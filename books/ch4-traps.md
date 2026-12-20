# 第 4 章 陷阱和系统调用（Chapter 4 Traps and system call）

> There are three kinds of event which cause the CPU to set aside ordinary execution of instructions and force a transfer of control to special code that handles the event. One situation is a system call, when a user program executes the `ecall` instruction to ask the kernel to do something for it. Another situation is an exception: an instruction (user or kernel) does something illegal, such as divide by zero or use an invalid virtual address. The third situation is a device *interrupt*, when a device signals that it needs attention, for example when the disk hardware finishes a read or write request.

有三种事件会导致 CPU 暂停正常的指令执行，并强制将执行流转移到处理该事件的特殊指令处。第一种情况是 “系统调用（system call）”，即用户程序执行 `ecall` 指令，发起对内核的请求，请求内核代替它执行某些操作。另一种情况是 “异常（exception）”：发生的场景是当一条（用户态或内核态的）指令执行了非法操作，例如除以零或访问了无效的虚拟地址。第三种情况是设备 *中断（interrupt）*，即设备主动发出信号，提醒处理器注意某个事件发生了，例如当磁盘硬件完成读写请求时。

> This book uses *trap* as a generic term for these situations. Typically whatever code was executing at the time of the trap will later need to resume, and shouldn’t need to be aware that anything special happened. That is, we often want traps to be transparent; this is particularly important for device interrupts, which the interrupted code typically doesn’t expect. The usual sequence is that a trap forces a transfer of control into the kernel; the kernel saves registers and other state so that execution can be resumed; the kernel executes appropriate handler code (e.g., a system call implementation or device driver); the kernel restores the saved state and returns from the trap; and the original code resumes where it left off.

在本书中使用 *陷阱（trap）* 作为这些情况的统称。通常，当 trap 发生时（被打断的）正在执行的指令序列稍后都需要恢复，并且从执行指令序列的角度来看并不需要知道发生了什么特殊情况。也就是说，我们通常希望 trap 是透明的；这对于设备中断尤其重要，因为被中断的代码通常对这种情况并没有预期。通常的顺序是：trap 强制将控制权转移到内核态；内核保存寄存器和其他状态，以便将来恢复执行；内核执行适当的处​​理程序代码（例如，系统调用函数或设备驱动程序）；内核恢复保存过的状态并从 trap 返回；原先的代码从被中断处继续恢复执行。

> The xv6 kernel handles all traps. This is natural for system calls. It makes sense for interrupts since isolation demands that user processes not directly use devices, and because only the kernel has the state needed for device handling. It also makes sense for exceptions since xv6 responds to all exceptions from user space by killing the offending program.

xv6 内核处理所有的 trap。这对于系统调用来说是很自然的。对于中断来说也说得通，因为隔离性要求用户进程不能直接使用设备，而且只有内核才拥有处理设备所需的状态。对于异常来说也同样成立，因为 xv6 对所有来自用户空间的异常都采取终止（kill）出错程序的方式。

> Xv6 trap handling proceeds in four stages: hardware actions taken by the RISC-V CPU, an assembly “vector” that prepares the way for kernel C code, a C trap handler that decides what to do with the trap, and the system call or device-driver service routine. While commonality among the three trap types suggests that a kernel could handle all traps with a single code path, it turns out to be convenient to have separate assembly vectors and C trap handlers for three distinct cases: traps from user space, traps from kernel space, and timer interrupts.

xv6 的 trap 处理分为四个阶段：RISC-V CPU 执行的硬件操作、为内核 C 代码做好准备的汇编 “向量（vector）”、决定如何处理 trap 的 C trap 处理程序，以及系统调用或设备驱动服务例程。虽然这三类 trap 的共性表明内核可以用一条代码路径处理所有 trap，但事实证明，针对三种不同的情况分别设置汇编向量和 C trap 处理程序更为方便：来自用户空间的 trap、来自内核空间的 trap，以及定时器中断。

## 4.1 RISC-V 的陷阱机制（RISC-V trap machinery）

> Each RISC-V CPU has a set of control registers that the kernel writes to tell the CPU how to handle traps, and that the kernel can read to find out about a trap that has occurred. The RISC-V documents contain the full story [1]. `riscv.h` (kernel/riscv.h:1) contains definitions that xv6 uses. Here’s an outline of the most important registers:

每个 RISC-V CPU 都有一组控制寄存器，内核通过写入这些寄存器来告诉 CPU 如何处理 trap，内核也可以读取这些寄存器来了解一个已发生的 trap。RISC-V 文档包含完整的内容 [1]。`riscv.h` (kernel/riscv.h:1) 包含了 xv6 所使用的定义。以下是一些最重要的寄存器的概述：

> - `stvec`: The kernel writes the address of its trap handler here; the RISC-V jumps here to handle a trap.
> - `sepc`: When a trap occurs, RISC-V saves the program counter here (since the `pc` is then overwritten with `stvec`). The `sret` (return from trap) instruction copies `sepc` to the `pc`. The kernel can write to `sepc` to control where `sret` goes.
> - `scause`: The RISC-V puts a number here that describes the reason for the trap.
> - `sscratch`: The kernel places a value here that comes in handy at the very start of a trap handler.
> - `sstatus`: The SIE bit in `sstatus` controls whether device interrupts are enabled. If the kernel clears SIE, the RISC-V will defer device interrupts until the kernel sets SIE. The SPP bit indicates whether a trap came from user mode or supervisor mode, and controls to what mode `sret` returns.

