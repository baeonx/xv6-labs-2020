# xv6 源码阅读:namex → iget → dirlookup → readi

> 代码来自 `kernel/fs.c`、`kernel/file.h`、`kernel/fs.h`。
>
> 主线：路径解析 `namex` → 取 inode `iget` → 目录查找 `dirlookup` → 按块读文件 `readi` → 块映射 `bmap`。

---

## 0. 总览

一次 `namei("/bin/ls")` 的调用链：

```
namei(path)
  └─ namex(path, 0, name)
       ├─ 起点:iget(ROOTDEV, ROOTINO) 或 idup(cwd)
       ├─ skipelem() 逐段拆路径
       ├─ ilock(ip) 把 inode 从磁盘读进内存
       ├─ 检查 ip->type == T_DIR
       ├─ dirlookup(ip, name) 在当前目录里找下一段
       │    └─ readi(dp, &de, off, 16)
       │         └─ bmap(dp, off/BSIZE) 找到磁盘块
       ├─ iunlockput(ip) 释放当前目录
       └─ ip = next，继续下一段
```

几个核心对象：

| 对象 | 作用 |
|------|------|
| `struct inode` | 文件的元数据 + 块地图 `addrs[]` |
| `struct dirent` | 目录项：名字 + inode 号，16 字节 |
| `icache` | 内存中的 inode 缓存（50 个槽） |
| `bmap` | 文件逻辑块号 → 磁盘块号 |
| `readi` | 按文件偏移读字节，内部调用 `bmap` |

---

## 1. `namex`:路径解析

### 1.1 入口函数

```c
struct inode*
namei(char *path)
{
  char name[DIRSIZ];
  return namex(path, 0, name);
}

struct inode*
nameiparent(char *path, char *name)
{
  return namex(path, 1, name);
}
```

- `namei(path)`：返回路径最终目标 inode；
- `nameiparent(path, name)`：返回**父目录** inode，并把最后一段名字写进 `name`。

`nameiparent` 用于 `create`、`unlink` 这类“要在父目录里改目录项”的操作。

---

### 1.2 `namex` 的起点

```c
static struct inode*
namex(char *path, int nameiparent, char *name)
{
  struct inode *ip, *next;

  if(*path == '/')
    ip = iget(ROOTDEV, ROOTINO);   // 绝对路径:根目录
  else
    ip = idup(myproc()->cwd);      // 相对路径:当前工作目录

  ...
```

- 绝对路径：`iget(ROOTDEV, ROOTINO)`，即设备 1 的 1 号 inode；
- 相对路径：`idup(myproc()->cwd)`，把当前目录的引用计数加一。

`iget` 只负责“占一个 icache 槽”，还不读磁盘；`idup` 只是 `ref++`。

---

### 1.3 `skipelem`:拆出路径的一段

```c
// skipelem("a/bb/c", name) = "bb/c", name = "a"
// skipelem("///a//bb", name) = "bb", name = "a"
// skipelem("a", name) = "", name = "a"
// skipelem("", name) = skipelem("////", name) = 0
static char*
skipelem(char *path, char *name)
{
  char *s;
  int len;

  while(*path == '/')
    path++;                    // 跳过开头的 '/'

  if(*path == 0)
    return 0;                  // 路径为空，结束

  s = path;
  while(*path != '/' && *path != 0)
    path++;                    // 找到这一段的结尾

  len = path - s;

  if(len >= DIRSIZ)
    memmove(name, s, DIRSIZ);  // 太长就截断到 DIRSIZ
  else {
    memmove(name, s, len);
    name[len] = 0;
  }

  while(*path == '/')
    path++;                    // 跳过这一段后面的 '/'

  return path;                 // 返回剩余路径
}
```

要点：

- 跳过连续的 `/`，所以 `///a//bb` 等价于 `a/bb`；
- 把当前段拷进 `name`；
- 返回**剩余路径**；
- 返回 0 表示路径已经拆完。

名字最长 `DIRSIZ = 14` 字节；超过会被截断。

---

### 1.4 主循环逐行

```c
  while((path = skipelem(path, name)) != 0){
    ilock(ip);

    if(ip->type != T_DIR){
      iunlockput(ip);
      return 0;
    }

    if(nameiparent && *path == '\0'){
      // Stop one level early.
      iunlock(ip);
      return ip;
    }

    if((next = dirlookup(ip, name, 0)) == 0){
      iunlockput(ip);
      return 0;
    }

    iunlockput(ip);
    ip = next;
  }
```

逐步解释：

1. **`skipelem(path, name)`**  
   取出下一段名字，例如 `name = "bin"`，`path = "ls"`。

2. **`ilock(ip)`**  
   给当前目录 inode 加睡眠锁，并在 `valid == 0` 时从磁盘读 `dinode`。  
   之后才能安全地看 `ip->type`、`ip->size`、`ip->addrs`。

3. **`ip->type != T_DIR`**  
   路径中间出现了普通文件，例如 `/etc/passwd/x`，直接失败。

4. **`nameiparent && *path == '\0'`**  
   这是 `nameiparent` 的“提前停一层”：
   - 当前 `name` 是最后一段；
   - 只想要父目录，不进入最后一段；
   - `iunlock(ip)` 解锁但**保留引用**，返回父目录。

