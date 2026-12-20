# 第 3 章:页表(Page Tables)读书笔记

> 对照 `books/ch3-pagetables.md`。本章记录我真正卡住的点。

---

## 3.2 内核地址空间:为什么内核栈不直接用"直接映射"?保护页为什么难做?

**出处**:`books/ch3-pagetables.md` 第 87–89 行(英文原文 + 译文):

原文:

> While the kernel uses its stacks via the high-memory mappings, they are also accessible to the kernel through a direct-mapped address. An alternate design might have just the direct mapping, and use the stacks at the direct-mapped address. In that arrangement, however, providing guard pages would involve unmapping virtual addresses that would otherwise refer to physical memory, which would then be hard to use.

译文:

> 虽然 xv6 内核在使用内核栈时采用了将其映射为较高虚拟地址的方式,但通过直接映射的方式也是可以的。譬如我们可以将所有的内核映射统一为直接映射方式,这样我们就可以通过直接映射的虚拟地址访问栈。然而,如果这么做的话,为了提供保护页将涉及取消映射虚拟地址的操作,这将增加实现的复杂度。

译者注:这里原文的意思是说,直接映射方式下保护页所占用的虚拟地址空间也默认直接映射了物理页,为了不浪费这些物理内存,我们可能需要先取消这些保护页直接映射的物理内存,再将它们重新映射到其他虚拟地址去访问。

### 我的疑问

"直接映射(va==pa)不是最简单吗?为什么内核栈要费劲映射到高地址?这段话说的'取消映射那些本来会指向物理内存的虚拟地址,而这些物理内存随后将难以使用'到底难在哪?"

### 核心矛盾

**直接映射的价值 = "整块物理 RAM 全被映射、处处可访问";保护页的本质 = "要求某段虚拟地址不被映射"。两者天然冲突。**

- 直接映射:`kvmmap(etext, etext, PHYSTOP-etext, R|W)`,把 `[KERNBASE, PHYSTOP)` 整段都映射成 `va==pa`。
- 保护页:需要一个 **PTE_V=0(未映射)** 的虚拟页,栈溢出写到这里就 page fault → panic。

所以直接映射下想造保护页,只能**把某段已经被映射的虚拟地址取消映射**。

### 现在 xv6 的做法(高地址映射)为什么干净

```
高虚拟地址区:
  TRAMPOLINE
  TRAPFRAME
  KSTACK(0)   ← 进程0 内核栈(映射到某个物理页)
  ┌─────────┐  保护页:虚拟地址【故意不映射】(PTE_V=0)
  KSTACK(1)   ← 进程1 内核栈
  ...
```
- 每个内核栈占一块**专属的高虚拟地址**;
- 紧挨着它下面留一个**虚拟地址空槽**,压根不建立映射 → 栈溢出写到这里就触发 page fault → panic;
- **不浪费任何物理内存**(那个虚拟地址本来就没对应物理页);
- 因为它是一块专属虚拟地址、与直接映射区完全无关,所以不干扰全局。

> 说白了:保护页只是"**占了个虚拟地址的位置,却没给任何物理内存**"——栈溢出写到这里会触发异常(而不是悄悄写坏别的内存),同时又不浪费 RAM。这就是高地址映射方案"干净"的地方。

### 直接映射下"取消映射"难在哪(三条)

```
物理/虚拟地址(直接映射,全段映射):
  pa=0x8001_0000  ← 物理页 A(某进程内核栈,va 就是 0x8001_0000)
  pa=0x8000_F000  ← 物理页 B(保护页本该在这)
  pa=0x8000_E000  ← 物理页 C(可能是别人的数据/页表/另一个栈…)
```

> 结构说明:与 ① 相关的追问,以及属于 ② 的「为什么不能用随便一个空闲页当保护页」,都统一放在本节最后。