- `stvec`：内核在此处写入其 trap 处理程序的地址；RISC-V 会跳转到此处来处理 trap。
- `sepc`：当一个 trap 发生时，RISC-V 会在此处保存 “程序计数器（program counter）” 的值（因为此时 `pc` 会被 `stvec` 中的值覆盖）。指令 `sret`（ret 是 return 的缩写，表示从 trap 返回）将 `sepc` 的值复制到 `pc` 中。内核可以写 `sepc` 的值来控制执行 `sret` 后跳转到哪里。
- `scause`：RISC-V 在此处放置一个数字来描述 trap 发生的原因。
- `sscratch`：内核在此处放置一个值，该值在 trap 处理程序的最开始处会派上用场。
- `sstatus`：`sstatus` 中的 SIE 比特位控制是否启用设备中断。如果内核清除了 SIE 比特位，RISC-V 将推迟设备中断，直到内核重新设置 SIE 比特位。SPP 比特位指示发生 trap 时机器处于用户模式还是管理员模式，从而控制执行 `sret` 时返回到哪个模式。

> The above registers relate to traps handled in supervisor mode, and they cannot be read or written in user mode. There is an equivalent set of control registers for traps handled in machine mode; xv6 uses them only for the special case of timer interrupts.

上述寄存器与在管理员模式下处理的 trap 相关，在用户模式下它们无法被读取或写入。对于在机器模式下处理的 trap，还有一组等价的控制寄存器；xv6 仅在定时器中断这一特殊情况下使用它们。

> Each CPU on a multi-core chip has its own set of these registers, and more than one CPU may be handling a trap at any given time.

对于此类寄存器，在多核芯片上的每个 CPU 核都有一组，也就是说在任意给定时刻，每个 CPU 可以独立地处理自己的 trap。

> When it needs to force a trap, the RISC-V hardware does the following for all trap types (other than timer interrupts):
>
> 1. If the trap is a device interrupt, and the `sstatus` SIE bit is clear, don’t do any of the following.
> 2. Disable interrupts by clearing SIE.
> 3. Copy the `pc` to `sepc`.
> 4. Save the current mode (user or supervisor) in the SPP bit in `sstatus`.
> 5. Set `scause` to reflect the trap’s cause.
> 6. Set the mode to supervisor.
> 7. Copy `stvec` to the `pc`.
> 8. Start executing at the new `pc`.

当需要强制触发 trap 时，RISC-V 硬件对所有 trap 类型（定时器中断除外）执行以下操作：

1. 如果 trap 是设备中断，并且 `sstatus` 的 SIE 位已清零，则不会执行以下任何操作（译者注：即关中断情况下设备中断即使发生也不会触发 trap）。
2. 清除 SIE 比特位来禁用中断。
3. 将 `pc` 的值复制到寄存器 `sepc` 中。
4. 将当前模式（用户模式或管理员模式）保存在 `sstatus` 的 SPP 比特位中。
5. 设置寄存器 `scause` 以反映 trap 发生的原因。
6. 将模式设置为管理员模式。
7. 用寄存器 `stvec` 中的值覆盖 `pc`。
8. 根据 `pc` 中新的指令地址取指执行。

> Note that the CPU doesn’t switch to the kernel page table, doesn’t switch to a stack in the kernel, and doesn’t save any registers other than the `pc`. Kernel software must perform these tasks. One reason that the CPU does minimal work during a trap is to provide flexibility to software; for example, some operating systems don’t require a page table switch in some situations, which can increase performance.

请注意，（当 trap 发生时）CPU 不会自动切换到内核页表，也不会自动切换为使用内核栈，同时也不会保存除 `pc` 之外的任何寄存器。内核程序必须自己执行这些操作。CPU 在 trap 发生期间只执行少量工作的原因之一是为软件实现提供灵活性；例如，某些操作系统在某些情况下不要求切换页表，从而可以提高性能。

> You might wonder whether the CPU hardware’s trap handling sequence could be further simplified. For example, suppose that the CPU didn’t switch program counters. Then a trap could switch to supervisor mode while still running user instructions. Those user instructions could break the user/kernel isolation, for example by modifying the `satp` register to point to a page table that allowed accessing all of physical memory. It is thus important that the CPU switch to a kernel-specified instruction address, namely `stvec`.

你可能会想，CPU 硬件的 trap 处理流程是否还可以进一步简化。例如，假设 CPU 不切换程序计数器。那么 trap 可能在仍然执行用户指令的情况下切换到管理员模式。这些用户指令可能会破坏用户/内核隔离，例如通过修改 `satp` 寄存器，使其指向一个允许访问全部物理内存的页表。因此，CPU 必须切换到由内核指定的指令地址，即 `stvec`，这一点非常重要。

## 4.2 用户空间触发的陷阱（Traps from user space）

