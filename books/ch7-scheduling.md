# 第 7 章 调度（Chapter 7 Scheduling）

> Any operating system is likely to run with more processes than the computer has CPUs, so a plan is needed to time-share the CPUs among the processes. Ideally the sharing would be transparent to user processes. A common approach is to provide each process with the illusion that it has its own virtual CPU by *multiplexing* the processes onto the hardware CPUs. This chapter explains how xv6 achieves this multiplexing.

一个操作系统上运行的进程数几乎总会超过计算机上处理器的数量，因此需要一个方案，在进程之间分时共享处理器。理想情况下，这种共享对用户进程透明。一种常见的方法是让进程 *复用（multiplex）* 硬件（处理器），让每个进程都感觉拥有自己专有的虚拟处理器。本章将解释 xv6 如何实现这种复用。

## 7.1 复用（Multiplexing）

> Xv6 multiplexes by switching each CPU from one process to another in two situations. First, xv6’s `sleep` and `wakeup` mechanism switches when a process waits for device or pipe I/O to complete, or waits for a child to exit, or waits in the `sleep` system call. Second, xv6 periodically forces a switch to cope with processes that compute for long periods without sleeping. This multiplexing creates the illusion that each process has its own CPU, just as xv6 uses the memory allocator and hardware page tables to create the illusion that each process has its own memory.

xv6 在两种情况下通过在一个处理器上从一个进程切换到另一个进程来实现复用。第一种情况是，当进程等待设备或管道 I/O 完成、等待子进程退出，或者在 `sleep` 系统调用中等待时，xv6 的 `sleep` 和 `wakeup` 机制会进行切换。第二种情况是，xv6 会定期强制切换，以应对那些长时间计算而不睡眠的进程。这种复用营造出每个进程都拥有自己处理器的错觉，就像 xv6 使用内存分配器和硬件页表营造出每个进程都拥有自己内存的错觉一样。

> Implementing multiplexing poses a few challenges. First, how to switch from one process to another? Although the idea of context switching is simple, the implementation is some of the most opaque code in xv6. Second, how to force switches in a way that is transparent to user processes? Xv6 uses the standard technique of driving context switches with timer interrupts. Third, many CPUs may be switching among processes concurrently, and a locking plan is necessary to avoid races. Fourth, a process’s memory and other resources must be freed when the process exits, but it cannot do all of this itself because (for example) it can’t free its own kernel stack while still using it. Fifth, each core of a multi-core machine must remember which process it is executing so that system calls affect the correct process’s kernel state. Finally, `sleep` and `wakeup` allow a process to give up the CPU and sleep waiting for an event, and allows another process to wake the first process up. Care is needed to avoid races that result in the loss of wakeup notifications. Xv6 tries to solve these problems as simply as possible, but nevertheless the resulting code is tricky.

实现复用面临一些挑战。首先，如何从一个进程切换到另一个进程？上下文切换的思想虽然简单，但其实现却是 xv6 中最晦涩难懂的代码之一。其次，如何以对用户进程透明的方式强制切换？xv6 采用标准技术，用定时器中断来驱动上下文切换。第三，多个处理器可能同时在不同进程之间切换，因此需要一套加锁方案来避免竞争。第四，进程退出时必须释放其内存和其他资源，但进程无法自行完成所有这些操作，因为（例如）它无法在仍使用自己的内核栈时释放该内核栈。第五，多核机器的每个核必须记住它正在执行哪个进程，以便系统调用作用于正确进程的内核状态。最后，`sleep` 和 `wakeup` 允许一个进程放弃处理器并睡眠等待某个事件，也允许另一个进程唤醒第一个进程。需要小心避免导致唤醒通知丢失的竞争。xv6 试图尽可能简单地解决这些问题，但即便如此，最终得到的代码依然很棘手。

![](./figures/figure-7.1.png)

*图 7.1：从一个用户进程切换到另一个用户进程。本示例中 xv6 运行在单 CPU 上（因此只有一个调度器线程）。*

## 7.2 代码讲解：上下文切换（Code: Context switching）

> Figure 7.1 outlines the steps involved in switching from one user process to another: a user-kernel transition (system call or interrupt) to the old process’s kernel thread, a context switch to the current CPU’s scheduler thread, a context switch to a new process’s kernel thread, and a trap return to the user-level process. The xv6 scheduler has a dedicated thread (saved registers and stack) per CPU because it is not safe for the scheduler to execute on the old process’s kernel stack: some other core might wake the process up and run it, and it would be a disaster to use the same stack on two different cores. In this section we’ll examine the mechanics of switching between a kernel thread and a scheduler thread.

图 7.1 概述了从一个用户进程切换到另一个用户进程所涉及的步骤：从用户态陷入内核（系统调用或中断）进入旧进程的内核线程，上下文切换到当前处理器的 scheduler 线程，再上下文切换到新进程的内核线程，最后从 trap 返回用户态进程。xv6 的 scheduler 为每个处理器都有一个专有的线程（保存的寄存器和栈），因为让 scheduler 在旧进程的内核栈上执行是不安全的：其他核可能会唤醒该进程并运行它，若在两个不同的核上使用同一个栈将是一场灾难。在本节中，我们将研究在内核线程和 scheduler 线程之间切换的机制。

> Switching from one thread to another involves saving the old thread’s CPU registers, and restoring the previously-saved registers of the new thread; the fact that the stack pointer and program counter are saved and restored means that the CPU will switch stacks and switch what code it is executing.

从一个线程切换到另一个线程涉及保存旧线程的 CPU 寄存器，并为新线程恢复以前保存的寄存器；切换上下文涉及保存和恢复 “栈指针（stack pointer）” 以及 “程序计数器（program counter）”，这说明 CPU 会切换栈以及切换正在执行的指令序列。

> The function `swtch` performs the saves and restores for a kernel thread switch. `swtch` doesn’t directly know about threads; it just saves and restores register sets, called *contexts*. When it is time for a process to give up the CPU, the process’s kernel thread calls `swtch` to save its own context and return to the scheduler context. Each context is contained in a `struct context` (kernel/proc.h:2), itself contained in a process’s `struct proc` or a CPU’s `struct cpu`. `swtch` takes two arguments: `struct context *old` and `struct context *new`. It saves the current registers in `old`, loads registers from `new`, and returns.

函数 `swtch` 在内核线程切换时执行保存和恢复操作。`swtch` 并不直接了解线程；它只是保存和恢复寄存器组，我们称之为 *上下文（context）*。当进程需要放弃处理器时，该进程的内核线程会调用 `swtch` 保存自己的上下文，并返回到 scheduler 的上下文。每个上下文都保存在一个 `struct context`（kernel/proc.h:2）中，而后者本身又包含在进程的 `struct proc` 或处理器的 `struct cpu` 中。`swtch` 接受两个参数：`struct context *old` 和 `struct context *new`。它将当前寄存器保存在 `old` 中，从 `new` 中加载寄存器，然后返回。

> Let’s follow a process through `swtch` into the scheduler. We saw in Chapter 4 that one possibility at the end of an interrupt is that `usertrap` calls `yield`. `yield` in turn calls `sched`, which calls `swtch` to save the current context in `p->context` and switch to the scheduler context previously saved in `cpu->scheduler` (kernel/proc.c:509).

让我们跟踪一个进程通过 `swtch` 进入 scheduler 的过程。我们在第 4 章中看到，中断处理结束时的一种可能性是 `usertrap` 调用 `yield`。`yield` 接着调用 `sched`，`sched` 调用 `swtch` 将当前上下文保存在 `p->context` 中，并切换到先前保存在 `cpu->scheduler` 中的 scheduler 上下文 (kernel/proc.c:509)。

> `swtch` (kernel/swtch.S:3) saves only callee-saved registers; caller-saved registers are saved on the stack (if needed) by the calling C code. `swtch` knows the offset of each register’s field in `struct context`. It does not save the program counter. Instead, `swtch` saves the `ra` register, which holds the return address from which `swtch` was called. Now `swtch` restores registers from the new context, which holds register values saved by a previous `swtch`. When `swtch` returns, it returns to the instructions pointed to by the restored `ra` register, that is, the instruction from which the new thread previously called `swtch`. In addition, it returns on the new thread’s stack.

`swtch` (kernel/swtch.S:3) 仅保存 “被调用方负责保存（callee-saved）” 的寄存器；而 “调用方负责保存（caller-saved）” 的寄存器由调用它的 C 代码在需要时保存在栈上。`swtch` 知道 `struct context` 中每个寄存器字段的偏移量。它不保存程序计数器（program counter）。相反，`swtch` 保存 `ra` 寄存器，该寄存器保存了调用 `swtch` 时的返回地址。随后 `swtch` 从新的上下文中恢复寄存器，其中保存着上一次 `swtch` 保存的寄存器值。当 `swtch` 返回时，它返回到恢复后的 `ra` 寄存器所指向的指令，即新线程先前调用 `swtch` 的那条指令。此外，它在新线程的栈上返回。