**① 那段虚拟地址 = 一段真实的物理 RAM**
取消映射后,这个 va 不再指向 pa。可这页物理内存是好的 RAM,现在通过内核正常的直接映射路径访问不到了。你要么永久把它当"禁区"浪费掉,要么得再想办法把它映射到另一个虚拟地址才能用——凭空多出一套映射管理,复杂度上升。(这就是译者注说的:先取消直接映射,再把这块物理内存重映射到别处去用。)

**② 栈的"物理邻居"未必是空闲的**
直接映射下,内核栈物理页来自 `kalloc()`,放哪由分配器决定,它下面那页可能是别人的数据/页表/另一个栈。你想把 `pa-PGSIZE` 设成保护页,就得把别人的页从直接映射里取消——直接把人家的内存搞没了。
要避免这点,就得专门保证"栈页 + 守卫页"两块物理内存相邻、且守卫页永久预留;这又得改分配器、浪费一页物理内存。

**③ 取消映射影响全局**
直接映射是"整段统一映射"的,一旦打了洞,`walkaddr`/各处假设"va==pa 随便用"的代码都可能踩坑;而高地址方案里保护页是一块与直接映射区无关的专属虚拟地址,不进任何物理映射,完全不干扰全局。

如果非要在直接映射下做,就必须:专门保证"栈页 + 守卫页"两块物理内存**相邻**、把守卫页**永久预留**、再从直接映射里取消它——要改分配器、浪费一页物理内存、还要处理重映射。复杂度陡增。

### 对比总结

| | 高地址映射(现方案) | 直接映射 |
|---|---|---|
| 保护页怎么来 | 留一块专属虚拟地址**不映射** | 从"全映射"里**取消映射**一段 |
| 浪费物理内存 | 无 | 取消映射那页 RAM 用不了(或要重映射) |
| 与别人冲突 | 无(专属 VA) | 邻居物理页可能是别人的 |
| 复杂度 | 低 | 高(改分配器、维护洞、重映射) |

### 一句话记住

> **直接映射"把全部 RAM 都映射上"正是它的价值;保护页"要一段不被映射的地址"正是它的需求,二者冲突。** 直接映射下造保护页就得从映射里挖掉真实物理内存,这块 RAM 便不好用(浪费或重映射),还可能挖到别人的页。所以 xv6 把内核栈放到**专属高虚拟地址**,保护页只是"没映射的虚拟空槽"——省内存、无冲突。

---

### 追问 1：把保护页对应的物理页放回 freelist 回收掉,不就行了?

你的直觉很自然,但这里有个关键区分:**"物理页是空闲的" ≠ "它能被用"**。在直接映射里,`kalloc()` 返回的物理地址是**直接当虚拟地址**用的(`va==pa`),而你为了做保护页**恰好把这个 va 挖掉了**,所以这个物理页就算在 freelist 里,一旦被分配出去就会被"用了就缺页"。

**用具体地址走一遍**

设某进程内核栈物理页 `P = 0x8001_0000`。直接映射下它就在 `va = 0x8001_0000` 被访问。

保护页必须在栈**下面一页**,即 `va = 0x8000_F000`(直接映射下,页虚拟相邻 = 物理相邻)。要把这里变成保护页,就得**取消 va 0x8000_F000 的映射**。

现在假设物理页 `0x8000_F000` 是空闲的,你把它放回 freelist。之后有人 `kalloc()` 拿到它:

```c
char *p = kalloc();        // 返回 0x8000F000(物理地址,直接当虚拟地址用)
memset(p, 0, 4096);        // 写 va 0x8000F000 ... 但这个 va 已被你取消映射!
                           // → page fault,内核崩溃
```

**问题不在"它在不在 freelist",而在"它的物理地址那个 va 已经不可访问了"。** freelist 里存的是物理页号,隐含契约是"拿到后 `va = pa` 直接用";你破坏了这条契约,这页就"出得来、用不了"。

**想真正用它,只有两条路(都很麻烦)**