> A trap may occur while executing in user space if the user program makes a system call (`ecall` instruction), or does something illegal, or if a device interrupts. The high-level path of a trap from user space is `uservec` (kernel/trampoline.S:16), then `usertrap` (kernel/trap.c:37); and when returning, `usertrapret` (kernel/trap.c:90) and then `userret` (kernel/trampoline.S:16).

当用户程序在用户空间执行时，如果发起系统调用（执行 `ecall` 指令）、执行了非法操作，或者发生设备中断，都可能触发 trap。来自用户空间的 trap 的高层执行路径是 `uservec` (kernel/trampoline.S:16)，然后是 `usertrap` (kernel/trap.c:37)；返回时依次为 `usertrapret` (kernel/trap.c:90) 和 `userret` (kernel/trampoline.S:16)。

> Traps from user code are more challenging than from the kernel, since `satp` points to a user page table that doesn’t map the kernel, and the stack pointer may contain an invalid or even malicious value.

处理来自用户代码的 trap 比处理来自内核的 trap 更具挑战性，因为此时 `satp` 指向的用户页表并未映射内核，而且栈指针可能包含无效甚至恶意的值。

> Because the RISC-V hardware doesn’t switch page tables during a trap, the user page table must include a mapping for `uservec`, the trap vector instructions that `stvec` points to. `uservec` must switch `satp` to point to the kernel page table; in order to continue executing instructions after the switch, `uservec` must be mapped at the same address in the kernel page table as in the user page table.

由于 RISC-V 硬件在 trap 期间不会切换页表，用户页表必须包含对 `uservec` 的映射，即 `stvec` 所指向的 trap 向量指令。`uservec` 必须将 `satp` 切换为指向内核页表；为了在切换后继续执行指令，`uservec` 在内核页表中必须映射到与用户页表中相同的地址。

> Xv6 satisfies these constraints with a trampoline page that contains `uservec`. Xv6 maps the trampoline page at the same virtual address in the kernel page table and in every user page table. This virtual address is `TRAMPOLINE` (as we saw in Figure 2.3 and in Figure 3.3). The trampoline contents are set in `trampoline.S`, and (when executing user code) `stvec` is set to `uservec` (kernel/trampoline.S:16).

xv6 通过一个包含 `uservec` 的蹦床页（trampoline page）来满足这些约束。xv6 将蹦床页映射到内核页表和每个用户页表中的相同虚拟地址。这个虚拟地址就是 `TRAMPOLINE`（正如我们在图 2.3 和图 3.3 中所见）。蹦床页的内容在 `trampoline.S` 中设置，并且在执行用户代码时，`stvec` 被设置为 `uservec` (kernel/trampoline.S:16)。

> When `uservec` starts, all 32 registers contain values owned by the interrupted code. But `uservec` needs to be able to modify some registers in order to set `satp` and generate addresses at which to save the registers. RISC-V provides a helping hand in the form of the `sscratch` register. The `csrrw` instruction at the start of `uservec` swaps the contents of `a0` and `sscratch`. Now the user code’s `a0` is saved; `uservec` has one register (`a0`) to play with; and `a0` contains the value the kernel previously placed in `sscratch`.

当 `uservec` 开始执行时，全部 32 个寄存器都保存着被中断代码的值。但 `uservec` 需要能够修改一些寄存器，以便设置 `satp` 并生成用于保存寄存器的地址。RISC-V 以 `sscratch` 寄存器的形式提供了一种帮助。`uservec` 开头的 `csrrw` 指令交换 `a0` 和 `sscratch` 的内容。现在用户代码的 `a0` 已被保存；`uservec` 有一个寄存器（`a0`）可以自由使用；而 `a0` 中存放的是内核先前放入 `sscratch` 的值。

> `uservec`’s next task is to save the user registers. Before entering user space, the kernel previously set `sscratch` to point to a per-process trapframe that (among other things) has space to save all the user registers (kernel/proc.h:44). Because `satp` still refers to the user page table, `uservec` needs the trapframe to be mapped in the user address space. When creating each process, xv6 allocates a page for the process’s trapframe, and arranges for it always to be mapped at user virtual address `TRAPFRAME`, which is just below `TRAMPOLINE`. The process’s `p->trapframe` also points to the trapframe, though at its physical address so the kernel can use it through the kernel page table.

`uservec` 的下一个任务是保存用户寄存器。在进入用户空间之前，内核先前已将 `sscratch` 设置为指向一个每进程的 trapframe，其中（除其他内容外）有保存所有用户寄存器的空间 (kernel/proc.h:44)。由于 `satp` 仍然指向用户页表，`uservec` 需要 trapframe 被映射到用户地址空间中。在创建每个进程时，xv6 为该进程的 trapframe 分配一个页，并安排它总是映射到用户虚拟地址 `TRAPFRAME`，该地址正好位于 `TRAMPOLINE` 下方。进程的 `p->trapframe` 也指向该 trapframe，不过保存的是其物理地址，以便内核可以通过内核页表使用它。

> Thus after swapping `a0` and `sscratch`, `a0` holds a pointer to the current process’s trapframe. `uservec` now saves all user registers there, including the user’s `a0`, read from `sscratch`.

因此，在交换 `a0` 和 `sscratch` 之后，`a0` 中保存着指向当前进程 trapframe 的指针。`uservec` 现在将所有用户寄存器保存到那里，包括从 `sscratch` 中读出的用户 `a0`。

