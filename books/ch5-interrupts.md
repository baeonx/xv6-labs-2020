# 第 5 章 中断和设备驱动（Chapter 5 Interrupts and device drivers）

> A *driver* is the code in an operating system that manages a particular device: it configures the device hardware, tells the device to perform operations, handles the resulting interrupts, and interacts with processes that may be waiting for I/O from the device. Driver code can be tricky because a driver executes concurrently with the device that it manages. In addition, the driver must understand the device’s hardware interface, which can be complex and poorly documented.

*驱动（driver）* 是操作系统中管理特定设备的代码：它配置硬件设备、通知设备执行操作、处理产生的中断以及与可能正在等待设备输入和输出的进程交互。编写驱动程序代码可能比较棘手，因为执行驱动程序的硬件（处理器）和驱动程序管理的硬件并非同一个设备（译者注：这也是下文要提到的中断等异步处理的来源）。此外，编写驱动程序必须了解设备的硬件接口，而这可能很复杂且常常缺少良好的文档说明。

> Devices that need attention from the operating system can usually be configured to generate interrupts, which are one type of trap. The kernel trap handling code recognizes when a device has raised an interrupt and calls the driver’s interrupt handler; in xv6, this dispatch happens in `devintr` (kernel/trap.c:177).

需要操作系统关注的设备通常可以配置为产生中断（interrupt），而中断是陷阱（trap）的一种。当设备触发中断时，内核的陷阱处理代码会识别出来，并调用驱动程序的中断处理程序；在 xv6 中，这个分发过程发生在 `devintr` (kernel/trap.c:177) 中。

> Many device drivers execute code in two contexts: a *top half* that runs in a process’s kernel thread, and a *bottom half* that executes at interrupt time. The top half is called via system calls such as `read` and `write` that want the device to perform I/O. This code may ask the hardware to start an operation (e.g., ask the disk to read a block); then the code waits for the operation to complete. Eventually the device completes the operation and raises an interrupt. The driver’s interrupt handler, acting as the bottom half, figures out what operation has completed, wakes up a waiting process if appropriate, and tells the hardware to start work on any waiting next operation.

许多设备驱动程序的代码在两种上下文中执行：一种称之为 *上半部分（top half）*，即在进程的内核线程中执行；另一种称之为 *下半部分（bottom half）*，即在中断时执行。上半部分通过诸如 `read` 和 `write` 这样希望设备执行 I/O 的系统调用触发。这段代码可能会要求硬件启动某项操作（例如，要求磁盘读取一个块）；然后代码等待操作完成。最终，设备完成操作并触发中断。此时，作为下半部分运行的驱动程序中断处理程序判断已完成的操作是什么，在适当时唤醒等待的进程，并告诉硬件开始处理任何排队等待的下一个操作。

## 5.1 代码讲解：控制台输入（Code: Console input）

> The console driver (console.c) is a simple illustration of driver structure. The console driver accepts characters typed by a human, via the *UART* serial-port hardware attached to the RISC-V. The console driver accumulates a line of input at a time, processing special input characters such as backspace and control-u. User processes, such as the shell, use the `read` system call to fetch lines of input from the console. When you type input to xv6 in QEMU, your keystrokes are delivered to xv6 by way of QEMU’s simulated UART hardware.

“控制台（console）” 驱动程序 (console.c) 是描述驱动程序结构的一个简单示例。控制台驱动程序通过连接到 RISC-V 处理器的 *UART* 串行端口硬件接收人工输入的字符（译者注：UART 的全称是 Universal Asynchronous Receiver/Transmitter）。控制台驱动程序每次累积一行输入，并处理其中的特殊输入字符，例如 “退格键（backspace）” 和 control-u（译者注：指同时按下 Ctrl 键和字符 u 键）。用户进程（例如 shell）使用 `read` 系统调用从控制台获取输入行。当你在 QEMU 中向 xv6 输入时，你的按键操作将通过 QEMU 模拟的 UART 硬件传递给 xv6。

> The UART hardware that the driver talks to is a 16550 chip [11] emulated by QEMU. On a real computer, a 16550 would manage an RS232 serial link connecting to a terminal or other computer. When running QEMU, it’s connected to your keyboard and display.