- **路 A:永久空着(浪费)** —— 把 `0x8000_F000` 永久留作"禁区"。保护页才成立,但这页 RAM 白扔了。
- **路 B:映射到另一个虚拟地址再用(额外映射管理)** —— 物理页 `0x8000_F000` 不放在 va `0x8000_F000`,而是映射到别的 va(比如 `0x9010_0000`),再把 `0x9010_0000` 交出去用。但这意味着:
  - `kalloc()` 不能再"返回的地址就是 va"(这条页要特殊处理),**破坏直接映射的契约**;
  - 你得记录"哪些页被搬家了",分配时建映射、释放时拆映射、还要刷 TLB……
  - 这就是"**凭空多出一套映射管理**"——而这套东西正是直接映射当初想省掉的。

**还有更根本的矛盾:"保护"和"能用"不能同时成立**

保护页能起作用的前提,就是**那个 va 指向的东西永远不可写**。一旦你把这块物理页"用起来"(不管是原地重映射还是搬到别处),那块 va 就又对应上真实内存了 → 栈溢出写进去不再触发异常 → **保护页失效**。

所以直接映射下这个物理页**必须永久当洞**,这与"把它放进 freelist 用掉"是直接冲突的:
- 用它 → 保护没了;
- 保保护 → 这页永久浪费。

> **一句话**:放进 freelist 只是"物理上找回了一页",但直接映射要求"`va = pa` 随处可访问",你偏偏把这个 va 挖了洞,所以这页分配得出来、却访问不了;要能用就得给它另外建一套"搬到别的虚拟地址"的映射(外加改分配器、刷 TLB、维护重映射)——这就是"凭空多出一套映射管理"。而真把它用起来,保护页也就失效了。所以高地址方案里那种"占个虚拟空位、不占物理页"的保护页,才显得干净。

---

### 追问 2：为什么不能用"随便一个空闲页"当保护页?

直接映射里虚拟相邻 = 物理相邻。保护页必须紧挨在栈下面,也就是**栈物理页下面那一页**这个特定物理页。你不能随便挑一个空闲物理页当保护页——那样虚拟地址对不上,栈溢出根本不会写到它上面。于是还得改分配器去专门保证"栈页 + 它下面那页"成对分配、下面那页永久预留。

---

### 追问 3：为什么"栈的物理邻居"是个麻烦

**前提:直接映射下,保护页的位置是被"算死"的**

直接映射 `va == pa`,所以"虚拟地址相邻"和"物理地址相邻"是同一件事。

```
物理页(同时也是虚拟页,va==pa):
  0x8001_0000  ← 栈页 P(kalloc 分给某进程当内核栈)
  0x8000_F000  ← 保护页必须在这一页(栈溢出向下,P - PGSIZE)
  0x8000_E000  ← ?
```
内核栈从 `P+PGSIZE`(栈顶)向下增长,溢出往**低地址**写,也就是 `P` 之下的 `P - PGSIZE`。所以保护页**只能**是 `P - PGSIZE` 这一页——不是"随便找个空闲页",位置从一开始就定死了。

**问题:这一页(P - PGSIZE)未必空闲,更未必属于你**

栈页 `P` 是 `kalloc()` 从空闲链表里随便抓的一页,它下面那页 `P - PGSIZE` 是什么**完全不由你决定**。可能是:另一个进程的内核栈、某个进程的**页表页**、内核数据 / 管道缓冲区 / 别人 `kalloc()` 走的页,也可能恰好空闲。

**致命点:取消映射 = 把别人正在用的内存挖掉**

设 `P - PGSIZE = 0x8000_F000`,而此刻它是**进程 B 的页表页**。保护页要求这一页"不可访问",而直接映射下 `va = 0x8000_F000` 本来就映射着它。要把它变成"洞"就得取消这个 va 的映射:

```
取消 va 0x8000_F000 的映射后……
  → 进程 B 的页表页 0x8000_F000 突然"访问不到了"
  → 进程 B 下一次走页表就 page fault / 崩溃
```
你只是想给 A 的栈加个保护页,结果**把 B 的内存搞没了**——这页不是你的,你没资格抹掉它。就算它碰巧空闲,也不保险:进了 freelist 下一轮可能就分给别人,而且它还被直接映射着,随时会被写。