> The trapframe contains pointers to the current process’s kernel stack, the current CPU’s hartid, the address of `usertrap`, and the address of the kernel page table. `uservec` retrieves these values, switches `satp` to the kernel page table, and calls `usertrap`.

trapframe 中包含指向当前进程内核栈、当前 CPU 的 hartid、`usertrap` 的地址以及内核页表地址的指针。`uservec` 取出这些值，将 `satp` 切换为内核页表，并调用 `usertrap`。

> The job of `usertrap` is to determine the cause of the trap, process it, and return (kernel/trap.c:37). As mentioned above, it first changes `stvec` so that a trap while in the kernel will be handled by `kernelvec`. It saves the `sepc` (the saved user program counter), again because there might be a process switch in `usertrap` that could cause `sepc` to be overwritten. If the trap is a system call, `syscall` handles it; if a device interrupt, `devintr`; otherwise it’s an exception, and the kernel kills the faulting process. The system call path adds four to the saved user pc because RISC-V, in the case of a system call, leaves the program pointer pointing to the `ecall` instruction. On the way out, `usertrap` checks if the process has been killed or should yield the CPU (if this trap is a timer interrupt).

`usertrap` 的工作是确定 trap 的原因、处理它并返回 (kernel/trap.c:37)。如上所述，它首先修改 `stvec`，以便在内核中发生 trap 时由 `kernelvec` 处理。它保存 `sepc`（已保存的用户程序计数器），同样是因为 `usertrap` 中可能发生进程切换，从而导致 `sepc` 被覆盖。如果 trap 是系统调用，则由 `syscall` 处理；如果是设备中断，则由 `devintr` 处理；否则就是异常，内核会终止出错的进程。系统调用路径会在已保存的用户 pc 上加 4，因为在系统调用的情况下，RISC-V 会让程序指针仍指向 `ecall` 指令。返回途中，`usertrap` 会检查进程是否已被终止，或者是否应该让出 CPU（如果该 trap 是定时器中断）。

> The first step in returning to user space is the call to `usertrapret` (kernel/trap.c:90). This function sets up the RISC-V control registers to prepare for a future trap from user space. This involves changing `stvec` to refer to `uservec`, preparing the trapframe fields that `uservec` relies on, and setting `sepc` to the previously saved user program counter. At the end, `usertrapret` calls `userret` on the trampoline page that is mapped in both user and kernel page tables; the reason is that assembly code in `userret` will switch page tables.

返回用户空间的第一步是调用 `usertrapret` (kernel/trap.c:90)。该函数设置 RISC-V 控制寄存器，为将来来自用户空间的 trap 做准备。这包括将 `stvec` 改为指向 `uservec`、准备 `uservec` 所依赖的 trapframe 字段，以及将 `sepc` 设置为先前保存的用户程序计数器。最后，`usertrapret` 调用 `userret`，后者位于同时映射在用户页表和内核页表中的蹦床页上；原因在于 `userret` 中的汇编代码将切换页表。

> `usertrapret`’s call to `userret` passes a pointer to the process’s user page table in `a0` and `TRAPFRAME` in `a1` (kernel/trampoline.S:88). `userret` switches `satp` to the process’s user page table. Recall that the user page table maps both the trampoline page and `TRAPFRAME`, but nothing else from the kernel. Again, the fact that the trampoline page is mapped at the same virtual address in user and kernel page tables is what allows `uservec` to keep executing after changing `satp`. `userret` copies the trapframe’s saved user `a0` to `sscratch` in preparation for a later swap with `TRAPFRAME`. From this point on, the only data `userret` can use is the register contents and the content of the trapframe. Next `userret` restores saved user registers from the trapframe, does a final swap of `a0` and `sscratch` to restore the user `a0` and save `TRAPFRAME` for the next trap, and uses `sret` to return to user space.

`usertrapret` 对 `userret` 的调用通过 `a0` 传递进程用户页表的指针，并通过 `a1` 传递 `TRAPFRAME` (kernel/trampoline.S:88)。`userret` 将 `satp` 切换为进程的用户页表。回想一下，用户页表同时映射了蹦床页和 `TRAPFRAME`，但不映射内核的其他内容。再次说明，蹦床页在用户页表和内核页表中映射到相同的虚拟地址，这正是 `uservec` 在更改 `satp` 后仍能继续执行的原因。`userret` 将 trapframe 中保存的用户 `a0` 复制到 `sscratch`，为之后与 `TRAPFRAME` 交换做准备。从此时起，`userret` 唯一能使用的数据是寄存器内容和 trapframe 的内容。接下来，`userret` 从 trapframe 恢复保存的用户寄存器，对 `a0` 和 `sscratch` 做最后一次交换，以恢复用户 `a0` 并为下一次 trap 保存 `TRAPFRAME`，然后使用 `sret` 返回用户空间。

## 4.3 代码讲解：执行系统调用（Code: Calling system calls）

> Chapter 2 ended with `initcode.S` invoking the `exec` system call (user/initcode.S:11). Let’s look at how the user call makes its way to the `exec` system call’s implementation in the kernel.