> In our example, `sched` called `swtch` to switch to `cpu->scheduler`, the per-CPU scheduler context. That context had been saved by `scheduler`’s call to `swtch` (kernel/proc.c:475). When the `swtch` we have been tracing returns, it returns not to `sched` but to `scheduler`, and its stack pointer points at the current CPU’s scheduler stack.

在我们的示例中，`sched` 调用 `swtch` 切换到 `cpu->scheduler`，即每个处理器专有的 scheduler 上下文。该上下文是在过去由 `scheduler` 调用 `swtch` 时保存的 (kernel/proc.c:475)。当我们一直跟踪的这个 `swtch` 返回时，它返回到的不是 `sched`，而是 `scheduler`，同时其栈指针指向当前处理器的 scheduler 栈。

## 7.3 代码讲解：调度（Code: Scheduling）

> The last section looked at the low-level details of `swtch`; now let’s take `swtch` as a given and examine switching from one process’s kernel thread through the scheduler to another process. The scheduler exists in the form of a special thread per CPU, each running the `scheduler` function. This function is in charge of choosing which process to run next. A process that wants to give up the CPU must acquire its own process lock `p->lock`, release any other locks it is holding, update its own state (`p->state`), and then call `sched`. `Yield` (kernel/proc.c:515) follows this convention, as do `sleep` and `exit`, which we will examine later. `Sched` double-checks those conditions (kernel/proc.c:499-504) and then an implication of those conditions: since a lock is held, interrupts should be disabled. Finally, `sched` calls `swtch` to save the current context in `p->context` and switch to the scheduler context in `cpu->scheduler`. `Swtch` returns on the scheduler’s stack as though `scheduler`’s `swtch` had returned. The scheduler continues the `for` loop, finds a process to run, switches to it, and the cycle repeats.

上一节介绍了 `swtch` 的底层细节；现在，我们把 `swtch` 当作已知的，来分析如何通过 scheduler 从一个进程的内核线程切换到另一个进程。scheduler 以每个处理器上一个特殊线程的形式存在，每个这样的线程运行 `scheduler` 函数。该函数负责选择下一个要运行的进程。想要放弃处理器的进程必须先获取自己的进程锁 `p->lock`，释放其持有的任何其他锁，更新自身状态（`p->state`），然后调用 `sched`。`yield` (kernel/proc.c:515) 遵循这一约定，`sleep` 和 `exit` 也是如此，我们将在后面讨论它们。`sched` 会再次检查这些条件 (kernel/proc.c:499-504)，然后检查这些条件的一个推论：由于持有锁，中断应当处于禁用状态。最后，`sched` 调用 `swtch` 将当前上下文保存在 `p->context` 中，并切换到 `cpu->scheduler` 中的 scheduler 上下文。`swtch` 在 scheduler 的栈上返回，就好像是 `scheduler` 的 `swtch` 返回了一样。scheduler 继续其 `for` 循环，找到一个要运行的进程，切换到它，如此循环往复。

> We just saw that xv6 holds `p->lock` across calls to `swtch`: the caller of `swtch` must already hold the lock, and control of the lock passes to the switched-to code. This convention is unusual with locks; usually the thread that acquires a lock is also responsible for releasing the lock, which makes it easier to reason about correctness. For context switching it is necessary to break this convention because `p->lock` protects invariants on the process’s state and context fields that are not true while executing in `swtch`. One example of a problem that could arise if `p->lock` were not held during `swtch`: a different CPU might decide to run the process after `yield` had set its state to `RUNNABLE`, but before `swtch` caused it to stop using its own kernel stack. The result would be two CPUs running on the same stack, which cannot be right.

我们刚刚看到，xv6 在调用 `swtch` 期间持有 `p->lock`：`swtch` 的调用者必须已经持有该锁，而对锁的控制权会传递给被切换到的代码。这种约定在锁的使用中并不常见；通常获取锁的线程同时也负责释放锁，这更容易保证正确性。对于上下文切换，必须打破这一约定，因为 `p->lock` 保护着进程状态和上下文字段上的一些不变式（invariant），这些不变式在 `swtch` 执行期间并不成立。如果在 `swtch` 期间不持有 `p->lock`，可能出现问题的一个例子是：在 `yield` 已将进程状态设置为 `RUNNABLE` 之后、但在 `swtch` 使其停止使用自己内核栈之前，另一个处理器可能决定运行该进程。结果将是两个处理器在同一个栈上运行，这不可能是正确的。

> A kernel thread always gives up its CPU in `sched` and always switches to the same location in the scheduler, which (almost) always switches to some kernel thread that previously called `sched`. Thus, if one were to print out the line numbers where xv6 switches threads, one would observe the following simple pattern: (kernel/proc.c:475), (kernel/proc.c:509), (kernel/proc.c:475), (kernel/proc.c:509), and so on. The procedures in which this stylized switching between two threads happens are sometimes referred to as *coroutines*; in this example, `sched` and `scheduler` are co-routines of each other.

内核线程总是在 `sched` 中放弃处理器，并且总是切换到 scheduler 中的同一位置，而 scheduler 又（几乎）总是切换到某个先前调用过 `sched` 的内核线程。因此，如果打印出 xv6 切换线程时的行号，就会观察到如下简单的模式：(kernel/proc.c:475)、(kernel/proc.c:509)、(kernel/proc.c:475)、(kernel/proc.c:509)，如此往复。这种在两个线程之间进行的程式化切换所在的过程（procedure）有时被称为 *协程（coroutine）*；在本例中，`sched` 和 `scheduler` 互为协程。

> There is one case when the scheduler’s call to `swtch` does not end up in `sched`. When a new process is first scheduled, it begins at `forkret` (kernel/proc.c:527). `Forkret` exists to release the `p->lock`; otherwise, the new process could start at `usertrapret`.

有一种情况，scheduler 对 `swtch` 的调用最终不会进入 `sched`。当新进程第一次被调度时，它从 `forkret` (kernel/proc.c:527) 开始执行。`forkret` 的存在是为了释放 `p->lock`；否则，新进程可以从 `usertrapret` 开始执行。

> `Scheduler` (kernel/proc.c:457) runs a simple loop: find a process to run, run it until it yields, repeat. The scheduler loops over the process table looking for a runnable process, one that has `p->state == RUNNABLE`. Once it finds a process, it sets the per-CPU current process variable `c->proc`, marks the process as `RUNNING`, and then calls `swtch` to start running it (kernel/proc.c:470-475).

`scheduler` (kernel/proc.c:457) 运行一个简单的循环：找到一个要运行的进程，运行它直到它让出处理器，然后重复。scheduler 遍历进程表，寻找一个可运行的进程，即 `p->state == RUNNABLE` 的进程。一旦找到，它就设置每个处理器专有的当前进程变量 `c->proc`，将该进程标记为 `RUNNING`，然后调用 `swtch` 开始运行它 (kernel/proc.c:470-475)。

> One way to think about the structure of the scheduling code is that it enforces a set of invariants about each process, and holds `p->lock` whenever those invariants are not true. One invariant is that if a process is `RUNNING`, a timer interrupt’s `yield` must be able to safely switch away from the process; this means that the CPU registers must hold the process’s register values (i.e. `swtch` hasn’t moved them to a context), and `c->proc` must refer to the process. Another invariant is that if a process is `RUNNABLE`, it must be safe for an idle CPU’s scheduler to run it; this means that `p->context` must hold the process’s registers (i.e., they are not actually in the real registers), that no CPU is executing on the process’s kernel stack, and that no CPU’s `c->proc` refers to the process. Observe that these properties are often not true while `p->lock` is held.

理解调度代码结构的一种方式是，它对每个进程强制执行一组不变式，并在这些不变式不成立时持有 `p->lock`。其中一个不变式是：如果进程处于 `RUNNING`，那么定时器中断的 `yield` 必须能够安全地从该进程切换走；这意味着处理器寄存器中必须保存该进程的寄存器值（即 `swtch` 尚未把它们移到上下文中），并且 `c->proc` 必须指向该进程。另一个不变式是：如果进程处于 `RUNNABLE`，那么空闲处理器的 scheduler 运行它必须是安全的；这意味着 `p->context` 必须保存该进程的寄存器（即寄存器实际上不在真实寄存器中），没有任何处理器正在该进程的内核栈上执行，并且没有任何处理器的 `c->proc` 指向该进程。可以看到，在持有 `p->lock` 期间，这些性质往往并不成立。

> Maintaining the above invariants is the reason why xv6 often acquires `p->lock` in one thread and releases it in other, for example acquiring in `yield` and releasing in `scheduler`. Once `yield` has started to modify a running process’s state to make it `RUNNABLE`, the lock must remain held until the invariants are restored: the earliest correct release point is after `scheduler` (running on its own stack) clears `c->proc`. Similarly, once `scheduler` starts to convert a `RUNNABLE` process to `RUNNING`, the lock cannot be released until the kernel thread is completely running (after the `swtch`, for example in `yield`).

