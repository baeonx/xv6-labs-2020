# 第 3 章：页表（Page Tables）读书笔记

> 对照 `books/ch3-pagetables.md`。本章记录我真正卡住的点。

## 目录

### 第一部分：第 3 章内容讲解

- [3.1 直接映射与间接映射的关系](#sec-mapping-types)
- [3.2 内核页表映射的空间：各虚拟地址映射了什么？](#sec-layout)
- [3.3 `p->kstack`：内核栈里放什么？](#sec-kstack)
- [3.4 用户页表映射的空间：各虚拟地址映射了什么？](#sec-user-space)
- [3.5 内核页表和用户页表的作用与区别](#sec-page-tables)
- [3.6 为什么让 MMU 代替内核软件查用户页表？](#sec-copyin-new)

### 第二部分：我的疑问与解答

- [3.7 内核栈保护页：问题、方案与取舍](#sec-3-2)
- [3.8 创建一个地址空间：`satp` 与 TLB](#sec-3-3)
- [3.9 物理内存分配与分配器](#sec-3-4)
- [3.10 进程地址空间：`p->sz` 记录什么](#sec-3-6)
- [3.11 疑惑：内核访问 srcva 时，硬件怎么知道它是虚拟地址？](#sec-mmu-va)
- [3.12 其它待补充的点](#sec-other)

### 第三部分：做实验遇到的错误

- [3.13 错误 1：fork 里 uvm2k 失败导致子进程用户页泄漏](#sec-exp-err-1)
- [3.14 错误 2：panic("remap") —— 重复映射已有 VA](#sec-exp-err-2)

### 第四部分：代码解读

- [3.15 exec 函数解读](#sec-code-exec)

---

# 第一部分：第 3 章内容讲解

<a id="sec-mapping-types"></a>
## 3.1 直接映射与间接映射的关系

### 1. 两者的共同点

不管直接还是间接，**都是通过页表做虚拟地址 `va` 到物理地址 `pa` 的翻译**：

```text
va ──PTE 查表──> pa
```

硬件机制完全一样，都是 Sv39 三级页表、PTE 里存物理页号 + 权限位。

区别只在于：

```text
直接映射：va == pa
间接映射：va != pa（虚拟地址独立选，指向任意物理页）
```

所以“直接映射”不是“没有页表”，也不是硬件特殊模式，它只是**页表翻译结果恰好等于原虚拟地址**的一种映射方式。

### 2. 直接映射

直接映射就是把一段物理地址区域按同样的虚拟地址铺开。xv6 内核里 `va == pa` 的映射有多段、并不连续：

```text
设备 MMIO（不是 RAM，但也是 va == pa）:
  0x02000000 CLINT   -> pa 0x02000000   R|W
  0x0C000000 PLIC    -> pa 0x0C000000   R|W
  0x10000000 UART0   -> pa 0x10000000   R|W
  0x10001000 VIRTIO0 -> pa 0x10001000   R|W

内核 RAM:
  0x80000000 KERNBASE..etext  -> pa 相同   R|X   内核代码
  etext..0x87FFFFFF           -> pa 相同   R|W   内核数据 + 空闲 RAM
```

在 xv6 里由 `kvmmake()` 中的 `mappages()` 建立，每条 `va` 和 `pa` 传同一个值：

```c
mappages(pt, CLINT,   0x10000,  CLINT,   PTE_R | PTE_W);
mappages(pt, PLIC,    0x400000, PLIC,    PTE_R | PTE_W);
mappages(pt, UART0,   PGSIZE,   UART0,   PTE_R | PTE_W);
mappages(pt, VIRTIO0, PGSIZE,   VIRTIO0, PTE_R | PTE_W);
mappages(pt, KERNBASE, (uint64)etext-KERNBASE, KERNBASE, PTE_R | PTE_X);
mappages(pt, (uint64)etext, PHYSTOP-(uint64)etext, (uint64)etext, PTE_R | PTE_W);
```

这些区域合起来就是内核页表的直接映射部分；它们不是一段连续地址，之间夹着大片未映射空洞。

**直接映射的好处**：

- 内核拿到任何物理地址 `pa`，直接写 `(char*)pa` 就能访问
- `kalloc()` 返回的物理页不用再建映射，也不用记录它对应的虚拟地址
- 代码简单，`va == pa` 到处成立

**直接映射的代价**：

- 映射是按整块区域铺开的，这段虚拟地址必须全部有映射，不能随便留洞
- 想留一个保护页，就得把某个已经映射的 `va` 取消，而那个 `va` 背后对应真实物理 RAM，会引出“物理页浪费或重映射”的问题

### 3. 间接映射

间接映射就是虚拟地址和物理地址**没有固定相等关系**，虚拟地址可以放到任何位置，指向任何物理页：

```text
va 0x3FFFFFD000 (KSTACK(0)) -> pa 0x87f... （kalloc 随机给的物理页）
va 0x3FFFFFF000 (TRAMPOLINE) -> pa 0x80007000
va 0x00000000 (用户代码)     -> pa 0x87f...
va 0x00001000 (用户数据)     -> pa 0x87e...
```

xv6 里典型例子：

- 用户页表：用户 VA `0x0`、`0x1000` 等映射到任意物理页
- 内核的 `KSTACK(p)`：高虚拟地址映射到 `kalloc()` 分配的任意物理栈页
- 内核的 `TRAMPOLINE`：高虚拟地址映射到内核镜像里的 trampoline 物理页
- `TRAPFRAME`：高虚拟地址映射到 `p->trapframe` 物理页

**间接映射的好处**：

- 虚拟地址空间可以按需要设计，不受物理页位置限制
- 进程都从 `va=0` 开始，看到的地址连续，物理页可以任意不连续
- 可以在高地址留一个“没映射的虚拟空位”做保护页，不占物理页
- 同一个物理页可以映射到多个虚拟地址（共享）

**间接映射的代价**：

- 建表/拆表更麻烦，要管理 PTE、TLB、释放
- 要专门算好虚拟地址放在哪
- 修改页表后要 `sfence_vma()`

### 4. 两者的关系：不是互相替代，而是可以共存

同一张页表里可以同时有直接映射和间接映射。

#### 例 1：全局内核页表

```text
va 0x02000000            -> pa 0x02000000       （直接映射：CLINT 设备）
va 0x0C000000            -> pa 0x0C000000       （直接映射：PLIC 设备）
va 0x10000000            -> pa 0x10000000       （直接映射：UART0）
va 0x10001000            -> pa 0x10001000       （直接映射：VIRTIO0）
va 0x80000000..0x87FFFFFF -> pa 相同地址         （直接映射：内核 RAM/代码/数据）
va 0x3FFFFFF000          -> trampoline 物理页   （间接映射：TRAMPOLINE）
va 0x3FFFFFD000          -> kstack 物理页       （间接映射：KSTACK）
```

这就是为什么“内核页表直接映射所有物理内存”这句话容易误解：

> 不是“内核页表里所有映射都是直接映射”，也不是“直接映射只有 RAM”：内核 RAM 和几个低地址设备区是直接映射；高地址的蹦床页、内核栈是间接映射。

#### 例 2：同一个物理页可以同时有直接和间接两种映射

比如 trampoline 物理页：

```text
物理页 P = 0x80007000（trampoline 代码所在物理页）

在内核页表里：
  va 0x80007000   -> pa 0x80007000  （直接映射区，内核代码的一部分）
  va 0x3FFFFFF000 -> pa 0x80007000  （TRAMPOLINE，间接映射到高地址）

在用户页表里：
  va 0x3FFFFFF000 -> pa 0x80007000  （TRAMPOLINE，间接映射）
```

同理，用户进程的某个物理页 P：

```text
在用户页表里：
  va 0x1000 -> pa P          （对用户来说间接映射）
在内核页表里：
  va P      -> pa P          （内核直接映射区，va == pa）
```

也就是说：**对内核而言，所有 RAM 的物理页都已经有一份直接映射路径；间接映射只是再给某些物理页挂上额外的虚拟地址。**

#### 例 3：为什么用户页表没有直接映射

用户进程不能访问物理 RAM 的 `va == pa` 地址，所以用户页表只包含间接映射：

```text
va 0x0    -> pa 0x87f...
va 0x1000 -> pa 0x87e...
...
va TRAMPOLINE/TRAPFRAME -> 高地址特殊物理页
```

如果用户页表也直接映射 `va=pa`，那所有物理内存都对用户可见，隔离就没了。

### 5. 一句话总结关系

> **直接映射和间接映射都靠页表完成 `va -> pa` 翻译；直接映射只是 `va == pa` 的特例。**
>
> - 直接映射：给内核一块“物理地址就是虚拟地址”的快捷通道，方便内核用物理地址当指针
> - 间接映射：让虚拟地址和物理地址解耦，实现用户进程隔离、高地址栈/蹦床、保护页空洞、共享物理页
> - 同一张页表可以两者混用；同一个物理页也可以同时拥有直接映射地址和若干间接映射地址
> - 内核页表 = 内核 RAM 直接映射 + 低地址设备 MMIO 恒等映射（CLINT/PLIC/UART0/VIRTIO0）+ TRAMPOLINE/KSTACK 间接映射；用户页表 = 基本只有间接映射

---

<a id="sec-layout"></a>
## 3.2 内核页表映射的空间：各虚拟地址映射了什么？

![xv6 内核虚拟地址空间布局](figures/ch3-kernel-address-space.svg)

内核页表由 `kernel/vm.c` 的 `kvmmake()` 建立，映射分为直接映射和间接映射。

### 直接映射（`va == pa`）

| 虚拟地址 = 物理地址 | 映射内容 | 权限 |
|---|---|---|
| `0x02000000 .. 0x0200FFFF` | CLINT（本地中断/定时器，MMIO） | `R\|W` |
| `0x0C000000 .. 0x0FFFFFFF` | PLIC（平台级中断控制器，MMIO） | `R\|W` |
| `0x10000000 .. 0x10000FFF` | UART0（串口，MMIO） | `R\|W` |
| `0x10001000 .. 0x10001FFF` | VIRTIO0（virtio 磁盘，MMIO） | `R\|W` |
| `0x80000000 .. etext-1` | 内核代码段 | `R\|X` |
| `etext .. 0x87FFFFFF` | 内核数据 + 全部空闲物理 RAM | `R\|W` |

这些直接映射都在 `kvmmake()` 里用 `mappages()` 建立：

```c
mappages(pt, CLINT,   0x10000,  CLINT,   PTE_R | PTE_W);
mappages(pt, PLIC,    0x400000, PLIC,    PTE_R | PTE_W);
mappages(pt, UART0,   PGSIZE,   UART0,   PTE_R | PTE_W);
mappages(pt, VIRTIO0, PGSIZE,   VIRTIO0, PTE_R | PTE_W);

mappages(pt, KERNBASE, (uint64)etext-KERNBASE, KERNBASE, PTE_R | PTE_X);
mappages(pt, (uint64)etext, PHYSTOP-(uint64)etext, (uint64)etext, PTE_R | PTE_W);
```

- 设备 MMIO（`CLINT`、`PLIC`、`UART0`、`VIRTIO0`）不是 RAM，但同样 `va == pa`，内核通过普通访存读写设备寄存器
- 内核 RAM 直接映射 `[KERNBASE, PHYSTOP)`：`kalloc()` 返回的物理地址可以直接当虚拟地址用
- 这些直接映射区域**不连续**，中间都是未映射空洞，访问会 page fault
- 常量以 `kernel/memlayout.h` / `kernel/riscv.h` 为准：`KERNBASE = 0x80000000`，`PHYSTOP = 0x88000000`，`MAXVA = 0x4000000000`（书中图 3.3 的 `0x86400000` 是旧值）

### 间接映射（`va != pa`，高地址区）

| 虚拟地址 | 映射到 | 权限 | 说明 |
|---|---|---|---|
| `TRAMPOLINE = 0x3FFFFFF000` | trampoline 物理页 | `R\|X` | 用户页表和内核页表都映射到同一个物理页 |
| `TRAPFRAME = 0x3FFFFFE000` | `p->trapframe` 物理页 | `R\|W` | 只映射在用户页表里 |
| `KSTACK(p)` | `kalloc()` 分配的内核栈物理页 | `R\|W` | 每个进程的内核栈 |
| `KSTACK(p) - PGSIZE` | 不映射 | - | guard 保护页，栈溢出触发 page fault |

- guard 页没有 PTE，也不占物理页，只占一段虚拟地址
- `PHYSTOP` 到高地址区之间基本都是未映射空洞；`PHYSTOP` 到 `MAXVA` 不是一整段有效区域
- 用户栈的 guard 是另一种做法：`uvmclear()` 清 `PTE_U`，`PTE_V` 仍为 1

### 和用户地址的关系

用户虚拟地址从 `0` 开始向上增长。如果第三部分把用户映射也加入每进程内核页表，会先遇到低地址设备直接映射：

```text
0x02000000 CLINT    0x0C000000 PLIC
0x10000000 UART0    0x10001000 VIRTIO0
0x80000000 KERNBASE
```

因此用户地址不能无限增长到设备映射上，否则会和已有内核映射冲突。实验说明以 `PLIC = 0x0C000000` 作为用户进程大小上限；代码里还存在更低的 `CLINT = 0x02000000`，同步用户映射时要注意不要随意覆盖已有内核映射。

---

<a id="sec-kstack"></a>
## 3.3 `p->kstack`：内核栈里放什么？

`p->kstack` 保存该进程内核栈的**高虚拟地址**，例如 `0x3FFFFFD000`：

```c
p->kstack = KSTACK((int)(p - proc));
```

它映射在 `p->kernel_pagetable` 中，背后是一页 `kalloc()` 分配的私有物理页，权限 `PTE_R | PTE_W`，不带 `PTE_U`。

### 内核栈里放什么？

内核态执行时的栈数据（栈向下增长）：

```text
p->kstack + PGSIZE   ← 初始 sp / 栈顶
  内核系统调用调用链的栈帧
  局部变量（struct elfhdr、ustack、buf0 等）
  函数返回地址、spilled 寄存器
p->kstack            ← 栈底
p->kstack - PGSIZE   ← guard 保护页，不映射
```

具体例子：

- `exec()` 的 `struct elfhdr elf`、`ustack[]`
- `virtio_disk_rw()` 的局部变量 `buf0`（所以用 `kvmpa(&buf0)` 取它的物理地址）
- `usertrap()` → `syscall()` → 具体系统调用这一整条调用链

### 使用时机

- 用户态运行用用户栈，`p->kstack` 暂时不用
- trap/系统调用/中断进入内核：`uservec` 把 `sp` 设为 `p->kstack + PGSIZE`，之后内核 C 代码都在这页上执行
- 进程 `sleep()` 或被切换走时，调用栈留在内核栈里；`p->context.sp` 指向当前位置，恢复后继续执行
- 返回用户态前，`usertrapret()` 把 `p->kstack + PGSIZE` 写回 `trapframe->kernel_sp`

### 几个要点

- 每个进程独占：进程可能睡眠/被切走，内核调用帧必须保留到下次恢复
- 固定在高地址，**不随 `sbrk()` 增长**；`sbrk()` 增长的是用户地址空间末尾 `p->sz`
- `p->kstack - PGSIZE` 不建立映射，栈溢出触发 page fault → panic
- 用户态不能访问：映射没有 `PTE_U`

---

<a id="sec-user-space"></a>
## 3.4 用户页表映射的空间：各虚拟地址映射了什么？

![xv6 用户页表地址空间布局](figures/ch3-user-address-space.svg)

用户页表 `p->pagetable` 描述**每个进程自己的用户地址空间**，从 `va = 0` 开始。每个进程一份，由 `proc_pagetable()` / `exec()` / `fork()` / `sbrk()` 建立和维护。所有用户映射都是**间接映射**（`va != pa`）。

### 用户页表映射一览

| 虚拟地址 | 映射内容 | 权限 | 建立/说明 |
|---|---|---|---|
| `0x0` 起 | text、data/bss（ELF 段） | `PTE_U \| R \| W \| X` | `exec()` 按 `proghdr` 加载 |
| 用户栈下面一页 | 用户栈 guard | `PTE_V=1`、`PTE_U=0` | `uvmclear()` 清 `PTE_U` |
| 紧挨 guard 上面 | 用户栈（1 页） | `PTE_U \| R \| W \| X` | `sp` 从栈顶向下增长 |
| 栈上面到 `p->sz` | 堆 heap | `PTE_U \| R \| W \| X` | `sbrk()` → `growproc()` → `uvmalloc()` 向上扩展 |
| `TRAMPOLINE = 0x3FFFFFF000` | trampoline 物理页 | `PTE_R \| PTE_X`，无 `PTE_U` | 所有进程共用同一物理页 |
| `TRAPFRAME = 0x3FFFFFE000` | `p->trapframe` 物理页 | `PTE_R \| PTE_W`，无 `PTE_U` | 每个进程自己的 trapframe |

```text
0x00000000   text
             data / bss
             guard（1 页，PTE_U=0）
             用户栈（1 页，sp 向下生长）
             heap（sbrk 向上增长）
p->sz ───►   用户内存末尾
             ... 未映射空洞 ...
0x3FFFFFE000 TRAPFRAME
0x3FFFFFF000 TRAMPOLINE
0x4000000000 MAXVA
```

- **`p->sz`**：当前用户内存末尾；`sbrk()` 使它向上增长
- **堆和栈方向相反**：栈向下（进入 guard 会 fault），堆向上（`sbrk` 扩展）
- **`[0, p->sz)` 内每页都有 PTE**；`p->sz` 到 `TRAPFRAME` 之间是未映射空洞
- **权限**：`uvmalloc()` 建的用户页统一为 `PTE_W | PTE_X | PTE_R | PTE_U`（可读写执行）；用户栈 guard 只清掉 `PTE_U`
- **间接映射**：用户页的物理页由 `kalloc()` 任意分配，进程只看到从 0 开始的连续虚拟地址；不同进程同一 `va` 指向不同物理页

---

<a id="sec-page-tables"></a>
## 3.5 内核页表和用户页表的作用与区别

内核页表和用户页表都是 **RISC-V Sv39 三级页表**，格式完全一样（每级 512 个 PTE，根页表物理地址写入 `satp`）。区别不在于页表本身的格式，而在于**它映射了什么、给谁用、什么时候装进 `satp`**。

### 1. 用户页表 `p->pagetable`

**作用**：描述进程自己的用户地址空间，让每个进程都以为自己从 `0` 开始独占一块连续内存。

**映射内容**：

- 用户程序的 text / data / heap / stack：`exec()`、`uvmalloc()` 建立，权限一般带 `PTE_U | PTE_R | PTE_W | PTE_X`
- 用户栈的保护页：`uvmclear()` 清掉 `PTE_U`，`PTE_V` 仍为 1
- 高地址 `TRAMPOLINE`：所有进程共用同一物理页，`PTE_R | PTE_X`（没有 `PTE_U`，陷入内核后由 S 模式执行）
- 高地址 `TRAPFRAME`：映射该进程的 trapframe，`PTE_R | PTE_W`

**用户页表里没有映射**：

- 内核代码/数据直接映射（`KERNBASE..PHYSTOP`）
- 设备 MMIO 映射（`CLINT`、`PLIC`、`UART0`、`VIRTIO0`）
- 内核栈 `KSTACK(p)`

因此用户 `sbrk()` 把地址长到 `0x02000000`、`0x0C000000` 时，用户页表本身完全可以映射成普通用户页；只有第三部分把用户映射镜像进 `p->kernel_pagetable` 时，才会与内核页表已有的低地址设备映射冲突，实验因此限制用户进程不能长到 `PLIC = 0x0C000000` 以上。

**什么时候用**：

- 进程在用户态运行时，`satp` 指向 `p->pagetable`
- 从内核态返回用户态时，`userret` 把 `satp` 切成 `p->pagetable`
- 内核处理系统调用时，用 `walkaddr(p->pagetable, va)` 手动把用户 VA 转成物理地址（`copyin`/`copyout`）

**谁创建 / 释放**：

- `proc_pagetable(p)`：创建空页表 + 映射 `TRAMPOLINE`、`TRAPFRAME`
- `exec()`：为新程序建新用户页表，映射 ELF 段和栈
- `fork()` → `uvmcopy()`：复制父进程用户页到子进程页表
- `sbrk()` → `uvmalloc()`：扩展用户内存映射
- 释放：`proc_freepagetable()`、`uvmfree()`、`uvmunmap()`

### 2. 内核页表

**作用**：描述内核自己的地址空间，让内核能直接访问物理内存、设备寄存器和内核代码/数据。

**全局 `kernel_pagetable` 的映射内容**：

- `[KERNBASE, PHYSTOP)` 直接映射：`va == pa`
  - `KERNBASE..etext`：内核代码，`PTE_R | PTE_X`
  - `etext..PHYSTOP`：内核数据 + 空闲物理内存，`PTE_R | PTE_W`
- 设备寄存器：`UART0`、`VIRTIO0`、`CLINT`、`PLIC`（恒等映射）
- `TRAMPOLINE`
- 原版里还有 `procinit()` 为每个进程映射的 `KSTACK(p)` 内核栈

**每进程内核页表（Lab 3）**：

- 每个进程有自己的 `p->kernel_pagetable`
- 内容与全局内核页表基本相同：设备、内核代码/数据、`TRAMPOLINE`
- 额外映射该进程自己的 `KSTACK(p)`
- 调度器切换到进程时，把 `satp` 指向 `p->kernel_pagetable`；无进程运行时用全局 `kernel_pagetable`
- Lab 3 后半部分还会把用户地址映射也加到每进程内核页表里，让 `copyin_new` 可以直接解引用用户指针

**谁创建 / 释放**：

- `kvminit()` 创建全局内核页表
- Lab 3 用 `kvmmake()` / 修改版 `kvminit` 为每个进程创建 `p->kernel_pagetable`，在 `allocproc()` 中调用
- `freeproc()` 释放进程内核页表（只释放页表页，不释放叶子物理页）

### 3. 核心区别对比

| 对比项 | 用户页表 `p->pagetable` | 内核页表 `kernel_pagetable` / `p->kernel_pagetable` |
|---|---|---|
| 描述谁的地址空间 | 每个进程的私有用户空间 | 内核地址空间 |
| 每个进程一张？ | 是 | 原版全局一张；Lab 3 每进程一张 |
| 主要映射 | 用户代码/数据/堆/栈、`TRAMPOLINE`、`TRAPFRAME` | 内核代码/数据、全部 RAM 直接映射、设备、`TRAMPOLINE`、`KSTACK(p)` |
| 是否带 `PTE_U` | 用户页带 `PTE_U` | 内核映射都不带 `PTE_U` |
| 虚拟地址范围 | 低地址 `0..p->sz` + 高地址 `TRAMPOLINE`/`TRAPFRAME` | `KERNBASE..PHYSTOP` 直接映射、设备低地址、高地址 `TRAMPOLINE`/`KSTACK` |
| 什么时候装进 `satp` | 返回用户态时（`userret`） | 陷入内核后（`uservec`）或调度器切换时 |
| 谁遍历它 | 硬件在 U 模式翻译；内核 `walkaddr` 等查用户指针 | 硬件在 S 模式翻译；`kvmpa` 等查内核栈地址 |
| 物理页视角 | 页表页本身也是 `kalloc` 分配的物理页 | 同样也是 `kalloc` 分配的物理页 |

### 4. 一个形象的理解

```text
用户态运行：  satp = p->pagetable
              VA 0x0 ...        -> 用户 text/data/heap/stack
              VA TRAPFRAME      -> p->trapframe
              VA TRAMPOLINE     -> trampoline 物理页
              （看不到内核代码和数据，也看不到别的进程）

陷入内核：    satp = kernel_pagetable（或 p->kernel_pagetable）
              VA 0x80000000..   -> 内核代码/数据/全部 RAM（va == pa）
              VA 设备地址        -> UART/VIRTIO/PLIC/CLINT
              VA TRAMPOLINE     -> 同一 trampoline 物理页
              VA KSTACK(p)      -> 当前进程内核栈
              （不包含用户页面的用户虚拟地址映射）
```

关键点：**两张表的页表格式、`walk`/`mappages` 机制完全相同，区别只是映射内容和使用时机。** 用户页表负责“隔离进程、给用户一个私有地址空间”；内核页表负责“让内核能直接掌控全部物理内存和硬件，并在 S 模式执行代码”。两者通过 `TRAMPOLINE` 共享同一物理页完成用户态/内核态切换时 PC 不断裂。

<a id="sec-copyin-new"></a>
## 3.6 为什么让 MMU 代替内核软件查用户页表？

![用户虚拟空间映射复制到内核虚拟空间](figures/ch3-copyin-kernel-user-map.svg)

### 要做什么

1. 把用户页表 `p->pagetable` 里 `[0, p->sz)` 的有效叶子 PTE 镜像进 `p->kernel_pagetable`：同一个 `va`、同一个 `pa`，权限 `flags & ~PTE_U`
2. 把 `kernel/vm.c` 里的 `copyin()` / `copyinstr()` 函数体换成调用 `kernel/vmcopyin.c` 的 `copyin_new()` / `copyinstr_new()`
3. 在 `userinit` / `fork` / `exec` / `growproc` 同步镜像；限制 `p->sz < PLIC`，避免与内核低地址设备映射冲突

### 以前：内核软件自己查三级页表

内核收到用户指针 `srcva`（例如 `copyin` 的源地址）时，当前 `satp` 指向的 `kernel_pagetable` 里没有用户 VA 映射，不能直接读。

所以原来的 `copyin()` 只能：

```text
srcva
  → walkaddr(p->pagetable, srcva)   内核软件按 Sv39 三级索引查用户页表
  → 得到物理地址 pa
  → memmove(dst, (void*)(pa + 页内偏移), n)
```

每一页都要内核用 C 代码手动查 `L2 -> L1 -> L0 -> PTE`。

### 现在：把用户映射放进当前内核页表，让 MMU 查

把用户叶子 PTE 镜像进 `p->kernel_pagetable`（清 `PTE_U`）后，`copyin_new()` 只需要：

```c
// 检查 srcva 在 [0, p->sz) 内且不溢出
memmove(dst, (void *)srcva, len);   // 直接解引用用户 VA
```

内核不再调用 `walkaddr()`。

### MMU 为什么能代替软件查表？

1. **做的是同一件事**
   MMU 硬件内部本来就有 Sv39 页表遍历器：按 `VPN[2] -> VPN[1] -> VPN[0]` 三级读页表，取出 PTE 里的 PPN，再拼上页内偏移得到 PA。  
   原来的 `walkaddr()` 只是用 C 代码把这套查表过程又实现了一遍。

2. **用哪张表由 `satp` 决定**
   CPU 不认 C 变量 `p->kernel_pagetable`，只认 `satp`。软件把 `MAKE_SATP(p->kernel_pagetable)` 写进 `satp` 后，MMU 就以它的根页表自动遍历。  
   现在这张表里已经有用户 VA 的映射，所以内核态访问 `srcva` 时，MMU 自动完成 `user VA -> pa`。

3. **权限检查也由 MMU 做**
   镜像的用户 PTE 去掉了 `PTE_U`，S 模式访问才合法；用户态仍用 `p->pagetable` 里带 `PTE_U=1` 的原映射。权限位/有效位不对，MMU 直接触发 page fault。

4. **TLB 缓存**
   翻译过的 `VA -> PA` 会缓存到 TLB，后续访问不用再走三级页表，比软件每次 `walk` 更快。

### 好处

- `copyin` / `copyinstr` 变成“范围检查 + `memmove`”，内核代码大幅简化
- 不再每页用软件 `walkaddr()` 查三级页表，交给硬件 MMU 自动翻译
- TLB 命中时无需再走页表，比每次软件遍历更快
- 内核可以像访问普通指针一样访问用户 VA，接口更自然
- 每进程内核页表同时包含内核映射和用户映射，更接近真实操作系统

### 代价

- 用户映射变化时（`userinit`/`fork`/`exec`/`sbrk`）必须在两边同步；缩小时也要删除
- 内核页表里的用户映射必须去掉 `PTE_U`
- `copyin_new()` 必须做范围/溢出检查，否则内核直接解引用用户指针会有安全问题
- 用户地址从 0 增长，不能撞到内核低地址设备直接映射（`CLINT 0x02000000`、`PLIC 0x0C000000` 等），实验限制 `p->sz < PLIC`
- 镜像的是**叶子页表项**，不是复制物理页数据；两边指向同一物理页
- 本任务只需替换 `copyin` / `copyinstr`，`copyout` 不动

### 一句话

> **原来内核拿到用户指针时，因为内核页表没有用户映射，只能由内核软件 `walkaddr()` 手动走三级用户页表；现在把用户叶子 PTE 镜像进当前内核页表，硬件 MMU 就能按同一套 Sv39 规则自动完成三级查表，`copyin/copyinstr` 只要检查边界后直接 `memmove`。**

---

# 第二部分：我的疑问与解答

<a id="sec-3-2"></a>
## 3.7 内核栈保护页：问题、方案与取舍

### 1. 问题：高地址部分应该采用直接映射还是间接映射？

高地址区现在是**间接映射**：`KSTACK(p)` 是高虚拟地址，PTE 指向 `kalloc()` 分配的任意物理页（`va != pa`）；栈下面一页不建 PTE，就是保护页。

如果改成**直接映射**（`va == pa`），栈页和保护页的虚拟地址都等于物理地址。要造一个“访问就 page fault”的保护页，只能取消这一页的直接映射，在整段已映射区里挖洞。后果有三个：

- **guard 物理页闲置/难用**：取消映射后这块 RAM 还在，但没有虚拟地址指向它；要么永久浪费，要么重映射到别处。
- **物理邻居不可控**：guard 只能是栈页下面那页 `P - PGSIZE`，它可能是别人的页表、栈或内核数据；取消映射会破坏别人，必须改分配器专门分配相邻两页并永久预留。
- **破坏全局 `va == pa` 约定**：直接映射区被打洞后，依赖“物理地址可直接当虚拟地址用”的代码（如 `walkaddr`）可能出错。

### 2. 方案 A：间接映射（xv6 采用）

xv6 不在直接映射区挖洞，而是把内核栈放在最高端独立的虚拟地址区：

```text
高地址区（独立于直接映射区）:
  TRAMPOLINE
  TRAPFRAME
  KSTACK(0)   ← 映射到 kalloc 分配的某个物理页
  [空槽]       ← guard：不建立 PTE
  KSTACK(1)   ← 进程 1 内核栈
  ...
```

- `KSTACK(p)` 映射一页到 `kalloc()` 给的物理页，权限 `PTE_R | PTE_W`
- `KSTACK(p) - PGSIZE` 不建立映射，作为 guard
- 直接映射区完全不动，仍然维持 `va == pa`

### 3. 方案 B：直接映射 + 永久保留 guard 物理页

仍然使用直接映射，把栈页 `P` 和它下面一页 `P - PGSIZE` 作为一对物理连续页分配：

- `P` 映射给 `KSTACK`，作为栈页
- `P - PGSIZE` 从直接映射里取消，作为 guard
- 这一页永久不放进 freelist，不再分配给别人

要配合：修改 `kalloc()`，能分配物理相邻的两页，并永久预留下面那页。

### 4. 方案 C：直接映射 + 把 guard 物理页重映射到别处使用

同样取消 `P - PGSIZE` 的直接映射作为 guard，但不浪费这块物理页：把同一物理页映射到另一个虚拟地址 `B`，之后通过 `B` 使用它。

要配合：修改分配器找到相邻两页；记录这块页被重映射；分配/释放时建立/拆掉 `B` 的映射并刷新 TLB。原 guard 虚拟地址 `P - PGSIZE` 仍然是洞，栈溢出仍会 page fault。

### 5. 优劣对比

| 方案 | 优点 | 缺点 |
|---|---|---|
| A 高地址独立虚拟地址（xv6 采用） | 不浪费物理页；不改分配器；不要求物理相邻；不影响直接映射 | 需要维护高地址区映射（xv6 本来已有 TRAMPOLINE/KSTACK 区域） |
| B 直接映射 + 永久保留 | 概念直观，保持直接映射 | 每个栈浪费 1 页物理内存；要改分配器保证相邻两页并预留 |
| C 直接映射 + 重映射 | 不浪费物理页；原 guard 仍有效 | 破坏 `kalloc()` “返回地址直接当 VA 用”的契约；要维护重映射、建拆映射、刷 TLB；仍需改分配器；复杂度最高 |

### 6. 几个容易混的点

- 把 guard 物理页放回 freelist 后，直接 `kalloc()` 拿到它并不能用：`kalloc()` 返回的地址会被当成 `va` 直接用，而那个 `va` 正是被挖掉的洞 → 一写就 page fault。想用只能走方案 C 的重映射，或者走方案 A 不给 guard 分配物理页。
- `guard` 不浪费物理页（方案 A）是因为它从来没有向 `kalloc()` 申请物理页，不是“申请了但空着”。
- 用户栈的 guard 又是另一种实现：`exec()` 分配两页，对下面一页 `uvmclear()` 清 `PTE_U`，保留 `PTE_V=1`，用户态访问才会 fault；内核栈 guard 则是直接不建立 PTE。
- 不能“随便挑一个空闲页”当 guard：栈向下增长，guard 必须是 `P - PGSIZE` 这个紧邻的物理页，位置被栈的物理页固定死了。

### 一句话

**直接映射要“全映射”，保护页要“不映射”，两者天然冲突。xv6 的解法是给内核栈一块专属高虚拟地址，guard 只占一个未映射的虚拟空槽，不花物理页、不改分配器、不破坏 `va == pa`；如果坚持直接映射，就只能永久浪费一页、或者承担重映射管理的复杂度。**

---

<a id="sec-3-3"></a>
## 3.8 创建一个地址空间：`satp` 每次都被覆盖，CPU 怎么“记得”所有页表？换表到底发生在哪？

**出处**:`books/ch3-pagetables.md` 3.3 最后一段(TLB 与 `sfence.vma`,2020 书第 34 页);`kernel/vm.c` 的 `kvminithart()`;`kernel/trampoline.S` 的 `uservec`/`userret`;`kernel/trap.c` 的 `usertrapret()`。

原文:

> Each RISC-V CPU caches page table entries in a *Translation Look-aside Buffer (TLB)*, and when xv6 changes a page table, it must tell the CPU to invalidate corresponding cached TLB entries. If it didn't, then at some point later the TLB might use an old cached mapping, pointing to a physical page that in the meantime has been allocated to another process, and as a result, a process might be able to scribble on some other process's memory. The RISC-V has an instruction `sfence.vma` that flushes the current CPU's TLB. Xv6 executes `sfence.vma` in `kvminithart` after reloading the `satp` register, and in the trampoline code that switches to a user page table before returning to user space (kernel/trampoline.S:79).

译文:

> 每一颗 RISC-V CPU 都会把页表项缓存到一个\*旁路转换缓冲(Translation Look-aside Buffer,TLB)\*中。当 xv6 改变页表时,它必须通知 CPU 将相应的 TLB 缓存项失效。如果不这样做,那么之后 TLB 可能在某个时刻使用一条过期的缓存映射,指向一个在此期间已被分配给另一个进程的物理页;结果,一个进程可能会在另一个进程的内存上乱写。RISC-V 有一条 `sfence.vma` 指令,用于刷新当前 CPU 的 TLB。xv6 在重新加载 `satp` 寄存器之后,于 `kvminithart` 中执行 `sfence.vma`;此外,在返回用户空间之前切换用户页表的 trampoline 代码中,也会执行该指令(kernel/trampoline.S:79)。

### 我的疑问

书上说"而对 `kvminithart` 的调用会把内核页表重新装入 `satp`,从而让硬件知道新增的 PTE"。但 `satp` 每次都被覆盖掉,CPU 怎么"记得"所有页表?进程切换时 `satp` 又是在哪切的?

### 核心

**`satp` 只是一个"当前页表指针",不存所有页表;页表本体一直在 RAM 里,根页表地址由软件变量记着。**

### `satp` 里只有“当前这一张”

`satp` 是一个 CSR,每个 hart 一份,布局就三块:

```
 63      60 59      44 43                12 11      0
┌──────────┬──────────┬───────────────────┬──────────┐
│   MODE   │   ASID   │       PPN         │  (0)     │
└──────────┴──────────┴───────────────────┴──────────┘
```

它只装:模式 + 当前根页表的物理页号。没有"所有页表的列表",也没有历史记录。

所以 `w_satp(MAKE_SATP(kernel_pagetable))` 的含义就是:

> 把"当前根页表"重新指向 `kernel_pagetable` 这个物理页。

覆盖掉旧值完全没问题,因为旧值随时可以由软件重新算出来。

### 页表本身不会因为换 `satp` 而消失

页表是实实在在存放在 RAM 里的数据结构:

```
物理内存
  0x87fff000  ← kernel_pagetable 根页表页(512 个 PTE)
  0x87ffe000  ← 某个中间页表页
  ...
  0x87f00000  ← 进程 A 的用户页表根页
  0x87e00000  ← 进程 B 的用户页表根页
```

`satp` 只是"现在用哪一张"的开关。切走再切回,只是把同一个 PPN 再写进去,页表内容一直在内存里,硬件每次 walk 都去内存读 PTE。

所以"CPU 怎么记得"——CPU 根本不用记得,它每次翻译都现场去内存查。记住地址的是软件。

### 软件把“根页表在哪”存在三个地方

**① 内核页表:全局变量 `kernel_pagetable`**

```c
// kernel/vm.c
pagetable_t kernel_pagetable;   // 根页表页的地址
```

所有 hart、所有进程共用这一张。`kvminithart()` 随时可以从这个变量重新生成 `satp`:

```c
w_satp(MAKE_SATP(kernel_pagetable));
```

**② 用户页表:每个进程的 `p->pagetable`**

```c
// kernel/proc.h
struct proc {
  ...
  pagetable_t pagetable;   // 该进程的用户页表根
};
```

`usertrapret()` 里:

```c
uint64 satp = MAKE_SATP(p->pagetable);
```

**③ 进内核时要恢复的值:`trapframe->kernel_satp`**

```c
// kernel/trap.c usertrapret()
p->trapframe->kernel_satp = r_satp();   // 把当前内核 satp 存起来
```

因为 `trampoline.S` 是汇编,不方便直接引用 C 全局变量,所以提前把这个值放进 trapframe 的固定偏移 0,`uservec` 直接 `ld t1, 0(a0)` 就能拿到。

### 那句注释在说什么

```c
// 因为 xv6 内核是恒等映射(虚拟地址 = 物理地址),所以这个指针的值 既是虚拟地址、也是物理地址
w_satp(MAKE_SATP(kernel_pagetable));
```

`MAKE_SATP` 的定义是:

```c
#define MAKE_SATP(pagetable) (SATP_SV39 | (((uint64)pagetable) >> 12))
```

它把 `pagetable` 右移 12 位当成物理页号。但 `kernel_pagetable` 在 C 里是个指针(虚拟地址),凭什么能当物理页号用?

因为恒等映射:`kernel_pagetable` 指向的物理页,其虚拟地址数值 = 物理地址数值。所以:

```
kernel_pagetable = 0x87fff000   (虚拟地址)
                 = 0x87fff000   (同时也是物理地址)
>> 12            = 0x87fff      (物理页号)
satp             = 0x8000000000087fff
```

如果内核不是恒等映射,这里必须先 `__pa(kernel_pagetable)` 才能塞进 `satp`。注释解释的正是这个前提。

### 多核：每个 hart 有自己的 `satp`

`satp` 是每 hart 私有的 CSR,不存在"全局 satp"。`main.c` 里:

```c
if(cpuid() == 0){
    ...
    kvminit();        // 只有 hart 0 建表
    kvminithart();    // hart 0 装入自己的 satp
    ...
} else {
    while(started == 0);
    ...
    kvminithart();    // 其他 hart 各自把自己的 satp 指向同一张内核页表
}
```

每颗核执行一次 `kvminithart()`,把自己的 `satp` 写成 `MAKE_SATP(kernel_pagetable)`。同一张页表,多个 `satp` 指向它。

运行时也一样:hart 0 在跑进程 A,hart 1 在跑进程 B,各自 `satp` 不同,互不影响。

### 写 `satp` 到底做了什么、没做什么

| 动作 | 是否发生 |
| --- | --- |
| 替换当前 hart 的 `satp` 寄存器值 | ✅ |
| 清空/删除旧页表内容 | ❌,页表还在内存里 |
| 自动清 TLB | ❌,需要软件执行 `sfence.vma` |
| 改变已经建好的 PTE | ❌ |
| 立即让新 PTE 生效 | 配合 `sfence.vma` 后生效 |

RISC-V 规定:改 `satp` 后必须用 `sfence.vma` 清 TLB,否则可能命中旧映射。所以 `kvminithart()` 是两条指令:

```c
w_satp(MAKE_SATP(kernel_pagetable));
sfence_vma();
```

"让硬件知道新增的 PTE"的准确含义是:新 PTE 已经写进内存里的页表页;重装 `satp` 保证根页表正确;`sfence.vma` 让 TLB 丢掉旧缓存,下次 walk 重新读内存,自然就看到新 PTE。

### TLB 和 `sfence.vma`：课本这段话到底在说什么

课本那段话的真正对象是 **TLB**,不是 satp 本身。拆开看:

**① TLB 是页表的缓存,不是"另一份页表"**

- 缓存项是"VA 的 VPN → PPN + 权限";
- 每颗 hart 各有一份;
- 只有访问过的地址才会进 TLB;没命中时仍然去内存 walk。

**② 换 `satp` 不会自动让 TLB 失效**

x86 的 `mov cr3` 通常会顺手刷 TLB,RISC-V **不保证**;规范要求软件在改 `satp` 后自己执行 `sfence.vma`。所以"写 satp"和"清 TLB"是两步,不能省第二步。

**③ 不清会出什么事(课本说的 scribble)**

设 A、B 两个进程都把代码放在 VA `0x1000`,但物理页不同:

```
A: VA 0x1000 → PA 0xA000
B: VA 0x1000 → PA 0xB000
```

A 运行时 TLB 里缓存了 `0x1000 → 0xA000`。切到 B 只写 `satp` 不 flush,CPU 再访问 `0x1000` 时可能直接用旧缓存,写到 A 的物理页 `0xA000`——这就是"一个进程在另一个进程的内存上乱写"。

**④ 三个执行点**

| 位置 | 方向 | 代码 |
| --- | --- | --- |
| `kvminithart()` | Bare → 内核页表 | `w_satp(...)` 后 `sfence_vma()`(`vm.c:61`) |
| `uservec` | 用户 → 内核 | `csrw satp, t1` 后 `sfence.vma zero, zero`(`trampoline.S:78–79`) |
| `userret` | 内核 → 用户 | `csrw satp, a1` 后 `sfence.vma zero, zero`(`trampoline.S:96–97`) |

书里写的 `kernel/trampoline.S:79`,就是 `uservec` 里那条 `sfence.vma`。

**⑤ 为什么只需要"当前 CPU"**

TLB 是每 hart 私有的。另一个 hart 要么在跑别的进程(它有自己的 satp/TLB),要么在内核态用内核页表,不会带着"这个进程用户页"的缓存。所以本 hart 刷掉就够了,不需要通知其他核。

> 注意:xv6 的 `sfence.vma zero, zero` 是**全量刷新**(ASID 字段没用,恒为 0)。RISC-V 支持 ASID,可以只刷某个地址空间,但 xv6 没利用这个优化。

**⑥ 回到"CPU 怎么记得"**

CPU 既不记得页表,也不记得 satp 历史;它只有:

- 一个 `satp`(当前根页表);
- 一个 TLB(最近用过的翻译缓存)。

页表在内存里,`kernel_pagetable`/`p->pagetable` 在软件变量里。每次换表 = 改 `satp` + 刷 TLB,让"缓存"和"当前表"重新对齐。

> **一句话**:`satp` 管"用哪张表",TLB 管"最近查过的结果";换表必须让缓存失效,否则旧的翻译结果会串到新地址空间。

### 进程切换时 `satp` 在哪切（完整时间线）

`satp` 的切换不在调度器 `swtch()` 里,而在 **`trampoline.S`**,每次用户态/内核态往返各一次:

```asm
# 进内核: kernel/trampoline.S uservec
ld t1, 0(a0)            # t1 = p->trapframe->kernel_satp
csrw satp, t1           # 用户页表 → 内核页表
sfence.vma zero, zero
```

```asm
# 回用户: kernel/trampoline.S userret
# a1 = MAKE_SATP(p->pagetable)
csrw satp, a1           # 内核页表 → 当前进程页表
sfence.vma zero, zero
```

```c
// kernel/trap.c  usertrapret()
p->trapframe->kernel_satp = r_satp();   // 提前存好内核 satp
uint64 satp = MAKE_SATP(p->pagetable);  // 当前进程的用户页表
uint64 fn = TRAMPOLINE + (userret - trampoline);
((void (*)(uint64,uint64))fn)(TRAPFRAME, satp);
```

完整流程:

```
启动:
  kernel_pagetable = 0x87fff000        (内存里建好根页表)
  w_satp(0x8000000000087fff)           (hart0 satp 指向它)

用户进程 A trap 进内核:
  uservec: satp ← trapframe->kernel_satp  (又指回 0x87fff000)

内核调度到 B:
  swtch 不碰 satp,仍是 0x87fff000
  (两个进程都在内核态,共用同一张内核页表,不需要换)

返回 B 的用户态:
  usertrapret: satp ← MAKE_SATP(B->pagetable)   (指向 B 的根页表)
  userret: csrw satp, a1

B 再 trap 进内核:
  uservec: satp ← trapframe->kernel_satp  (再指回 0x87fff000)
```

所以准确说法是:**不是"每次进程切换切一次 satp",而是"每次返回用户态切一次 satp"**;进程切换恰好发生在两次返回用户态之间,看起来就像每个进程切一次。

> 切换瞬间代码还能继续跑,是因为 trampoline 页在用户页表和内核页表里映射到**同一个虚拟地址** `TRAMPOLINE`:
> 
> ```c
> kvmmap(TRAMPOLINE, (uint64)trampoline, PGSIZE, PTE_R | PTE_X);  // 内核页表
> mappages(pagetable, TRAMPOLINE, PGSIZE, (uint64)trampoline, PTE_R | PTE_X); // 用户页表
> ```
> 
> 两张表里 `TRAMPOLINE` 都指向同一段物理代码,所以 `csrw satp` 前后 PC 还能继续取下一条指令。而 `TRAPFRAME` 只映射在用户页表里,所以 `uservec` 必须在切换**之前**把 `sp`、`tp`、`kernel_trap`、`kernel_satp` 从 trapframe 读到寄存器。

### 打个比方

- **页表** = 书架上的一本本书,一直放在那儿;
- **`satp`** = 你手里"当前看第几号书架"的便签;
- **`kernel_pagetable` / `p->pagetable`** = 你笔记本上记着"每本书在几号书架"。

你换便签(写 `satp`)不会把书扔掉;下次要看那本书,翻笔记本(全局变量 / `p->pagetable`)把编号重新写上即可。CPU 不需要"记得所有 satp",它只看你当前递给它的那一张。

### 一句话记住

> **`satp` 每 hart 只有一个,写它就是"换当前页表指针";页表数据在内存里不会丢,根页表地址由软件存在 `kernel_pagetable`、`p->pagetable`、`trapframe->kernel_satp` 里。所谓"重新装入",就是把已知的地址再算成 `satp` 写一次,再 `sfence.vma` 清 TLB,而不是让 CPU 记住一堆 `satp`。** 切换点则在 `trampoline.S` 的 `uservec`(进内核)和 `userret`(回用户),不在 `swtch()`。

---

<a id="sec-3-4"></a>
## 3.9 物理内存分配与分配器：页从哪来、怎么串成链表、`kalloc`/`kfree` 到底做了什么

这段话描述的是 xv6 的**物理页分配器**。用一句大白话说：

> 内核把“内核代码/数据结束之后、到物理内存顶端 `PHYSTOP` 之前”的所有 RAM 切成 4096 字节一页；**空闲页自己组成一条单链表**（链表的 `next` 指针就存在空闲页自己的开头几个字节里）；要内存就从表头摘一页，不要了就挂回表头。

下面拆开讲。

---

### 1\. 可分配的内存范围：`end` → `PHYSTOP`

```
物理地址
0x80000000  ┌──────────────┐  KERNBASE
            │ entry.S      │
            │ 内核 text     │  ← 内核代码
            │ 内核 data/bss │
end         ├──────────────┤  ← 链接器符号，内核占用到此结束
            │              │
            │  可分配的 RAM │  ← kalloc/kfree 管这一段
            │              │
0x87fff000  ├──────────────┤
0x88000000  └──────────────┘  PHYSTOP
```

- `end` 是 `kernel.ld` 里的链接器符号，指向内核 BSS 之后；
- `[KERNBASE, end)` 是内核自己，**绝不能**交给别人，否则会被覆盖；
- `[end, PHYSTOP)` 是内核可以自由支配的物理内存；
- `PHYSTOP` 之上不用（QEMU 可能还有内存，但 xv6 只用到这）。

`kinit()` 就是遍历这一段，把每一页都“释放”进空闲链表：

```c
void kinit() {
  initlock(&kmem.lock, "kmem");
  freerange(end, (void*)PHYSTOP);
}

void freerange(void *pa_start, void *pa_end) {
  char *p = (char*)PGROUNDUP((uint64)pa_start);
  for(; p + PGSIZE <= (char*)pa_end; p += PGSIZE)
    kfree(p);          // 每页都挂进 freelist
}
```

注意 `PGROUNDUP`：`end` 不一定页对齐，先向上取整，避免把内核最后一页的一部分也分出去。

所以实际范围是：

```
[PGROUNDUP(end), PHYSTOP)

0x80000000  entry.S / text / data / bss
end         ├── 内核结束
            │
0x80021000  ├── 第一页可分配（举例，取决于 end）
            │   ...
0x87fff000  ├── 最后一页可分配（PHYSTOP - PGSIZE）
0x88000000  └── PHYSTOP
```

`p + PGSIZE <= pa_end` 保证只登记**完整页**，不会把 `PHYSTOP` 之后的地址或半页登记进来。

---

### 2\. 分配单位：一整页 4096 字节

`kalloc()` 没有 `malloc(100)` 这种接口，只有：

```c
void *kalloc(void);      // 返回一页，或 0
void  kfree(void *pa);   // 归还一页
```

不管你要 1 字节还是 4096 字节，都拿一整页。xv6 里需要动态内存的东西恰好都是页级的：

| 用途 | 大小 |
| --- | --- |
| 页表页 | 4096 |
| 内核栈 | 4096 |
| 用户进程的代码/数据/栈页 | 4096 |
| 管道缓冲区 | 4096 |
| trapframe | 4096 |

所以不需要更细的分配器，也不需要处理“一页里塞多个对象”的复杂情况。

---

### 3\. 空闲链表：链表节点就藏在空闲页里

关键技巧：**空闲页反正没人用，干脆把“下一页的地址”存在它自己的开头。**

```c
// kernel/kalloc.c
struct run {
  struct run *next;      // 8 字节
};

struct {
  struct spinlock lock;
  struct run *freelist;  // 链表头
} kmem;
```

一页 4096 字节，只用了前 8 字节存 `next`，剩下的 4088 字节闲着——但反正这页是空闲的，不浪费额外内存。

```
kmem.freelist
     │
     ▼
┌─────────────┬─────────────┬─────────────┬─────
│ next        │ next        │ next        │ ...
│ = 0x87ffe000│ = 0x87ffd000│ = ...       │
└─────────────┴─────────────┴─────────────┴─────
  0x87fff000    0x87ffe000    0x87ffd000
```

注意：**链表里只有“空闲页”，不是所有物理页。** 已被分配出去的页不在链表里。

---

### 4\. `kalloc()`：从表头摘一页

```c
void *kalloc(void) {
  struct run *r;

  acquire(&kmem.lock);
  r = kmem.freelist;          // 取表头
  if(r)
    kmem.freelist = r->next;  // 表头后移
  release(&kmem.lock);

  if(r)
    memset((char*)r, 5, PGSIZE);  // 填 0x05，未初始化就读会很明显
  return (void*)r;
}
```

发生的事：

```
之前:  freelist → 页A → 页B → 页C → 0
之后:  freelist → 页B → 页C → 0
返回:  页A
```

O(1)，就是从链表头摘一个节点。

---

### 5\. `kfree()`：挂回表头

```c
void kfree(void *pa) {
  // 检查：页对齐、在内核之后、在 PHYSTOP 之前
  if(((uint64)pa % PGSIZE) != 0 || (char*)pa < end || (uint64)pa >= PHYSTOP)
    panic("kfree");

  memset(pa, 1, PGSIZE);      // 填 0x01，抓 use-after-free

  struct run *r = (struct run*)pa;
  acquire(&kmem.lock);
  r->next = kmem.freelist;    // 新页指向原表头
  kmem.freelist = r;          // 新页成为表头
  release(&kmem.lock);
}
```

发生的事：

```
之前:  freelist → 页B → 页C → 0
之后:  freelist → 页A → 页B → 页C → 0
```

所以这是个 **LIFO（后进先出）** 的栈式链表。

---

### 6\. 用具体地址走一遍

假设 `end` 向上取整后是 `0x80020000`，`PHYSTOP = 0x88000000`。

**`kinit()` 之后**，`freerange` 从低到高逐页 `kfree`，每页都插到表头，于是链表顺序是**从高到低**：

```
freelist → 0x87fff000 → 0x87ffe000 → 0x87ffd000 → ... → 0x80020000 → 0
```

**第一次 `kalloc()`**：

```
r = 0x87fff000
freelist = 0x87ffe000
返回 0x87fff000
```

**第二次 `kalloc()`**：

```
r = 0x87ffe000
freelist = 0x87ffd000
返回 0x87ffe000
```

**`kfree(0x87fff000)`**：

```
0x87fff000->next = 0x87ffd000
freelist = 0x87fff000
```

```
freelist → 0x87fff000 → 0x87ffd000 → ...
```

下次 `kalloc()` 又会先拿到 `0x87fff000`。

> 这也解释了之前那个问题：为什么 `kernel_pagetable` 第一次 `kalloc` 得到的是 `0x87fff000`——因为 `kinit` 把最高页最后挂进去，它排在表头。

---

### 7\. 为什么这样设计

**优点**

1. **零额外元数据**：不用位图、不用数组、不用每页一个 `struct page`；空闲页自己就是节点。
2. **O(1)**：分配/释放都是链表头操作。
3. **没有外部碎片问题**：所有块都是同样大小的 4096，不存在“大小不一、拼不回去”的问题。
4. **实现极短**：`kalloc.c` 一共几十行。

**代价**

1. 不能分配小于一页的对象；
2. 空闲页的内容会被 `next` 指针覆盖（所以 `kalloc` 要填垃圾值，提醒调用者“这页不是干净的”）；
3. 没有“连续多页”保证（需要连续页的地方得自己处理）。

对 xv6 这种教学内核来说，这些代价都可以接受。

---

### 8\. 几个容易忽略的点

- **`kfree` 的参数是物理地址**：`kalloc` 返回的也是物理地址。因为内核是恒等映射，这个地址可以**直接当指针**用（`r->next = ...` 就是在写这一页）。
- **链表的 `next` 只在页空闲时有效**：一旦 `kalloc` 把这页交出去，调用者可能立刻覆盖开头 8 字节，链表节点就不存在了。
- **`kmem.lock` 保护 `freelist`**：多个 hart 可能同时 `kalloc/kfree`，不加锁会把链表改坏。
- **`kinit` 在 `kvminit` 之前**：此时分页还没开，`end`、`PHYSTOP` 都是物理地址，直接访问没问题；开分页后恒等映射保证这些地址仍然有效。

---

### 一句话

**“用链表把所有物理页串起来”= 把空闲页的开头 8 字节当作 `next` 指针，串成一条 LIFO 单链表；`kalloc` 从表头摘一页，`kfree` 把页挂回表头。** 链表里只有空闲页，节点就住在空闲页自己身上，所以不需要任何额外内存来管理它们。

---

### 追问

#### 追问 1：`pa_start` / `pa_end` 是哪到哪

```c
void kinit() {
  initlock(&kmem.lock, "kmem");
  freerange(end, (void*)PHYSTOP);
}
```

| 参数 | 值 | 含义 |
| --- | --- | --- |
| `pa_start` | `end` | 链接器符号，内核 text/data/bss 结束后的第一个地址（`kernel.ld:43`） |
| `pa_end` | `PHYSTOP` | `KERNBASE + 128MB = 0x88000000`（`kernel/memlayout.h` 里的定义） |

`freerange` 内部先做 `PGROUNDUP(pa_start)`，因为 `end` 不一定页对齐：

```c
p = (char*)PGROUNDUP((uint64)pa_start);
for(; p + PGSIZE <= (char*)pa_end; p += PGSIZE)
  kfree(p);
```

所以实际范围是：

```
[PGROUNDUP(end), PHYSTOP)

0x80000000  entry.S / text / data / bss
end         ├── 内核结束
            │
0x80021000  ├── 第一页可分配（举例，取决于 end）
            │   ...
0x87fff000  ├── 最后一页可分配（PHYSTOP - PGSIZE）
0x88000000  └── PHYSTOP
```

`p + PGSIZE <= pa_end` 保证只登记**完整页**，不会把 `PHYSTOP` 之后的地址或半页登记进来。

---

#### 追问 2：`(struct run*)pa` 这个强转的妙用

**出处**：`books/ch3-pagetables.md` 3.5；`kernel/kalloc.c` 的 `kfree()`/`kalloc()`。

原文：

> The function kfree (kernel/kalloc.c:47) begins by setting every byte in the memory being freed to the value 1. This will cause code that uses memory after freeing it (uses “dangling references”) to read garbage instead of the old valid contents; hopefully that will cause such code to break faster. Then kfree prepends the page to the free list: it casts pa to a pointer to struct run, records the old start of the free list in r->next, and sets the free list equal to r. kalloc removes and returns the first element in the free list.

译文：

> 函数 kfree (kernel/kalloc.c:47) 首先将需要释放的物理页中的每一个字节的值设置为 1。这么做的目的是将原先内存中的信息擦除，确保一旦出现 “悬空引用（dangling references）”，即一块内存被释放后未经分配而被访问的情况下不会暴露原先存放的有效信息，同时也希望籍此让错误的代码更快崩溃。然后 kfree 将物理页插入到空闲链表的头部，具体做法是：先将 pa 强制转换为一个指向 struct run 的指针 r，然后将空闲链表原来的头部节点地址记录在 r->next 中，最后将空闲链表的头节点指向 r。kalloc 负责删除并返回空闲链表中的第一个元素。

这里的强转**没有搬运任何数据，也没有新建一个 `struct run` 对象**，它只是换了一副“眼镜”去看同一块内存：

```c
struct run *r = (struct run*)pa;
// 等价于：把 pa 这个地址解释成“这里有一个 struct run”
// struct run 只有 8 字节：struct run *next;
```

`pa` 本来就是指向一整个 4096 字节物理页的 `void*`；强转后，`r->next` 就是**往这一页的开头 8 字节写一个指针**。如此而已。

---

**① 关键：空闲页自己就是链表节点**

```c
struct run {
  struct run *next;   // 8 字节
};
```

一页 4096 字节，空闲时没人用，于是 xv6 把**前 8 字节**拿来存“下一个空闲页的地址”：

```
pa = 0x87fff000
┌──────────────────────────────────────────────┐
│ next = 0x87ffe000 │ 0x01 0x01 0x01 ...        │
└──────────────────────────────────────────────┘
  ↑ 偏移 0，8 字节        ↑ 剩下 4088 字节是垃圾
```

所以：

```c
r->next = kmem.freelist;   // 在 pa 的开头写 8 字节
kmem.freelist = r;         // 链表头指向这一页
```

等价于“把这一页挂到链表头”。**链表节点不是另外 `malloc` 出来的，而是直接住在空闲页里。**

这就是课本说的：

> threading a linked list through the pages themselves

---

**② 为什么这个强转是安全的**

`(struct run*)pa` 本身不检查任何东西，但 xv6 保证了三个前提：

| 前提 | 保证方式 |
| --- | --- |
| **地址对齐** | `kfree` 开头检查 `pa % PGSIZE == 0`；4096 对齐自然满足 8 字节对齐 |
| **这块内存归分配器管** | `pa` 来自 `kalloc`，现在被释放，没有别人拥有它 |
| **节点放得下** | `sizeof(struct run) = 8 << PGSIZE = 4096` |

所以往 `pa` 开头写 8 字节不会踩到别人，也不会因未对齐而触发异常。

在 C 语言层面，`void*` 转成对象指针是合法的；这块内存本身没有“有效类型”（它是 `kalloc` 返回的原始页），把它当 `struct run` 用没有问题。

---

**③ `kalloc` 里的反向强转**

```c
void *kalloc(void) {
  struct run *r;

  acquire(&kmem.lock);
  r = kmem.freelist;          // r 指向链表头那一页
  if(r)
    kmem.freelist = r->next;  // 读这一页开头 8 字节，表头后移
  release(&kmem.lock);

  if(r)
    memset((char*)r, 5, PGSIZE);
  return (void*)r;            // 又转回 void*，交给调用者
}
```

`r` 和 `(void*)r` 是**同一个地址**，只是类型不同：

- 对分配器来说，它是 `struct run*`，可以读 `r->next`；
- 对调用者来说，它是 `void*`，可以当页表页、内核栈、用户页……

一旦 `kalloc` 返回，调用者可能立刻覆盖开头 8 字节（比如 `memset`、写页表项），**链表节点就“消失”了**——但这没关系，因为这页已经不在链表里了。

---

**④ 妙在哪：一页两用，零额外元数据**

同一块 4096 字节，在生命周期的两个阶段扮演两个角色：

```
空闲时：  [ next | 垃圾 ... ]        ← 作为链表节点
分配后：  [ 页表项 / 用户数据 / ... ]  ← 作为普通内存页
```

好处：

1. **不需要位图**：不用 `1 bit / page` 的 bitmap；
2. **不需要 `struct page` 数组**：不用为每页维护一个元数据结构；
3. **不需要为链表节点分配内存**：节点就是页本身；
4. **O(1)**：push/pop 都在表头；
5. **实现极短**：`kalloc.c` 几十行。

代价：

- 空闲页的内容会被 `next` 覆盖（所以 `kfree` 先 `memset(pa, 1, PGSIZE)`，`kalloc` 再 `memset(r, 5, PGSIZE)`）；
- 节点只在“页空闲”期间有效，分配后不能再去读 `next`；
- 这种技巧只适用于“页可写、页归分配器所有、页足够大”的场景。

---

**⑤ 和“填 1 / 填 5”的配合**

课本那段说 `kfree` 把每个字节设成 1，目的是：

- 擦掉旧内容，防止悬空引用读到有效信息；
- 让错误的代码更快崩溃（比如把 `0x0101010101010101` 当指针用，基本必崩）。

紧接着：

```c
r->next = kmem.freelist;   // 前 8 字节又被指针覆盖
```

所以释放后的页是：

```
[ 8 字节 next 指针 ][ 4088 字节 0x01 ]
```

`kalloc` 取出来后又填 `0x05`：

```
[ 4096 字节 0x05 ]   ← 调用者拿到的是“明显的垃圾”，不是旧数据
```

这三件事配合起来：**释放时擦除旧信息 → 用开头 8 字节挂链表 → 分配时再填垃圾**，既实现了空闲链表，又让 use-after-free / 未初始化读更容易暴露。

---

**⑥ 为什么不能用一个局部变量当节点**

有人会想：

```c
struct run r;              // 栈上的局部变量
r.next = kmem.freelist;
kmem.freelist = &r;        // 函数一返回，r 就没了！
```

`kfree` 返回后栈帧销毁，`&r` 变成野指针，链表直接坏掉。

所以节点必须**存放在生命周期足够长的地方**——而这块刚释放的页正好合适：它要等到下次 `kalloc` 才会被重新使用。

---

**一句话**

`(struct run*)pa` 的妙用是：**不额外分配节点，直接把“空闲页自己的开头 8 字节”当作链表的 `next` 指针**。强转只是让编译器允许用 `r->next` 的语法去访问这块内存；真正的前提是——页是 4096 对齐的、已经空闲、且足够大。这样空闲链表就“长在空闲内存自己身上”，零元数据、O(1)、实现极简。

---

#### 追问 3：为什么“一开始没人用”还要“释放”

因为这里的 **free 不是“归还给别人用过的内存”，而是“登记到分配器的可用池里”**。

**① 分配器只认 `freelist` 里的页**

`kalloc()` 的全部逻辑就是：

```c
r = kmem.freelist;
if(r)
  kmem.freelist = r->next;
return r;
```

**不在 `freelist` 里的页，对 `kalloc` 来说就等于不存在。** 哪怕物理上它是空闲的，只要没挂进链表，`kalloc` 也拿不到它。

所以 `kinit()` 必须把 `[end, PHYSTOP)` 的每一页都挂进去；否则：

```c
kmem.freelist = 0;      // 没登记
kalloc();               // 返回 0 —— “内存耗尽”
```

明明有 100MB RAM，却一页都分不出来。

**② `kfree` 在这里只是“插入链表”的复用**

`kfree` 做的事：

```c
memset(pa, 1, PGSIZE);       // 填垃圾
r = (struct run*)pa;
r->next = kmem.freelist;     // 指向原表头
kmem.freelist = r;           // 成为新表头
```

初始化时调用它，效果就是“把这一页登记为空闲页”。叫 `kfree` 只是复用同一个函数，语义是：

> **把这页标记为“可分配”，并挂进空闲链表。**

并不是说这页之前被谁占用了。

**③ 为什么不在编译期就把链表建好**

因为链表节点是**存在每一页自己的开头 8 字节**里的：

```c
struct run { struct run *next; };
```

而每页的物理地址取决于：

- 内核链接后的 `end` 在哪；
- `PHYSTOP` 配置是多少；
- QEMU 给的内存布局。

这些只有**运行时**才知道，所以只能在 `kinit()` 里现场遍历、现场写 `next` 指针。不能静态初始化一个数组了事。

**④ 用个比方**

仓库一开始是空的，但管理员手里**没有货架清单**。

`kinit()` 做的事就是：

> 拿着钥匙从第一个空货架走到最后一个，把每个空货位登记到“可用货架表”上。

不登记，管理员就不知道有这些货位，来取货时只会说“没地方了”。

这里的“释放”= **登记为可用**，不是“把别人占的地方腾出来”。

---

<a id="sec-3-6"></a>
## 3.10 进程地址空间：0~MAXVA 都映射了吗？`p->sz` 记录什么？

**出处**:`books/ch3-pagetables.md` 3.6(进程地址空间);`kernel/proc.h` 的 `p->sz`;`kernel/vm.c` 的 `uvmalloc`/`uvmunmap`;`kernel/exec.c`;`kernel/proc.c` 的 `growproc`。

原文:

> Each process has a separate page table, and when xv6 switches between processes, it also changes page tables. As Figure 2.3 shows, a process’s user memory starts at virtual address zero and can grow up to MAXVA (kernel/riscv.h:348), allowing a process to address in principle 256 Gigabytes of memory.
> 
> When a process asks xv6 for more user memory, xv6 first uses kalloc to allocate physical pages. It then adds PTEs to the process’s page table that point to the new physical pages. Xv6 sets the PTE_W, PTE_X, PTE_R, PTE_U, and PTE_V flags in these PTEs. Most processes do not use the entire user address space; xv6 leaves PTE_V clear in unused PTEs.
> 
> We see here a few nice examples of use of page tables. First, different processes’ page tables translate user addresses to different pages of physical memory, so that each process has private user memory. Second, each process sees its memory as having contiguous virtual addresses starting at zero, while the process’s physical memory can be non-contiguous. Third, the kernel maps a page with trampoline code at the top of the user address space, thus a single page of physical memory shows up in all address spaces.
> 
> Figure 3.4 shows the layout of the user memory of an executing process in xv6 in more detail. The stack is a single page, and is shown with the initial contents as created by exec. Strings containing the command-line arguments, as well as an array of pointers to them, are at the very top of the stack. Just under that are values that allow a program to start at main as if the function main(argc, argv) had just been called.
> 
> To detect a user stack overflowing the allocated stack memory, xv6 places an invalid guard page right below the stack. If the user stack overflows and the process tries to use an address below the stack, the hardware will generate a page-fault exception because the mapping is not valid. A real-world operating system might instead automatically allocate more memory for the user stack when it overflows.

译文:

> 每个进程都有单独的页表,当 xv6 在进程之间切换时,也会切换页表。如图 2.3 所示,进程的用户内存从虚拟地址 0 开始,最多可以增长到 `MAXVA` (kernel/riscv.h:348),原则上允许一个进程寻址 256 GB 的内存。
> 
> 当进程向 xv6 请求更多用户内存时,xv6 首先使用 `kalloc` 分配物理页,然后向进程的页表中添加指向这些新物理页的 PTE。xv6 在这些 PTE 中设置 `PTE_W`、`PTE_X`、`PTE_R`、`PTE_U` 和 `PTE_V` 标志。大多数进程不会用完整个用户地址空间;xv6 在未使用的 PTE 中保持 `PTE_V` 为清除状态。
> 
> 我们在这里看到几个使用页表的好例子。首先,不同进程的页表将用户地址转换为不同的物理内存页,因此每个进程都拥有私有的用户内存。其次,每个进程都认为自己的内存是从 0 开始的连续虚拟地址,而进程的物理内存可以是不连续的。第三,内核将包含蹦床代码的页映射到用户地址空间的顶部,因此同一个物理页会出现在所有地址空间中。
> 
> 图 3.4 更详细地展示了一个正在执行的进程在 xv6 中的用户内存布局。栈只有一个页,图中显示的是 `exec` 创建它时的初始内容。存放命令行参数的字符串以及指向它们的指针数组位于栈的最顶部。紧接其下的是让程序能够像刚刚调用过函数 `main(argc, argv)` 一样从 `main` 开始执行的值。
> 
> 为了检测用户栈是否溢出了已分配的栈内存,xv6 在栈的正下方放置一个无效的保护页。如果用户栈溢出,进程尝试使用栈下方的地址,硬件会因该映射无效而产生页错误异常。真实世界中的操作系统则可能在用户栈溢出时自动为其分配更多内存。

### 问题 1：0 到 MAXVA 一开始全部都不映射，而是“用到才分配”吗？

方向对了一半:**确实大部分地址空间是“未映射”的,但并不是“0 到 MAXVA 一开始全都不映射、等第一次访问才分配”。**

要分清两件事:

1. **页表里有没有这条映射**(PTE 是否存在、`PTE_V` 是否为 1);
2. **什么时候建立这条映射**(exec / sbrk / fork,还是缺页异常)。

xv6 的答案是:

> **映射是在 `exec`、`sbrk`、`fork` 这些操作里显式建立的,不是第一次访问时靠缺页异常“懒分配”。**

---

**1\. 进程刚创建时:页表几乎是空的**

```c
pagetable_t uvmcreate() {
  pagetable = kalloc();
  memset(pagetable, 0, PGSIZE);   // 根页表 512 个 PTE 全是 0
  return pagetable;
}
```

`proc_pagetable()` 调用 `uvmcreate()` 得到一张空根页表,然后立刻映射两页:

```c
mappages(pagetable, TRAMPOLINE, PGSIZE, trampoline, PTE_R | PTE_X);
mappages(pagetable, TRAPFRAME,  PGSIZE, p->trapframe, PTE_R | PTE_W);
```

所以刚建好时:

```
0x0          ？ 没有映射
...
TRAPFRAME    已映射(trapframe)
TRAMPOLINE   已映射(蹦床代码)
```

中间的 0 到 `TRAMPOLINE` 之间,**没有有效的用户映射**。

---

**2\. `exec` 之后:程序需要的部分立刻被映射**

`exec()` 做的是:

- 按 ELF 的段,用 `uvmalloc()` 把 text/data 逐页 `kalloc` + `mappages`;
- 再分配 **2 页**给用户栈,其中下面一页通过 `uvmclear()` 清掉 `PTE_U` 当保护页;
- `p->sz` 记录当前用户内存的末尾。

`uvmalloc()` 的核心:

```c
for(a = oldsz; a < newsz; a += PGSIZE){
  mem = kalloc();
  memset(mem, 0, PGSIZE);
  mappages(pagetable, a, PGSIZE, (uint64)mem,
           PTE_W|PTE_X|PTE_R|PTE_U);
}
```

注意:**它是把 `[oldsz, newsz)` 里的每一页都立刻分配并映射**,不是等访问到那一页才分配。

所以 `exec` 之后,地址空间大致是:

```
0x0         text
            data
            stack(两页:下面一页保护页 PTE_U=0,上面一页真栈)
p->sz       ← 已映射区域的末尾
...
            (未映射,PTE_V=0 或根本没有 PTE)
TRAPFRAME   已映射
TRAMPOLINE  已映射
MAXVA
```

**\[0, `p->sz`) 这一段是连续映射的**,不是稀疏的;`p->sz` 之上才是未映射区。

---

**3\. `sbrk`:也是“一次要多少,立刻映射多少”**

```c
int growproc(int n) {
  sz = p->sz;
  if(n > 0)
    sz = uvmalloc(p->pagetable, sz, sz + n);  // 逐页 kalloc + mappages
  ...
  p->sz = sz;
}
```

所以:

```c
sbrk(4096 * 100);   // 立刻分配并映射 100 页
```

**不是“先记下要 100 页,等程序真的访问第 1 页再缺页分配”。** xv6 基础版没有 demand paging / lazy allocation;第一次访问未映射地址会直接 page fault,内核不会替你补页,而是把进程杀掉。

> lazy allocation 是后面的 lab 才加的功能,不是当前 xv6 的行为。

---

**4\. “未使用的 PTE 保持 PTE_V=0”是什么意思**

有两种情况:

**① PTE 根本不存在**

如果某个地址从来没人映射过,`walk(pagetable, va, 0)` 在中间某一级就会返回 0——连叶子 PTE 都没有。硬件走页表时发现某级 PTE 无效,直接 page fault。

**② PTE 存在但无效**

比如 `uvmunmap()` 释放一段映射:

```c
*pte = 0;      // 清掉 PPN 和所有权限位,PTE_V 自然为 0
```

这时叶子 PTE 还在,但 `PTE_V=0`,硬件同样视为“未映射”。

所以书上说“未使用的 PTE 保持 PTE_V 为 0”,是**笼统说法**;准确说是:

> **未映射的地址,要么没有叶子 PTE,要么叶子 PTE 的 `PTE_V=0`;两者硬件都会触发缺页。**

内核里的 `walkaddr()` 也会检查:

```c
if((*pte & PTE_V) == 0) return 0;
if((*pte & PTE_U) == 0) return 0;
```

---

**5\. 那“大多数进程不会用完整个地址空间”是什么意思**

`MAXVA` 是 256GB,但一个普通程序可能只用了:

```
text + data + 栈 + 少量堆  ≈ 几十 KB ~ 几 MB
```

剩下的 250 多 GB:

- **没有物理页**(没 `kalloc`);
- **没有叶子 PTE**(或 PTE_V=0);
- 中间级页表页也只在有映射的区域才分配。

所以“不用完”不等于“预留了 256GB”,而是**根本不存在对应的页表项**,不占物理内存。

---

**6\. 一个容易混的点:保护页不是 `PTE_V=0`**

xv6 的栈保护页是用 `uvmclear()` 实现的:

```c
*pte &= ~PTE_U;    // 清 PTE_U,不是清 PTE_V
```

也就是说,保护页**仍然是有效映射(V=1)**,只是用户态没有权限访问(U=0)。用户栈溢出写到保护页 → 因为 U=0 触发 page fault;内核态仍能访问这一页。

书上“unused PTEs 保持 PTE_V=0”说的是**未使用的地址**,不是栈保护页,这两者不要混。

---

**7\. 所以你的理解可以改成**

> **进程地址空间不是一开始全部映射,也不是“第一次访问才分配”。**
> 
> - `exec`:把程序 text/data 和栈**立刻**映射好;
> - `sbrk`:要扩展多少,就**立刻** `kalloc` + `mappages` 多少页;
> - `fork`:把父进程已映射的页**立刻**复制一份;
> - 其余地址:没有 PTE(或 PTE_V=0),访问就缺页;
> - xv6 基础版**没有**“缺页时再分配”的 demand paging。

一句话:

**“用到才分配”在 xv6 里指的是“调用 exec/sbrk/fork 时才分配”,不是“第一次读写那一页时才分配”。**

---

### 问题 2：`p->sz = sz`，所以 `sz` 记录的是什么？

**出处**:`books/ch3-pagetables.md` 3.7(代码讲解:sbrk);`kernel/proc.h:100` 的 `p->sz`;`kernel/proc.c` 的 `growproc`;`kernel/vm.c` 的 `uvmalloc`/`uvmdealloc`/`uvmunmap`。

原文:

> Sbrk is the system call for a process to shrink or grow its memory. The system call is implemented by the function growproc (kernel/proc.c:239). growproc calls uvmalloc or uvmdealloc, depending on whether n is postive or negative. uvmalloc (kernel/vm.c:229) allocates physical memory with kalloc, and adds PTEs to the user page table with mappages. uvmdealloc calls uvmunmap (kernel/vm.c:174), which uses walk to find PTEs and kfree to free the physical memory they refer to.
> 
> Xv6 uses a process’s page table not just to tell the hardware how to map user virtual addresses, but also as the only record of which physical memory pages are allocated to that process. That is the reason why freeing user memory (in uvmunmap) requires examination of the user page table.

译文:

> 进程通过 `sbrk` 系统调用来缩小或增长自己的内存。该系统调用由函数 `growproc` (kernel/proc.c:239) 实现。`growproc` 根据 `n` 是正数还是负数调用 `uvmalloc` 或 `uvmdealloc`。`uvmalloc` (kernel/vm.c:229) 使用 `kalloc` 分配物理内存,并使用 `mappages` 向用户页表添加 PTE。`uvmdealloc` 调用 `uvmunmap` (kernel/vm.c:174),后者使用 `walk` 找到 PTE,并使用 `kfree` 释放它们所引用的物理内存。
> 
> 在 xv6 中,进程的页表不仅是用于告诉硬件如何映射用户虚拟地址,同时也记录了分配给该进程的物理内存页(这也是内核中唯一一处记录相关信息的地方)。这也是为何我们在 `uvmunmap` 中释放用户内存时需要检查用户页表的原因。

`p->sz` 记录的是:

> **进程用户内存的“末尾地址”,也就是 program break(堆顶)。**
> 
> 因为用户虚拟地址从 0 开始,所以这个“末尾地址”的数值,恰好也等于“用户内存的字节大小”。

`proc.h` 里的注释写得很直接:

```c
uint64 sz;                   // Size of process memory (bytes)
```

---

**1\. 它表示哪一段**

```
0x0         text
            data
            栈(保护页 + 栈页)
p->sz  ───► 当前用户内存末尾 / 堆顶
            (未映射区)
...
TRAPFRAME   已映射,但不属于 p->sz
TRAMPOLINE  已映射,但不属于 p->sz
MAXVA
```

- `[0, p->sz)`:进程当前拥有的用户内存;
- `p->sz` 之上:未映射,访问就缺页;
- `TRAMPOLINE` / `TRAPFRAME` 在高地址,**不计入** `p->sz`。

所以 `p->sz` 不是“物理内存大小”,也不是“页数”,而是一个**虚拟地址边界**。

---

**2\. 它一开始是多少**

**`exec` 之后**:

```c
// 先按 ELF 段映射 text/data,sz 是程序末尾
sz = PGROUNDUP(sz);

// 再分配两页栈:下面一页是保护页,上面一页是真栈
uvmalloc(pagetable, sz, sz + 2*PGSIZE);
sz += 2*PGSIZE;

// 最后才提交
p->sz = sz;
```

所以 `exec` 成功后,`p->sz` 指向**栈顶**(此时堆还是 0 字节)。

**`fork` 时**:

```c
uvmcopy(p->pagetable, np->pagetable, p->sz);
np->sz = p->sz;
```

子进程复制父进程 `[0, p->sz)` 的全部映射。

**进程释放时**:

```c
uvmfree(p->pagetable, p->sz);   // 释放 [0, p->sz) 的物理页
p->sz = 0;
```

---

**3\. `sbrk` 就是改这个值**

```c
int growproc(int n) {
  sz = p->sz;
  if(n > 0)
    sz = uvmalloc(p->pagetable, sz, sz + n);   // 映射 [旧sz, 新sz)
  else if(n < 0)
    sz = uvmdealloc(p->pagetable, sz, sz + n);
  p->sz = sz;
  return 0;
}
```

- `sbrk(4096)`:`p->sz += 4096`,同时把新的一页映射好;
- `sbrk(-4096)`:`p->sz -= 4096`,同时解除映射、释放物理页;
- `sbrk(0)`:不改 `p->sz`,返回当前值。

`sys_sbrk` 返回的是**调用前的旧 `p->sz`**:

```c
addr = myproc()->sz;
if(growproc(n) < 0) return -1;
return addr;
```

所以 `sbrk` 的返回值是“新分配区域的起始地址”。

---

**4\. 为什么 `exec` 里要最后才 `p->sz = sz`**

`exec` 会先建一张**新的页表**,把程序加载进去;只有全部成功后才切换:

```c
oldpagetable = p->pagetable;
p->pagetable = pagetable;
p->sz = sz;
p->trapframe->epc = elf.entry;
```

如果中途失败(比如 ELF 格式错、内存不够),会走 `bad:` 释放新页表,**`p->sz` 保持旧值**,原进程不受影响。`p->sz = sz` 是“提交”动作。

---

**5\. 几个容易混的点**

| 问题 | 答案 |
| --- | --- |
| `p->sz` 是物理内存大小吗? | 不是,是用户虚拟地址的末尾 |
| 是页数吗? | 不是,是字节数 |
| 包含 trampoline/trapframe 吗? | 不包含,它们在高地址单独映射 |
| `[0, p->sz)` 里每一页都映射了吗? | 是,`uvmalloc` 逐页建的;其中栈保护页 U=0,但仍在范围内 |
| `p->sz` 等于栈顶吗? | `exec` 刚结束时等于栈顶;之后 `sbrk` 让它向上长(堆在栈上面) |

---

**一句话**

**`p->sz` 就是进程的 program break:`[0, p->sz)` 是当前已建立的用户地址空间,`sbrk` 通过增大/减小它来扩展/收缩堆;`fork` 按它复制,`exit` 按它释放。** 它记的是**虚拟地址的末尾**,不是物理内存量。

---

<a id="sec-mmu-va"></a>
## 3.11 疑惑：内核访问 srcva 时，硬件怎么知道它是虚拟地址？

### 问题

第三部分之后，`copyin_new()` 里直接写：

```c
memmove(dst, (void *)srcva, len);
```

这里没有调用 `walkaddr()`，也没有显式“调用 MMU”。硬件怎么知道 `srcva` 是虚拟地址、又怎么自动得到物理地址？

### 解决：MMU 不需要被调用，分页开启后所有访存地址默认是 VA

- 指针只是寄存器里的一个数值，没有虚拟/物理标签；C 变量名 `srcva` 对 CPU 没有意义
- CPU 只看当前 `satp`：
  - `satp.MODE = Bare`：访存地址直接当物理地址
  - `satp.MODE = Sv39`（xv6 启动 `kvminithart()` 后一直是）：每条取指/load/store 的有效地址都自动送入 MMU，作虚拟地址
- 软件只需提前做好两件事：
  1. 把用户叶子 PTE 镜像进当前内核页表 `p->kernel_pagetable`：同一 VA、同一 PA，清 `PTE_U`
  2. 让 `satp` 指向它：调度器 `w_satp(MAKE_SATP(p->kernel_pagetable))`，`uservec` 从 `trapframe->kernel_satp` 恢复

### MMU 内部流程

执行 `ld a0, 0(a1)`（`a1 = srcva`）时，硬件自动：

```text
1. 由 satp 找到根页表物理地址
2. 用 srcva 的 VPN[2]、VPN[1]、VPN[0] 逐级读 PTE
3. 叶子 PTE 检查 PTE_V 和权限 R/W/X/U
4. 取 PTE 中的 PPN，拼上 offset，得到 PA
5. 用 PA 访问内存，并把翻译结果缓存到 TLB
```

- 以后同一页 TLB 命中，直接得到 PA，不再走三级页表
- `PTE_V=0`、权限不对（如 S 模式访问 `PTE_U=1`）→ page fault
- 修改页表/`satp` 后要 `sfence_vma()` 清 TLB

### 物理地址只出现在哪里？

正常 C 指针都是虚拟地址；物理页号只出现在：

- `satp` 的根页表 PPN
- PTE 里的 PPN

旧 `copyin` 里 `pa = walkaddr(p->pagetable, srcva)` 是内核用 C 代码手动读用户页表算 PA；之后 `(void *)(pa + off)` 也还是走 MMU，只是内核页表里有 `va == pa` 的直接映射。

### 一句话

> **硬件不识别哪个变量“是虚拟地址”；Sv39 模式下指令产生的所有访存地址都被当作虚拟地址送入 MMU。软件把用户映射写进 `satp` 指向的内核页表后，`memmove` 的普通 load/store 就自动由 MMU 三级查表得到 PA，不需要显式调用或 `walkaddr`。**

---

<a id="sec-other"></a>
## 3.12 其它待补充的点

- (待写)


---

# 第三部分：做实验遇到的错误

<a id="sec-exp-err-1"></a>
## 3.13 错误 1：fork 里 uvm2k 失败导致子进程用户页泄漏

### 1. 先把几个名词说清楚

假设父进程要复制的用户内存占 3 页。`fork()` 调用：

```c
uvmcopy(p->pagetable, np->pagetable, p->sz);
```

成功后，发生了这些事：

- `np->pagetable`：子进程的**用户页表**
- `kalloc()` 给子进程分配了 3 个**新的物理页**（父进程的物理页不会被共享），记作：
  - `A`：对应子进程用户虚拟地址 `va0`
  - `B`：对应 `va1`
  - `C`：对应 `va2`
- 子进程用户页表里的叶子 PTE 是：
  ```text
  va0 -> pa A（PTE_U=1）
  va1 -> pa B（PTE_U=1）
  va2 -> pa C（PTE_U=1）
  ```
- 此时这三页 `A/B/C` **只属于子进程的用户页表 `np->pagetable`**

### 2. 原版 fork 为什么不会漏？

```c
if(uvmcopy(p->pagetable, np->pagetable, p->sz) < 0){
  freeproc(np);
  ...
  return -1;
}
np->sz = p->sz;
```

- **`uvmcopy` 自己失败**：它把已经复制出的子进程用户页回滚：
  ```c
  uvmunmap(new, 0, i / PGSIZE, 1);   // do_free=1：unmap 并 kfree 子进程用户物理页
  ```
  所以 A/B/C 不会漏
- **`uvmcopy` 成功**：下一句立刻 `np->sz = p->sz`，中间没有会失败并调用 `freeproc()` 的代码，不会出现“子进程物理页已分配、但 `np->sz` 还是 0”的状态

### 3. 加入 uvm2k 后失败链出了什么问题？

修改前（bug）：

```c
if(uvmcopy(p->pagetable, np->pagetable, p->sz) < 0){
  freeproc(np);
  release(&np->lock);
  return -1;
}

if(uvm2k(np->pagetable, np->kernel_pagetable, p->sz) < 0){
  freeproc(np);          // ← 此时 np->sz 还是 0
  release(&np->lock);
  return -1;
}

np->sz = p->sz;
```

`uvm2k()` 本来要做的事：

```text
对于子进程用户页表里 va0 -> A、va1 -> B、va2 -> C 这些叶子 PTE，
在子进程内核页表 np->kernel_pagetable 里再写一份：
  va0 -> A（清 PTE_U）
  va1 -> B（清 PTE_U）
  va2 -> C（清 PTE_U）
```

注意：**`uvm2k` 不分配新的物理页**，它只是把内核页表里的 PTE 也指向子进程已经有的物理页 A/B/C。执行到一半，A/B/C 同时被子进程用户页表和内核页表引用。

现在假设 `uvm2k()` 失败：

1. **`uvm2k` 自己只能清内核页表里的镜像 PTE**：
   ```c
   uvmunmap(kernel_table, 0, i/PGSIZE, 0);   // do_free=0
   ```
   只删除 `np->kernel_pagetable` 里已经写入的 `va -> A/B/C` 映射，**不能释放 A/B/C 物理页**  
   因为 A/B/C 此时仍在子进程用户页表 `np->pagetable` 里被引用着，如果这里 `kfree` 了，后续清理用户页表又会释放一次，double free

2. **`fork()` 看到 `uvm2k` 失败，调用 `freeproc(np)`**  
   `freeproc` 清理子进程用户页表的调用：
   ```c
   proc_freepagetable(np->pagetable, np->sz);
   ```
   它内部：
   ```c
   uvmfree(np->pagetable, np->sz);
   ```
   `uvmfree` 的真实行为：
   ```c
   if(sz > 0)
     uvmunmap(np->pagetable, 0, PGROUNDUP(sz)/PGSIZE, 1);  // 取消用户页映射并 kfree 叶子物理页
   freewalk(np->pagetable);                              // 只释放页表页
   ```

3. **bug 就在这里：此时 `np->sz` 还是 0**（因为 `np->sz = p->sz` 写在 `uvm2k` 之后）：
   - `if(sz > 0)` 不成立
   - `uvmunmap(np->pagetable, ..., 1)` 被跳过
   - `proc_freepagetable` 只 `freewalk` 释放了子进程用户页表的页表页
   - **叶子物理页 A/B/C 既没被 unmap，也没被 kfree**
   - 子进程页表结构也被释放后，再也没有任何路径能找到 A/B/C → **内存泄漏**

![fork 中 uvm2k 失败导致子进程用户页泄漏](figures/ch3-fork-uvm2k-leak.svg)

### 4. 修复前后对比

修改前：

```c
if(uvmcopy(...) < 0){ freeproc(np); ... return -1; }

if(uvm2k(np->pagetable, np->kernel_pagetable, p->sz) < 0){
  freeproc(np);          // np->sz == 0 → 清不到 A/B/C
  release(&np->lock);
  return -1;
}

np->sz = p->sz;
```

修改后：

```c
if(uvmcopy(...) < 0){ freeproc(np); ... return -1; }

np->sz = p->sz;          // 先记下子进程用户内存大小

if(uvm2k(np->pagetable, np->kernel_pagetable, np->sz) < 0){
  freeproc(np);          // 按 np->sz 释放 A/B/C 和子进程用户页表
  release(&np->lock);
  return -1;
}
```

修复后，`uvm2k` 失败时：

```text
freeproc(np)
  → proc_freepagetable(np->pagetable, np->sz)   sz = 3 页
  → uvmfree(np->pagetable, 3*PGSIZE)
  → uvmunmap(np->pagetable, 0, 3, 1)
        unmap np->pagetable 里 va0/va1/va2 -> A/B/C
        kfree A、B、C
  → freewalk(np->pagetable)  释放子进程用户页表的页表页
  → proc_freekernelpagetable(np->kernel_pagetable) 释放内核页表的页表页（镜像 PTE 是叶子，不释放物理页）
  → kfree 内核栈物理页、trapframe 等
```

### 5. 一句话

> **`uvmcopy` 成功后，子进程用户页表已经给 `va0/va1/va2` 分配了物理页 A/B/C；如果后面的 `uvm2k` 失败，它自己的清理只能清掉内核页表里的镜像 PTE（`do_free=0`，不能动 A/B/C），A/B/C 和子进程用户页表映射必须由 `freeproc(np)` 按 `np->sz` 去 unmap 并 `kfree`。所以 `np->sz = p->sz` 必须在 `uvm2k` 之前，否则 `np->sz==0` 时 `uvmfree` 跳过 `uvmunmap`，A/B/C 泄漏。**



<a id="sec-exp-err-2"></a>
## 3.14 错误 2：panic("remap") —— 重复映射已有 VA

### 在哪里出现

`kernel/vm.c` 的 `mappages()`：

```c
*pte = walk(pagetable, a, 1);
if(*pte & PTE_V)
  panic("remap");
```

含义：**往某张页表写 `va -> pa` 时，那个 `va` 的叶子 PTE 已经有有效映射（PTE_V=1）**。`mappages()` 只适合建全新映射，不适合往已有映射上覆盖。

### 这次实验里常见的三个触发点

1. **`uvm2k` 从 0 全量映射**
   - 例如 `growproc()` 增长时调用 `uvm2k(..., newsz)` 从 `va=0` 开始重扫
   - `[0, oldsz)` 已经在 `p->kernel_pagetable` 里映射过
   - 第二次 `mappages` 发现 PTE_V=1 → `panic("remap")`
   - 正确做法：`uvm2k(user, kernel, oldsz, newsz)` 只处理 `[oldsz, newsz)`

2. **`exec()` 新映像覆盖旧映像**
   - exec 复用同一个 `p->kernel_pagetable`
   - 里面还留着旧程序 `[0, oldsz)` 的用户镜像
   - 新映像镜像到相同 VA 时与旧 PTE 重叠 → `panic("remap")`
   - 正确做法：写新镜像时直接改叶子 PTE（允许覆盖），并在 `oldsz > sz` 时清掉旧尾部 `[PGROUNDUP(sz), PGROUNDUP(oldsz))`

3. **用户地址增长到 `CLINT = 0x02000000`**
   - 内核页表本来就在低地址恒等映射了设备：`CLINT`、`PLIC` 等
   - `sbrkmuch` 把用户堆增长到 100MB，会经过 `0x02000000`
   - 若 `uvm2k` 用 `mappages` 写这个 VA，会发现 CLINT 已有 PTE → `panic("remap")`
   - 正确做法：`uvm2k` 不调用 `mappages`，而用 `walk` 找到/分配叶子 PTE 后直接赋值：

```c
if(walk(kernel_table, va, 1) == 0)
  return -1;

src = walk(user_table, va, 0);
dst = walk(kernel_table, va, 0);
*dst = (*src) & ~PTE_U;   // 同 VA、同 PA，仅清 PTE_U；可覆盖 CLINT 的旧映射
```

- `CLINT` 映射只在 M 模式按物理地址使用，S 模式页表里覆盖它不影响 xv6 运行
- 高地址 `PLIC = 0x0C000000` 起是 S 模式中断处理要用的设备映射，不能覆盖
- 因此用 `if(PGROUNDUP(newsz) >= PLIC) return -1;` 限制用户进程大小

### 修复要点

```c
// uvm2k(user_table, kernel_table, oldsz, newsz)
if(newsz < oldsz){
  // 缩小：只删内核页表镜像 PTE，do_free=0
  if(PGROUNDUP(newsz) < PGROUNDUP(oldsz))
    uvmunmap(kernel_table, PGROUNDUP(newsz),
             (PGROUNDUP(oldsz)-PGROUNDUP(newsz))/PGSIZE, 0);
  return 0;
}

if(PGROUNDUP(newsz) >= PLIC)
  return -1;

// 先预分配所有需要的中间页表页，失败不改旧 PTE
for(va = PGROUNDUP(oldsz); va < newsz; va += PGSIZE)
  if(walk(kernel_table, va, 1) == 0)
    return -1;

// 再直接写叶子 PTE：同一 VA、同一 PA、清 PTE_U
for(va = PGROUNDUP(oldsz); va < newsz; va += PGSIZE){
  src = walk(user_table, va, 0);
  dst = walk(kernel_table, va, 0);
  *dst = (*src) & ~PTE_U;
}
```

### 一句话

> **`panic("remap")` 表示目标 VA 在该页表中已经有有效 PTE；`uvm2k` 镜像用户映射时只应处理新增/变化的 VA 范围，并且用 `walk` 直接写叶子 PTE（清 `PTE_U`、允许覆盖低地址 CLINT），不要对可能已映射的 VA 调用要求“全新映射”的 `mappages()`。**
---

# 第四部分：代码解读

<a id="sec-code-exec"></a>
## 3.15 exec 函数解读

### 1. 函数作用

```c
int exec(char *path, char **argv)
```

`exec` **不创建新进程**，而是：

> 打开 `path` 指向的 ELF 文件，在当前进程里新建用户页表，按 ELF 加载代码/数据，建立用户栈和 `argv`，全部成功后再把当前进程切换到新映像；失败则保持旧映像不变，返回 `-1`。

### 2. 局部变量

```c
char *s, *last;
int i, off;
uint64 argc, sz = 0, sp, ustack[MAXARG+1], stackbase;
struct elfhdr elf;
struct inode *ip;
struct proghdr ph;
pagetable_t pagetable = 0, oldpagetable;
struct proc *p = myproc();
```

- `path`：程序路径字符串
- `argv`：内核里拿到的参数指针数组（来自 `sys_exec`）
- `argc`：参数个数
- `sz`：新用户地址空间当前大小，从 0 开始增长
- `pagetable`：**新用户页表**，最后提交为 `p->pagetable`
- `oldpagetable`：旧用户页表，提交成功后释放
- `elf`：ELF 文件头
- `ph`：单个 ELF 程序段头
- `ustack[]`：内核栈上的局部数组，保存各参数字符串在用户栈里的地址
- `sp`：用户栈顶/栈指针
- `stackbase`：用户栈页的最低合法地址

### 3. 打开文件并检查 ELF 头

```c
begin_op();

if((ip = namei(path)) == 0){
  end_op();
  return -1;
}
ilock(ip);

// Check ELF header
if(readi(ip, 0, (uint64)&elf, 0, sizeof(elf)) != sizeof(elf))
  goto bad;
if(elf.magic != ELF_MAGIC)
  goto bad;
```

- `begin_op()`：开启文件系统日志事务
- `namei(path)`：路径解析得到 `struct inode *ip`
- `ilock(ip)`：锁住 inode
- `readi(...)` 从文件偏移 0 读 `struct elfhdr` 到内核变量 `elf`
- 检查 ELF 魔数，不是 ELF 就失败

### 4. 新建用户页表

```c
if((pagetable = proc_pagetable(p)) == 0)
  goto bad;
```

`proc_pagetable(p)` 创建一张**新的用户页表**：

```text
uvmcreate()              分配页表根页
mappages(TRAMPOLINE)     → trampoline 物理页
mappages(TRAPFRAME)      → p->trapframe 物理页
```

此时：

- 新表只存在局部变量 `pagetable`
- `p->pagetable` 还是旧表，旧进程仍完好
- 后面所有加载都操作这个新的 `pagetable`

### 5. 遍历 ELF 程序头，加载段

```c
for(i=0, off=elf.phoff; i<elf.phnum; i++, off+=sizeof(ph)){
  if(readi(ip, 0, (uint64)&ph, off, sizeof(ph)) != sizeof(ph))
    goto bad;
  if(ph.type != ELF_PROG_LOAD)
    continue;
  if(ph.memsz < ph.filesz)
    goto bad;
  if(ph.vaddr + ph.memsz < ph.vaddr)
    goto bad;
  uint64 sz1;
  if((sz1 = uvmalloc(pagetable, sz, ph.vaddr + ph.memsz)) == 0)
    goto bad;
  sz = sz1;
  if(ph.vaddr % PGSIZE != 0)
    goto bad;
  if(loadseg(pagetable, ph.vaddr, ip, ph.off, ph.filesz) < 0)
    goto bad;
}
```

**程序段头 `ph`**：每个 `ph` 描述要加载的一段：

- `ph.type == ELF_PROG_LOAD` 才是内存段
- `ph.vaddr`：目标用户虚拟地址
- `ph.off`：文件内偏移
- `ph.filesz`：文件里实际字节数
- `ph.memsz`：内存里需要的大小

检查：

- `memsz < filesz` 非法
- `vaddr + memsz` 溢出非法
- 新段大小由 `uvmalloc` 映射进**新用户页表** `pagetable`

`uvmalloc(pagetable, sz, newsz)` 做：

```text
从 sz 开始按页循环到 newsz
  kalloc() 分配一页物理页
  memset 0
  mappages(pagetable, va, PGSIZE, pa, PTE_W|PTE_X|PTE_R|PTE_U)
返回 newsz
```

`loadseg` 逐页：

```c
pa = walkaddr(pagetable, va + i);   // 在局部新用户页表里查该页物理地址
readi(ip, 0, (uint64)pa, offset + i, n); // 把文件内容读到物理页
```

- `ph.filesz` 的内容从文件读入
- 多出的 `ph.memsz - ph.filesz` 因为在 `uvmalloc()` 里已经清零，所以是 0（BSS/未初始化全局变量）
- 仍然只操作局部 `pagetable`，不碰旧 `p->pagetable`

### 6. 关闭文件和事务

```c
iunlockput(ip);
end_op();
ip = 0;
```

之后不再需要 inode，解锁、结束日志事务，并把 `ip` 置 0，`bad` 路径据此判断是否需要 `iunlockput`。

### 7. 分配用户栈：两页，低页 guard，高页栈

```c
p = myproc();
uint64 oldsz = p->sz;

sz = PGROUNDUP(sz);
uint64 sz1;
if((sz1 = uvmalloc(pagetable, sz, sz + 2*PGSIZE)) == 0)
  goto bad;
sz = sz1;
uvmclear(pagetable, sz-2*PGSIZE);
sp = sz;
stackbase = sp - PGSIZE;
```

- `oldsz = p->sz`：旧进程内存大小，提交后释放旧页表要用
- `sz = PGROUNDUP(sz)`：程序段结束地址向上取整到页
- `uvmalloc(..., sz, sz + 2*PGSIZE)`：连续分配两页
  - 低页：用户栈 guard
  - 高页：用户栈
- `uvmclear(pagetable, sz - 2*PGSIZE)`：
  ```c
  *pte &= ~PTE_U;
  ```
  只清低页的 `PTE_U`，`PTE_V` 仍为 1；用户访问触发 page fault
- `sp = sz`：栈顶
- `stackbase = sp - PGSIZE`：栈页底部

### 8. 把参数字符串压入用户栈

```c
for(argc = 0; argv[argc]; argc++) {
  if(argc >= MAXARG)
    goto bad;
  sp -= strlen(argv[argc]) + 1;
  sp -= sp % 16; // riscv sp must be 16-byte aligned
  if(sp < stackbase)
    goto bad;
  if(copyout(pagetable, sp, argv[argc], strlen(argv[argc]) + 1) < 0)
    goto bad;
  ustack[argc] = sp;
}
ustack[argc] = 0;
```

逐个字符串：

1. `sp` 向下移动 `strlen + 1`
2. `sp` 对齐到 16 字节
3. 不能低于 `stackbase`
4. `copyout(pagetable, sp, argv[argc], ...)`：
   - 注意 `copyout` 传入的是**新用户页表 `pagetable`**
   - 它内部用 `walkaddr(pagetable, dstva)` 查新表物理页，再 `memmove` 字符串
5. `ustack[argc] = sp` 记录用户栈中该字符串地址
6. `ustack[argc] = 0` 终止指针

### 9. 压入 `argv` 指针数组

```c
// push the array of argv[] pointers.
sp -= (argc+1) * sizeof(uint64);
sp -= sp % 16;
if(sp < stackbase)
  goto bad;
if(copyout(pagetable, sp, (char *)ustack, (argc+1)*sizeof(uint64)) < 0)
  goto bad;

// arguments to user main(argc, argv)
// argc is returned via the system call return
// value, which goes in a0.
p->trapframe->a1 = sp;
```

- `ustack` 是内核栈上的局部数组，里面存的是刚才各字符串的用户栈地址
- 把 `ustack`（`argc+1` 个 `uint64`）复制到用户栈的新 `sp`
- `p->trapframe->a1 = sp`：返回用户态时 `a1` 寄存器就是 `argv`
- 返回值 `argc` 将来会放在用户 `a0` 寄存器

用户 `main` 收到：

```text
a0 = argc
a1 = argv（指向用户栈上的指针数组）
```

### 10. 保存进程名

```c
for(last=s=path; *s; s++)
  if(*s == '/')
    last = s+1;
safestrcpy(p->name, last, sizeof(p->name));
```

取路径最后一段作为 `p->name`，例如 `/bin/sh` → `"sh"`。

### 11. 提交新映像

```c
// Commit to the user image.
oldpagetable = p->pagetable;
p->pagetable = pagetable;
p->sz = sz;
p->trapframe->epc = elf.entry;
p->trapframe->sp = sp;
proc_freepagetable(oldpagetable, oldsz);

if(p->pid==1) vmprint(p->pagetable, 1);
return argc;
```

到这一步所有可能失败的准备工作都做完了，才一次性切换：

- 保存 `oldpagetable` 旧用户页表
- `p->pagetable = pagetable` 换新用户页表
- `p->sz = sz` 新进程内存大小
- `trapframe->epc = elf.entry` 回到用户态入口
- `trapframe->sp = sp` 用户栈指针
- `trapframe->a1` 已经在上面设成 `argv`
- `proc_freepagetable(oldpagetable, oldsz)` 释放旧用户内存和旧页表
- `pid == 1` 时调用 `vmprint(p->pagetable, 1)` 输出第一个进程页表供 Lab 3 测试
- 返回 `argc`（系统调用返回值会放到用户 `a0`）

### 12. 失败路径 `bad`

```c
bad:
  if(pagetable)
    proc_freepagetable(pagetable, sz);
  if(ip){
    iunlockput(ip);
    end_op();
  }
  return -1;
```

失败时：

- 只释放**新创建的用户页表**和已经加载进去的新用户内存（`sz` 记录已映射大小）
- 解开/结束可能仍然持有的 inode 和事务
- 返回 `-1`
- `p->pagetable`、`p->sz`、旧进程映像都没变，旧进程还能继续运行

### 13. `loadseg` 单独看

```c
static int
loadseg(pagetable_t pagetable, uint64 va, struct inode *ip, uint offset, uint sz)
{
  uint i, n;
  uint64 pa;

  if((va % PGSIZE) != 0)
    panic("loadseg: va must be page aligned");

  for(i = 0; i < sz; i += PGSIZE){
    pa = walkaddr(pagetable, va + i);
    if(pa == 0)
      panic("loadseg: address should exist");
    n = (sz - i < PGSIZE) ? sz - i : PGSIZE;
    if(readi(ip, 0, (uint64)pa, offset+i, n) != n)
      return -1;
  }
  return 0;
}
```

作用：把 inode 文件偏移 `offset` 开始的 `sz` 字节读到用户页表 `pagetable` 里虚拟地址 `va` 对应的物理页。

- 它用 `walkaddr(pagetable, va+i)` 在**新的用户页表**里查物理页
- 传的 `pagetable` 是局部新表，不是当前 `p->pagetable`
- `readi(ip, user_dst=0, (uint64)pa, ...)` 里的 `pa` 是物理页；因为内核直接映射，可当内核地址写

### 14. `exec` 与 Lab 3 第三部分的关系

当前 `exec.c` 只维护了**用户页表**。第三部分还要求同步 `p->kernel_pagetable` 的用户映射，成功提交前需要：

1. 清掉 `p->kernel_pagetable` 中旧用户映像 `[0, PGROUNDUP(oldsz))` 的镜像 PTE：
   ```c
   if(oldsz > 0)
     uvmunmap(p->kernel_pagetable, 0, PGROUNDUP(oldsz)/PGSIZE, 0);
   ```
   `do_free=0`，物理页由旧用户页表释放

2. 把新 `pagetable` 的 `[0, sz)` 镜像进 `p->kernel_pagetable`：
   ```c
   if(uvm2k(pagetable, p->kernel_pagetable, 0, sz) < 0)
     goto bad;   // 注意失败恢复旧镜像的问题
   ```

只有同步后，`exec` 返回用户态后新映像的用户地址在 `copyin_new/copyinstr_new` 里才可见。现在代码里还没加这一段。

### 15. 一句话总结

```text
exec(path, argv):
  打开 ELF → 检查 ELF 头 → 建新用户页表
  → 按 proghdr 映射 ELF 段并 loadseg 填内容（memsz-filesz 补 0）
  → 分配 2 页：低页 guard（uvmclear）、高页用户栈
  → 把 argv 字符串和指针数组压用户栈，设置 trapframe->a1
  → 保存进程名
  → 提交：换 p->pagetable / p->sz / epc / sp，释放旧用户页表
  → pid==1 时 vmprint，返回 argc
失败 → 释放新用户页表，保留旧进程映像，返回 -1
```

第三部分还要在提交阶段补：**清旧用户映射在内核页表里的镜像，并把新用户映射清 `PTE_U` 后镜像进 `p->kernel_pagetable`。**