第 2 章以 `initcode.S` 调用 `exec` 系统调用 (user/initcode.S:11) 结束。让我们看看用户调用是如何进入内核对 `exec` 系统调用的实现的。

> The user code places the arguments for `exec` in registers `a0` and `a1`, and puts the system call number in `a7`. System call numbers match the entries in the `syscalls` array, a table of function pointers (kernel/syscall.c:108). The `ecall` instruction traps into the kernel and executes `uservec`, `usertrap`, and then `syscall`, as we saw above.

用户代码将 `exec` 的参数放在寄存器 `a0` 和 `a1` 中，并将系统调用号放在 `a7` 中。系统调用号与 `syscalls` 数组（一个函数指针表）中的条目相匹配 (kernel/syscall.c:108)。`ecall` 指令陷入内核，并依次执行 `uservec`、`usertrap` 和 `syscall`，正如我们在上面看到的那样。

> `syscall` (kernel/syscall.c:133) retrieves the system call number from the saved `a7` in the trapframe and uses it to index into `syscalls`. For the first system call, `a7` contains `SYS_exec` (kernel/syscall.h:8), resulting in a call to the system call implementation function `sys_exec`.

`syscall` (kernel/syscall.c:133) 从 trapframe 中保存的 `a7` 取出系统调用号，并用它作为 `syscalls` 的索引。对于第一个系统调用，`a7` 中包含 `SYS_exec` (kernel/syscall.h:8)，从而调用系统调用实现函数 `sys_exec`。

> When the system call implementation function returns, `syscall` records its return value in `p->trapframe->a0`. This will cause the original user-space call to `exec()` to return that value, since the C calling convention on RISC-V places return values in `a0`. System calls conventionally return negative numbers to indicate errors, and zero or positive numbers for success. If the system call number is invalid, `syscall` prints an error and returns −1.

当系统调用实现函数返回时，`syscall` 会将其返回值记录到 `p->trapframe->a0` 中。这将使原先用户空间对 `exec()` 的调用返回该值，因为 RISC-V 上的 C 调用约定将返回值放在 `a0` 中。系统调用通常返回负数表示错误，返回零或正数表示成功。如果系统调用号无效，`syscall` 会打印错误并返回 -1。

## 4.4 代码讲解：系统调用参数（Code: System call arguments）

> System call implementations in the kernel need to find the arguments passed by user code. Because user code calls system call wrapper functions, the arguments are initially where the RISC-V C calling convention places them: in registers. The kernel trap code saves user registers to the current process’s trap frame, where kernel code can find them. The functions `argint`, `argaddr`, and `argfd` retrieve the *n*’th system call argument from the trap frame as an integer, pointer, or a file descriptor. They all call `argraw` to retrieve the appropriate saved user register (kernel/syscall.c:35).

内核中的系统调用实现需要找到用户代码传入的参数。由于用户代码调用的是系统调用的封装函数，参数最初位于 RISC-V C 调用约定所放置的位置：寄存器中。内核的 trap 代码将用户寄存器保存到当前进程的 trapframe 中，内核代码可以在那里找到它们。函数 `argint`、`argaddr` 和 `argfd` 从 trapframe 中取出第 *n* 个系统调用参数，分别作为整数、指针或文件描述符。它们都调用 `argraw` 来取出相应的已保存用户寄存器 (kernel/syscall.c:35)。

> Some system calls pass pointers as arguments, and the kernel must use those pointers to read or write user memory. The `exec` system call, for example, passes the kernel an array of pointers referring to string arguments in user space. These pointers pose two challenges. First, the user program may be buggy or malicious, and may pass the kernel an invalid pointer or a pointer intended to trick the kernel into accessing kernel memory instead of user memory. Second, the xv6 kernel page table mappings are not the same as the user page table mappings, so the kernel cannot use ordinary instructions to load or store from user-supplied addresses.

一些系统调用通过参数传递指针，内核需要使用这些指针来读取或写入用户内存。例如，`exec` 系统调用向内核传递一个指向用户空间中字符串参数的指针数组。这些指针带来了两个挑战。首先，用户程序可能存在缺陷或者纯粹怀有恶意，它们可能会向内核传递无效指针，或传递一个指针试图诱骗内核进而访问内核内存而不是用户内存。其次，由于 xv6 内核页表与用户页表的映射方式不同，因此内核无法直接使用普通指令从用户提供的地址读取或存储数据。

> The kernel implements functions that safely transfer data to and from user-supplied addresses. `fetchstr` is an example (kernel/syscall.c:25). File system calls such as `exec` use `fetchstr` to retrieve string file-name arguments from user space. `fetchstr` calls `copyinstr` to do the hard work.

内核实现了安全地根据用户提供的地址传输数据的函数。例如 `fetchstr` (kernel/syscall.c:25)。诸如 `exec` 之类的系统调用通过使用 `fetchstr` 从用户空间获取字符串形式的文件名参数。`fetchstr` 中通过调用 `copyinstr` 来完成这项复杂的工作。