驱动程序负责控制的 UART 硬件是 QEMU 模拟的 16550 芯片 [11]。在真实计算机上，16550 芯片会管理连接到终端或其他计算机的 RS232 串行链路。在 QEMU 上，模拟的 16550 芯片直接连接到键盘和显示器。

> The UART hardware appears to software as a set of *memory-mapped* control registers. That is, there are some physical addresses that RISC-V hardware connects to the UART device, so that loads and stores interact with the device hardware rather than RAM. The memory-mapped addresses for the UART start at 0x10000000, or `UART0` (kernel/memlayout.h:21). There are a handful of UART control registers, each the width of a byte. Their offsets from `UART0` are defined in (kernel/uart.c:22). For example, the `LSR` register contains bits that indicate whether input characters are waiting to be read by the software. These characters (if any) are available for reading from the `RHR` register. Each time one is read, the UART hardware deletes it from an internal FIFO of waiting characters, and clears the “ready” bit in `LSR` when the FIFO is empty. The UART transmit hardware is largely independent of the receive hardware; if software writes a byte to the `THR`, the UART transmits that byte.

对于 UART 硬件，从软件的角度来看，就是一组 *内存映射（memory-mapped）* 的控制寄存器。也就是说，RISC-V 处理器通过一些物理地址连接到 UART 设备，同样是调用 “加载（load）” 和 “存储（store）” 指令，但此时访问的是设备硬件而不是内存。UART 的内存映射的起始物理地址是 0x10000000，代码中对应的是宏常量 `UART0` (kernel/memlayout.h:21)。UART 有少量控制寄存器，每个寄存器的宽度为一个字节。它们相对于 `UART0` 的偏移量值定义在 (kernel/uart.c:22) 中。例如，`LSR` 寄存器中的比特位用于指示输入字符是否正在等待软件读取。我们可以从 `RHR` 寄存器读取字符（如果有的话）。每次读取一个字符时，UART 硬件都会将其从内部缓存字符的 “队列（FIFO，First In First Out 的缩写）” 中删除，并在队列为空时清除 `LSR` 中的 “就绪（ready）” 位。UART 控制器中负责发送的硬件单元很大程度上独立于接收单元；如果软件将一个字节写入寄存器 `THR`，则 UART 发送该字节。

> Xv6’s `main` calls `consoleinit` (kernel/console.c:184) to initialize the UART hardware. This code configures the UART to generate a receive interrupt when the UART receives each byte of input, and a *transmit complete* interrupt each time the UART finishes sending a byte of output (kernel/uart.c:53).

xv6 的 `main` 函数调用 `consoleinit` (kernel/console.c:184) 来初始化 UART 硬件。这段代码配置 UART，使其在接收到每个输入字节时产生一个接收中断，并在每次发送完一个输出字节时产生一个 *传输完成（transmit complete）* 中断 (kernel/uart.c:53)。

> The xv6 shell reads from the console by way of a file descriptor opened by `init.c` (user/init.c:19). Calls to the `read` system call make their way through the kernel to `consoleread` (kernel/console.c:82). `consoleread` waits for input to arrive (via interrupts) and be buffered in `cons.buf`, copies the input to user space, and (after a whole line has arrived) returns to the user process. If the user hasn’t typed a full line yet, any reading processes will wait in the `sleep` call (kernel/console.c:98) (Chapter 7 explains the details of `sleep`).

在 `init.c` (user/init.c:19) 中, xv6 的 shell 程序通过打开一个文件描述符从控制台读取数据。调用系统调用 `read` 在内核中会执行 `consoleread` (kernel/console.c:82)。`consoleread` 等待输入到达（通过中断）并缓存在 `cons.buf` 中，将输入复制到用户空间，并在（一整行到达后）返回用户进程。如果用户尚未输入整行，则所有读取进程都会等待在 `sleep` 调用 (kernel/console.c:98) 中（第 7 章详细介绍了 `sleep`）。