5. **`dirlookup(ip, name, 0)`**  
   在当前目录里找 `name`，返回对应 inode：
   - 返回的 inode 已经 `iget`（`ref` 已加），但**没有加锁**；
   - 找不到返回 0。

6. **`iunlockput(ip)`**  
   释放当前目录的锁，并 `iput` 减少引用。

7. **`ip = next`**  
   继续下一段。

---

### 1.5 循环结束后

```c
  if(nameiparent){
    iput(ip);
    return 0;
  }
  return ip;
}
```

- 普通 `namei`：返回最终 inode（带引用，未加锁）；
- `nameiparent`：如果循环正常结束（路径为空），说明没有“最后一段”可返回，`iput` 后返回 0。

---

### 1.6 锁与引用计数

| 操作 | 锁 | 引用 |
|------|----|------|
| `iget` | 不加 inode 锁 | `ref = 1` |
| `ilock` | 加睡眠锁，可能读磁盘 | 不变 |
| `iunlock` | 解锁 | 不变 |
| `iput` | 不加锁（内部可能加） | `ref--`，为 0 时可能释放 |
| `iunlockput` | 解锁 + `iput` | `ref--` |
| `dirlookup` 返回 | 不加锁 | `iget` 已 `ref++` |

`namex` 的约定：

- 每一轮只持有**当前目录**的锁；
- 找到 `next` 后立刻 `iunlockput(ip)`；
- 返回的 inode 是“带引用、未加锁”的，调用者需要自己 `ilock`。

---

### 1.7 完整例子:`namei("/bin/ls")`

```
ip = iget(1, 1)                 // 根目录，ref=1

skipelem("/bin/ls") → name="bin", path="ls"
  ilock(root)
  root->type == T_DIR
  dirlookup(root, "bin") → iget(1, bin_inum)   // ref=1
  iunlockput(root)
  ip = bin

skipelem("ls") → name="ls", path=""
  ilock(bin)
  bin->type == T_DIR
  dirlookup(bin, "ls") → iget(1, ls_inum)      // ref=1
  iunlockput(bin)
  ip = ls

skipelem("") → 0
  return ls
```

`nameiparent("/bin/ls")`：

```
第一轮: name="bin", path="ls"    → 进入 bin
第二轮: name="ls",  path=""      → nameiparent && *path==0
        iunlock(bin); return bin   // 返回父目录 bin，name="ls"
```

---

### 1.8 错误情况

- 路径中间不是目录：`iunlockput` 后返回 0；
- 某一级名字不存在：`dirlookup` 返回 0，`iunlockput` 后返回 0；
- `nameiparent` 但路径没有最后一段：`iput` 后返回 0；
- 名字超过 `DIRSIZ`：`skipelem` 截断（不是报错）。

---

## 2. `iget` 与 `ip->dev`

### 2.1 `iget` 的代码

```c
static struct inode*
iget(uint dev, uint inum)
{
  struct inode *ip, *empty;

  acquire(&icache.lock);

  empty = 0;

  for(ip = &icache.inode[0]; ip < &icache.inode[NINODE]; ip++){
    if(ip->ref > 0 && ip->dev == dev && ip->inum == inum){
      ip->ref++;
      release(&icache.lock);
      return ip;
    }
    if(empty == 0 && ip->ref == 0)
      empty = ip;
  }

  if(empty == 0)
    panic("iget: no inodes");

  ip = empty;
  ip->dev = dev;
  ip->inum = inum;
  ip->ref = 1;
  ip->valid = 0;
  release(&icache.lock);

  return ip;
}
```

三种情况：

1. **缓存命中**：`ref > 0 && dev == dev && inum == inum` → `ref++`，直接返回；
2. **缓存未命中，有空槽**：拿第一个 `ref == 0` 的槽；
3. **没有空槽**：`panic("iget: no inodes")`。

新占用槽时：

```c
ip->dev = dev;
ip->inum = inum;
ip->ref = 1;
ip->valid = 0;   // 还没从磁盘读
```

### 2.2 `ip->dev` 从哪来

`ip->dev` 在 `iget` 里赋值，值来自调用者：

| 调用场景 | `dev` 来源 |
|----------|-----------|
| 绝对路径起点 | `ROOTDEV`（`kernel/param.h`，值为 1） |
| 相对路径起点 | `myproc()->cwd->dev`（通过 `idup` 保留） |
| 目录项查找 | `dirlookup(dp, ...)` → `iget(dp->dev, inum)` |
| 新建 inode | `ialloc(dp->dev, type)` |
| 子进程继承 cwd | `idup(p->cwd)` |

`ROOTDEV`：

```c
// kernel/param.h
#define ROOTDEV       1  // device number of file system root disk
```

`ROOTINO`：

```c
// kernel/fs.h
#define ROOTINO  1   // root i-number
```

所以根目录是 `(dev=1, inum=1)`。

### 2.3 `dev` 不是 `dinode` 的字段

磁盘 inode：

```c
struct dinode {
  short type;
  short major;
  short minor;
  short nlink;
  uint size;
  uint addrs[NDIRECT+1];
};
```