> `copyinstr` (kernel/vm.c:406) copies up to `max` bytes to `dst` from virtual address `srcva` in the user page table `pagetable`. It uses `walkaddr` (which calls `walk`) to walk the page table in software to determine the physical address `pa0` for `srcva`. Since the kernel maps all physical RAM addresses to the same kernel virtual address, `copyinstr` can directly copy string bytes from `pa0` to `dst`. `walkaddr` (kernel/vm.c:95) checks that the user-supplied virtual address is part of the process’s user address space, so programs cannot trick the kernel into reading other memory. A similar function, `copyout`, copies data from the kernel to a user-supplied address.

`copyinstr` (kernel/vm.c:406) 从用户页表 `pagetable` 中的虚拟地址 `srcva` 复制最多 `max` 个字节到 `dst`。它使用 `walkaddr`（其内部调用 `walk`）在软件中遍历页表，以确定 `srcva` 对应的物理地址 `pa0`。由于内核将所有物理 RAM 地址映射到相同的内核虚拟地址，`copyinstr` 可以直接将字符串字节从 `pa0` 复制到 `dst`。`walkaddr` (kernel/vm.c:95) 检查用户提供的虚拟地址是否属于进程的用户地址空间，因此程序无法诱骗内核读取其他内存。类似的函数 `copyout` 将数据从内核复制到用户提供的地址。

## 4.5 内核空间触发的陷阱（Traps from kernel space）

> Xv6 configures the CPU trap registers somewhat differently depending on whether user or kernel code is executing. When the kernel is executing on a CPU, the kernel points `stvec` to the assembly code at `kernelvec` (kernel/kernelvec.S:10). Since xv6 is already in the kernel, `kernelvec` can rely on `satp` being set to the kernel page table, and on the stack pointer referring to a valid kernel stack. `kernelvec` saves all registers so that the interrupted code can eventually resume without disturbance.

xv6 根据当前执行的是用户代码还是内核代码，对 CPU 的 trap 寄存器进行略微不同的配置。当内核在某个 CPU 上执行时，内核将 `stvec` 指向 `kernelvec` 处的汇编代码 (kernel/kernelvec.S:10)。由于 xv6 已经处于内核中，`kernelvec` 可以假定 `satp` 已被设置为内核页表，且栈指针指向有效的内核栈。`kernelvec` 保存所有寄存器，以便被中断的代码最终能够不受干扰地恢复执行。

> `kernelvec` saves the registers on the stack of the interrupted kernel thread, which makes sense because the register values belong to that thread. This is particularly important if the trap causes a switch to a different thread – in that case the trap will actually return on the stack of the new thread, leaving the interrupted thread’s saved registers safely on its stack.

`kernelvec` 将寄存器保存在被中断的内核线程的栈中，这么做是合理的，因为每个线程需要独立地保存一份自己被中断时的寄存器上下文信息。尤其重要的是我们需要意识到 trap 发生时可能导致线程切换，一旦发生线程切换，trap 返回时我们就可以从新线程的栈中恢复寄存器上下文，而同时被中断的线程的寄存器信息则被保存在自己的栈中，这也是安全的。

> `kernelvec` jumps to `kerneltrap` (kernel/trap.c:134) after saving registers. `kerneltrap` is prepared for two types of traps: device interrrupts and exceptions. It calls `devintr` (kernel/trap.c:177) to check for and handle the former. If the trap isn’t a device interrupt, it must be an exception, and that is always a fatal error if it occurs in the xv6 kernel; the kernel calls `panic` and stops executing.

保存好寄存器后，`kernelvec` 跳转到 `kerneltrap` (kernel/trap.c:134)。`kerneltrap` 可处理两种类型的 trap：设备中断和异常。它调用 `devintr` (kernel/trap.c:177) 来检查并处理前者。如果 trap 不是设备中断，则一定是异常，而对于 xv6 来说，内核态中发生的异常都被认为是一种致命的错误；内核会调用 `panic` 停止内核的执行。

> If `kerneltrap` was called due to a timer interrupt, and a process’s kernel thread is running (rather than a scheduler thread), `kerneltrap` calls `yield` to give other threads a chance to run. At some point one of those threads will yield, and let our thread and its `kerneltrap` resume again. Chapter 7 explains what happens in `yield`.

对于定时器中断触发执行 `kerneltrap` 的情况，如果被打断的是普通的进程的内核线程（而不是调度器线程），`kerneltrap` 会调用 `yield` 让其他线程有机会运行。此后的某个时刻，当其他运行的线程中的某一个让出处理器时，我们这里先前让出处理器的线程会再次恢复运行并完成 `kerneltrap`。第 7 章将解释 `yield` 中发生的细节。

> When `kerneltrap`’s work is done, it needs to return to whatever code was interrupted by the trap. Because a `yield` may have disturbed the saved `sepc` and the saved previous mode in `sstatus`, `kerneltrap` saves them when it starts. It now restores those control registers and returns to `kernelvec` (kernel/kernelvec.S:48). `kernelvec` pops the saved registers from the stack and executes `sret`, which copies `sepc` to `pc` and resumes the interrupted kernel code.

当 `kerneltrap` 的工作完成后，它需要返回到被 trap 中断的代码。考虑到这期间可能发生过 `yield` 导致已保存的 `sepc` 和 `sstatus` 中保存的先前模式被修改，我们在刚进入 `kerneltrap` 时会保存它们的值。在 `kerneltrap` 的最后会恢复这些控制寄存器并返回到 `kernelvec` (kernel/kernelvec.S:48)。`kernelvec` 会从栈中弹出保存的寄存器上下文并执行 `sret`，这条指令会将 `sepc` 复制到 `pc`，并恢复执行被中断的内核代码。