> When the user types a character, the UART hardware asks the RISC-V to raise an interrupt, which activates xv6’s trap handler. The trap handler calls `devintr` (kernel/trap.c:177), which looks at the RISC-V `scause` register to discover that the interrupt is from an external device. Then it asks a hardware unit called the PLIC [1] to tell it which device interrupted (kernel/trap.c:186). If it was the UART, `devintr` calls `uartintr`.

当用户输入字符时，UART 硬件会请求 RISC-V 处理器发出中断，从而激活 xv6 的陷阱处理程序。陷阱处理程序会调用 `devintr` (kernel/trap.c:177)，它会查看 RISC-V 的 `scause` 寄存器，以确定中断是否来自外部设备。然后，它会请求一个名为 PLIC [1] 的硬件单元告知它哪个设备发出了中断 (kernel/trap.c:186)。如果是 UART，`devintr` 则调用 `uartintr`。

> `uartintr` (kernel/uart.c:180) reads any waiting input characters from the UART hardware and hands them to `consoleintr` (kernel/console.c:138); it doesn’t wait for characters, since future input will raise a new interrupt. The job of `consoleintr` is to accumulate input characters in `cons.buf` until a whole line arrives. `consoleintr` treats backspace and a few other characters specially. When a newline arrives, `consoleintr` wakes up a waiting `consoleread` (if there is one).

`uartintr` (kernel/uart.c:180) 从 UART 硬件读取所有等待的输入字符，并将它们传递给 `consoleintr` (kernel/console.c:138)；它不会等待字符，因为后续的输入会引发新的中断。`consoleintr` 的作用是将输入字符累积到 `cons.buf` 中，直到一整行到达。`consoleintr` 会对 “退格键（backspace）” 和其他一些字符进行特殊处理。当 “换行符（newline）” 到达时，`consoleintr` 会唤醒正在等待的 `consoleread`（如果有的话）。

> Once woken, `consoleread` will observe a full line in `cons.buf`, copy it to user space, and return (via the system call machinery) to user space.

一旦被唤醒，`consoleread` 将会获取到 `cons.buf` 中的一整行字符并将其复制到用户空间，然后（通过系统调用机制）返回到用户空间。

## 5.2 代码讲解：控制台输出（Code: Console output）

> A `write` system call on a file descriptor connected to the console eventually arrives at `uartputc` (kernel/uart.c:87). The device driver maintains an output buffer (`uart_tx_buf`) so that writing processes do not have to wait for the UART to finish sending; instead, `uartputc` appends each character to the buffer, calls `uartstart` to start the device transmitting (if it isn’t already), and returns. The only situation in which `uartputc` waits is if the buffer is already full.

对连接到控制台的文件描述符执行 `write` 系统调用时，程序执行路径最终会到达 `uartputc` (kernel/uart.c:87)。设备驱动程序维护一个输出缓冲区 (`uart_tx_buf`)，以便写入进程无需等待 UART 发送完成；`uartputc` 会将每个字符追加到缓冲区，调用 `uartstart` 启动设备发送（如果尚未启动），然后返回。唯一会让 `uartputc` 等待的情况是缓冲区已满。

> Each time the UART finishes sending a byte, it generates an interrupt. `uartintr` calls `uartstart`, which checks that the device really has finished sending, and hands the device the next buffered output character. Thus if a process writes multiple bytes to the console, typically the first byte will be sent by `uartputc`’s call to `uartstart`, and the remaining buffered bytes will be sent by `uartstart` calls from `uartintr` as transmit complete interrupts arrive.

UART 每次发送完一个字节后，都会产生一个中断。`uartintr`（中断处理程序）会调用 `uartstart`，后者会检查设备是否确实已完成发送，并将下一个缓冲的输出字符交给设备。因此，如果一个进程向控制台写入多个字节，通常第一个字节会由 `uartputc` 调用 `uartstart` 发送，其余缓冲的字节则会在 “发送完成” 中断到达时由 `uartintr` 调用 `uartstart` 发送。