维护上述不变式，正是 xv6 经常在一个线程中获取 `p->lock` 而在另一个线程中释放它的原因，例如在 `yield` 中获取、在 `scheduler` 中释放。一旦 `yield` 开始修改一个正在运行的进程的状态使其变为 `RUNNABLE`，锁就必须保持持有，直到不变式恢复：最早的正确释放点是在 `scheduler`（运行在自己的栈上）清除 `c->proc` 之后。类似地，一旦 `scheduler` 开始把一个 `RUNNABLE` 进程转换为 `RUNNING`，在进程的内核线程完全运行起来之前（即在 `swtch` 之后，例如在 `yield` 中），锁不能被释放。

> `p->lock` protects other things as well: the interplay between `exit` and `wait`, the machinery to avoid lost wakeups (see Section 7.5), and avoidance of races between a process exiting and other processes reading or writing its state (e.g., the `exit` system call looking at `p->pid` and setting `p->killed` (kernel/proc.c:611)). It might be worth thinking about whether the different functions of `p->lock` could be split up, for clarity and perhaps for performance.

`p->lock` 还保护其他一些东西：`exit` 与 `wait` 之间的相互作用、避免丢失唤醒的机制（见 7.5 节），以及避免进程退出与其他进程读写其状态之间的竞争（例如，`exit` 系统调用查看 `p->pid` 并设置 `p->killed` (kernel/proc.c:611)）。值得思考一下，是否可以为了清晰性乃至性能，把 `p->lock` 的这些不同功能拆分到不同的锁上。

## 7.4 代码讲解：`mycpu` 和 `myproc`（Code: `mycpu` and `myproc`）

> Xv6 often needs a pointer to the current process’s `proc` structure. On a uniprocessor one could have a global variable pointing to the current `proc`. This doesn’t work on a multi-core machine, since each core executes a different process. The way to solve this problem is to exploit the fact that each core has its own set of registers; we can use one of those registers to help find per-core information.

xv6 经常需要使用一个指向当前进程的 `proc` 结构体的指针。在单处理器上，可以定义一个指向当前 `proc` 的全局变量。但这在多核机器上行不通，因为每个核执行的进程不同。解决这个问题的方法是利用每个核都有自己的一组寄存器这一事实；我们可以用其中一个寄存器来帮助找到每个核的信息。

> Xv6 maintains a `struct cpu` for each CPU (kernel/proc.h:22), which records the process currently running on that CPU (if any), saved registers for the CPU’s scheduler thread, and the count of nested spinlocks needed to manage interrupt disabling. The function `mycpu` (kernel/proc.c:60) returns a pointer to the current CPU’s `struct cpu`. RISC-V numbers its CPUs, giving each a hartid. Xv6 ensures that each CPU’s hartid is stored in that CPU’s `tp` register while in the kernel. This allows `mycpu` to use `tp` to index an array of `cpu` structures to find the right one.

xv6 为每个处理器维护一个 `struct cpu` (kernel/proc.h:22)，它记录当前在该处理器上运行的进程（如果有）、该处理器 scheduler 线程保存的寄存器，以及管理中断禁用所需的嵌套自旋锁计数。函数 `mycpu` (kernel/proc.c:60) 返回指向当前处理器的 `struct cpu` 的指针。RISC-V 给每个处理器编号，称为 hartid。xv6 确保在内核中时，每个处理器的 hartid 都保存在该处理器的 `tp` 寄存器中。这使得 `mycpu` 可以用 `tp` 作为索引来查找 `cpu` 结构体数组，从而找到正确的那个。

> Ensuring that a CPU’s `tp` always holds the CPU’s hartid is a little involved. `mstart` sets the `tp` register early in the CPU’s boot sequence, while still in machine mode (kernel/start.c:46). `usertrapret` saves `tp` in the trampoline page, because the user process might modify `tp`. Finally, `uservec` restores that saved `tp` when entering the kernel from user space (kernel/trampoline.S:70). The compiler guarantees never to use the `tp` register. It would be more convenient if RISC-V allowed xv6 to read the current hartid directly, but that is allowed only in machine mode, not in supervisor mode.

确保处理器的 `tp` 始终保存该处理器的 hartid 稍微有点复杂。`mstart` 在处理器启动序列的早期、仍处于机器模式时设置 `tp` 寄存器 (kernel/start.c:46)。`usertrapret` 将 `tp` 保存在 trampoline 页中，因为用户进程可能会修改 `tp`。最后，`uservec` 在从用户空间进入内核时恢复所保存的 `tp` (kernel/trampoline.S:70)。编译器保证永远不使用 `tp` 寄存器。如果 RISC-V 允许 xv6 直接读取当前的 hartid 会更方便，但这只在机器模式下允许，在管理员（supervisor）模式下不允许。

> The return values of `cpuid` and `mycpu` are fragile: if the timer were to interrupt and cause the thread to yield and then move to a different CPU, a previously returned value would no longer be correct. To avoid this problem, xv6 requires that callers disable interrupts, and only enable them after they finish using the returned `struct cpu`.

`cpuid` 和 `mycpu` 的返回值需要被保护起来：因为定时器中断有可能会导致当前（调用了 `cpuid` 和 `mycpu` 的）线程让出处理器，而该线程稍后又在另一个处理器上恢复执行，则先前返回的值将不再正确。为了避免这个问题，xv6 要求调用这些函数时禁用中断，并且仅在使用完返回的 `struct cpu` 的指针值后才能开启中断。

> The function `myproc` (kernel/proc.c:68) returns the `struct proc` pointer for the process that is running on the current CPU. `myproc` disables interrupts, invokes `mycpu`, fetches the current process pointer (`c->proc`) out of the `struct cpu`, and then enables interrupts. The return value of `myproc` is safe to use even if interrupts are enabled: if a timer interrupt moves the calling process to a different CPU, its `struct proc` pointer will stay the same.

函数 `myproc` (kernel/proc.c:68) 返回当前处理器上运行的进程的 `struct proc` 指针。`myproc` 禁用中断，调用 `mycpu`，从 `struct cpu` 中取出当前进程指针（`c->proc`），然后启用中断。即使启用了中断，`myproc` 的返回值也可以安全使用：如果定时器中断把调用进程移动到另一个处理器，它的 `struct proc` 指针仍保持不变。

## 7.5 睡眠与唤醒（Sleep and wakeup）

> Scheduling and locks help conceal the existence of one process from another, but so far we have no abstractions that help processes intentionally interact. Many mechanisms have been invented to solve this problem. Xv6 uses one called sleep and wakeup, which allow one process to sleep waiting for an event and another process to wake it up once the event has happened. Sleep and wakeup are often called *sequence coordination* or *conditional synchronization* mechanisms.

调度和锁有助于把一个进程的存在对另一个进程隐藏起来，但到目前为止，我们还没有帮助进程有意交互的抽象。人们已经发明了许多机制来解决这个问题。xv6 使用一种称为 “睡眠（sleep）” 和 “唤醒（wakeup）” 的机制，它们允许一个进程睡眠等待某个事件，并允许另一个进程在该事件发生后将其唤醒。“睡眠” 和 “唤醒” 通常被称为 *次序协调（sequence coordination）* 或 *条件同步（conditional synchronization）* 机制。

> To illustrate, let’s consider a synchronization mechanism called a *semaphore* [4] that coordinates producers and consumers. A semaphore maintains a count and provides two operations. The “V” operation (for the producer) increments the count. The “P” operation (for the consumer) waits until the count is non-zero, and then decrements it and returns. If there were only one producer thread and one consumer thread, and they executed on different CPUs, and the compiler didn’t optimize too aggressively, this implementation would be correct:

为了说明，让我们考虑一种称为 *信号量（semaphore）* [4] 的同步机制，它用于协调生产者和消费者。信号量维护一个计数并提供两种操作。“V” 操作（供生产者使用）增加计数。“P” 操作（供消费者使用）等待计数变为非零，然后减少计数并返回。如果只有一个生产者线程和一个消费者线程，并且它们在不同的处理器上执行，而且编译器没有进行过于激进的优化，那么下面的实现将是正确的：

```c
100 struct semaphore {
101   struct spinlock lock;
102   int count;
103 };
104
105 void
106 V(struct semaphore *s)
107 {
108   acquire(&s->lock);
109   s->count += 1;
110   release(&s->lock);
111 }
112
113 void
114 P(struct semaphore *s)
115 {
116   while(s->count == 0)
117     ;
118   acquire(&s->lock);
119   s->count -= 1;
120   release(&s->lock);
121 }
```

> The implementation above is expensive. If the producer acts rarely, the consumer will spend most of its time spinning in the `while` loop hoping for a non-zero count. The consumer’s CPU could find more productive work than *busy waiting* by repeatedly polling `s->count`. Avoiding busy waiting requires a way for the consumer to yield the CPU and resume only after `V` increments the count.