**想真做成,只能"专门安排"**

要让 `P - PGSIZE` 当保护页,必须同时满足:① 它空闲;② 它就在 `P` 正下方(物理相邻,位置不能选);③ 它永久留着、不再被分配。也就是需要一个"**栈页 + 紧邻其下的守卫页**"的**物理连续对** `[P-PGSIZE, P]`。这带来三件麻烦事:

- **改分配器**:`kalloc()` 原来一次给一页、随便哪页都行;现在得能**找到两块物理相邻的空闲页**,一页当栈、下面一页当守卫。但 freelist 是 LIFO,相邻两页不一定挨在一起,要专门找/维护。
- **永久预留守卫页**:那页一旦又被分出去、又被重映射,保护就失效;所以它必须**永远不进 freelist**(相当于物理内存白白占着、不能用)。
- **还要在直接映射里把它挖成洞**:取消 `va = P-PGSIZE` 的映射,并保证永远不恢复。

**对比:高地址方案为什么没这个问题**

xv6 现在把内核栈放到**专属高虚拟地址** `KSTACK(i)`:

```
高虚拟地址区(独立于直接映射区):
  KSTACK(0)     ← 栈,映射到某个物理页(哪页都行,不需要连续)
  [空槽]         ← 保护页 = 只是"这个虚拟地址不建映射",压根不牵扯物理页
  KSTACK(1)
```
- 保护页是个**专属虚拟地址空位**,跟"它下面物理上是谁的页"**毫无关系**——因为它根本不映射到任何物理页。
- 栈物理页 `kalloc()` 给哪页都无所谓:**不需要找相邻页、不需要预留物理页、不用改分配器**。
- 保护依旧有效:栈溢出打到那个未映射的虚拟地址 → page fault → panic。

> **小结**:直接映射下,保护页位置**被迫**是"栈物理页的下一物理页";这页可能是别人的页表/栈/数据,**你没法随便取消它的映射**(会毁掉别人),它空闲时你也得**永久预留**。要满足"空闲 + 物理相邻 + 永久预留",就得**改分配器、找连续页、浪费一页物理内存**。而高地址方案把保护页做成"专属虚拟空位",完全不碰物理页,所以干净、零成本。

---

## 3.3 创建一个地址空间:satp 每次都被覆盖,CPU 怎么"记得"所有页表?换表到底发生在哪?

**出处**:`books/ch3-pagetables.md` 3.3 最后一段(TLB 与 `sfence.vma`,2020 书第 34 页);`kernel/vm.c` 的 `kvminithart()`;`kernel/trampoline.S` 的 `uservec`/`userret`;`kernel/trap.c` 的 `usertrapret()`。

原文:

> Each RISC-V CPU caches page table entries in a *Translation Look-aside Buffer (TLB)*, and when xv6 changes a page table, it must tell the CPU to invalidate corresponding cached TLB entries. If it didn't, then at some point later the TLB might use an old cached mapping, pointing to a physical page that in the meantime has been allocated to another process, and as a result, a process might be able to scribble on some other process's memory. The RISC-V has an instruction `sfence.vma` that flushes the current CPU's TLB. Xv6 executes `sfence.vma` in `kvminithart` after reloading the `satp` register, and in the trampoline code that switches to a user page table before returning to user space (kernel/trampoline.S:79).

译文:

> 每一颗 RISC-V CPU 都会把页表项缓存到一个*旁路转换缓冲(Translation Look-aside Buffer,TLB)*中。当 xv6 改变页表时,它必须通知 CPU 将相应的 TLB 缓存项失效。如果不这样做,那么之后 TLB 可能在某个时刻使用一条过期的缓存映射,指向一个在此期间已被分配给另一个进程的物理页;结果,一个进程可能会在另一个进程的内存上乱写。RISC-V 有一条 `sfence.vma` 指令,用于刷新当前 CPU 的 TLB。xv6 在重新加载 `satp` 寄存器之后,于 `kvminithart` 中执行 `sfence.vma`;此外,在返回用户空间之前切换用户页表的 trampoline 代码中,也会执行该指令(kernel/trampoline.S:79)。