> A general pattern to note is the decoupling of device activity from process activity via buffering and interrupts. The console driver can process input even when no process is waiting to read it; a subsequent read will see the input. Similarly, processes can send output without having to wait for the device. This decoupling can increase performance by allowing processes to execute concurrently with device I/O, and is particularly important when the device is slow (as with the UART) or needs immediate attention (as with echoing typed characters). This idea is sometimes called *I/O concurrency*.

注意我们这里用到了一个通用设计模式，即通过缓冲和中断将设备活动与进程活动解耦。即使没有进程在等待读取输入，控制台驱动程序也会处理输入（译者注：驱动会将其收到的数据先缓存起来）；后续（进程的）读取操作将直接读取（驱动程序缓存的）输入。同样，进程可以发送输出而无需等待设备完成。这种解耦允许进程与设备 I/O 并发执行，从而提高性能，尤其是在设备速度较慢（例如 UART）或需要立即处理（例如回显输入字符）时尤为重要。这种理念有时被称为 *输入/输出并发(I/O concurrency)*。

## 5.3 驱动中的并发（Concurrency in drivers）

> You may have noticed calls to `acquire` in `consoleread` and in `consoleintr`. These calls acquire a lock, which protects the console driver’s data structures from concurrent access. There are three concurrency dangers here: two processes on different CPUs might call `consoleread` at the same time; the hardware might ask a CPU to deliver a console (really UART) interrupt while that CPU is already executing inside `consoleread`; and the hardware might deliver a console interrupt on a different CPU while `consoleread` is executing. Chapter 6 explores how locks help in these scenarios.

您可能已经注意到在 `consoleread` 和 `consoleintr` 中对 `acquire` 的调用。这些调用会获取一个锁，用于保护控制台驱动程序的数据结构免受并发访问的影响。这里存在三种并发风险：首先，不同 CPU 上的两个进程可能同时调用 `consoleread`；其次，当 `consoleread` 在一个 CPU 上执行时，硬件可能会请求同一个 CPU 递送控制台中断（实际上是由于收到 UART 中断）；再次，`consoleread` 在一个 CPU 上执行的同时，硬件可能会在另一个 CPU 上递送控制台中断。第 6 章将探讨锁在这些场景中如何发挥作用。

> Another way in which concurrency requires care in drivers is that one process may be waiting for input from a device, but the interrupt signaling arrival of the input may arrive when a different process (or no process at all) is running. Thus interrupt handlers are not allowed to think about the process or code that they have interrupted. For example, an interrupt handler cannot safely call `copyout` with the current process’s page table. Interrupt handlers typically do relatively little work (e.g., just copy the input data to a buffer), and wake up top-half code to do the rest.

驱动程序中针对并发处理还需要注意的另一个方面是，一个进程可能正在等待来自设备的输入，但输入到达的中断信号可能是在另一个进程（或根本没有进程）正在运行时到达的。因此，中断处理程序不能对被其中断的进程或代码有任何假设。例如，中断处理程序不能安全地使用当前进程的页表来调用 `copyout`。中断处理程序通常只执行相对较少的工作（例如，仅将输入数据复制到缓冲区），然后唤醒上半部分代码来完成剩余的工作。

## 5.4 定时器中断（Timer interrupts）

> Xv6 uses timer interrupts to maintain its clock and to enable it to switch among compute-bound processes; the `yield` calls in `usertrap` and `kerneltrap` cause this switching. Timer interrupts come from clock hardware attached to each RISC-V CPU. Xv6 programs this clock hardware to interrupt each CPU periodically.

xv6 使用定时器中断来维护它的时钟，并使其能够在 “计算密集型（compute-bound）” 进程之间切换；`usertrap` 和 `kerneltrap` 中的 `yield` 调用导致了这种切换（译者注：所谓 “计算密集型” 进程是指那些不轻易主动放弃处理器的进程，譬如执行 `while (1) i++` 这样的指令序列）。定时器中断来自连接到每个 RISC-V CPU 的时钟硬件。xv6 对该时钟硬件进行编程，使其定期中断每个 CPU。

> RISC-V requires that timer interrupts be taken in machine mode, not supervisor mode. RISC-V machine mode executes without paging, and with a separate set of control registers, so it’s not practical to run ordinary xv6 kernel code in machine mode. As a result, xv6 handles timer interrupts completely separately from the trap mechanism laid out above.