上面的实现开销很大。如果生产者很少行动，消费者将把大部分时间花在 `while` 循环中空转，盼望计数变成非零。消费者的处理器如果反复轮询 `s->count` 进行 *忙等待（busy waiting）*，本可以找到更有成效的工作来做。避免忙等待需要一种让消费者让出处理器、并且只在 `V` 增加计数之后才恢复运行的机制。

> Here’s a step in that direction, though as we will see it is not enough. Let’s imagine a pair of calls, `sleep` and `wakeup`, that work as follows. `sleep(chan)` sleeps on the arbitrary value `chan`, called the *wait channel*. `sleep` puts the calling process to sleep, releasing the CPU for other work. `wakeup(chan)` wakes all processes sleeping on `chan` (if any), causing their `sleep` calls to return. If no processes are waiting on `chan`, `wakeup` does nothing. We can change the semaphore implementation to use `sleep` and `wakeup` (changes highlighted in yellow):

下面朝这个方向迈进了一步，但正如我们将看到的，这还不够。设想有一对函数调用 `sleep` 和 `wakeup`，它们的工作方式如下。`sleep(chan)` 在任意值 `chan`（称为 *等待通道（wait channel）*）上睡眠。`sleep` 使调用进程进入睡眠，把处理器让给其他工作。`wakeup(chan)` 唤醒所有在 `chan` 上睡眠的进程（如果有），使它们的 `sleep` 调用返回。如果没有进程在 `chan` 上等待，`wakeup` 什么也不做。我们可以把信号量的实现改为使用 `sleep` 和 `wakeup`（更改以黄色突出显示）：

```c
200 void
201 V(struct semaphore *s)
202 {
203   acquire(&s->lock);
204   s->count += 1;
205   wakeup(s); // 此行黄色高亮
206   release(&s->lock);
207 }
208
209 void
210 P(struct semaphore *s)
211 {
212   while(s->count == 0)
213     sleep(s); // 此行黄色高亮
214   acquire(&s->lock);
215   s->count -= 1;
216   release(&s->lock);
217 }
```

> `P` now gives up the CPU instead of spinning, which is nice. However, it turns out not to be straightforward to design `sleep` and `wakeup` with this interface without suffering from what is known as the *lost wake-up* problem. Suppose that `P` finds that `s->count == 0` on line 212. While `P` is between lines 212 and 213, `V` runs on another CPU: it changes `s->count` to be nonzero and calls `wakeup`, which finds no processes sleeping and thus does nothing. Now `P` continues executing at line 213: it calls `sleep` and goes to sleep. This causes a problem: `P` is asleep waiting for a `V` call that has already happened. Unless we get lucky and the producer calls `V` again, the consumer will wait forever even though the count is non-zero.

`P` 现在会放弃处理器而不是空转，这很好。然而，事实证明，用这种接口设计 `sleep` 和 `wakeup` 并不简单，会遭遇所谓的 *丢失唤醒（lost wake-up）* 问题。假设 `P` 在第 212 行发现 `s->count == 0`。当 `P` 处于第 212 行和第 213 行之间时，`V` 在另一个处理器上运行：它把 `s->count` 改为非零并调用 `wakeup`，后者没有发现任何睡眠的进程，因此什么也没做。现在 `P` 继续执行第 213 行：它调用 `sleep` 并进入睡眠。这导致一个问题：`P` 正在睡眠等待一个已经发生过的 `V` 调用。除非我们走运，生产者再次调用 `V`，否则即使计数非零，消费者也将永远等待下去。

> The root of this problem is that the invariant that `P` sleeps only when `s->count == 0` is violated by `V` running at just the wrong moment. An incorrect way to protect the invariant would be to move the lock acquisition (highlighted in yellow below) in `P` so that its check of the count and its call to `sleep` are atomic:

这个问题的根源在于，“`P` 仅在 `s->count == 0` 时才睡眠” 这一不变式被恰好在错误时刻运行的 `V` 破坏了。一种错误的保护不变式的方法，是把 `P` 中获取锁的操作（下面以黄色突出显示）前移，使其对计数的检查和 `sleep` 调用成为原子操作：

```c
300 void
301 V(struct semaphore *s)
302 {
303   acquire(&s->lock);
304   s->count += 1;
305   wakeup(s);
306   release(&s->lock);
307 }
308
309 void
310 P(struct semaphore *s)
311 {
312   acquire(&s->lock); // 此行黄色高亮
313   while(s->count == 0)
314     sleep(s);
315   s->count -= 1;
316   release(&s->lock);
317 }
```

> One might hope that this version of `P` would avoid the lost wakeup because the lock prevents `V` from executing between lines 313 and 314. It does that, but it also deadlocks: `P` holds the lock while it sleeps, so `V` will block forever waiting for the lock.

人们可能希望这个版本的 `P` 能避免丢失唤醒，因为锁阻止了 `V` 在第 313 行和第 314 行之间执行。它确实做到了这一点，但它也会导致死锁：`P` 在睡眠时持有锁，因此 `V` 将永远阻塞等待该锁。

> We’ll fix the preceding scheme by changing `sleep`’s interface: the caller must pass the *condition lock* to `sleep` so it can release the lock after the calling process is marked as asleep and waiting on the sleep channel. The lock will force a concurrent `V` to wait until `P` has finished putting itself to sleep, so that the `wakeup` will find the sleeping consumer and wake it up. Once the consumer is awake again `sleep` reacquires the lock before returning. Our new correct sleep/wakeup scheme is usable as follows (change highlighted in yellow):

我们通过修改 `sleep` 的接口来修正前面的方案：调用者必须把 *条件锁（condition lock）* 传给 `sleep`，以便在调用进程被标记为睡眠并在睡眠通道上等待之后释放该锁。该锁将迫使并发的 `V` 等待，直到 `P` 完成进入睡眠，这样 `wakeup` 就能找到睡眠中的消费者并将其唤醒。一旦消费者再次醒来，`sleep` 会在返回前重新获取该锁。我们新的正确的睡眠/唤醒方案用法如下（更改以黄色突出显示）：

```c
400 void
401 V(struct semaphore *s)
402 {
403   acquire(&s->lock);
404   s->count += 1;
405   wakeup(s);
406   release(&s->lock);
407 }
408
409 void
410 P(struct semaphore *s)
411 {
412   acquire(&s->lock);
413   while(s->count == 0)
414     sleep(s, &s->lock); // 此行黄色高亮
415   s->count -= 1;
416   release(&s->lock);
417 }
```

> The fact that `P` holds `s->lock` prevents `V` from trying to wake it up between `P`’s check of `c->count` and its call to `sleep`. Note, however, that we need `sleep` to atomically release `s->lock` and put the consuming process to sleep.

`P` 持有 `s->lock` 这一事实，阻止了 `V` 在 `P` 检查 `c->count` 和调用 `sleep` 之间试图唤醒它。但请注意，我们需要 `sleep` 原子地释放 `s->lock` 并把消费者进程置于睡眠。

## 7.6 代码讲解：睡眠与唤醒（Code: Sleep and wakeup）

> Let’s look at the implementation of `sleep` (kernel/proc.c:548) and `wakeup` (kernel/proc.c:582). The basic idea is to have `sleep` mark the current process as `SLEEPING` and then call `sched` to release the CPU; `wakeup` looks for a process sleeping on the given wait channel and marks it as `RUNNABLE`. Callers of `sleep` and `wakeup` can use any mutually convenient number as the channel. Xv6 often uses the address of a kernel data structure involved in the waiting.

让我们看看 `sleep` (kernel/proc.c:548) 和 `wakeup` (kernel/proc.c:582) 的实现。其基本思想是让 `sleep` 将当前进程标记为 `SLEEPING`，然后调用 `sched` 释放处理器；`wakeup` 查找在给定等待通道上睡眠的进程，并将其标记为 `RUNNABLE`。`sleep` 和 `wakeup` 的调用者可以使用任何彼此方便的值作为通道。xv6 通常使用等待过程中涉及的内核数据结构的地址。

> `sleep` acquires `p->lock` (kernel/proc.c:559). Now the process going to sleep holds both `p->lock` and `lk`. Holding `lk` was necessary in the caller (in the example, `P`): it ensured that no other process (in the example, one running `V`) could start a call to `wakeup(chan)`. Now that `sleep` holds `p->lock`, it is safe to release `lk`: some other process may start a call to `wakeup(chan)`, but `wakeup` will wait to acquire `p->lock`, and thus will wait until `sleep` has finished putting the process to sleep, keeping the `wakeup` from missing the sleep.

`sleep` 获取 `p->lock` (kernel/proc.c:559)。现在将要睡眠的进程同时持有 `p->lock` 和 `lk`。在调用者（在示例中是 `P`）中持有 `lk` 是必要的：它确保没有其他进程（在示例中是运行 `V` 的进程）能够开始调用 `wakeup(chan)`。现在 `sleep` 持有 `p->lock`，因此释放 `lk` 是安全的：其他进程可能开始调用 `wakeup(chan)`，但 `wakeup` 会等待获取 `p->lock`，因此会等到 `sleep` 把该进程置于睡眠之后，从而避免唤醒错过这次睡眠。