**没有 `dev`。** 因为 `dev` 是“这个 inode 存在哪块磁盘上”的运行时信息，由路径查找时的设备上下文决定。

内存 inode 才有：

```c
struct inode {
  uint dev;                 // 哪块磁盘
  uint inum;                // 磁盘 inode 号
  int ref;
  struct sleeplock lock;
  int valid;

  short type;
  short major, minor;
  short nlink;
  uint size;
  uint addrs[NDIRECT+1];
};
```

`(dev, inum)` 才能唯一确定一个 inode。

### 2.4 `dev` 与 `major/minor` 的区别

| 字段 | 含义 | 来源 |
|------|------|------|
| `ip->dev` | 这块 inode 所在的**磁盘设备号** | `iget` 参数，运行时决定 |
| `ip->major/minor` | 如果这是**设备文件**，对应哪个设备驱动 | `mknod` 设置，写进 `dinode` |

例如：

- `ip->dev = 1`：文件系统在 virtio 磁盘 1 上；
- `ip->major = 1, ip->minor = 1`：这个文件代表控制台设备。

两者完全不是一回事。

### 2.5 “设备树”到底指什么

这里有两个容易混的“树”：

**① 硬件设备树（Device Tree / DTB）**

QEMU virt 启动时会在寄存器 `a1` 里传一个 **device tree blob** 指针，描述内存、CPU、串口、PLIC、CLINT 等硬件布局。

但 **xv6 不使用设备树**：

- `start()` 不解析 `a1`；
- 设备地址直接硬编码在 `kernel/memlayout.h`：

```c
#define UART0   0x10000000L
#define VIRTIO0 0x10001000
#define CLINT   0x2000000L
#define PLIC    0x0c000000L
```

- `ip->dev = 1` 只是“第 1 块磁盘”，不是设备树里的节点。

**② 文件系统目录树**

文件系统的“树”是 **inode + dirent** 组成的：

```
根目录 (dev=1, inum=1)
 ├─ "bin"  → inode 2
 │    ├─ "sh"  → inode 3
 │    └─ "ls"  → inode 4
 ├─ "etc"  → inode 5
 └─ "init" → inode 6
```

`namex` 就是沿着这棵目录树，一段一段往下走：

```
"/" → "bin" → "ls"
```

`ip->dev` 在整棵树里通常都是 1（同一块磁盘），所以 `dirlookup` 可以直接把 `dp->dev` 传给子 inode。

### 2.6 `iget` 与 `ilock` 的分工

- `iget`：只占槽，设置 `dev/inum/ref/valid=0`；
- `ilock`：真正从磁盘读 `dinode`，填充 `type/size/addrs`，并设置 `valid=1`。

所以刚 `iget` 出来的 inode **不能直接读 `type/size/addrs`**，必须先 `ilock`。

---

## 3. `dirlookup`

### 3.1 目录也是文件

准确说：

> 目录是一个“文件”，它的内容是一串 `struct dirent`；这串内容存在磁盘块里；inode 本身不存这些 dirent，只存 `addrs[]` 指向哪些磁盘块。
>
> 所以“文件夹这个 inode 下存储着 dirent”要改成：
>
> **inode 存的是“目录内容在哪几块”；那些块里才存着 dirent。**

三层结构：

```
struct inode（目录的登记卡）
├── type  = T_DIR
├── size  = 80                  ← 目录内容共 80 字节 = 5 条 dirent
└── addrs[0] = 30               ← 指向磁盘第 30 块
        │
        │  磁盘第 30 块（1024 字节）
        ▼
   ┌──────────┬──────────┬──────────┬──────────┬──────────┬─────
   │ dirent 0 │ dirent 1 │ dirent 2 │ dirent 3 │ dirent 4 │ ...（空）
   │  "."     │  ".."    │ "init"   │ "sh"     │ "ls"     │
   │ 16 字节  │ 16 字节  │ 16 字节  │ 16 字节  │ 16 字节  │
   └──────────┴──────────┴──────────┴──────────┴──────────┴─────
   块内偏移: 0        16        32        48        64       80
```

- **inode**：`size` + `addrs[]`；
- **数据块**：真正躺着 dirent 的地方，一块放 `1024/16 = 64` 条；
- **dirent**：名字 + `inum`，16 字节。

### 3.2 索引一条 dirent 需要两次定位

要找“第 n 条”（也就是文件偏移 `off = n*16`）：

第一次：定位到块

```c
bn   = off / 1024;          // 第几块
addr = ip->addrs[bn];       // 那块在磁盘哪儿（bn≥12 时还要查间接块）
bp   = bread(dev, addr);    // 把块读进内存
```

第二次：在块内定位到第几条

```c
block_off = off % 1024;     // 块内第几字节
slot      = block_off / 16; // 块内第几条（0 ~ 63）
```

合起来：

```
文件偏移 off
   │
   ├── /1024 ──► 第几块 bn ──addrs[bn]──► 磁盘块号 addr ──bread──► 块内容
   │
   └── %1024 ──► 块内字节 ──/16──► 块内第几条 ──► de = 块内容 + 块内字节
```