RISC-V 要求定时器中断必须在机器模式（machine mode）而不是管理员模式（supervisor mode）下处理。RISC-V 的机器模式在没有分页的情况下执行，并且使用一套独立的控制寄存器，因此在机器模式下运行普通的 xv6 内核代码并不现实。因此，xv6 完全独立于上面介绍的陷阱机制来处理定时器中断。

> Code executed in machine mode in `start.c`, before `main`, sets up to receive timer interrupts (kernel/start.c:57). Part of the job is to program the CLINT hardware (core-local interruptor) to generate an interrupt after a certain delay. Another part is to set up a scratch area, analogous to the trapframe, to help the timer interrupt handler save registers and the address of the CLINT registers. Finally, `start` sets `mtvec` to `timervec` and enables timer interrupts.

在 `main` 之前，`start.c` 中在机器模式下执行的代码为接收定时器中断做好了准备 (kernel/start.c:57)。这项工作的一部分是对 CLINT 硬件（core-local interruptor，核心本地中断控制器）进行编程，使其在一定的延迟之后产生中断。另一部分是建立一个暂存区（scratch area），它类似于 trapframe，用于帮助定时器中断处理程序保存寄存器和 CLINT 寄存器的地址。最后，`start` 将 `mtvec` 设置为 `timervec` 并使能定时器中断。

> A timer interrupt can occur at any point when user or kernel code is executing; there’s no way for the kernel to disable timer interrupts during critical operations. Thus the timer interrupt handler must do its job in a way guaranteed not to disturb interrupted kernel code. The basic strategy is for the handler to ask the RISC-V to raise a “software interrupt” and immediately return. The RISC-V delivers software interrupts to the kernel with the ordinary trap mechanism, and allows the kernel to disable them. The code to handle the software interrupt generated by a timer interrupt can be seen in `devintr` (kernel/trap.c:204).

定时器中断可能在用户代码或内核代码执行的任意时刻发生；内核无法在关键操作期间禁用定时器中断。因此，定时器中断处理程序必须以某种保证不会干扰被中断的内核代码的方式来完成任务。基本策略是让处理程序请求 RISC-V 发出一个 “软件中断（software interrupt）” 并立即返回。RISC-V 通过普通的陷阱机制将软件中断传递给内核，并允许内核禁用它们。处理由定时器中断产生的软件中断的代码可以在 `devintr` (kernel/trap.c:204) 中看到。

> The machine-mode timer interrupt vector is `timervec` (kernel/kernelvec.S:93). It saves a few registers in the scratch area prepared by `start`, tells the CLINT when to generate the next timer interrupt, asks the RISC-V to raise a software interrupt, restores registers, and returns. There’s no C code in the timer interrupt handler.

机器模式的定时器中断向量是 `timervec` (kernel/kernelvec.S:93)。它在 `start` 准备好的暂存区中保存几个寄存器，告诉 CLINT 何时产生下一次定时器中断，请求 RISC-V 发出一个软件中断，恢复寄存器，然后返回。定时器中断处理程序中没有 C 代码。

## 5.5 现实世界（Real world）

> Xv6 allows device and timer interrupts while executing in the kernel, as well as when executing user programs. Timer interrupts force a thread switch (a call to `yield`) from the timer interrupt handler, even when executing in the kernel. The ability to time-slice the CPU fairly among kernel threads is useful if kernel threads sometimes spend a lot of time computing, without returning to user space. However, the need for kernel code to be mindful that it might be suspended (due to a timer interrupt) and later resume on a different CPU is the source of some complexity in xv6. The kernel could be made somewhat simpler if device and timer interrupts only occurred while executing user code.

xv6 在内核中执行时允许设备中断和定时器中断，在执行用户程序时也同样允许。定时器中断会从定时器中断处理程序中强制进行线程切换（即调用 `yield`），即使当前正在内核中执行也是如此。如果内核线程有时会花费大量时间进行计算而不返回用户空间，那么在各个内核线程之间公平地对 CPU 进行时间分片的能力就很有用。然而，内核代码需要时刻注意它可能会（由于定时器中断）被挂起，并在之后于不同的 CPU 上恢复执行，这正是 xv6 中一些复杂性的来源。如果设备中断和定时器中断仅在执行用户代码时发生，内核可以变得稍微简单一些。