> There is a minor complication: if `lk` is the same lock as `p->lock`, then `sleep` would deadlock with itself if it tried to acquire `p->lock`. But if the process calling `sleep` already holds `p->lock`, it doesn’t need to do anything more in order to avoiding missing a concurrent wakeup. This case arises when `wait` (kernel/proc.c:582) calls `sleep` with `p->lock`.

有一个小问题：如果 `lk` 与 `p->lock` 是同一把锁，那么 `sleep` 若试图获取 `p->lock` 就会与自身死锁。但如果调用 `sleep` 的进程已经持有 `p->lock`，它就不需要再做任何事来避免错过并发的唤醒。当 `wait` (kernel/proc.c:582) 带着 `p->lock` 调用 `sleep` 时就是这种情况。

> Now that `sleep` holds `p->lock` and no others, it can put the process to sleep by recording the sleep channel, changing the process state to `SLEEPING`, and calling `sched` (kernel/proc.c:564-567). In a moment it will be clear why it’s critical that `p->lock` is not released (by `scheduler`) until after the process is marked `SLEEPING`.

既然 `sleep` 持有 `p->lock` 而不持有其他锁，它就可以通过记录睡眠通道、把进程状态改为 `SLEEPING` 并调用 `sched` 让进程睡眠 (kernel/proc.c:564-567)。稍后就会明白，为什么在进程被标记为 `SLEEPING` 之前，`p->lock` 不能被（`scheduler`）释放，这一点至关重要。

> At some point, a process will acquire the condition lock, set the condition that the sleeper is waiting for, and call `wakeup(chan)`. It’s important that `wakeup` is called while holding the condition lock. `wakeup` loops over the process table (kernel/proc.c:582). It acquires the `p->lock` of each process it inspects, both because it may manipulate that process’s state and because `p->lock` ensures that `sleep` and `wakeup` do not miss each other. When `wakeup` finds a process in state `SLEEPING` with a matching `chan`, it changes that process’s state to `RUNNABLE`. The next time the scheduler runs, it will see that the process is ready to be run.

在某个时刻，会有进程获取条件锁，设置睡眠者等待的条件，然后调用 `wakeup(chan)`。重要的是在持有条件锁的情况下调用 `wakeup`。`wakeup` 遍历进程表 (kernel/proc.c:582)。它获取所检查的每个进程的 `p->lock`，这既因为它可能会修改该进程的状态，也因为 `p->lock` 确保 `sleep` 和 `wakeup` 不会互相错过。当 `wakeup` 找到状态为 `SLEEPING` 且 `chan` 匹配的进程时，它就把该进程的状态改为 `RUNNABLE`。下次 scheduler 运行时，就会看到该进程已准备好可以运行。

> Why do the locking rules for `sleep` and `wakeup` ensure a sleeping process won’t miss a wakeup? The sleeping process holds either the condition lock or its own `p->lock` or both from a point before it checks the condition to a point after it is marked `SLEEPING`. The process calling `wakeup` holds both of those locks in `wakeup`’s loop. Thus the waker either makes the condition true before the consuming thread checks the condition; or the waker’s `wakeup` examines the sleeping thread strictly after it has been marked `SLEEPING`. Then `wakeup` will see the sleeping process and wake it up (unless something else wakes it up first).

为什么 `sleep` 和 `wakeup` 的加锁规则能确保一个即将睡眠的进程不会错过唤醒？即将睡眠的进程从检查条件之前的某个时刻起，直到被标记为 `SLEEPING` 之后的某个时刻，始终持有条件锁或它自己的 `p->lock` 或两者。调用 `wakeup` 的进程在 `wakeup` 循环中同时持有这两把锁。因此，唤醒者要么在消费者线程检查条件之前使条件成立；要么它的 `wakeup` 在睡眠线程被标记为 `SLEEPING` 之后才严格地检查该线程。这样 `wakeup` 就会看到睡眠的进程并将其唤醒（除非其他东西先把它唤醒）。

> It is sometimes the case that multiple processes are sleeping on the same channel; for example, more than one process reading from a pipe. A single call to `wakeup` will wake them all up. One of them will run first and acquire the lock that `sleep` was called with, and (in the case of pipes) read whatever data is waiting in the pipe. The other processes will find that, despite being woken up, there is no data to be read. From their point of view the wakeup was “spurious,” and they must sleep again. For this reason `sleep` is always called inside a loop that checks the condition.

有时会有多个进程在同一个通道上睡眠；例如，多个进程从同一个管道读取。一次 `wakeup` 调用会把它们全部唤醒。其中一个会先运行，获取调用 `sleep` 时传入的锁，并（在管道的情况下）读取等待在管道中的数据。其他进程会发现，尽管被唤醒，却没有数据可读。从它们的角度看，这次唤醒是 “虚假的（spurious）”，它们必须再次睡眠。因此，`sleep` 总是在检查条件的循环内调用。

> No harm is done if two uses of sleep/wakeup accidentally choose the same channel: they will see spurious wakeups, but looping as described above will tolerate this problem. Much of the charm of sleep/wakeup is that it is both lightweight (no need to create special data structures to act as sleep channels) and provides a layer of indirection (callers need not know which specific process they are interacting with).

如果两次使用 sleep/wakeup 意外选择了同一个通道，也不会造成危害：它们会看到虚假唤醒，但如上所述在循环中处理即可容忍这个问题。sleep/wakeup 的魅力很大程度上在于它既轻量（无需创建特殊的数据结构来充当睡眠通道），又提供了一层间接性（调用者无需知道自己在与哪个具体进程交互）。

## 7.7 代码讲解：管道（Code: Pipes）

> A more complex example that uses `sleep` and `wakeup` to synchronize producers and consumers is xv6’s implementation of pipes. We saw the interface for pipes in Chapter 1: bytes written to one end of a pipe are copied to an in-kernel buffer and then can be read from the other end of the pipe. Future chapters will examine the file descriptor support surrounding pipes, but let’s look now at the implementations of `pipewrite` and `piperead`.

一个更复杂的使用 `sleep` 和 `wakeup` 来同步生产者和消费者的例子是 xv6 中实现的 “管道（pipe）”。我们在第 1 章中了解了管道的接口定义：写入管道一端的字节会被复制到内核中的一块内存缓冲区中，然后可以被管道的另一端读取。后续章节将探讨如何通过文件描述符操作管道，现在我们先来看看 `pipewrite` 和 `piperead` 的实现。

> Each pipe is represented by a `struct pipe`, which contains a `lock` and a `data` buffer. The fields `nread` and `nwrite` count the total number of bytes read from and written to the buffer. The buffer wraps around: the next byte written after `buf[PIPESIZE-1]` is `buf[0]`. The counts do not wrap. This convention lets the implementation distinguish a full buffer (`nwrite == nread+PIPESIZE`) from an empty buffer (`nwrite == nread`), but it means that indexing into the buffer must use `buf[nread % PIPESIZE]` instead of just `buf[nread]` (and similarly for `nwrite`).

每个管道由一个 `struct pipe` 的结构体表示，该结构体中包含一个 `lock` 和一个 `data` 缓冲区。`nread` 和 `nwrite` 字段分别用于计数从缓冲区读取和写入的字节总数。对缓冲区的写入会回绕：超出 `buf[PIPESIZE-1]` 写入的下一个字节会写入 `buf[0]`。计数不会回绕。基于以上约定我们可以区分缓冲区的状态是 “满（`nwrite == nread+PIPESIZE`）” 还是 “空（`nwrite == nread`）”，这也意味着当我们需要索引缓冲区中的某个字节时必须使用 `buf[nread % PIPESIZE]`，而不能使用 `buf[nread]`（对 `nwrite` 也是如此）。

> Let’s suppose that calls to `piperead` and `pipewrite` happen simultaneously on two different CPUs. `pipewrite` (kernel/pipe.c:77) begins by acquiring the pipe’s lock, which protects the counts, the data, and their associated invariants. `piperead` (kernel/pipe.c:103) then tries to acquire the lock too, but cannot. It spins in `acquire` (kernel/spinlock.c:22) waiting for the lock. While `piperead` waits, `pipewrite` loops over the bytes being written (`addr[0..n-1]`), adding each to the pipe in turn (kernel/pipe.c:95). During this loop, it could happen that the buffer fills (kernel/pipe.c:85). In this case, `pipewrite` calls `wakeup` to alert any sleeping readers to the fact that there is data waiting in the buffer and then sleeps on `&pi->nwrite` to wait for a reader to take some bytes out of the buffer. `sleep` releases `pi->lock` as part of putting `pipewrite`’s process to sleep.