`dirlookup` 其实只做了第一层的“字节偏移”，`readi` 内部又做了“块 + 块内偏移”，最后按 16 字节读出来。

具体数字：

假设 `dp->size = 80`（5 条）：

| 第几条 | off | off/1024 | 磁盘块 | off%1024 | 块内第几条 |
|--------|-----|----------|--------|----------|------------|
| 0 | 0 | 0 | 30 | 0 | 0 |
| 1 | 16 | 0 | 30 | 16 | 1 |
| 2 | 32 | 0 | 30 | 32 | 2 |
| 3 | 48 | 0 | 30 | 48 | 3 |
| 4 | 64 | 0 | 30 | 64 | 4 |
| 63 | 1008 | 0 | 30 | 1008 | 63 |
| 64 | 1024 | 1 | 31 | 0 | 0 |

注意最后一行：第 64 条已经跨到下一块了，所以 `bn` 从 0 变成 1，`addrs[1]` 指向另一块磁盘块。这正是“按块索引”的意义。

### 3.3 和普通文件是一模一样的机制

唯一的区别是内容怎么解释：

| | 普通文件 | 目录 |
|---|---|---|
| inode 类型 | `T_FILE` | `T_DIR` |
| 内容 | 任意字节（代码、文本……） | 一串 16 字节的 `dirent` |
| 存哪 | `addrs[]` 指向的数据块 | `addrs[]` 指向的数据块 |
| 读法 | `readi` | `readi`（`dirlookup` 里调） |

`dirlookup` 之所以能“按名字找”，不是因为目录有特殊存储，而是因为它知道内容被格式化成了 `dirent`，所以用 `off += 16` 的顺序扫。

### 3.4 总结

> 目录也是文件。inode 记录目录内容的长度 `size` 和数据块位置 `addrs[]`。目录内容由一条条 16 字节的 `dirent` 组成，存放在这些数据块里。查找时用字节偏移 `off`：`off/1024` 选出第几块、再经 `addrs[bn]` 得到磁盘块号、`bread` 把块读进来；`off%1024` 定位块内位置，读出 16 字节就是一条 `dirent`。

一句话：

> **inode 是“索引的索引”：`addrs[off/1024]` 找到块，块内 `off%1024` 找到那条 dirent。**

### 3.5 `dirlookup` 的代码

```c
struct inode*
dirlookup(struct inode *dp, char *name, uint *poff)
{
  uint off, inum;
  struct dirent de;

  if(dp->type != T_DIR)
    panic("dirlookup not DIR");

  for(off = 0; off < dp->size; off += sizeof(de)){
    if(readi(dp, 0, (uint64)&de, off, sizeof(de)) != sizeof(de))
      panic("dirlookup read");

    if(de.inum == 0)
      continue;

    if(namecmp(name, de.name) == 0){
      if(poff)
        *poff = off;
      inum = de.inum;
      return iget(dp->dev, inum);
    }
  }

  return 0;
}
```

逐行对应：

1. `dp->type != T_DIR` → 不是目录，panic；
2. `off` 从 0 到 `dp->size`，每次加 `sizeof(struct dirent)`（16）；
3. `readi(dp, 0, &de, off, 16)`：按文件偏移读 16 字节；
4. `de.inum == 0`：空目录项，跳过；
5. `namecmp(name, de.name) == 0`：名字匹配；
6. `poff`：如果需要，记录这条 dirent 的偏移（`dirlink`/`unlink` 用）；
7. `return iget(dp->dev, de.inum)`：用父目录的设备和目录项里的 inum 取子 inode。

注意：

- `de.name` 最长 `DIRSIZ`，不保证 `'\0'` 结尾，所以用 `namecmp` 的 `strncmp(..., DIRSIZ)`；
- `.` 和 `..` 也是普通 dirent，`dirlookup` 不特殊处理；
- `readi` 返回不足 16 字节就 panic，说明目录被截断/损坏。

---

## 4. `readi`:按块读文件

### 4.1 代码

```c
int
readi(struct inode *ip, int user_dst, uint64 dst, uint off, uint n)
{
  uint tot, m;
  struct buf *bp;

  if(off > ip->size || off + n < off)
    return 0;

  if(off + n > ip->size)
    n = ip->size - off;

  for(tot=0; tot<n; tot+=m, off+=m, dst+=m){
    bp = bread(ip->dev, bmap(ip, off/BSIZE));
    m = min(n - tot, BSIZE - off%BSIZE);

    if(either_copyout(user_dst, dst, bp->data + (off % BSIZE), m) == -1) {
      brelse(bp);
      break;
    }

    brelse(bp);
  }

  return tot;
}
```

### 4.2 流程

1. **边界检查**
   - `off > ip->size`：起点超过文件末尾 → 返回 0；
   - `off + n < off`：加法溢出 → 返回 0；
   - `off + n > ip->size`：截断到文件末尾。

2. **按块循环**
   - `bmap(ip, off/BSIZE)`：把文件逻辑块号翻译成磁盘块号；
   - `bread(ip->dev, addr)`：把磁盘块读进缓冲区；
   - `m = min(剩余字节, 当前块剩余字节)`：不跨块；
   - `either_copyout`：拷到用户地址或内核地址；
   - `brelse`：释放缓冲区。