> It’s worth thinking through how the trap return happens if `kerneltrap` called `yield` due to a timer interrupt.

对于定时器中断所导致的 `kerneltrap` 调用 `yield` 的情况，值得深入思考一下 trap 的返回是如何发生的。

> Xv6 sets a CPU’s `stvec` to `kernelvec` when that CPU enters the kernel from user space; you can see this in `usertrap` (kernel/trap.c:29). There’s a window of time when the kernel is executing but `stvec` is set to `uservec`, and it’s crucial that device interrupts be disabled during that window. Luckily the RISC-V always disables interrupts when it starts to take a trap, and xv6 doesn’t enable them again until after it sets `stvec`.

当 CPU 从用户态进入内核时，xv6 会将 CPU 的 `stvec` 设置为 `kernelvec`；你可以在 `usertrap` (kernel/trap.c:29 译者注：原文这里貌似写错了，应该是 37 行) 中看到这一点。在内核开始执行但 `stvec` 仍设置为 `uservec` 的时间段内，至关重要的一点是在此期间必须禁用设备中断。所幸的是，RISC-V 规定当 trap 发生时硬件会自动禁用中断，而 xv6 直到设置 `stvec` 后才会再次启用中断。

## 4.6 缺页异常（Page-fault exceptions）

> Xv6’s response to exceptions is quite boring: if an exception happens in user space, the kernel kills the faulting process. If an exception happens in the kernel, the kernel panics. Real operating systems often respond in much more interesting ways.

xv6 对异常的处理相当简单粗暴：如果异常发生在用户空间，内核会终止触发异常的进程。如果异常发生在内核，内核则直接 “崩溃 (panic)”。真正的操作系统通常会以更复杂的方式处理异常。

> As an example, many kernels use page faults to implement *copy-on-write (COW) fork*. To explain copy-on-write fork, consider xv6’s `fork`, described in Chapter 3. `fork` causes the child to have the same memory content as the parent, by calling `uvmcopy` (kernel/vm.c:309) to allocate physical memory for the child and copy the parent’s memory into it. It would be more efficient if the child and parent could share the parent’s physical memory. A straightforward implementation of this would not work, however, since it would cause the parent and child to disrupt each other’s execution with their writes to the shared stack and heap.

例如，许多内核使用缺页异常来实现 *写时复制（copy-on-write，COW）fork*。为了解释写时复制 fork，考虑第 3 章描述的 xv6 的 `fork`。`fork` 通过调用 `uvmcopy` (kernel/vm.c:309) 为子进程分配物理内存并将父进程的内存复制到其中，从而使子进程拥有与父进程相同的内存内容。如果子进程和父进程能够共享父进程的物理内存，效率会更高。然而，这种直接的实现方式并不可行，因为它会导致父进程和子进程对共享栈和堆的写入相互干扰对方的执行。

> Parent and child can safely share phyical memory using copy-on-write fork, driven by page faults. When a CPU cannot translate a virtual address to a physical address, the CPU generates a page-fault exception. RISC-V has three different kinds of page fault: load page faults (when a load instruction cannot translate its virtual address), store page faults (when a store instruction cannot translate its virtual address), and instruction page faults (when the address for an instruction doesn’t translate). The value in the `scause` register indicates the type of the page fault and the `stval` register contains the address that couldn’t be translated.

父进程和子进程可以通过由缺页异常驱动的写时复制 fork 安全地共享物理内存。当 CPU 无法将虚拟地址转换为物理地址时，CPU 会产生缺页异常。RISC-V 有三种不同的缺页异常：加载页异常（当加载指令无法转换其虚拟地址时）、存储页异常（当存储指令无法转换其虚拟地址时）和指令页异常（当指令的地址无法转换时）。`scause` 寄存器中的值指示缺页异常的类型，`stval` 寄存器则包含无法转换的地址。

> The basic plan in COW fork is for the parent and child to initially share all physical pages, but to map them read-only. Thus, when the child or parent executes a store instruction, the RISC-V CPU raises a page-fault exception. In response to this exception, the kernel makes a copy of the page that contains the faulted address. It maps one copy read/write in the child’s address space and the other copy read/write in the parent’s address space. After updating the page tables, the kernel resumes the faulting process at the instruction that caused the fault. Because the kernel has updated the relevant PTE to allow writes, the faulting instruction will now execute without a fault.

COW fork 的基本方案是让父进程和子进程最初共享所有物理页，但将它们映射为只读。因此，当子进程或父进程执行存储指令时，RISC-V CPU 会触发缺页异常。作为对该异常的响应，内核复制包含出错地址的那个页。它将一份副本以读/写方式映射到子进程的地址空间，将另一份副本以读/写方式映射到父进程的地址空间。更新页表之后，内核在导致出错的指令处恢复出错进程的执行。由于内核已更新相关 PTE 以允许写入，出错指令现在将不再触发异常而顺利执行。