假设对 `piperead` 和 `pipewrite` 的调用同时发生在两个不同的处理器上。`pipewrite` (kernel/pipe.c:77) 首先获取管道的锁，该锁保护计数、数据及其相关的不变式。随后 `piperead` (kernel/pipe.c:103) 也尝试获取该锁，但获取不到。它在 `acquire` (kernel/spinlock.c:22) 中空转等待该锁。在 `piperead` 等待期间，`pipewrite` 循环遍历要写入的字节（`addr[0..n-1]`），依次将每个字节加入管道 (kernel/pipe.c:95)。在这个循环中，可能出现缓冲区被填满的情况 (kernel/pipe.c:85)。此时，`pipewrite` 调用 `wakeup` 提醒任何睡眠的读者缓冲区中有数据等待，然后在 `&pi->nwrite` 上睡眠，等待读者从缓冲区中取走一些字节。`sleep` 在把 `pipewrite` 的进程置于睡眠的同时释放 `pi->lock`。

> Now that `pi->lock` is available, `piperead` manages to acquire it and enters its critical section: it finds that `pi->nread != pi->nwrite` (kernel/pipe.c:110) (`pipewrite` went to sleep because `pi->nwrite == pi->nread+PIPESIZE` (kernel/pipe.c:85)), so it falls through to the `for` loop, copies data out of the pipe (kernel/pipe.c:117), and increments `nread` by the number of bytes copied. That many bytes are now available for writing, so `piperead` calls `wakeup` (kernel/pipe.c:124) to wake any sleeping writers before it returns. `wakeup` finds a process sleeping on `&pi->nwrite`, the process that was running `pipewrite` but stopped when the buffer filled. It marks that process as `RUNNABLE`.

既然 `pi->lock` 已经可用，`piperead` 便成功获取它并进入自己的临界区：它发现 `pi->nread != pi->nwrite` (kernel/pipe.c:110)（`pipewrite` 之所以睡眠，是因为 `pi->nwrite == pi->nread+PIPESIZE` (kernel/pipe.c:85)），于是它进入 `for` 循环，把数据从管道中复制出来 (kernel/pipe.c:117)，并按复制的字节数增加 `nread`。现在有这么多字节可供写入，因此 `piperead` 在返回前调用 `wakeup` (kernel/pipe.c:124) 唤醒任何睡眠的写者。`wakeup` 找到一个在 `&pi->nwrite` 上睡眠的进程，即之前运行 `pipewrite` 但在缓冲区填满时停下的那个进程。它把该进程标记为 `RUNNABLE`。

> The pipe code uses separate sleep channels for reader and writer (`pi->nread` and `pi->nwrite`); this might make the system more efficient in the unlikely event that there are lots of readers and writers waiting for the same pipe. The pipe code sleeps inside a loop checking the sleep condition; if there are multiple readers or writers, all but the first process to wake up will see the condition is still false and sleep again.

管道的代码为读取端和写入端维护单独的睡眠通道（`pi->nread` 和 `pi->nwrite`）；这对于存在大量读取端和写入端等待同一个管道的情况（虽然这种情况不太可能发生）可能会提高系统效率。管道代码将睡眠操作放在检查睡眠条件的循环中；如果有多个读取端或写入端，除了第一个被唤醒的进程之外，其他所有进程都会发现条件仍然为假，并再次进入睡眠。

## 7.8 代码讲解：`wait`、`exit` 和 `kill`（Code: Wait, exit, and kill）

> `sleep` and `wakeup` can be used for many kinds of waiting. An interesting example, introduced in Chapter 1, is the interaction between a child’s `exit` and its parent’s `wait`. At the time of the child’s death, the parent may already be sleeping in `wait`, or may be doing something else; in the latter case, a subsequent call to `wait` must observe the child’s death, perhaps long after it calls `exit`. The way that xv6 records the child’s demise until `wait` observes it is for `exit` to put the caller into the `ZOMBIE` state, where it stays until the parent’s `wait` notices it, changes the child’s state to `UNUSED`, copies the child’s exit status, and returns the child’s process ID to the parent. If the parent exits before the child, the parent gives the child to the `init` process, which perpetually calls `wait`; thus every child has a parent to clean up after it. The main implementation challenge is the possibility of races and deadlock between parent and child `wait` and `exit`, as well as `exit` and `exit`.

`sleep` 和 `wakeup` 可用于多种等待的场景。第 1 章介绍过一个有趣的例子，即子进程的 `exit` 与其父进程的 `wait` 之间的交互。子进程退出时，父进程可能已经在 `wait` 中睡眠，或者正在执行其他操作；在后一种情况下，后续对 `wait` 的调用必须观察到子进程已退出，这很可能发生在（子进程）调用 `exit` 很久之后。xv6 记录子进程结束的方式是，在 `wait` 观察到该结果之前，`exit` 会将调用者的状态设置为 `ZOMBIE`，该状态会一直保持到父进程调用 `wait` 发现它，`wait` 会将子进程的状态更改为 `UNUSED`，复制子进程的退出状态，并将子进程的进程 ID 返回给父进程。如果父进程先于子进程退出，则父进程会将子进程交给 `init` 进程，而后者会循环调用 `wait`；所以，每个子进程都会有一个父进程来负责回收它。主要的实现挑战在于父子进程的 `wait` 与 `exit` 之间、以及 `exit` 与 `exit` 之间可能发生的竞争和死锁。

> `wait` uses the calling process’s `p->lock` as the condition lock to avoid lost wakeups, and it acquires that lock at the start (kernel/proc.c:398). Then it scans the process table. If it finds a child in `ZOMBIE` state, it frees that child’s resources and its `proc` structure, copies the child’s exit status to the address supplied to `wait` (if it is not 0), and returns the child’s process ID. If `wait` finds children but none have exited, it calls `sleep` to wait for one of them to exit (kernel/proc.c:445), then scans again. Here, the condition lock being released in `sleep` is the waiting process’s `p->lock`, the special case mentioned above. Note that `wait` often holds two locks; that it acquires its own lock before trying to acquire any child’s lock; and that thus all of xv6 must obey the same locking order (parent, then child) in order to avoid deadlock.

`wait` 使用调用进程的 `p->lock` 作为避免丢失唤醒的条件锁，并在开始时获取该锁 (kernel/proc.c:398)。然后它扫描进程表。如果发现一个处于 `ZOMBIE` 状态的子进程，它释放该子进程的资源及其 `proc` 结构，把子进程的退出状态复制到传给 `wait` 的地址（如果该地址不为 0），并返回子进程的进程 ID。如果 `wait` 发现有子进程但都没有退出，它调用 `sleep` 等待其中一个退出 (kernel/proc.c:445)，然后再次扫描。在这里，`sleep` 中释放的条件锁就是等待进程的 `p->lock`，即上面提到的特殊情况。注意 `wait` 常常持有两把锁；它在尝试获取任何子进程的锁之前先获取自己的锁；因此所有 xv6 代码都必须遵守相同的加锁顺序（先父后子）以避免死锁。

> `wait` looks at every process’s `np->parent` to find its children. It uses `np->parent` without holding `np->lock`, which is a violation of the usual rule that shared variables must be protected by locks. It is possible that `np` is an ancestor of the current process, in which case acquiring `np->lock` could cause a deadlock since that would violate the order mentioned above. Examining `np->parent` without a lock seems safe in this case; a process’s parent field is only changed by its parent, so if `np->parent==p` is true, the value can’t change unless the current process changes it.

`wait` 查看每个进程的 `np->parent` 来找出自己的子进程。它在不持有 `np->lock` 的情况下使用 `np->parent`，这违反了共享变量必须由锁保护的常规规则。`np` 可能是当前进程的祖先，此时获取 `np->lock` 可能导致死锁，因为那会违反上面提到的顺序。在这种情况下，不加锁检查 `np->parent` 似乎是安全的；进程的 parent 字段只由其父进程修改，因此如果 `np->parent==p` 为真，除非当前进程自己修改它，否则该值不会改变。

> `exit` (kernel/proc.c:333) records the exit status, frees some resources, gives any children to the `init` process, wakes up the parent in case it is in `wait`, marks the caller as a zombie, and permanently yields the CPU. The final sequence is a little tricky. The exiting process must hold its parent’s lock while it sets its state to `ZOMBIE` and wakes the parent up, since the parent’s lock is the condition lock that guards against lost wakeups in `wait`. The child must also hold its own `p->lock`, since otherwise the parent might see it in state `ZOMBIE` and free it while it is still running. The lock acquisition order is important to avoid deadlock: since `wait` acquires the parent’s lock before the child’s lock, `exit` must use the same order.

`exit` (kernel/proc.c:333) 记录退出状态，释放一些资源，把任何子进程交给 `init` 进程，唤醒父进程以防它正在 `wait` 中，把调用者标记为僵尸进程，并永久放弃处理器。最后的步骤有点棘手。正在退出的进程在把自己的状态设为 `ZOMBIE` 并唤醒父进程时，必须持有父进程的锁，因为父进程的锁正是防止 `wait` 中丢失唤醒的条件锁。子进程还必须持有自己的 `p->lock`，否则父进程可能看到它处于 `ZOMBIE` 状态并在它仍在运行时释放它。加锁顺序对于避免死锁很重要：由于 `wait` 先获取父进程的锁再获取子进程的锁，`exit` 必须使用相同的顺序。