3. **返回实际读到的字节数 `tot`**，到文件末尾时可能小于 `n`。

---

### 4.3 `bmap` 和 inode 的完整分析

`bmap` 里的 inode 就是这个文件的“元数据 + 块地图”。`bmap` 要回答的问题是：

> 文件里的第 `bn` 个逻辑块，实际存在磁盘的哪一块？

这个答案就存在 `inode->addrs[]` 里。没有 inode，`bmap` 根本不知道文件数据在哪。

#### 1. inode 里和 bmap 相关的字段

```c
// kernel/file.h
struct inode {
  uint dev;                 // 设备号
  uint inum;                // inode 编号
  int ref;                  // 引用计数
  struct sleeplock lock;    // 保护下面这些字段
  int valid;                // 是否已从磁盘读入

  short type;               // 文件类型
  short major, minor;       // 设备号（T_DEVICE）
  short nlink;              // 硬链接数
  uint size;                // 文件大小（字节）
  uint addrs[NDIRECT+1];    // 数据块地址数组
};
```

bmap 主要用：

| 字段 | 作用 |
|------|------|
| `ip->addrs[]` | 逻辑块 → 磁盘块的映射表 |
| `ip->dev` | `balloc` 分配新块、`bread` 读间接块时要用 |
| `ip->lock` | 调用者必须持有，保护 `addrs` 的读写 |
| `ip->valid` | 保证 `addrs` 已经从磁盘的 `dinode` 读进来了 |

而 `ip->inum` 用于定位磁盘上的 `dinode`，`ip->size` 用于 `readi/writei` 的边界，`bmap` 本身不直接用它们。

#### 2. inode 是磁盘 dinode 的内存缓存

磁盘上的 inode 长这样：

```c
struct dinode {
  short type;
  short major;
  short minor;
  short nlink;
  uint size;
  uint addrs[NDIRECT+1];   // 12 个直接块 + 1 个间接块指针
};
```

`struct inode` 是它在内存中的副本，额外加了：

- `dev`、`inum`：它是哪个设备上的哪个 inode；
- `ref`：有多少人还在用；
- `lock`：睡眠锁；
- `valid`：是否已经从磁盘加载。

关系：

```
磁盘 dinode                 内存 inode
┌──────────────┐           ┌──────────────┐
│ type/size    │  ilock()  │ type/size    │
│ addrs[13]    │ ────────► │ addrs[13]    │
└──────────────┘           │ dev/inum     │
                           │ lock/ref     │
                           │ valid        │
                           └──────────────┘
                                  │
                                  │ iupdate()
                                  ▼
                             写回 dinode
```

- `ilock(ip)`：如果 `valid==0`，用 `bread` 读 inode 所在磁盘块，把 `dinode` 的字段拷进内存 inode；
- `iupdate(ip)`：把内存 inode 的字段写回磁盘 `dinode`（通过日志）。

所以 `bmap` 操作的是内存里的 inode，不是每次都去读磁盘 inode。

#### 3. bmap 用 inode 做什么

```c
static uint
bmap(struct inode *ip, uint bn)
{
  uint addr, *a;
  struct buf *bp;

  if(bn < NDIRECT){
    if((addr = ip->addrs[bn]) == 0)
      ip->addrs[bn] = addr = balloc(ip->dev);
    return addr;
  }

  bn -= NDIRECT;

  if(bn < NINDIRECT){
    if((addr = ip->addrs[NDIRECT]) == 0)
      ip->addrs[NDIRECT] = addr = balloc(ip->dev);

    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;

    if((addr = a[bn]) == 0){
      a[bn] = addr = balloc(ip->dev);
      log_write(bp);
    }

    brelse(bp);
    return addr;
  }

  panic("bmap: out of range");
}
```

##### ① 直接块：`bn < 12`

```c
addr = ip->addrs[bn];
```

`ip->addrs[0..11]` 直接存 12 个数据块的磁盘块号。

文件前 12 个块（0–11）就在这里查。

如果 `addr == 0`，说明这个逻辑块还没分配，`bmap` 调用：

```c
balloc(ip->dev)
```

从磁盘空闲位图里分配一个块，并把块号写回 `ip->addrs[bn]`。

##### ② 间接块：`bn >= 12`

前 12 个用完，就用 `addrs[12]` 指向一个间接块：

```
ip->addrs[12] ──► 间接块（1024 字节 = 256 个 uint）
                  ┌────┬────┬────┬─────┐
                  │ 33 │ 47 │ 12 │ ... │
                  └────┴────┴────┴─────┘
                   a[0] a[1] a[2]
```

代码：

```c
bp = bread(ip->dev, addr);   // 把间接块读进缓冲区
a = (uint*)bp->data;         // 当成 256 个 uint 的数组
addr = a[bn];                // 第 bn 个数据块的磁盘块号
```

如果 `a[bn] == 0`，同样分配新块，并且：

```c
a[bn] = addr = balloc(ip->dev);
log_write(bp);               // 间接块内容变了，写日志
```

注意：`ip->addrs[12]` 本身如果为 0，也要先分配间接块。

##### ③ 超出范围

```c
panic("bmap: out of range");
```