### 我的疑问

书上说"而对 `kvminithart` 的调用会把内核页表重新装入 `satp`,从而让硬件知道新增的 PTE"。但 `satp` 每次都被覆盖掉,CPU 怎么"记得"所有页表?进程切换时 `satp` 又是在哪切的?

### 核心

**`satp` 只是一个"当前页表指针",不存所有页表;页表本体一直在 RAM 里,根页表地址由软件变量记着。**

### `satp` 里只有"当前这一张"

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

### 软件把"根页表在哪"存在三个地方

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

### 多核:每个 hart 有自己的 `satp`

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
|------|----------|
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

### TLB 和 `sfence.vma`:课本这段话到底在说什么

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
|------|------|------|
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

### 进程切换时 `satp` 在哪切(完整时间线)

`satp` 的切换不在调度器 `swtch()` 里,而在 **`trampoline.S`**,每次用户态/内核态往返各一次:

```asm
# 进内核: kernel/trampoline.S  uservec
ld t1, 0(a0)            # t1 = p->trapframe->kernel_satp
csrw satp, t1           # 用户页表 → 内核页表
sfence.vma zero, zero
```

```asm
# 回用户: kernel/trampoline.S  userret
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

## 3.4–3.5 物理内存分配与分配器:页从哪来、怎么串成链表、kalloc/kfree 到底做了什么

这段话描述的是 xv6 的**物理页分配器**。用一句大白话说：

> 内核把“内核代码/数据结束之后、到物理内存顶端 `PHYSTOP` 之前”的所有 RAM 切成 4096 字节一页；**空闲页自己组成一条单链表**（链表的 `next` 指针就存在空闲页自己的开头几个字节里）；要内存就从表头摘一页，不要了就挂回表头。

下面拆开讲。

---

### 1. 可分配的内存范围：`end` → `PHYSTOP`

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

### 2. 分配单位：一整页 4096 字节

`kalloc()` 没有 `malloc(100)` 这种接口，只有：

```c
void *kalloc(void);      // 返回一页，或 0
void  kfree(void *pa);   // 归还一页
```

不管你要 1 字节还是 4096 字节，都拿一整页。xv6 里需要动态内存的东西恰好都是页级的：

| 用途 | 大小 |
|------|------|
| 页表页 | 4096 |
| 内核栈 | 4096 |
| 用户进程的代码/数据/栈页 | 4096 |
| 管道缓冲区 | 4096 |
| trapframe | 4096 |

所以不需要更细的分配器，也不需要处理“一页里塞多个对象”的复杂情况。

---

### 3. 空闲链表：链表节点就藏在空闲页里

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

### 4. `kalloc()`：从表头摘一页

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

### 5. `kfree()`：挂回表头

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

### 6. 用具体地址走一遍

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

### 7. 为什么这样设计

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

### 8. 几个容易忽略的点

- **`kfree` 的参数是物理地址**：`kalloc` 返回的也是物理地址。因为内核是恒等映射，这个地址可以**直接当指针**用（`r->next = ...` 就是在写这一页）。
- **链表的 `next` 只在页空闲时有效**：一旦 `kalloc` 把这页交出去，调用者可能立刻覆盖开头 8 字节，链表节点就不存在了。
- **`kmem.lock` 保护 `freelist`**：多个 hart 可能同时 `kalloc/kfree`，不加锁会把链表改坏。
- **`kinit` 在 `kvminit` 之前**：此时分页还没开，`end`、`PHYSTOP` 都是物理地址，直接访问没问题；开分页后恒等映射保证这些地址仍然有效。

---

### 一句话

**“用链表把所有物理页串起来”= 把空闲页的开头 8 字节当作 `next` 指针，串成一条 LIFO 单链表；`kalloc` 从表头摘一页，`kfree` 把页挂回表头。** 链表里只有空闲页，节点就住在空闲页自己身上，所以不需要任何额外内存来管理它们。

---

### 追问 1：`pa_start` / `pa_end` 是哪到哪

```c
void kinit() {
  initlock(&kmem.lock, "kmem");
  freerange(end, (void*)PHYSTOP);
}
```

| 参数 | 值 | 含义 |
|------|-----|------|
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

### 追问 2：`(struct run*)pa` 这个强转的妙用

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
|------|----------|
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

### 追问 3：为什么“一开始没人用”还要“释放”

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

## 3.6 进程地址空间:0~MAXVA 都映射了吗?`p->sz` 记录什么?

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

### 问题 1:0 到 MAXVA 一开始全部都不映射,而是“用到才分配”吗?

方向对了一半:**确实大部分地址空间是“未映射”的,但并不是“0 到 MAXVA 一开始全都不映射、等第一次访问才分配”。**

要分清两件事:

1. **页表里有没有这条映射**(PTE 是否存在、`PTE_V` 是否为 1);
2. **什么时候建立这条映射**(exec / sbrk / fork,还是缺页异常)。

xv6 的答案是:

> **映射是在 `exec`、`sbrk`、`fork` 这些操作里显式建立的,不是第一次访问时靠缺页异常“懒分配”。**

---

**1. 进程刚创建时:页表几乎是空的**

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

**2. `exec` 之后:程序需要的部分立刻被映射**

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

**[0, `p->sz`) 这一段是连续映射的**,不是稀疏的;`p->sz` 之上才是未映射区。

---

**3. `sbrk`:也是“一次要多少,立刻映射多少”**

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

**4. “未使用的 PTE 保持 PTE_V=0”是什么意思**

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

**5. 那“大多数进程不会用完整个地址空间”是什么意思**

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

**6. 一个容易混的点:保护页不是 `PTE_V=0`**

xv6 的栈保护页是用 `uvmclear()` 实现的:

```c
*pte &= ~PTE_U;    // 清 PTE_U,不是清 PTE_V
```

也就是说,保护页**仍然是有效映射(V=1)**,只是用户态没有权限访问(U=0)。用户栈溢出写到保护页 → 因为 U=0 触发 page fault;内核态仍能访问这一页。

书上“unused PTEs 保持 PTE_V=0”说的是**未使用的地址**,不是栈保护页,这两者不要混。

---

**7. 所以你的理解可以改成**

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

### 问题 2:`p->sz = sz`,所以 `sz` 记录的是什么?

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

**1. 它表示哪一段**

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

**2. 它一开始是多少**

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

**3. `sbrk` 就是改这个值**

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

**4. 为什么 `exec` 里要最后才 `p->sz = sz`**

`exec` 会先建一张**新的页表**,把程序加载进去;只有全部成功后才切换:

```c
oldpagetable = p->pagetable;
p->pagetable = pagetable;
p->sz = sz;
p->trapframe->epc = elf.entry;
```

如果中途失败(比如 ELF 格式错、内存不够),会走 `bad:` 释放新页表,**`p->sz` 保持旧值**,原进程不受影响。`p->sz = sz` 是“提交”动作。

---

**5. 几个容易混的点**

| 问题 | 答案 |
|------|------|
| `p->sz` 是物理内存大小吗? | 不是,是用户虚拟地址的末尾 |
| 是页数吗? | 不是,是字节数 |
| 包含 trampoline/trapframe 吗? | 不包含,它们在高地址单独映射 |
| `[0, p->sz)` 里每一页都映射了吗? | 是,`uvmalloc` 逐页建的;其中栈保护页 U=0,但仍在范围内 |
| `p->sz` 等于栈顶吗? | `exec` 刚结束时等于栈顶;之后 `sbrk` 让它向上长(堆在栈上面) |

---

**一句话**

**`p->sz` 就是进程的 program break:`[0, p->sz)` 是当前已建立的用户地址空间,`sbrk` 通过增大/减小它来扩展/收缩堆;`fork` 按它复制,`exit` 按它释放。** 它记的是**虚拟地址的末尾**,不是物理内存量。

---

## 其它待补充的点

- (待写)