> This COW plan works well for `fork`, because often the child calls `exec` immediately after the `fork`, replacing its address space with a new address space. In that common case, the child will experience only a few page faults, and the kernel can avoid making a complete copy. Furthermore, COW fork is transparent: no modifications to applications are necessary for them to benefit.

这个 COW 方案对 `fork` 很有效，因为子进程常常在 `fork` 之后立即调用 `exec`，用新的地址空间替换其地址空间。在这种常见情况下，子进程只会经历少量缺页异常，内核也就可以避免进行完整的复制。此外，COW fork 是透明的：无需对应用程序做任何修改即可从中受益。

> The combination of page tables and page faults opens up a wide-range of interesting possibilities other than COW fork. Another widely-used feature is called *lazy allocation*, which has two parts. First, when an application calls `sbrk`, the kernel grows the address space, but marks the new addresses as not valid in the page table. Second, on a page fault on one of those new addresses, the kernel allocates physical memory and maps it into the page table. Since applications often ask for more memory than they need, lazy allocation is a win: the kernel allocates memory only when the application actually uses it. Like COW fork, the kernel can implement this feature transparently to applications.

除 COW fork 之外，页表与缺页异常的结合还开启了广泛而有趣的可能性。另一个广泛使用的特性称为 *延迟分配（lazy allocation）*，它包含两部分。首先，当应用程序调用 `sbrk` 时，内核会扩大地址空间，但在页表中将新地址标记为无效。其次，当这些新地址之一发生缺页异常时，内核分配物理内存并将其映射到页表中。由于应用程序经常请求超出其需要的内存，延迟分配是一种优势：内核只在应用程序实际使用内存时才分配内存。与 COW fork 一样，内核可以实现此特性且对应用程序透明。

> Yet another widely-used feature that exploits page faults is *paging from disk*. If applications need more memory than the available physical RAM, the kernel can evict some pages: write them to a storage device such as a disk and mark their PTEs as not valid. If an application reads or writes an evicted page, the CPU will experience a page fault. The kernel can then inspect the faulting address. If the address belongs to a page that is on disk, the kernel allocates a page of physical memory, reads the page from disk to that memory, updates the PTE to be valid and refer to that memory, and resumes the application. To make room for the page, the kernel may have to evict another page. This feature requires no changes to applications, and works well if applications have locality of reference (i.e., they use only a subset of their memory at any given time).

还有一个利用缺页异常的广泛使用的特性是 *从磁盘分页（paging from disk）*。如果应用程序需要的内存超过可用的物理 RAM，内核可以驱逐（evict）一些页：将它们写入诸如磁盘之类的存储设备，并将其 PTE 标记为无效。如果应用程序读取或写入已被驱逐的页，CPU 就会发生缺页异常。内核随后可以检查出错的地址。如果该地址属于磁盘上的某个页，内核就分配一个物理内存页，将该页从磁盘读入该内存，更新 PTE 使其有效并指向该内存，然后恢复应用程序的执行。为了给该页腾出空间，内核可能不得不驱逐另一个页。此特性无需对应用程序做任何修改，并且在应用程序具有引用局部性（即任意时刻只使用其内存的一个子集）时效果良好。

> Other features that combine paging and page-fault exceptions include automatically extending stacks and *memory-mapped files*.

结合分页和缺页异常的其他特性还包括自动扩展栈和 *内存映射文件（memory-mapped files）*。

## 4.7 现实世界（Real world）

> The need for special trampoline pages could be eliminated if kernel memory were mapped into every process’s user page table (with appropriate PTE permission flags). That would also eliminate the need for a page table switch when trapping from user space into the kernel. That in turn would allow system call implementations in the kernel to take advantage of the current process’s user memory being mapped, allowing kernel code to directly dereference user pointers. Many operating systems have used these ideas to increase efficiency. Xv6 avoids them in order to reduce the chances of security bugs in the kernel due to inadvertent use of user pointers, and to reduce some complexity that would be required to ensure that user and kernel virtual addresses don’t overlap.

如果将内核内存映射到每个进程的用户页表中（并设置适当的 PTE 权限标志），就可以消除对特殊蹦床页的需求。这也将消除从用户空间陷入内核时切换页表的需要。这反过来又允许内核中的系统调用实现利用当前进程已映射的用户内存，使内核代码可以直接解引用用户指针。许多操作系统已利用这些思路来提高效率。xv6 避免这样做，是为了减少因无意中使用用户指针而导致内核安全漏洞的可能性，并减少为确保用户虚拟地址和内核虚拟地址不重叠所需的一些复杂性。

## 4.8 练习（Exercises）

> 1. The functions `copyin` and `copyinstr` walk the user page table in software. Set up the kernel page table so that the kernel has the user program mapped, and `copyin` and `copyinstr` can use `memcpy` to copy system call arguments into kernel space, relying on the hardware to do the page table walk.

1. 函数 `copyin` 和 `copyinstr` 在软件中遍历用户页表。设置内核页表，使内核映射用户程序，并让 `copyin` 和 `copyinstr` 可以使用 `memcpy` 将系统调用参数复制到内核空间，依赖硬件完成页表遍历。

> 2. Implement lazy memory allocation

2. 实现 lazy memory allocation.

> 3. Implement COW fork

3. 实现 COW fork。