> `exit` calls a specialized wakeup function, `wakeup1`, that wakes up only the parent, and only if it is sleeping in `wait` (kernel/proc.c:598). It may look incorrect for the child to wake up the parent before setting its state to `ZOMBIE`, but that is safe: although `wakeup1` may cause the parent to run, the loop in `wait` cannot examine the child until the child’s `p->lock` is released by `scheduler`, so `wait` can’t look at the exiting process until well after `exit` has set its state to `ZOMBIE` (kernel/proc.c:386).

`exit` 调用一个专门的唤醒函数 `wakeup1`，它只唤醒父进程，而且只在父进程正睡眠于 `wait` 时才唤醒 (kernel/proc.c:598)。子进程在把自己的状态设为 `ZOMBIE` 之前就唤醒父进程，看起来可能不正确，但这是安全的：尽管 `wakeup1` 可能使父进程运行，但 `wait` 中的循环在子进程的 `p->lock` 被 scheduler 释放之前无法检查该子进程，因此 `wait` 要等到 `exit` 已把状态设为 `ZOMBIE` 很久之后才能查看这个正在退出的进程 (kernel/proc.c:386)。

> While `exit` allows a process to terminate itself, `kill` (kernel/proc.c:611) lets one process request that another terminate. It would be too complex for `kill` to directly destroy the victim process, since the victim might be executing on another CPU, perhaps in the middle of a sensitive sequence of updates to kernel data structures. Thus `kill` does very little: it just sets the victim’s `p->killed` and, if it is sleeping, wakes it up. Eventually the victim will enter or leave the kernel, at which point code in `usertrap` will call `exit` if `p->killed` is set. If the victim is running in user space, it will soon enter the kernel by making a system call or because the timer (or some other device) interrupts.

`exit` 允许进程终止自己，而 `kill` (kernel/proc.c:611) 则允许一个进程请求另一个进程终止。让 `kill` 直接销毁受害者进程会过于复杂，因为受害者可能正在另一个处理器上执行，也许正处于对内核数据结构进行一系列敏感更新的中途。因此 `kill` 做的事很少：它只是设置受害者的 `p->killed`，如果它正在睡眠则将其唤醒。最终受害者会进入或离开内核，此时如果 `p->killed` 已被设置，`usertrap` 中的代码将调用 `exit`。如果受害者正在用户空间运行，它很快会通过系统调用或因为定时器（或其他设备）中断而进入内核。

> If the victim process is in `sleep`, `kill`’s call to `wakeup` will cause the victim to return from `sleep`. This is potentially dangerous because the condition being waiting for may not be true. However, xv6 calls to `sleep` are always wrapped in a `while` loop that re-tests the condition after `sleep` returns. Some calls to `sleep` also test `p->killed` in the loop, and abandon the current activity if it is set. This is only done when such abandonment would be correct. For example, the pipe read and write code returns if the killed flag is set; eventually the code will return back to trap, which will again check the flag and exit.

如果受害者进程正处于 `sleep` 中，`kill` 对 `wakeup` 的调用会使受害者从 `sleep` 返回。这可能有危险，因为所等待的条件可能并不成立。然而，xv6 中对 `sleep` 的调用总是包在一个 `while` 循环中，该循环会在 `sleep` 返回后重新测试条件。有些 `sleep` 调用还会在循环中测试 `p->killed`，如果它已被设置就放弃当前活动。只有在这种放弃是正确的时机才会这样做。例如，管道的读写代码如果发现 killed 标志被设置就返回；最终代码会返回到 trap，trap 会再次检查该标志并退出。

> Some xv6 `sleep` loops do not check `p->killed` because the code is in the middle of a multi-step system call that should be atomic. The virtio driver (kernel/virtio_disk.c:242) is an example: it does not check `p->killed` because a disk operation may be one of a set of writes that are all needed in order for the file system to be left in a correct state. A process that is killed while waiting for disk I/O won’t exit until it completes the current system call and `usertrap` sees the killed flag.

有些 xv6 的 `sleep` 循环不检查 `p->killed`，因为代码正处于一个应当原子执行的多步骤系统调用中间。virtio 驱动 (kernel/virtio_disk.c:242) 就是一个例子：它不检查 `p->killed`，因为一次磁盘操作可能是使文件系统处于正确状态所需的一组写操作之一。在等待磁盘 I/O 时被杀的进程，要等到完成当前系统调用并且 `usertrap` 看到 killed 标志后才会退出。

## 7.9 现实世界（Real world）

> The xv6 scheduler implements a simple scheduling policy, which runs each process in turn. This policy is called *round robin*. Real operating systems implement more sophisticated policies that, for example, allow processes to have priorities. The idea is that a runnable high-priority process will be preferred by the scheduler over a runnable low-priority process. These policies can become complex quickly because there are often competing goals: for example, the operating might also want to guarantee fairness and high throughput. In addition, complex policies may lead to unintended interactions such as *priority inversion* and *convoys*. Priority inversion can happen when a low-priority and high-priority process share a lock, which when acquired by the low-priority process can prevent the high-priority process from making progress. A long convoy of waiting processes can form when many high-priority processes are waiting for a low-priority process that acquires a shared lock; once a convoy has formed it can persist for long time. To avoid these kinds of problems additional mechanisms are necessary in sophisticated schedulers.

xv6 的 scheduler 实现了一个简单的调度策略，即依次运行每个进程。这个策略称为 *轮转（round robin）*。真正的操作系统会实现更复杂的策略，例如允许进程拥有优先级。基于优先级的设计想法是，scheduler 可以优先选择已 “就绪（runnable）” 的高优先级进程，而不是就绪的低优先级进程。这些策略会变得很复杂，因为通常存在相互冲突的目标：例如，操作系统可能也希望保证公平性和高吞吐量。此外，复杂的策略可能会导致意想不到的相互作用，例如 *优先级反转（priority inversion）* 和 *拥堵（convoys）*。当低优先级进程和高优先级进程共享同一把锁时，就会发生优先级反转：低优先级进程获取该锁后，会阻止高优先级进程取得进展。当许多高优先级进程都在等待某个获取共享锁的低优先级进程时，就会形成一长串等待进程的拥堵；拥堵一旦形成，可能会持续很长时间。为了避免这类问题，复杂的 scheduler 需要引入额外的机制。

> `sleep` and `wakeup` are a simple and effective synchronization method, but there are many others. The first challenge in all of them is to avoid the “lost wakeups” problem we saw at the beginning of the chapter. The original Unix kernel’s `sleep` simply disabled interrupts, which sufficed because Unix ran on a single-CPU system. Because xv6 runs on multiprocessors, it adds an explicit lock to `sleep`. FreeBSD’s `msleep` takes the same approach. Plan 9’s `sleep` uses a callback function that runs with the scheduling lock held just before going to sleep; the function serves as a last-minute check of the sleep condition, to avoid lost wakeups. The Linux kernel’s `sleep` uses an explicit process queue, called a wait queue, instead of a wait channel; the queue has its own internal lock.

`sleep` 和 `wakeup` 是一种简单有效的同步方法，当然还有许多其他方法。所有这些方法中的第一个挑战是避免我们在本章开头看到的 “丢失唤醒（lost wakeups）” 问题。早期 Unix 内核的 `sleep` 实现只是禁用中断就足够了，因为当时 Unix 只在单 CPU 系统上运行。由于 xv6 运行在多处理器上，所以它在 `sleep` 的实现中添加了显式的锁。FreeBSD 的 `msleep` 采用相同的方法。Plan 9 的 `sleep` 使用一个回调函数，该函数在即将睡眠之前、持有调度锁的情况下运行；该函数用作睡眠条件的最后一刻检查，以避免丢失唤醒。Linux 内核的 `sleep` 使用一个显式的进程队列，称为 “等待队列（wait queue）”，而不是等待通道；该队列有自己的内部锁。

> Scanning the entire process list in `wakeup` for processes with a matching `chan` is inefficient. A better solution is to replace the `chan` in both `sleep` and `wakeup` with a data structure that holds a list of processes sleeping on that structure, such as Linux’s wait queue. Plan 9’s `sleep` and `wakeup` call that structure a rendezvous point or *Rendez*. Many thread libraries refer to the same structure as a condition variable; in that context, the operations `sleep` and `wakeup` are called `wait` and `signal`. All of these mechanisms share the same flavor: the sleep condition is protected by some kind of lock dropped atomically during sleep.