xv6 文件最大：

```
NDIRECT + NINDIRECT
= 12 + 1024/4
= 12 + 256
= 268 块
= 268 KB
```

超过就 panic。

#### 4. 一个具体例子

假设文件 3000 字节，`BSIZE=1024`，逻辑块 0、1、2：

```
文件逻辑块 0 → ip->addrs[0]  = 33
文件逻辑块 1 → ip->addrs[1]  = 47
文件逻辑块 2 → ip->addrs[2]  = 12
```

`readi` 读 `off=900`：

```
bn = 900 / 1024 = 0
bmap(ip, 0) → ip->addrs[0] → 33
bread(dev, 33)
```

如果文件有 300 个块：

```
块 0..11   → ip->addrs[0..11]
块 12..267 → ip->addrs[12] → 间接块 → a[bn-12]
```

#### 5. bmap 对 inode 的修改，什么时候落到磁盘

bmap 会改两类东西：

1. **直接块指针**：`ip->addrs[bn] = balloc(...)`  
   只改了内存里的 inode，还没有写回磁盘 dinode。

2. **间接块内容**：`a[bn] = balloc(...); log_write(bp);`  
   间接块通过 `log_write` 进入日志，最终会落盘。

内存 inode 的 `addrs` 要等 `iupdate(ip)` 才写回磁盘：

```c
void iupdate(struct inode *ip) {
  bp = bread(ip->dev, IBLOCK(ip->inum, sb));
  dip = (struct dinode*)bp->data + ip->inum % IPB;

  dip->type  = ip->type;
  dip->size  = ip->size;
  memmove(dip->addrs, ip->addrs, sizeof(ip->addrs));

  log_write(bp);
  brelse(bp);
}
```

调用时机通常是：

- `writei()` 修改完文件后；
- `iput()` 最后一个引用释放时；
- `itrunc()` 截断文件时。

所以 bmap 负责“在内存里找到/分配块”，`iupdate` 负责“把新的块地图持久化”。

#### 6. 为什么 bmap 要求 inode 锁

`readi` / `writei` 的注释都写着：

> Caller must hold `ip->lock`.

因为 bmap 会：

- 读 `ip->addrs[]`；
- 写 `ip->addrs[]`；
- 通过 `balloc` 修改空闲位图；
- 修改间接块。

如果多个进程同时读写同一个文件，不加锁会出现：

- 两个进程同时发现 `addrs[bn]==0`，各自 `balloc` 一个块，最后一个覆盖前一个 → 丢块/泄漏；
- 一个进程正在改 `addrs`，另一个进程读到半更新状态。

所以调用链是：

```
sys_read/sys_write
  → fileread/filewrite
    → readi/writei
      → ilock(ip)          ← 先拿 inode 睡眠锁
      → bmap(ip, bn)       ← 安全地查/改 addrs
      → ...
      → iunlock(ip)
```

bmap 本身不再加锁，它假设调用者已经持有。

#### 7. 没有 inode 会怎样

`readi` 拿到的是 `off`，它需要知道：

- 这个文件的第 `off/BSIZE` 个逻辑块在磁盘哪里；
- 文件有多大（边界检查）；
- 是哪个设备（`bread`/`balloc`）。

这些信息全在 inode 里。没有 inode，`readi` 只能拿着一个文件偏移，根本找不到磁盘块。

所以：

> **inode 是文件系统里“文件”这个抽象的核心对象**：它记录文件类型、大小、链接数，以及最重要的——逻辑块到磁盘块的映射表 `addrs[]`。`bmap` 就是操作这张映射表的函数。

#### 一句话

**bmap 里的 inode 提供了三样东西：`addrs[]` 块地图、`dev` 设备号、以及保护这些字段的锁。** bmap 用 `ip->addrs[bn]` 查直接块，用 `ip->addrs[NDIRECT]` 找间接块，缺块时通过 `balloc(ip->dev)` 分配并更新 inode；这些修改先留在内存 inode 里，最后由 `iupdate()` 写回磁盘 `dinode`。

---

## 5. 补充:bmap 的间接块

`readi` 每读一块都要经过 `bmap`：直接块看 `addrs[bn]`，间接块则要多一层 `addrs[12] → 间接块 → a[bn]`。这里把 4.3 里没有完全展开的间接块单独讲清楚。

### 1. 先记住三个常量

```c
#define NDIRECT 12
#define NINDIRECT (BSIZE / sizeof(uint))   // 1024 / 4 = 256
#define MAXFILE (NDIRECT + NINDIRECT)       // 12 + 256 = 268
```

`inode` 里的数组:

```c
uint addrs[NDIRECT + 1];   // 13 个元素
```

```
addrs[0]   ┐
addrs[1]   │
...        ├─ 12 个直接块指针
addrs[11]  ┘

addrs[12]  ── 1 个间接块指针(不是数据块!)
```

所以文件逻辑块号 `bn` 分三种情况:

| 逻辑块号 `bn` | 数据块地址存在哪 | 说明 |
|---|---|---|
| `0 .. 11` | `addrs[bn]` | 直接块 |
| `12 .. 267` | 间接块里的 `a[bn - 12]` | 一级间接 |
| `>= 268` | 没有 | `panic("bmap: out of range")` |