> Supporting all the devices on a typical computer in its full glory is much work, because there are many devices, the devices have many features, and the protocol between device and driver can be complex and poorly documented. In many operating systems, the drivers account for more code than the core kernel.

在典型的计算机上全面支持所有设备是一项艰巨的工作，因为设备数量众多，功能各异，而且设备和驱动程序之间的协议可能非常复杂，文档也很少。在许多操作系统中，驱动程序的代码量甚至超过了内核的核心部分的代码量。

> The UART driver retrieves data a byte at a time by reading the UART control registers; this pattern is called *programmed I/O*, since software is driving the data movement. Programmed I/O is simple, but too slow to be used at high data rates. Devices that need to move lots of data at high speed typically use *direct memory access* (DMA). DMA device hardware directly writes incoming data to RAM, and reads outgoing data from RAM. Modern disk and network devices use DMA. A driver for a DMA device would prepare data in RAM, and then use a single write to a control register to tell the device to process the prepared data.

UART 驱动程序通过读取 UART 控制寄存器，一次获取一个字节的数据；由于数据的搬运由软件驱动，这种模式称为 *程序控制输入输出（programmed I/O）*。程序控制输入输出实现简单，但速度太慢，无法支持高速吞吐的需求。需要高速搬运大量数据的设备通常使用 *直接内存访问（direct memory access）* (简称 DMA)。DMA 设备硬件直接将传入的数据写入 RAM，并从 RAM 读取传出的数据。现代磁盘和网络设备都使用 DMA。DMA 设备的驱动程序会将数据在 RAM 中准备好，然后只要通过对控制寄存器发起一次写操作，通知设备去处理准备好的数据就可以了。

> Interrupts make sense when a device needs attention at unpredictable times, and not too often. But interrupts have high CPU overhead. Thus high speed devices, such as network and disk controllers, use tricks that reduce the need for interrupts. One trick is to raise a single interrupt for a whole batch of incoming or outgoing requests. Another trick is for the driver to disable interrupts entirely, and to check the device periodically to see if it needs attention. This technique is called *polling*. Polling makes sense if the device performs operations very quickly, but it wastes CPU time if the device is mostly idle. Some drivers dynamically switch between polling and interrupts depending on the current device load.

对于设备来说，如果其需要关注的情况在不可预测的时间发生，且频率不高时，中断是有意义的。但中断的 CPU 开销很高。因此，高速设备（例如网络和磁盘控制器）会使用一些技巧来减少对中断的需求。一个技巧是为整批传入或传出的请求只触发一个中断。另一个技巧是驱动程序完全禁用中断，而是定期检查设备是否需要关注。这种技术称为 *轮询（polling）*。如果设备执行操作非常快，轮询是有意义的，但如果设备大部分时间处于空闲状态，轮询会浪费 CPU 时间。某些驱动程序会根据当前设备负载动态地在轮询和中断两种处理方式之间切换。

> The UART driver copies incoming data first to a buffer in the kernel, and then to user space. This makes sense at low data rates, but such a double copy can significantly reduce performance for devices that generate or consume data very quickly. Some operating systems are able to directly move data between user-space buffers and device hardware, often with DMA.

UART 驱动程序会将传入的数据先复制到内核的缓冲区中，然后再复制到用户空间去。这在低速处理下是合理的，但对于产生数据或消费数据速度都非常快的设备来说，这种两次复制会显著降低性能。某些操作系统能够直接在用户空间缓冲区和设备硬件之间搬运数据，这通常也是通过使用 DMA。

## 5.6 练习（Exercises）

> 1. Modify `uart.c` to not use interrupts at all. You may need to modify `console.c` as well.

1. 修改 `uart.c` 使其完全不使用中断。您可能还需要修改 `console.c`。

> 2. Add a driver for an Ethernet card.

2. 添加以太网卡的驱动程序。