在 `wakeup` 中扫描整个进程列表以查找 `chan` 匹配的进程是低效的。更好的解决方案是将 `sleep` 和 `wakeup` 中的 `chan` 替换为一个数据结构，并在该结构中维护一张在该结构上睡眠的进程列表，譬如 Linux 的 “等待队列（wait queue）”。Plan 9 的 `sleep` 和 `wakeup` 将该结构称为 “汇合点（rendezvous point）” 或 *Rendez*。许多线程库将同样的结构称为 “条件变量（condition variable）”；在这种情况下，`sleep` 和 `wakeup` 操作分别称为 `wait` 和 `signal`。所有这些机制的思路都相同：睡眠条件受到某种在睡眠期间被原子地释放的锁的保护。

> The implementation of `wakeup` wakes up all processes that are waiting on a particular channel, and it might be the case that many processes are waiting for that particular channel. The operating system will schedule all these processes and they will race to check the sleep condition. Processes that behave in this way are sometimes called a *thundering herd*, and it is best avoided. Most condition variables have two primitives for wakeup: `signal`, which wakes up one process, and `broadcast`, which wakes up all waiting processes.

`wakeup` 的实现会唤醒所有在特定通道上等待的进程，而可能存在许多进程都在等待该特定通道的情况。操作系统会调度所有这些进程，它们将争相检查睡眠条件。以这种方式行为的进程有时被称为 *惊群（thundering herd）*，最好避免这种情况。大多数条件变量为唤醒提供两种原语：`signal`（唤醒一个进程）和 `broadcast`（唤醒所有等待的进程）。

> Semaphores are often used for synchronization. The count typically corresponds to something like the number of bytes available in a pipe buffer or the number of zombie children that a process has. Using an explicit count as part of the abstraction avoids the “lost wakeup” problem: there is an explicit count of the number of wakeups that have occurred. The count also avoids the spurious wakeup and thundering herd problems.

“信号量（semaphore）” 通常用于同步。其计数值通常对应于管道缓冲区中可用的字节数，或者进程中僵尸子进程的数量。使用显式计数作为抽象的一部分可以避免 “丢失唤醒（lost wakeup）” 问题：即对已发生的唤醒次数进行显式计数。该计数还可以避免 “虚假唤醒（spurious wakeup）” 和 “惊群（thundering herd）” 问题。

> Terminating processes and cleaning them up introduces much complexity in xv6. In most operating systems it is even more complex, because, for example, the victim process may be deep inside the kernel sleeping, and unwinding its stack requires much careful programming. Many operating systems unwind the stack using explicit mechanisms for exception handling, such as `longjmp`. Furthermore, there are other events that can cause a sleeping process to be woken up, even though the event it is waiting for has not happened yet. For example, when a Unix process is sleeping, another process may send a `signal` to it. In this case, the process will return from the interrupted system call with the value -1 and with the error code set to EINTR. The application can check for these values and decide what to do. Xv6 doesn’t support signals and this complexity doesn’t arise.

在 xv6 中，终止并清理进程引入了很多复杂性。在大多数操作系统中，情况会更加复杂，例如，受害者进程可能正在内核深处睡眠，而展开它的栈需要非常小心的编程。许多操作系统使用显式的异常处理机制（例如 `longjmp`）来展开栈。此外，还有其他事件可以导致睡眠进程被唤醒，即使它正在等待的事件尚未发生。例如，当一个 Unix 进程正在睡眠时，另一个进程可能会向它发送一个 “信号（signal）”。在这种情况下，该进程将从中断的系统调用返回，返回值为 -1，错误代码设置为 EINTR。应用程序可以检查这些值并决定如何处理。xv6 不支持 signal，因此不会出现这种复杂性。

> Xv6’s support for `kill` is not entirely satisfactory: there are sleep loops which probably should check for `p->killed`. A related problem is that, even for sleep loops that check `p->killed`, there is a race between `sleep` and `kill`; the latter may set `p->killed` and try to wake up the victim just after the victim’s loop checks `p->killed` but before it calls `sleep`. If this problem occurs, the victim won’t notice the `p->killed` until the condition it is waiting for occurs. This may be quite a bit later (e.g., when the virtio driver returns a disk block that the victim is waiting for) or never (e.g., if the victim is waiting from input from the console, but the user doesn’t type any input).

xv6 对 `kill` 的支持并不完全令人满意：代码中有些包裹 `sleep` 的循环大概应该检查 `p->killed`。一个相关的问题是，即使是检查 `p->killed` 的睡眠循环，`sleep` 和 `kill` 之间也存在竞争；`kill` 可能在受害者的循环检查 `p->killed` 之后、但在它调用 `sleep` 之前设置 `p->killed` 并试图唤醒受害者。如果出现这个问题，受害者在它等待的条件发生之前不会注意到 `p->killed`。这可能要晚得多（例如，当 virtio 驱动返回受害者正在等待的磁盘块时），或者永远不会发生（例如，如果受害者正在等待来自控制台的输入，但用户没有输入任何内容）。

> A real operating system would find free `proc` structures with an explicit free list in constant time instead of the linear-time search in `allocproc`; xv6 uses the linear scan for simplicity.

真正的操作系统会通过显式的空闲列表在常数时间内找到空闲的 `proc` 结构，而不是像 `allocproc` 那样进行线性时间搜索；xv6 为了简单起见使用线性扫描。

## 7.10 练习（Exercises）

> 1. `Sleep` has to check `lk != &p->lock` to avoid a deadlock (kernel/proc.c:558-561). Suppose the special case were eliminated by replacing
>
> ```
>    if(lk != &p->lock){
>      acquire(&p->lock);
>      release(lk);
>    }
> ```
>
> with
>
> ```
>    release(lk);
>    acquire(&p->lock);
> ```
>
> Doing this would break `sleep`. How?

1. `sleep` 必须检查 `lk != &p->lock` 以避免死锁 (kernel/proc.c:558-561)。假设通过将

```
   if(lk != &p->lock){
     acquire(&p->lock);
     release(lk);
   }
```

替换为

```
   release(lk);
   acquire(&p->lock);
```

来消除这个特殊情况。这样做会破坏 `sleep`。为什么？

> 2. Most process cleanup could be done by either `exit` or `wait`. It turns out that `exit` must be the one to close the open files. Why? The answer involves pipes.

2. 大多数进程清理工作既可以由 `exit` 完成，也可以由 `wait` 完成。事实证明，必须由 `exit` 来关闭已打开的文件。为什么？答案与管道有关。

> 3. Implement semaphores in xv6 without using `sleep` and `wakeup` (but it is OK to use spin locks). Replace the uses of `sleep` and `wakeup` in xv6 with semaphores. Judge the result.

3. 在 xv6 中实现信号量，不使用 `sleep` 和 `wakeup`（但可以使用自旋锁）。用信号量替换 xv6 中使用 `sleep` 和 `wakeup` 的地方。评判结果。

> 4. Fix the race mentioned above between `kill` and `sleep`, so that a `kill` that occurs after the victim’s sleep loop checks `p->killed` but before it calls `sleep` results in the victim abandoning the current system call.

4. 修复上面提到的 `kill` 和 `sleep` 之间的竞争，以便在受害者的睡眠循环检查 `p->killed` 之后但在调用 `sleep` 之前发生的 `kill` 会导致受害者放弃当前的系统调用。

> 5. Design a plan so that every sleep loop checks `p->killed` so that, for example, a process that is in the virtio driver can return quickly from the while loop if it is killed by another process.

5. 设计一个方案，使每个睡眠循环都检查 `p->killed`，这样，例如，处于 virtio 驱动中的进程如果被另一个进程杀死，就能从 while 循环中快速返回。

> 6. Modify xv6 to use only one context switch when switching from one process’s kernel thread to another, rather than switching through the scheduler thread. The yielding thread will need to select the next thread itself and call `swtch`. The challenges will be to prevent multiple cores from executing the same thread accidentally; to get the locking right; and to avoid deadlocks.

6. 修改 xv6，使其在从一个进程的内核线程切换到另一个进程时仅使用一次上下文切换，而不是通过 scheduler 线程进行切换。让出 CPU 的线程需要自行选择下一个线程并调用 `swtch`。挑战在于如何防止多个核意外执行同一个线程；如何正确加锁；以及如何避免死锁。

> 7. Modify xv6’s scheduler to use the RISC-V `WFI` (wait for interrupt) instruction when no processes are runnable. Try to ensure that, any time there are runnable processes waiting to run, no cores are pausing in `WFI`.

7. 修改 xv6 的 scheduler，使其在没有可运行进程时使用 RISC-V 的 `WFI`（wait for interrupt）指令。尽量确保每当有可运行进程等待运行时，没有核暂停在 `WFI` 指令中。

> 8. The lock `p->lock` protects many invariants, and when looking at a particular piece of xv6 code that is protected by `p->lock`, it can be difficult to figure out which invariant is being enforced. Design a plan that is more clean by splitting `p->lock` into several locks.

8. 锁 `p->lock` 保护着许多不变式，在查看 xv6 中某段受 `p->lock` 保护的代码时，可能很难弄清楚到底在维护哪个不变式。设计一个更清晰的方案，把 `p->lock` 拆分成几把锁。