---

### 2. 间接块是什么

当文件超过 12 个块时,`addrs[12]` 指向一个**完整的磁盘块**,这个块不存文件内容,而是存 **256 个磁盘块号**:

```
ip->addrs[12] = 99
        │
        ▼
磁盘块 99(间接块,1024 字节 = 256 个 uint)
┌────────┬────────┬────────┬─────┬─────────┐
│ a[0]   │ a[1]   │ a[2]   │ ... │ a[255]  │
│ = 100  │ = 101  │ = 102  │     │ = 355   │
└────────┴────────┴────────┴─────┴─────────┘
   │        │        │              │
   ▼        ▼        ▼              ▼
 数据块   数据块   数据块         数据块
 100      101      102            355
```

对应关系:

```
文件逻辑块 12  → a[0]   → 磁盘块 100
文件逻辑块 13  → a[1]   → 磁盘块 101
文件逻辑块 14  → a[2]   → 磁盘块 102
...
文件逻辑块 267 → a[255] → 磁盘块 355
```

注意:

> **`addrs[12]` 存的是“间接块”的磁盘块号,不是文件数据;间接块里的每个 `uint` 才是数据块的磁盘块号。**

---

### 3. 逐行解释代码

```c
bn -= NDIRECT;
```

进入这里时,原来的 `bn` 已经 `>= 12`。

减去 12 的目的是:**把“文件逻辑块号”转换成“间接块数组的下标”**。

```
原 bn = 12  → 12 - 12 = 0   → 用 a[0]
原 bn = 13  → 13 - 12 = 1   → 用 a[1]
原 bn = 267 → 267 - 12 = 255 → 用 a[255]
```

如果不减 12,`a[12]` 就会从第 12 项开始,直接错位,前 12 个间接项永远用不到。

---

```c
if(bn < NINDIRECT){
```

`NINDIRECT = 256`。减完之后 `bn` 必须落在 `0 .. 255`:

- `bn == 0`:合法;
- `bn == 255`:合法;
- `bn == 256`:说明原来的逻辑块是 `268`,超出最大文件,走最后的 `panic`。

---

```c
if((addr = ip->addrs[NDIRECT]) == 0)
  ip->addrs[NDIRECT] = addr = balloc(ip->dev);
```

`NDIRECT` 是 12,所以这里操作的是 `ip->addrs[12]`,也就是**间接块指针**。

分两种情况:

**情况 A:间接块已经存在**

```c
addr = ip->addrs[12];   // 比如 99
```

`addr` 就是间接块所在的磁盘块号,直接往下走。

**情况 B:第一次用到间接块**

```c
ip->addrs[12] == 0
```

说明这个文件以前从没超过 12 个块,间接块还没分配。于是:

```c
addr = balloc(ip->dev);       // 从磁盘空闲位图分配一个块,比如 99
ip->addrs[NDIRECT] = addr;    // 记到 inode 的 addrs[12]
```

`balloc` 会:

- 在空闲位图里找一个空闲块;
- 把它标记为已用;
- 把块内容清零;
- 返回块号。

此时 `addrs[12] = 99`,表示“间接块在磁盘块 99”。

---

```c
bp = bread(ip->dev, addr);
```

把**间接块**从磁盘读进缓冲区缓存。

- `ip->dev`:设备号;
- `addr`:间接块的磁盘块号,比如 99;
- `bp`:指向一个加锁的 `struct buf`;
- `bp->data`:这个块的 1024 字节内容。

---

```c
a = (uint*)bp->data;
```

`bp->data` 是 `uchar data[BSIZE]`(1024 字节)。把它强制转换成 `uint*`:

```
1024 字节 / sizeof(uint) = 1024 / 4 = 256 个 uint
```

于是 `a[0] .. a[255]` 就是间接块里的 256 个磁盘块号。

这只是“换一种看法”看同一块内存,没有拷贝。

---

```c
if((addr = a[bn]) == 0){
  a[bn] = addr = balloc(ip->dev);
  log_write(bp);
}
```

读取间接块里下标为 `bn` 的那一项。

- 如果 `a[bn] != 0`:这个逻辑块已经分配过,`addr` 就是数据块的磁盘块号;
- 如果 `a[bn] == 0`:这个逻辑块还没分配,需要现在分配。

如果没分配:

1. `balloc(ip->dev)` 分配一个新的**数据块**,比如磁盘块 100;
2. `a[bn] = 100`:把数据块号写进间接块;
3. `log_write(bp)`:间接块的内容被修改了,必须写日志。

为什么这里要 `log_write`,而直接块不用?

- **直接块**:修改的是 `ip->addrs[bn]`,它在 **inode** 里,等 `iupdate(ip)` 时统一写日志;
- **间接块**:修改的是**另一个磁盘块** `bp->data`,必须单独 `log_write(bp)` 才能保证崩溃一致性。

---

```c
brelse(bp);
return addr;
```

- `brelse(bp)`:释放间接块的缓冲区锁;
- `return addr`:返回**数据块的磁盘块号**。

调用者(`readi` / `writei`)拿到 `addr` 后,会:

