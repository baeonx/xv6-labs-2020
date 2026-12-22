# 第 3 章：页表（Page Tables）读书笔记

> 对照 `books/ch3-pagetables.md`。本章记录我真正卡住的点。

## 目录

### 第一部分：第 3 章内容讲解

- [3.2 内核地址空间整体布局：PHYSTOP 到 MAXVA 怎么映射？直接映射在哪里？](#sec-layout)
- [内核页表和用户页表的作用与区别](#sec-page-tables)
- [直接映射与间接映射的关系](#sec-mapping-types)

### 第二部分：我的疑问与解答

- [3.2 内核栈保护页：问题、方案与取舍](#sec-3-2)
- [3.3 创建一个地址空间：`satp` 与 TLB](#sec-3-3)
- [3.4–3.5 物理内存分配与分配器](#sec-3-4)
- [3.6 进程地址空间：`p->sz` 记录什么](#sec-3-6)
- [其它待补充的点](#sec-other)

---

# 第一部分：第 3 章内容讲解

<a id="sec-layout"></a>
## 3.2 内核地址空间整体布局：PHYSTOP 到 MAXVA 怎么映射？直接映射在哪里？

![xv6 内核虚拟地址空间布局](figures/ch3-kernel-address-space.svg)

**核心结论**：`PHYSTOP` 到 `MAXVA` 中间绝大部分没有映射；内核地址空间主要有两块映射：

- **直接映射区** `[KERNBASE, PHYSTOP)`：`va == pa`
- **高地址特殊映射区**（`MAXVA` 附近）：`TRAMPOLINE`、`TRAPFRAME`、`KSTACK(p)`

```c
#define KERNBASE   0x80000000L                  // 2GB
#define PHYSTOP    (KERNBASE + 128*1024*1024)   // 0x88000000
#define MAXVA      (1L << 38)                   // 0x4000000000，256GB
#define TRAMPOLINE (MAXVA - PGSIZE)             // 0x3FFFFFF000
#define TRAPFRAME  (TRAMPOLINE - PGSIZE)        // 0x3FFFFFE000
#define KSTACK(p)  (TRAMPOLINE - ((p)+1)* 2*PGSIZE)
```

> 注：`books/ch3-pagetables.md` 的正文和图 3.3 写的是 `0x86400000`（旧值，100MB）；本仓库 `kernel/memlayout.h` 和 `Makefile` 的 `-m 128M` 实际使用 `0x88000000`。以代码为准。

### PHYSTOP 到 MAXVA 之间怎么映射？

- 从 `PHYSTOP`（`0x88000000`）直到高地址栈区之前：**完全不映射**，访问触发 page fault
- `MAXVA` 附近只有几页映射：
  - `TRAMPOLINE` → trampoline 物理页，`PTE_R | PTE_X`
  - `TRAPFRAME` → 只出现在用户页表，指向 `p->trapframe`，`PTE_R | PTE_W`
  - `KSTACK(p)` → `kalloc()` 分配的物理栈页，`PTE_R | PTE_W`
  - `KSTACK(p) - PGSIZE` → 不建立 PTE，作为 guard 保护页

### 直接映射在哪里？

在 `kernel/vm.c` 的 `kvminit()` 里：

```c
// 内核代码：va = pa，R|X
kvmmap(KERNBASE, KERNBASE, (uint64)etext-KERNBASE, PTE_R | PTE_X);
// 内核数据 + 空闲 RAM：va = pa，R|W
kvmmap((uint64)etext, (uint64)etext, PHYSTOP-(uint64)etext, PTE_R | PTE_W);
```

- 两条调用的 `va` 和 `pa` 相同，所以 `[KERNBASE, PHYSTOP)` 全部 `va == pa`，内核可以直接 `(char*)pa` 访问物理内存
- `UART0`、`VIRTIO0`、`CLINT`、`PLIC` 也恒等映射（`va == pa`），但位于 `KERNBASE` 以下，不属于内核 RAM 直接映射区
- `TRAMPOLINE` 和 `KSTACK` 是**间接映射**（`va != pa`），与直接映射区互不干扰

### guard 保护页占不占物理内存？

不占。高地址方案里 `guard` 只是没有 PTE 的虚拟地址空位，从未向 `kalloc()` 申请物理页，浪费的只有 4KB 虚拟地址空间。用户栈的 guard 则是另一种实现：用 `uvmclear()` 清掉 `PTE_U`，`PTE_V` 仍为 1，用户态访问才触发 page fault。


---

<a id="sec-page-tables"></a>
## 内核页表和用户页表的作用与区别

内核页表和用户页表都是 **RISC-V Sv39 三级页表**，格式完全一样（每级 512 个 PTE，根页表物理地址写入 `satp`）。区别不在于页表本身的格式，而在于**它映射了什么、给谁用、什么时候装进 `satp`**。

### 1. 用户页表 `p->pagetable`

**作用**：描述进程自己的用户地址空间，让每个进程都以为自己从 `0` 开始独占一块连续内存。

**映射内容**：

- 用户程序的 text / data / heap / stack：`exec()`、`uvmalloc()` 建立，权限一般带 `PTE_U | PTE_R | PTE_W | PTE_X`
- 用户栈的保护页：`uvmclear()` 清掉 `PTE_U`，`PTE_V` 仍为 1
- 高地址 `TRAMPOLINE`：所有进程共用同一物理页，`PTE_R | PTE_X`（没有 `PTE_U`，陷入内核后由 S 模式执行）
- 高地址 `TRAPFRAME`：映射该进程的 trapframe，`PTE_R | PTE_W`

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


---

<a id="sec-mapping-types"></a>
## 直接映射与间接映射的关系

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

直接映射就是把一块连续的物理地址区域按同样的虚拟地址铺开：

```text
某块物理 RAM:
pa 0x80000000
pa 0x80001000
pa 0x80002000
...
pa 0x87fff000

直接映射后的虚拟地址:
va 0x80000000 -> pa 0x80000000
va 0x80001000 -> pa 0x80001000
va 0x80002000 -> pa 0x80002000
...
va 0x87fff000 -> pa 0x87fff000
```

在 xv6 里就是：

```c
kvmmap(KERNBASE, KERNBASE, PHYSTOP - KERNBASE, PTE_R | PTE_W);
```

或者两条分开的代码/数据映射，本质都是 `va` 和 `pa` 传同一个值。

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
va 0x80000000..0x87FFFFFF -> pa 相同地址       （直接映射：内核 RAM/代码/数据）
va 0x3FFFFFF000            -> trampoline 物理页 （间接映射：TRAMPOLINE）
va 0x3FFFFFD000            -> kstack 物理页     （间接映射：KSTACK）
```

这就是为什么“内核页表直接映射所有物理内存”这句话容易误解：

> 不是“内核页表里所有映射都是直接映射”，而是**内核 RAM 区域是直接映射**；高地址的蹦床页、内核栈仍然是间接映射。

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
> - 内核页表 = 内核 RAM/设备直接映射 + TRAMPOLINE/KSTACK 间接映射；用户页表 = 基本只有间接映射

---

# 第二部分：我的疑问与解答

<a id="sec-3-2"></a>
## 3.2 内核栈保护页：问题、方案与取舍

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
## 3.3 创建一个地址空间：`satp` 每次都被覆盖，CPU 怎么“记得”所有页表？换表到底发生在哪？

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
## 3.4–3.5 物理内存分配与分配器：页从哪来、怎么串成链表、`kalloc`/`kfree` 到底做了什么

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
## 3.6 进程地址空间：0~MAXVA 都映射了吗？`p->sz` 记录什么？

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

<a id="sec-other"></a>
## 其它待补充的点

- (待写)