```c
bp = bread(ip->dev, bmap(ip, off/BSIZE));
```

再用这个数据块号去读/写真正的文件内容。

---

```c
panic("bmap: out of range");
```

如果减完 12 之后 `bn >= 256`,说明原逻辑块号 `>= 268`,超过 xv6 最大文件:

```
MAXFILE = 12 + 256 = 268 块
268 * 1024 = 274432 字节 = 268 KB
```

此时 `bmap` 直接 panic。

正常情况下不会走到这里,因为:

- `writei` 有检查:

```c
if(off + n > MAXFILE*BSIZE)
  return -1;
```

- `readi` 会把 `n` 截断到 `ip->size`,而 `ip->size <= MAXFILE*BSIZE`。

所以这个 `panic` 是最后一道防线:如果上层没拦住,内核直接报错,而不是越界访问 `a[bn]`。

---

### 4. 用具体地址走一遍

假设:

```
addrs[0..11] 都有值
addrs[12] = 99          ← 间接块在磁盘块 99

间接块 99:
  a[0]   = 100
  a[1]   = 101
  a[2]   = 102
  ...
  a[255] = 355
```

**读文件逻辑块 12**

```
bn = 12
bn -= 12        → bn = 0
bn < 256        → 成立
addr = addrs[12] = 99
bread(dev, 99)  → 读间接块
a = bp->data
addr = a[0] = 100
brelse
return 100
```

`readi` 接着 `bread(dev, 100)`,读到的就是文件第 12 块的内容。

**读文件逻辑块 13**

```
bn = 13
bn -= 12        → bn = 1
a[1] = 101
return 101
```

**读文件逻辑块 267**

```
bn = 267
bn -= 12        → bn = 255
a[255] = 355
return 355
```

**读文件逻辑块 268**

```
bn = 268
bn -= 12        → bn = 256
bn < 256        → 不成立
panic("bmap: out of range")
```

---

### 5. 为什么需要“间接”这一层

如果只有 `addrs[13]`,xv6 文件最大只有 13 块(约 13KB)。

加一个间接块后:

- 间接块本身占 1 个磁盘块;
- 里面能放 256 个块号;
- 文件最大变成 12 + 256 = 268 块(268KB)。

```
inode
 ├─ addrs[0..11]  → 12 个数据块
 └─ addrs[12]     → 间接块
                     ├─ a[0]  → 数据块
                     ├─ a[1]  → 数据块
                     └─ ... 共 256 个
```

这就是“一级间接块”。真实文件系统还会有二级、三级间接(ext2 的 12 直接 + 1 一级 + 1 二级 + 1 三级),xv6 只做了一级。

---

### 6. 几个容易误解的点

1. **`a[bn]` 里的 `bn` 是减过 12 之后的**

   如果原逻辑块是 12,`a[0]`;不是 `a[12]`。

2. **`addrs[12]` 不是数据块**

   它指向“存块号的块”。真正文件数据在 `a[bn]` 指向的块里。

3. **间接块也要从磁盘读**

   `bread(ip->dev, addr)` 读的是间接块,不是文件数据。

4. **`a[bn] == 0` 表示“这个逻辑块还没分配”**

   不是“文件内容为空”。分配后 `a[bn]` 变成具体磁盘块号。

5. **`log_write(bp)` 只保护间接块本身**

   直接块指针的修改在 inode 里,由 `iupdate` 统一写日志。

6. **`brelse(bp)` 之后不能再访问 `a`**

   返回的 `addr` 已经复制到局部变量,所以安全。

7. **`panic` 是越界保护**

   正常情况下 `writei` 的 `MAXFILE*BSIZE` 检查会先拦住;`bmap` 的 `panic` 是兜底。

---

### 一句话

**`bn -= NDIRECT` 把文件逻辑块号变成间接块数组下标;`addrs[12]` 指向间接块,`bread` 读出这 256 个块号,`a[bn]` 取到真正的数据块,缺块就 `balloc` 并 `log_write`;减完仍 `>= 256` 就说明超过 268 块上限,直接 panic。**

---

## 6. 一条线串起来

```
namei("/bin/ls")
  → namex
       → iget(1, 1)                 根目录 inode
       → ilock(root)                从磁盘读 dinode
       → dirlookup(root, "bin")
            → readi(root, &de, off, 16)
                 → bmap(root, off/1024)
                      → root->addrs[bn] → 磁盘块号
                 → bread(dev, 块号)
                 → 拷 16 字节 dirent
            → iget(root->dev, de.inum)
       → iunlockput(root)
       → 重复 "ls"
  → 返回 ls 的 inode
```

- `namex`：路径怎么走；
- `iget`：`(dev, inum)` 怎么变成内存 inode；
- `dirlookup`：目录内容怎么按名字找；
- `readi`：目录/文件内容怎么按偏移读；
- `bmap`：文件偏移怎么变成磁盘块号。

一句话：

> **`namex` 负责“走目录树”，`dirlookup` 负责“在目录内容里按名字找 dirent”，`readi` 负责“按偏移读字节”，`bmap` 负责“把逻辑块翻译成磁盘块”，而它们共同依赖 inode 里的 `dev + addrs[] + size`。**
