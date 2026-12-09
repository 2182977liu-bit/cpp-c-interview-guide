# 8.3 调试与性能分析
> 作者：青松与桑叶
> 本系列教程定位：保姆级、通俗易懂、每一步都可运行、中文原创

## 目录
- [1. 全景：程序错了和程序慢了是两种病](#1-全景程序错了和程序慢了是两种病)
- [2. 开工准备：-g、-O0 与符号表](#2-开工准备-g-o0-与符号表)
- [3. gdb 快速上手：第一个调试会话](#3-gdb-快速上手第一个调试会话)
- [4. gdb 命令速查表](#4-gdb-命令速查表)
- [5. 断点进阶：条件断点与观察点](#5-断点进阶条件断点与观察点)
- [6. 底层原理：ptrace 与 int3](#6-底层原理ptrace-与-int3)
- [7. 多线程调试与死锁定位](#7-多线程调试与死锁定位)
- [8. core dump：崩溃现场怎么保留](#8-core-dump崩溃现场怎么保留)
- [9. 用 gdb 分析 core：还原崩溃现场](#9-用-gdb-分析-core还原崩溃现场)
- [10. 线上调试纪律：attach 之前先想清楚](#10-线上调试纪律attach-之前先想清楚)
- [11. valgrind 快速上手：第一次全身体检](#11-valgrind-快速上手第一次全身体检)
- [12. 泄漏四分类：valgrind 的泄漏判定](#12-泄漏四分类valgrind-的泄漏判定)
- [13. 实验一：一个病人三种工具会诊](#13-实验一一个病人三种工具会诊)
- [14. 底层原理：合成 CPU 与影子内存](#14-底层原理合成-cpu-与影子内存)
- [15. valgrind 与 AddressSanitizer 选型](#15-valgrind-与-addresssanitizer-选型)
- [16. 性能分析全景：on-CPU 与 off-CPU](#16-性能分析全景on-cpu-与-off-cpu)
- [17. perf stat：计数模式与 IPC](#17-perf-stat计数模式与-ipc)
- [18. 实验二：缓存友好性对比](#18-实验二缓存友好性对比)
- [19. perf record 与 report：采样模式](#19-perf-record-与-report采样模式)
- [20. 实验三：抓出 CPU 热点](#20-实验三抓出-cpu-热点)
- [21. 火焰图：三步生成与正确读法](#21-火焰图三步生成与正确读法)
- [22. 调用栈断裂：帧指针、DWARF 与 LBR](#22-调用栈断裂帧指针dwarf-与-lbr)
- [23. 组合拳：症状到工具的速查表](#23-组合拳症状到工具的速查表)
- [24. 踩坑清单](#24-踩坑清单)
- [25. 面试真题](#25-面试真题)
- [26. 参考资料](#26-参考资料)
- [27. 上一节 | 下一节](#27-上一节--下一节)

---

## 1. 全景：程序错了和程序慢了是两种病

前面所有章节都在教你"怎么把程序写对、写好"。这一章解决的是最后两个问题：**程序已经错了，怎么找到错在哪；程序没错但太慢，怎么找到慢在哪**。这是两种完全不同的病，用的药也不一样：

- **正确性问题**：段错误、结果不对、内存泄漏、死锁——程序的行为偏离了预期。
- **性能问题**：CPU 占用高、响应慢、吞吐上不去——程序行为正确，但代价太大。

面试官问"你平时怎么调试"，其实是在看你有没有一张清晰的工具地图。先把这张表记住：

| 工具 | 治什么病 | 工作方式 | 开销 | 一句话定位 |
|------|---------|---------|------|-----------|
| gdb | 崩溃、逻辑错误、死锁 | 暂停程序，逐行检查 | 停住就全停 | 外科手术刀 |
| valgrind | 内存错误、泄漏 | 逐条指令翻译检查 | 慢 10~30 倍 | 全身体检仪 |
| ASan | 内存错误、泄漏 | 编译期插桩 | 慢约 2 倍 | 随身健康监测 |
| perf | CPU 热点、缓存问题 | 定时采样统计 | 约 1%~5% | 心电图 |
| 火焰图 | 热点的可视化 | 把 perf 采样画成图 | 无额外开销 | CT 片子 |

生活类比：gdb 是**把病人按在手术台上开刀看**，valgrind 是**住院做全套检查**，perf 是**戴个手环长期监测心率**。开刀看得最清楚但病人不能动，手环几乎无感但只能看个统计规律。**工具没有高低之分，只有场景之分**。

别以为这是纯软件话题。嵌入式里程序跑飞了靠 core + 交叉 gdb 定位；后端服务 CPU 飙高靠 perf 火焰图找热点；面试官问"你们线上出过什么问题、怎么查的"，这一章就是你的弹药库。

本章环境约定：

1. 所有 C++ 代码用 **C++17** 编译。调试类示例统一 `g++ -std=c++17 -g -O0 -Wall demo.cpp -o demo`；性能类示例用 `-O2 -g`（原因见第 2 节）；多线程示例额外加 `-pthread`。
2. 三个实验都是**单文件、零第三方依赖**，复制保存即可编译。工具本身需要安装：Debian/Ubuntu 用 `sudo apt install gdb valgrind linux-tools-generic`，CentOS/openEuler 用 `sudo yum install gdb valgrind perf`（安装命令会改系统状态，标注**慎用**，按需执行）。
3. 涉及 root 权限、改内核参数、attach 线上进程的命令，一律标注**慎用**；纯查看类命令标注**只读**。
4. 文中 gdb 会话、valgrind 报告、perf 输出均为**示意转录**：地址、PID、具体数值每次运行都不同，但行号、结构、比例关系是确定的，照着对就能看懂。
5. perf 依赖 CPU 的硬件性能计数器（PMU）。部分云主机和容器里拿不到 PMU，文中给出软件事件替代方案，实验照样能做。

## 2. 开工准备：-g、-O0 与符号表

调试工具不是神仙，它需要程序"自报家门"。编译选项决定了工具能看到多少信息：

| 选项 | 作用 | 不加会怎样 |
|------|------|-----------|
| `-g` | 生成 DWARF 调试信息：行号表、变量名、类型、作用域 | gdb 只能看到汇编和地址，valgrind/perf 报告里没有文件名行号 |
| `-O0` | 关闭优化，代码和源码一一对应 | 变量被优化掉、断点行号漂移、单步乱跳 |
| `-O2` | 常规优化，性能分析要用它 | 测出来的热点不是真实上线版本的热点 |
| `-fno-omit-frame-pointer` | 保留帧指针 rbp | perf 的调用栈可能断成一层（见第 22 节） |
| `strip` | 删掉符号表（发布时常用） | 发布版二进制没法直接调试，要另存符号文件 |

三个关键认知，面试常考：

1. **`-g` 不改变生成的机器码**。它只是往 ELF 文件里追加调试段，`-O2 -g` 完全可以共存。所以"带调试信息"和"开优化"不矛盾，矛盾的是"开优化"和"逐行对应源码"。
2. **调试用 `-g -O0`，性能分析用 `-O2 -g`**。用 `-O0` 测性能是经典错误：没开优化的程序慢好几倍，热点分布也和线上完全不同，测了个寂寞。
3. **优化后的程序依然能调试，但体验打折**。`-O2` 下常见三种现象：变量显示 `<optimized out>`（被优化进寄存器或干脆删了）、断点落在"看起来没执行到"的行（指令重排）、单步时执行顺序跳来跳去（内联和循环变换）。这不是 gdb 坏了，是编译器动了代码。

```bash
# 调试版：逐行对应源码，变量都活着
g++ -std=c++17 -g -O0 -Wall crash.cpp -o crash

# 性能版：和上线版本同样的优化等级，但保留符号
g++ -std=c++17 -O2 -g -Wall hotspot.cpp -o hotspot

# 发布时常见的"分离符号"做法（只读了解，不必执行）：
# objcopy --only-keep-debug app app.debug   # 把调试信息单独存一份
# strip app                                  # 发布版瘦身
# gdb 里用 symbol-file app.debug 加载符号
```

**踩坑**：拿到一个 stripped 的线上二进制，gdb 里 `bt` 全是 `??`。别急着放弃——找构建系统要同一次构建的未 strip 版本或 `.debug` 文件，**版本必须严格一致**，差一次编译地址就对不上。

## 3. gdb 快速上手：第一个调试会话

先造一个必崩的程序，再亲手抓一次崩溃。下面这段代码保存为 `crash.cpp`：

```cpp
// crash.cpp —— 一个必崩的程序，用来练 gdb 和 core 分析
#include <cstdio>

struct User {
    int id;
};

// 第三层：真正崩溃的地方
void print_user(const User* u) {
    std::printf("id=%d\n", u->id);   // 第 10 行：u 是空指针，解引用即段错误
}

// 第二层：把"查不到用户"的空指针传了下去
void show(int id) {
    User* u = nullptr;               // 模拟查库失败返回空指针
    (void)id;                        // 避免未使用参数告警
    print_user(u);                   // 第 17 行：调用崩溃函数
}

int main() {
    show(42);
    return 0;
}
```

编译并启动 gdb，完整会话如下（地址是示意，每次运行都不同，看行号和参数就够了）：

```text
$ g++ -std=c++17 -g -O0 -Wall crash.cpp -o crash
$ gdb ./crash
GNU gdb (GDB) ...
(gdb) run
Starting program: /home/you/crash

Program received signal SIGSEGV, Segmentation fault.
0x0000555555555169 in print_user (u=0x0) at crash.cpp:10
10          std::printf("id=%d\n", u->id);
(gdb) bt
#0  0x0000555555555169 in print_user (u=0x0) at crash.cpp:10
#1  0x00005555555551a4 in show (id=42) at crash.cpp:17
#2  0x00005555555551c1 in main () at crash.cpp:21
(gdb) frame 1
#1  0x00005555555551a4 in show (id=42) at crash.cpp:17
17          print_user(u);
(gdb) info locals
u = 0x0
(gdb) p u
$1 = (User *) 0x0
(gdb) p *u
Cannot access memory at address 0x0
(gdb) quit
A debugging session is active.
        Inferior 1 [process 2900] will be killed.
Quit anyway? (y or n) y
```

逐行解读这次会话，这就是崩溃排查的标准四步：

1. `run`：在 gdb 里跑程序，崩溃时 gdb 自动停住，报出**信号名（SIGSEGV）+ 崩溃函数 + 文件行号**。
2. `bt`（backtrace）：打印调用栈，从崩溃点一路回溯到 main。三层调用一目了然：main → show → print_user。
3. `frame 1`：切换到上一层栈帧（show 函数），`info locals` 看局部变量——`u = 0x0`，空指针的来源找到了。
4. `p`（print）：打印表达式。`p *u` 报"无法访问地址 0x0"，坐实了空指针解引用。

**结论**：show 函数里"查库失败"返回了空指针却没检查，直接传给了 print_user。修复方向要么在 show 里判空，要么在 print_user 入口防御。整个过程不到一分钟——这就是 gdb 的价值：**崩溃不可怕，可怕的是没有现场**。

gdb 的三种启动方式，对应三种场景：

| 启动方式 | 场景 | 说明 |
|---------|------|------|
| `gdb ./prog` | 本地复现 | 最常用，`run` 开始 |
| `gdb -p PID` | 进程还活着但行为异常 | attach 上去，**会暂停整个进程**，线上慎用 |
| `gdb ./prog core` | 进程已经崩了 | 事后分析 core 文件，不影响任何活进程 |

## 4. gdb 命令速查表

gdb 命令几乎都有单字母缩写。按用途分四组，先混个脸熟，用到再查：

**运行控制**

| 命令 | 缩写 | 作用 |
|------|------|------|
| `run` | `r` | 从头运行程序（可带参数：`r arg1 arg2`） |
| `start` | — | 运行并停在 main 第一行，适合"还没想好断哪" |
| `continue` | `c` | 继续运行直到下一个断点/信号 |
| `next` | `n` | 单步，**遇到函数调用不进去**（一步跨过） |
| `step` | `s` | 单步，**遇到函数调用跟进去** |
| `finish` | — | 执行完当前函数，停在返回处 |
| `until` | `u` | 执行到指定行，常用来快速跳出循环 |

**断点管理**

| 命令 | 作用 |
|------|------|
| `break 函数名` / `break 文件:行号` | 下断点 |
| `tbreak 位置` | 临时断点，命中一次后自动删除 |
| `break 位置 if 条件` | 条件断点 |
| `watch 表达式` | 观察点：表达式**被写**时停下 |
| `info breakpoints` | 查看所有断点及编号 |
| `delete 编号` / `disable 编号` / `enable 编号` | 删除 / 暂时停用 / 恢复 |
| `ignore 编号 次数` | 前 N 次命中不停，第 N+1 次才停 |
| `condition 编号 新条件` | 修改已有断点的条件 |

**查看数据**

| 命令 | 作用 |
|------|------|
| `print 表达式`（`p`） | 打印变量/表达式，支持 `p *arr@10` 看数组前 10 个元素 |
| `display 表达式` | 每次停下自动打印，`undisplay 编号` 取消 |
| `info locals` / `info args` | 当前帧的局部变量 / 参数 |
| `bt` / `bt full` | 调用栈 / 调用栈+每帧局部变量 |
| `frame N` / `up` / `down` | 切换栈帧 |
| `list`（`l`） | 显示当前位置附近的源码 |
| `x/16xb 地址` | 按字节查看内存（16 个、十六进制、字节单位） |

**多线程与进程**

| 命令 | 作用 |
|------|------|
| `info threads` | 列出所有线程（gdb 编号、系统 LWP、停在哪个函数） |
| `thread N` | 切换到 N 号线程 |
| `thread apply all bt` | **让每个线程都打印调用栈**，查死锁神器 |
| `set scheduler-locking on` | 单步时只让当前线程跑，其他线程冻结 |
| `attach PID` / `detach` | 附加到活进程 / 放手让它继续跑 |
| `gcore` | 给当前停住的进程生成 core 文件，不杀进程 |

两个新手最容易混淆的点：

- **next 和 step**：next 把函数调用当一行跨过去，step 钻进函数内部。想看库函数内部就 step，只想走自己代码就 next。
- **delete 的编号不是行号**：`delete 2` 删的是 2 号断点（`info breakpoints` 里那个编号），不是第 2 行的断点。

## 5. 断点进阶：条件断点与观察点

普通断点解决"停在哪"，进阶断点解决"什么时候停"。造一个循环程序 `loop.cpp`：

```cpp
// loop.cpp —— 练条件断点与观察点
#include <cstdio>

int main() {
    int sum = 0;
    for (int i = 0; i < 1000; ++i) {
        sum += i;                    // 第 7 行：想抓 sum 第一次超过 100 的瞬间
    }
    std::printf("sum=%d\n", sum);
    return 0;
}
```

**场景一：循环一千次，只有某一次出错**。逐次按 continue 会按到手断，条件断点一步到位：

```text
$ g++ -std=c++17 -g -O0 -Wall loop.cpp -o loop
$ gdb ./loop
(gdb) break loop.cpp:7 if sum > 100
Breakpoint 1 at 0x...: file loop.cpp, line 7.
(gdb) run
Breakpoint 1, main () at loop.cpp:7
7               sum += i;
(gdb) p i
$1 = 15
(gdb) p sum
$2 = 105
```

注意断点停在第 7 行**即将执行**的时刻：此时 sum=105 是上一轮加完 14 的结果（0+1+…+14=105），i 已经是 15。条件断点让你直接跳到"案发现场"，前面 15 轮循环一秒跳过。

**场景二：变量不知道被谁改坏了**。这是 C/C++ 最阴间的 bug——某个结构体字段莫名其妙变了值。观察点（watchpoint）专治这个：

```text
(gdb) start
Temporary breakpoint 1, main () at loop.cpp:5
5           int sum = 0;
(gdb) watch sum
Hardware watchpoint 2: sum
(gdb) continue
Hardware watchpoint 2: sum

Old value = 0
New value = 1
main () at loop.cpp:7
```

`watch sum` 之后，**每次 sum 被写入且值变化**，程序就停下，并告诉你旧值、新值、改它的那行代码。三兄弟的区别：

| 命令 | 触发时机 |
|------|---------|
| `watch expr` | 被**写**时停 |
| `rwatch expr` | 被**读**时停 |
| `awatch expr` | 被**读或写**时都停 |

**底层原理**：x86 CPU 提供 4 个调试寄存器（DR0~DR3），可以登记"监控某个地址的读/写"，由硬件在访问发生时触发异常——这就是输出里 `Hardware watchpoint` 的含义，几乎不拖慢程序。但硬件槽位只有 4 个，监控大范围内存（比如 `watch 整个数组`）时 gdb 退化为**软件观察点**：每执行一条指令就单步检查一次，能慢上千倍。所以观察点要**盯小不盯大**：监控一个 4 字节字段很快，监控 1MB 缓冲区会慢到怀疑人生。

再补两个冷门但好用的：

- `tbreak 位置`：临时断点，命中一次自动消失，适合"只想看第一次进入"。
- `catch throw`：在 C++ 异常**抛出的瞬间**停下（而不是 catch 处），查"异常从哪来的"特别好用；`catch syscall write` 还能拦系统调用。

## 6. 底层原理：ptrace 与 int3

面试官最爱追问："gdb 凭什么能停住别的进程？断点是怎么实现的？"答案分两层：**ptrace 系统调用**和 **int3 指令**。

**第一层：ptrace——内核授权的"提线木偶"机制**

Linux 的 `ptrace(2)` 允许一个进程（tracer，追踪者）观察和控制另一个进程（tracee，被追踪者）：读它的内存、读改它的寄存器、让它单步、拦截它的信号。gdb 就是 tracer，你的程序就是 tracee。关键机制：

1. **建立追踪关系有两条路**：gdb 启动程序时，fork 出子进程，子进程先调 `ptrace(PTRACE_TRACEME)` 声明"我愿意被父进程追踪"，再 exec 目标程序；gdb attach 活进程时，用 `PTRACE_ATTACH`（或更现代的 `PTRACE_SEIZE`）直接挂上去。
2. **tracee 每收到一个信号都会先停下**，tracer 通过 `waitpid` 得知停因，趁停住的间隙检查/修改现场，然后 `PTRACE_CONT` 放行。你在 gdb 里看到的每次"停住"，本质都是一次信号停 + waitpid。
3. **读写内存靠 PEEK/POKE**：`PTRACE_PEEKTEXT` 读一个字，`PTRACE_POKETEXT` 写一个字；寄存器靠 `PTRACE_GETREGS`/`PTRACE_SETREGS`。gdb 的 `p`、`set var` 底层就是这些操作。
4. **追踪是按线程的**：多线程进程里每个线程要单独 attach。这解释了为什么 gdb attach 多线程程序时要逐个挂线程。

顺带一提：`strace` 也是 ptrace 实现的（拦截每次系统调用进出），所以 strace 会把程序拖慢很多——同一个机制，不同的用法。

**第二层：int3——断点就是一条"陷阱指令"**

x86 有一条特殊指令 `int3`，机器码只有一个字节 `0xCC`，执行它就触发 SIGTRAP 异常。gdb 下断点的完整流程：

```text
① 你在 foo 函数第 3 行下断点
② gdb 通过 ptrace 把该行第一条指令的首字节读出保存，改写成 0xCC
③ 程序跑到这里 → 执行 int3 → 内核发 SIGTRAP → tracee 停住
④ gdb 收到停因，把 0xCC 恢复成原指令，把 PC 回退一格
⑤ 你按 continue：gdb 先单步执行原指令，再重新埋回 0xCC，放行
```

所以断点**不需要修改源码、不需要重新编译**，它改的是内存里的机器码。这也解释了几个现象：

- 断点下在"空行/注释行"会漂移：gdb 只能埋在有指令的地址上，会自动挪到最近的有代码行。
- 代码段通常是只读的？ptrace 有内核特权，可以绕过页保护写 tracee 的内存。
- **反调试**：程序自己先调 `ptrace(PTRACE_TRACEME)` 占坑，调试器再 attach 就会失败（一个 tracee 只能有一个 tracer）。很多加固壳用这招防逆向。

**权限边界**：attach 不是想挂就挂。除了同用户/ root 的基本要求，Ubuntu 等发行版默认开启 Yama 限制（`/proc/sys/kernel/yama/ptrace_scope` 为 1），只允许追踪自己的子孙进程。attach 一个无亲缘关系的进程需要 root，或临时把该值改为 0（**慎用**，改的是系统安全策略，查完记得改回去）。

## 7. 多线程调试与死锁定位

多线程 bug 的难点是"现场稍纵即逝"。gdb 的多线程工具就三招：**看线程、切线程、冻结线程**。

先造一个经典死锁程序 `deadlock.cpp`（**注意：运行后必然卡死，这是故意的**）：

```cpp
// deadlock.cpp —— 交叉加锁造成死锁，演示 gdb 定位手法
// 注意：本程序运行后必然卡死，练完用 kill 结束它
#include <cstdio>
#include <mutex>
#include <thread>
#include <chrono>

std::mutex m1, m2;                       // 两把全局锁

void worker_a() {
    std::lock_guard<std::mutex> g1(m1);  // A 先拿 m1
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
    std::lock_guard<std::mutex> g2(m2);  // 第 13 行：再等 m2，永远等不到
    std::printf("A done\n");
}

void worker_b() {
    std::lock_guard<std::mutex> g2(m2);  // B 先拿 m2
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
    std::lock_guard<std::mutex> g1(m1);  // 第 20 行：再等 m1，永远等不到
    std::printf("B done\n");
}

int main() {
    std::thread ta(worker_a);
    std::thread tb(worker_b);
    ta.join();                           // 第 27 行：主线程卡在等 A
    tb.join();
    return 0;
}
```

编译运行，程序卡住。另开一个终端，attach 上去（本地自己起的进程，不涉及线上）：

```text
$ g++ -std=c++17 -g -O0 -Wall -pthread deadlock.cpp -o deadlock
$ ./deadlock &
$ gdb -p $(pidof deadlock)
(gdb) info threads
  Id   Target Id                          Frame
* 1    Thread ... (LWP 3000) "deadlock"   __futex_abstimed_wait_common ...
  2    Thread ... (LWP 3001) "deadlock"   __lll_lock_wait () ...
  3    Thread ... (LWP 3002) "deadlock"   __lll_lock_wait () ...
(gdb) thread apply all bt
```

（若 attach 提示 `Operation not permitted`，是第 6 节的 Yama 限制在起作用：shell 后台起的进程和 gdb 是兄弟关系，不算子孙进程。改用 `sudo gdb -p PID`，或干脆 `gdb ./deadlock` 里 `run` 起来后按 Ctrl+C 中断，效果相同。）

`thread apply all bt` 的输出（省略标准库内部帧，函数名随 glibc 版本略有差异）：

```text
Thread 3 (Thread ... (LWP 3002) "deadlock"):
#0  __lll_lock_wait () ...
#1  pthread_mutex_lock@@GLIBC_2.2.5 () ...
#2  std::mutex::lock() ()
#3  std::lock_guard<std::mutex>::lock_guard(std::mutex&) ()
#4  worker_b () at deadlock.cpp:20
...（线程启动框架帧省略）

Thread 2 (Thread ... (LWP 3001) "deadlock"):
#0  __lll_lock_wait () ...
#1  pthread_mutex_lock@@GLIBC_2.2.5 () ...
#2  std::mutex::lock() ()
#3  std::lock_guard<std::mutex>::lock_guard(std::mutex&) ()
#4  worker_a () at deadlock.cpp:13
...

Thread 1 (Thread ... (LWP 3000) "deadlock"):
#0  __futex_abstimed_wait_common ...（不同 glibc 版本名字不同）
#1  pthread_join () ...
...
#4  main () at deadlock.cpp:27
```

**读图三步**：

1. 两个工作线程都停在 `__lll_lock_wait` / `pthread_mutex_lock` 这类**等锁函数**里——不是死循环，是在等锁。
2. 一个卡在 deadlock.cpp:13（A 等 m2），一个卡在 :20（B 等 m1）——**交叉等待**，死锁实锤。
3. 主线程停在 pthread_join，是被连带卡住的，不是根因。

进阶技巧：glibc 的互斥锁结构里记录着持有者的线程 ID（`__data.__owner` 字段，值为 LWP）。用 `p m1` 展开内部结构找到它，和 `info threads` 里的 LWP 对照，就能直接说出"m1 被 3001 号线程持有"。字段路径随 glibc 版本有差异，思路不变。

**修复**：两个线程用同一顺序加锁，或者直接用 C++17 的 `std::scoped_lock g(m1, m2);` 一次拿两把锁（内部有死锁避免算法）。这在 5.4 节讲过，这里是它的实战验收。

最后补一个单步技巧：默认单步时**所有线程一起跑**，你 step 一行，别的线程可能已经改了共享变量。`set scheduler-locking on` 可以冻结其他线程，只让当前线程动，排查数据竞争时非常有用（`step` 模式则只在单步时冻结，continue 时放开）。

## 8. core dump：崩溃现场怎么保留

本地能复现的崩溃好办，gdb 直接 run。但线上崩溃往往是"一个月一次、复现不了"——这时需要程序在崩溃瞬间**自动把内存快照存下来**，这就是 core dump（核心转储）。

core 文件是进程崩溃时的完整内存镜像：堆、栈、寄存器、加载的共享库列表都在里面。拿它配合**同一次构建的二进制**，就能在 gdb 里还原崩溃现场，等于把案发现场搬回了实验室。

**开启 core 的三步**：

```bash
# ① 解除大小限制（默认很多发行版是 0，即不生成）
ulimit -c unlimited          # 只对当前 shell 及其子进程有效

# ② 查看 core 的命名/去向（只读）
cat /proc/sys/kernel/core_pattern

# ③ 跑程序，崩溃后按 core_pattern 的指引找文件
./crash
```

`core_pattern` 决定 core 去哪，两种形态：

| core_pattern 内容 | 含义 | core 在哪 |
|------------------|------|----------|
| `core` 或 `core.%p` | 传统模式：写到崩溃进程的当前目录 | 进程 cwd 下的 core 文件 |
| `\|/usr/lib/systemd/systemd-coredump %P %u %g %s %t %c %e` | 管道模式：交给收集程序处理 | systemd 收走，用 `coredumpctl` 取 |

模板里的 `%` 占位符：`%e` 程序名、`%p` PID、`%s` 导致崩溃的信号号、`%t` 时间戳。比如设成 `/var/coredump/core-%e-%p-%t`（**慎用**：需要 root，且目录要先建好），core 就会带名字带时间地集中存放，不再散落在各进程的工作目录。

**systemd 系统（Ubuntu/CentOS 8+ 等）默认走管道模式**，这就是"明明 ulimit 开了却找不到 core 文件"的头号原因——文件根本不在当前目录，被 systemd-coredump 收进了 `/var/lib/systemd/coredump/`。取用方法：

```bash
coredumpctl list             # 只读：列出收集到的崩溃记录
coredumpctl info 3000        # 只读：看某条记录的详情（含崩溃栈摘要）
coredumpctl gdb 3000         # 直接调 gdb 加载该 core
coredumpctl dump 3000 -o core.3000   # 导出成文件
```

**崩了却没有 core？按这张表排查**（来自 core(5) 手册的常见情形）：

| 原因 | 检查方法 |
|------|---------|
| `ulimit -c` 为 0 | `ulimit -c`（只读） |
| core_pattern 是管道，被收集程序收走 | `cat /proc/sys/kernel/core_pattern`，用 coredumpctl 找 |
| 目标目录不可写 / 磁盘满 / 配额用尽 | `df -h`、目录权限 |
| 二进制本身没有读权限 | 安全机制：不可读的程序不产生可读的 core |
| setuid 程序 | 默认不 dump，受 `suid_dumpable` 控制 |
| 容器里 | core_pattern 继承宿主机，管道程序在容器内不存在，core 悄悄丢失 |

容器那条特别阴：容器和宿主机共享内核，`core_pattern` 是宿主机的管道配置，但管道指向的程序在容器的文件系统里找不到，core 就无声无息地没了。容器内调试要么在宿主机收 core，要么把 pattern 临时改成普通文件路径（**慎用**，影响全机）。

## 9. 用 gdb 分析 core：还原崩溃现场

拿到 core 后，分析是**完全离线**的，不碰任何活进程。用第 3 节的 crash 程序演示：

```text
$ ulimit -c unlimited
$ ./crash
Segmentation fault (core dumped)
$ gdb ./crash core
(gdb) bt
#0  0x0000555555555169 in print_user (u=0x0) at crash.cpp:10
#1  0x00005555555551a4 in show (id=42) at crash.cpp:17
#2  0x00005555555551c1 in main () at crash.cpp:21
(gdb) bt full
#0  ... in print_user (u=0x0) at crash.cpp:10
No locals.
#1  ... in show (id=42) at crash.cpp:17
        u = 0x0
#2  ... in main () at crash.cpp:21
No locals.
(gdb) frame 1
(gdb) info locals
u = 0x0
```

和活体调试几乎一样的体验：`bt` 看栈、`frame` 切帧、`info locals` 看变量、`p` 打印——因为 core 里就是崩溃瞬间的完整内存。几个 core 专属要点：

1. **不能 run/continue**：进程已经死了，core 是照片不是活人，只能看不能动。
2. **二进制必须和崩溃时完全一致**：重新编译一次，地址布局就可能变，栈会对不上。线上服务要保留每次发布的带符号二进制（或分离的 .debug 文件）。
3. **共享库也要对得上**：core 里只有库的映射信息，gdb 要加载崩溃时同版本的 libc/libstdc++ 才能解析库内帧。跨机器分析时用 `set sysroot /path/to/libs` 指向拷来的库目录。
4. `bt full` 一次打印所有帧的局部变量，信息量最大，崩溃分析第一条命令建议就是它。

**嵌入式场景**：ARM 板子上崩的 core，拿回 x86 主机用交叉 gdb 分析：`gdb-multiarch ./app core`，再 `set sysroot` 指向板子的根文件系统副本（里面有同版本的 .so）。思路完全一样，只是换了架构的"翻译官"。

**活进程也能主动拍快照**：进程没崩但行为诡异（比如内存涨得离谱），可以用 `gcore PID`（**慎用**：会短暂暂停进程）生成 core，事后慢慢分析堆里到底存了什么。这比长时间 attach 着 gdb 对线上友好得多——停一下拍张照就放手。

## 10. 线上调试纪律：attach 之前先想清楚

gdb 很强，但它是**侵入式**工具。线上使用有几条铁律，面试聊"线上排障"时说出来非常加分：

1. **attach 会停住整个进程的所有线程**。你停下来思考的几十秒里，服务不处理任何请求，上游全部超时。正确姿势：先把实例从负载均衡摘掉，再 attach；或者用 `gcore` 拍快照秒级放手。
2. **断点慎下在热点路径**。就算只停一个线程，条件断点的条件求值、观察点的检查都有开销；软件观察点更是灾难。
3. **detach 前确认进程状态**。`detach` 后进程继续跑；直接 `quit` 时 gdb 会问你要不要杀掉被调试进程——手滑选 yes 就是生产事故。
4. **优先选非侵入手段**。日志、监控指标、perf 采样（第 16 节起）都不停进程；core 分析完全离线。侵入程度排序：`perf 采样 < gcore 快照 < attach 单步 < 下断点长跑`。
5. **权限最小化**。需要 root 才能 attach 时，用完即退；不要为了调试长期放开 ptrace_scope。

一句话总结：**线上先 perf 后 gdb，能拍照不动刀**。

## 11. valgrind 快速上手：第一次全身体检

gdb 抓的是"已经发作"的病：崩溃、卡死。但 C/C++ 还有一大类**潜伏期**疾病：越界写了但没崩、内存漏了但还没 OOM、读了未初始化值但结果碰巧对。这些 bug 靠 gdb 很难抓——程序根本不给你停下来的机会。

valgrind 的 memcheck 工具就是为潜伏期疾病设计的：**程序每读写一次内存，它都检查一遍合法性**，错误在发生的当下就报告，而不是等它日后发作。

先造一个泄漏程序 `leak.cpp`：

```cpp
// leak.cpp —— 演示 valgrind 的泄漏分类（示例数字按 64 位 Linux）
// 程序本身不打印任何东西，"输出"全在 valgrind 的报告里

struct Node {
    int value;
    Node* next;
};

Node* g_cache = nullptr;             // 全局指针：退出时仍指向块 → still reachable

int main() {
    // ① definitely lost：指针被覆盖，第一块内存再也找不回来
    int* orphan = new int(1);
    orphan = new int(2);             // 唯一指针指向了新块，旧块失联
    delete orphan;                   // 新块正常释放

    // ② 链表头丢了：头节点 definitely lost，后续节点 indirectly lost
    Node* head = new Node{1, nullptr};
    head->next = new Node{2, nullptr};
    head = nullptr;                  // 整条链表失联

    // ③ possibly lost：只剩指向块中间的指针，valgrind 不敢断言
    char* buf = new char[64];
    buf += 8;                        // 起始地址丢了，只剩内部指针

    // ④ still reachable：退出时全局指针还指着它
    g_cache = new Node{3, nullptr};

    return 0;
}
```

编译（加 `-g` 让报告带行号；建议 `-O0` 或 `-O1`，`-O2` 可能把分配优化掉）并体检：

```bash
g++ -std=c++17 -g -O0 -Wall leak.cpp -o leak
valgrind --leak-check=full --show-leak-kinds=all ./leak
```

输出很长，先看最后两段（PID 是示意）：

```text
==3125== HEAP SUMMARY:
==3125==     in use at exit: 116 bytes in 5 blocks
==3125==   total heap usage: 6 allocs, 1 frees, 120 bytes allocated
==3125==
==3125== LEAK SUMMARY:
==3125==    definitely lost: 20 bytes in 2 blocks
==3125==    indirectly lost: 16 bytes in 1 blocks
==3125==      possibly lost: 64 bytes in 1 blocks
==3125==    still reachable: 16 bytes in 1 blocks
==3125==         suppressed: 0 bytes in 0 blocks
==3125==
==3125== ERROR SUMMARY: 3 errors from 3 contexts (suppressed: 0 from 0)
```

程序正常退出（return 0），**表面上没有任何问题**——但 valgrind 告诉你：退出时还有 116 字节没释放，其中 20 字节是铁定的泄漏。这就是体检的意义：**没症状不等于没病**。

几个数字的来历（64 位 Linux，int 4 字节，Node 含指针共 16 字节）：

- definitely lost 20 = 被覆盖的 int（4）+ 失联的链表头 Node（16）
- indirectly lost 16 = 链表第二个节点，它本身没丢指针，但唯一指向它的头节点丢了
- possibly lost 64 = 那个只剩内部指针的 char[64]
- still reachable 16 = 全局 g_cache 还指着的 Node

注意 `total heap usage`：6 次分配只有 1 次释放，剩下的 5 块里 4 块是泄漏或疑似泄漏，1 块是 still reachable 的全局缓存。**看泄漏要按分类看，不能只盯 alloc/free 差值**。真实程序里 printf 等库函数还会分配自己的缓冲（计入 still reachable，属正常现象），所以更要按分类判断，而不是见"没释放"就慌。

## 12. 泄漏四分类：valgrind 的泄漏判定

valgrind 判定泄漏的思路很朴素：程序退出时，扫描所有还活着的指针（寄存器、栈、全局区），看每个未释放的堆块**还能不能被找到**。按"找得到的程度"分四类：

| 分类 | 判定 | 人话 | 要不要修 |
|------|------|------|---------|
| definitely lost | 没有任何指针指向块 | 钥匙丢了，房间永远进不去 | **必须修** |
| indirectly lost | 指向它的指针在另一个 lost 块里 | 钥匙锁在了另一个丢了钥匙的房间 | 修好头节点就连带解决 |
| possibly lost | 只剩指向块**中间**的指针 | 不确定是钥匙还是巧合 | 人工确认 |
| still reachable | 退出时仍有指针指向块起始 | 钥匙还在手里，只是没来得及还房 | 看情况 |

逐个展开：

1. **definitely lost**：唯一指针被覆盖或销毁，块彻底失联。leak.cpp 的 ① 和 ② 的头节点。这是最标准的泄漏，CI 里应该零容忍。
2. **indirectly lost**：块本身有指针指着，但那些指针存在"已经失联的块"里。链表丢头节点，后续节点全部间接丢失。**修复时只找 definitely lost 的根**，indirectly 会跟着消失，别一个一个节点去追。
3. **possibly lost**：只找到指向块中间的指针（interior pointer）。可能是程序员把指针挪进了块内部（真泄漏），也可能那个值根本不是指针（巧合），还可能是合法用法——比如 `std::string` 的内部实现、`new[]` 对象数组的 cookie 都会产生内部指针。所以 valgrind 只说"可能"，需要人工判断。
4. **still reachable**：退出时指针还在（典型如全局单例、库的内部缓存）。严格说这也是"没释放"，但程序马上退出、操作系统会回收全部内存，所以**通常不算 bug**。长驻服务里如果这类块随时间无限增长，那才是问题。

常用选项速查：

| 选项 | 作用 |
|------|------|
| `--leak-check=full` | 逐条列出泄漏的分配栈（默认 summary 只给总数） |
| `--show-leak-kinds=all` | 四类全显示（默认只显示 definite,possible） |
| `--errors-for-leak-kinds=definite` | 只把 definite 计为错误，配合 CI |
| `--error-exitcode=99` | 发现错误时进程返回 99，CI 脚本据此判失败 |
| `--track-origins=yes` | 追查未初始化值的来源（更慢，但能定位到分配点） |
| `--log-file=vg.log` | 报告写文件，方便归档比对 |

**踩坑**：把 still reachable 当泄漏去"修"，给全局单例加退出释放逻辑，反而可能引入析构顺序问题。正确的优先级：**definitely > indirectly（随根修复）> possibly（人工确认）> still reachable（长驻服务才关注增长趋势）**。

## 13. 实验一：一个病人三种工具会诊

现在把四种典型内存错误集齐在一个程序里，分别用 valgrind、ASan、gdb 会诊，体会三种工具的视角差异。保存为 `memerr.cpp`（**反例集合，只用于工具实验，别学写法**）：

```cpp
// memerr.cpp —— 集齐四种内存错误的"病人"，只用于工具实验
#include <cstdio>

int main() {
    // 错误一：堆越界写。申请 10 个 int，合法下标 0~9，却写第 11 个
    int* a = new int[10];
    a[10] = 42;                      // 第 7 行：越界写

    // 错误二：读未初始化内存，还拿它做分支判断
    int* p = new int;                // 没有初始化，*p 是垃圾值
    if (*p > 0) {                    // 第 11 行：条件依赖未初始化值
        std::printf("positive\n");
    }

    // 错误三：释放后使用（use-after-free）
    delete p;                        // 内存已归还
    *p = 7;                          // 第 17 行：往已释放的内存里写

    // 错误四：new[] 配 delete，分配/释放不匹配
    delete a;                        // 第 20 行：应该用 delete[]

    return 0;
}
```

**先直接跑一次**：`g++ -std=c++17 -g -O0 -Wall memerr.cpp -o memerr && ./memerr`。大概率什么都不报、正常退出，偶尔崩一次——四种错误全是未定义行为，**"没崩"只是运气好**，这正是内存 bug 难查的原因。

**会诊一：valgrind（全身体检，四个错误全报）**

```bash
valgrind --leak-check=full --track-origins=yes ./memerr
```

报告摘录（地址省略，行号确定）：

```text
==3200== Invalid write of size 4
==3200==    at 0x...: main (memerr.cpp:7)
==3200==  Address 0x... is 0 bytes after a block of size 40 alloc'd
==3200==    at 0x...: operator new[](unsigned long) ...
==3200==    by 0x...: main (memerr.cpp:6)
...
==3200== Conditional jump or move depends on uninitialised value(s)
==3200==    at 0x...: main (memerr.cpp:11)
==3200==  Uninitialised value was created by a heap allocation
==3200==    at 0x...: operator new(unsigned long) ...
==3200==    by 0x...: main (memerr.cpp:10)
...
==3200== Invalid write of size 4
==3200==    at 0x...: main (memerr.cpp:17)
==3200==  Address 0x... is 0 bytes inside a block of size 4 free'd
==3200==    at 0x...: operator delete(void*) ...
==3200==    by 0x...: main (memerr.cpp:16)
...
==3200== Mismatched free() / delete / delete []
==3200==    at 0x...: operator delete(void*) ...
==3200==    by 0x...: main (memerr.cpp:20)
==3200==  Address 0x... is 0 bytes inside a block of size 40 alloc'd
==3200==    at 0x...: operator new[](unsigned long) ...
```

四份诊断书，每份都带**错误类型 + 出错行 + 地址身份 + 分配/释放栈**：

| 报告关键词 | 对应错误 | 地址描述的含义 |
|-----------|---------|---------------|
| Invalid write of size 4 | 越界写（第 7 行） | "0 bytes after a block of size 40"：紧挨着 40 字节块的右边界外 |
| Conditional jump ... uninitialised | 未初始化分支（第 11 行） | --track-origins 追到第 10 行的 new |
| Invalid write ... free'd | 释放后写（第 17 行） | "inside a block ... free'd"：块已在第 16 行释放 |
| Mismatched free/delete/delete[] | 配对错误（第 20 行） | new[] 的块用了 delete |

读 valgrind 报告的口诀：**先看错误类型，再看 at 的行号，最后看 Address 那句"地址身份"**——它会告诉你这块内存是谁分配的、什么时候释放的、你越过了边界几个字节。

**会诊二：ASan（随身监测，第一现场就拉闸）**

```bash
g++ -std=c++17 -g -O1 -fsanitize=address -fno-omit-frame-pointer memerr.cpp -o memerr_asan
./memerr_asan
```

ASan 在**第一个错误（第 7 行越界写）处直接终止程序**，输出 `heap-buffer-overflow` 报告：WRITE of size 4、出错栈、分配栈、影子内存图。后面三个错误没机会执行——这是和 valgrind 最大的行为差异：**ASan 默认首错即停（fail-fast），valgrind 默认带病继续跑、一次报全**。想一次体检看全部问题用 valgrind，想开发时第一时间拦住错误用 ASan。

**会诊三：gdb（外科视角）**

直接跑 memerr 多数时候不崩，gdb 没有停下来的机会——**这正是 gdb 的盲区：不发作的内存错误它看不见**。把错误一改成越界写一大片（比如循环写 a[10] 到 a[100000]）踩坏分配器元数据，程序才可能崩，gdb 才能在崩溃点停下。但那时现场已经被破坏，栈可能都是乱的。**结论：内存错误交给 valgrind/ASan，gdb 负责崩溃和逻辑问题**，分工明确。

## 14. 底层原理：合成 CPU 与影子内存

面试官追问"valgrind 为什么能抓到没崩的越界？为什么那么慢？"，用这一节回答。

**动态二进制翻译**：valgrind 不是让程序直接跑在真 CPU 上。它把程序的机器码逐段翻译成中间表示，在每条访存指令前后**插入检查代码**，再翻译回机器码，跑在一个"合成 CPU"上。程序每读写一次内存，都要先过一遍检查——这就是慢 10~30 倍的根源，也是它能看到一切访存的原因。

**两套影子状态**：

1. **A 位（Addressable，可寻址性）**：记录每个字节"当前是否允许访问"。malloc/new 时把块标记为可访问，free/delete 时标记为不可访问，块两侧还画上**红区（redzone）**——永远不可访问的隔离带。越界写踩到红区、写已释放块踩到"不可访问"标记，当场报 Invalid write，**不需要等段错误**。
2. **V 位（Valid，值有效性）**：记录每个 bit"是否有确定的值"。未初始化的内存 V 位为"未定义"，且会**随运算传播**：垃圾值加 1 还是垃圾值。只有当未定义值被用于**危险操作**（分支判断、系统调用参数、解引用地址）时才报错——单纯复制未初始化内存不报，因为还没造成实际危害。

**malloc/free 拦截**：valgrind 把 libc 的分配函数替换成自己的包装，记录每块的分配栈、大小、红区，退出时做第 12 节的指针扫描。这也解释了它的盲区：

| 盲区 | 原因 |
|------|------|
| 栈数组越界、全局数组越界 | 这些内存不经 malloc，没有红区登记（ASan 能查） |
| 自定义内存池/分配器 | 池子内部怎么切分，valgrind 看不见 |
| 某些 SIMD 字符串指令 | 按 16 字节整块读可能"越界读"到红区，历史上有误报，可用 suppression 屏蔽 |

**和 gdb 的本质区别**：gdb 是"停下来看"，valgrind 是"每条指令都陪着跑"。前者零额外开销但只能看停住的瞬间，后者全程覆盖但代价高昂。所以 valgrind 适合**测试环境跑用例**，不适合线上常驻。

## 15. valgrind 与 AddressSanitizer 选型

ASan（AddressSanitizer）是 GCC/Clang 内置的内存检查器，思路完全不同：**编译期插桩**——编译器在每条访存指令前插入检查代码，并用 1/8 大小的影子内存记录可访问性，释放的块先进"隔离区"延迟复用以便抓 use-after-free。

| 维度 | valgrind (memcheck) | ASan |
|------|--------------------|------|
| 原理 | 运行时二进制翻译 | 编译期插桩 + 影子内存 |
| 运行开销 | 慢 10~30 倍 | 慢约 2 倍 |
| 需要重新编译？ | 不需要，拿现有二进制直接跑 | 需要，加 `-fsanitize=address` |
| 堆越界 / UAF / double-free | ✅ | ✅ |
| 栈越界 / 全局越界 | ❌ | ✅ |
| 未初始化值检查 | ✅（V 位传播） | ❌（那是 MSan 的活） |
| 泄漏检查 | ✅ 四分类 | ✅（LeakSanitizer，分类较粗） |
| 默认错误策略 | 报完继续跑 | 首错即停 |
| 典型场景 | 测试环境全身体检、第三方二进制 | 开发期日常开启、CI 与模糊测试 |

ASan 标准用法：

```bash
g++ -std=c++17 -g -O1 -fsanitize=address -fno-omit-frame-pointer demo.cpp -o demo
ASAN_OPTIONS=detect_leaks=1 ./demo
```

选型口诀：**自己的代码、开发期 → ASan 常开；拿不到源码或要查未初始化值 → valgrind；上线前夜最后一轮体检 → valgrind 全量跑一遍**。两者**不能叠加使用**（valgrind 跑 ASan 插桩的程序会互相干扰）。

补充两个同门师兄弟，面试提到能加分：TSan（`-fsanitize=thread`）查数据竞争，UBSan（`-fsanitize=undefined`）查未定义行为（有符号溢出、非法位移等）。它们和 ASan 一样是编译期插桩，思路一脉相承。

**嵌入式视角**：内存小的板子上 valgrind 常常跑不动（它自己要占大量内存），ASan 插桩又需要工具链支持。退路是 glibc 的 mtrace、自研分配统计钩子，或者把可疑模块抽出来在主机上体检。

## 16. 性能分析全景：on-CPU 与 off-CPU

从这里开始换赛道：程序没病，就是慢。性能分析的第一原则：**先定位瓶颈类型，再选工具**，上来就 perf 是碰运气。

程序"慢"只有两种可能：

- **on-CPU 慢**：线程在 CPU 上跑，但跑的是低效代码——死循环、烂算法、缓存不友好、频繁拷贝。特征：CPU 占用高。
- **off-CPU 慢**：线程根本没在跑，在等——等锁、等磁盘 IO、等网络、等调度。特征：CPU 占用不高但响应慢。

| 症状 | 瓶颈方向 | 首选工具 |
|------|---------|---------|
| CPU 占用高 | on-CPU：热点函数 | perf top → perf record → 火焰图 |
| CPU 不高但慢 | off-CPU：锁/IO/网络 | `strace -c` 看系统调用、`pidstat -w` 看切换、off-CPU 火焰图 |
| 时快时慢 | 调度/抖动/缓存冷热 | perf sched、多次采样对比 |
| 内存涨 | 泄漏或缓存膨胀 | valgrind/ASan、堆分析 |

perf 是 Linux 内核自带的性能分析框架，基于 CPU 的**性能监控单元（PMU）**——一组硬件计数器，能数周期、指令、缓存命中/缺失、分支预测失败等事件。它有两种工作模式：

1. **计数（perf stat）**：程序跑完，告诉你事件总共发生了多少次。回答"效率怎么样"。
2. **采样（perf record）**：每隔固定间隔打断程序一次，记下"此刻在执行哪个函数、调用栈是什么"。样本攒多了，统计分布就是热点图。回答"时间花在哪"。

采样的精髓是**统计近似**：不记录每一次函数调用（那开销太大），而是像人口普查抽样一样，99Hz 采一秒就有约 99 个样本，某函数占 60% 样本 ≈ 占 60% CPU 时间。开销只有百分之几，**线上可用**——这是 perf 相对 gdb/valgrind 的决定性优势。

权限提示：`/proc/sys/kernel/perf_event_paranoid` 控制 perf 权限，值越大越严（很多发行版默认 2，普通用户只能采自己进程的用户态）。采内核态或全机需要调低该值或 sudo（**慎用**）。云主机/容器里 PMU 常常不可用，`perf stat` 的硬件事件显示 `<not supported>`——改用软件事件 `cpu-clock,task-clock,page-faults,context-switches`，采样实验照样能做。

## 17. perf stat：计数模式与 IPC

`perf stat` 跑一遍程序，输出一张"效率体检单"：

```bash
perf stat ./hotspot          # hotspot 见第 20 节；任何程序都行
perf stat -e cycles,instructions,cache-references,cache-misses ./cache row
```

输出形如（数值纯属示意，因机器而异）：

```text
 Performance counter stats for './cache row':

     1,234,567,890      cycles
     2,345,678,901      instructions      #    1.90  insn per cycle
        12,345,678      cache-references
         1,234,567      cache-misses      #    9.99 % of all cache refs

       0.523456789 seconds time elapsed
```

最重要的派生指标是 **IPC（Instructions Per Cycle，每周期执行指令数）**：

| IPC 范围 | 通常意味着 |
|---------|-----------|
| > 1 | 流水线吃得比较饱，计算密集且顺畅 |
| 0.5 ~ 1 | 一般水平 |
| < 0.5 | CPU 大量周期在**等**：等内存、分支预测失败、依赖链太长 |

注意 IPC 低不等于"代码烂"，它指示的是**瓶颈类型**：IPC 低 + cache-misses 高 → 访存瓶颈，优化数据布局；IPC 低 + branch-misses 高 → 分支不可预测，考虑消除分支或排序数据。现代超标量 CPU 理论 IPC 可以到 4 以上，所以 1.9 也只是"还行"。

**事件多路复用**：PMU 计数器数量有限（常见 4~8 个），同时测的事件多于计数器时，内核轮流切换（多路复用），最后按"实际测量时间占比"**放大估算**总数。所以 perf stat 输出里带 `(scaled from xx%)` 的数字是估算值，事件开太多会降低精度——**一次测 4 个以内最准**。

常用事件速查（`perf list` 只读查看本机支持的全部事件，名称随架构不同）：

| 事件 | 含义 |
|------|------|
| cycles / instructions | CPU 周期 / 指令数，算 IPC |
| cache-references / cache-misses | 末级缓存访问 / 缺失 |
| branch-instructions / branch-misses | 分支总数 / 预测失败 |
| context-switches / cpu-migrations | 上下文切换 / 跨核迁移（软件事件，无需 PMU） |
| page-faults | 缺页次数（软件事件） |

## 18. 实验二：缓存友好性对比

用 perf stat 亲手量一次"数据布局决定性能"。保存为 `cache.cpp`：

```cpp
// cache.cpp —— 行优先 vs 列优先遍历同一矩阵，体会缓存命中率差异
// 用法：./cache row 或 ./cache col
#include <cstdio>
#include <cstring>
#include <cstdint>

constexpr int N = 2048;              // 2048×2048 个 int = 16 MB，远超单核 L2
static int mat[N][N];                // 放静态区，避免 16 MB 压爆栈

int main(int argc, char** argv) {
    // 先写一遍：防止编译器把"全零数组求和"优化掉，也让两种模式起点一致
    for (int i = 0; i < N; ++i)
        for (int j = 0; j < N; ++j)
            mat[i][j] = i + j;

    bool by_col = (argc > 1 && std::strcmp(argv[1], "col") == 0);
    uint64_t sum = 0;
    if (!by_col) {
        for (int i = 0; i < N; ++i)          // 行优先：地址连续，一条缓存行装 16 个 int
            for (int j = 0; j < N; ++j)
                sum += mat[i][j];
    } else {
        for (int j = 0; j < N; ++j)          // 列优先：每步跨 8 KB，缓存行几乎次次作废
            for (int i = 0; i < N; ++i)
                sum += mat[i][j];
    }
    std::printf("sum=%llu\n", (unsigned long long)sum);
    return 0;
}
```

编译运行对比（perf 不可用的机器就只比耗时）：

```bash
g++ -std=c++17 -O2 -g -Wall cache.cpp -o cache
perf stat -e cycles,instructions,cache-references,cache-misses ./cache row
perf stat -e cycles,instructions,cache-references,cache-misses ./cache col
```

预期结果（趋势确定，数值因机器而异）：

1. 两种模式输出相同的 `sum=8585740288`（同一个矩阵同样求和，结果必须一致，这是实验正确性的自检）。
2. **列优先的 cache-misses 高出一个数量级，总耗时常见 3~10 倍于行优先**。
3. 行优先 IPC 明显更高；列优先 IPC 低，周期大多在等内存。

原理一句话：C/C++ 二维数组**按行存储**，行优先遍历顺着地址走，一条 64 字节缓存行装 16 个 int，装一次用 16 次；列优先每步跳 8KB（一行 2048×4 字节），刚拉进来的缓存行只用 1 个 int 就被挤走，下次又要重新拉。**同样的指令数，访存代价天差地别**——这就是 5.1 节局部性原理的实测版。

这个实验的面试价值：被问"你做过什么性能优化"时，"把列优先遍历改成行优先，perf stat 实测 cache-misses 降一个数量级"是一个有数据、有原理、可复现的完整故事。

## 19. perf record 与 report：采样模式

perf stat 告诉你"效率低"，但不告诉你"低在哪个函数"。定位热点用采样三件套：

```bash
# ① 采样：跑一遍程序，按 99Hz 记录 IP 和调用栈，存入 perf.data
perf record -F 99 -g ./hotspot

# ② 报告：按函数聚合样本，交互式查看（只读分析）
perf report

# ③ 指令级下钻：看热点函数里哪条指令最热
perf annotate busy_a
```

关键参数：

| 参数 | 含义 |
|------|------|
| `-F 99` | 采样频率 99Hz（每秒约 99 个样本/每 CPU） |
| `-g` | 记录调用栈（call graph），火焰图的原料 |
| `-p PID -- sleep 30` | 不启动新程序，采已运行的进程 30 秒 |
| `-a` | 全机所有 CPU（需要权限，慎用） |
| `-e 事件` | 换采样事件，如 `-e cache-misses` 采"缓存缺失都发生在哪" |
| `--call-graph dwarf` | 用 DWARF 展开调用栈（帧指针被优化掉时的救星，见第 22 节） |

**为什么是 99 而不是 100？** 系统里大量活动按 100Hz/1000Hz 的节拍发生（时钟中断、定时任务）。100Hz 采样会和它们**锁步**——每次都采在同一相位，样本严重偏科。99 这种奇数频率错开节拍，样本才无偏。这是 Brendan Gregg 反复强调的细节，面试说出来很加分。

**perf report 怎么读**：

```text
# Overhead  Command   Shared Object   Symbol
# ........  ........  ..............  ....................
    66.52%  hotspot   hotspot         [.] busy_a
    24.91%  hotspot   hotspot         [.] busy_b
     8.30%  hotspot   hotspot         [.] busy_c
```

- **Overhead**：该函数占的样本百分比，就是"CPU 时间花在这的比例"。
- `[.]` 表示用户态符号，`[k]` 表示内核态。
- 新版 perf 默认开调用图聚合，多出 **Children / Self** 两列：Self 是函数自身指令的样本，Children 是"它+它调用的所有子函数"的样本。**找根因看 Self，找责任链看 Children**——main 的 Children 永远接近 100%，但 Self 可能是 0。

**perf top**：实时版 report，类似 top 命令，线上先看它一眼定位大方向（只读，开销低）：

```bash
perf top -p PID        # 盯住某个进程
```

**采样不是计数**，三个推论要记牢：样本是统计近似，占比有误差；极短的函数可能一个样本都采不到（不代表没执行）；采样只拍"在 CPU 上"的瞬间，**off-CPU 的等待时间它看不见**——CPU 不高但服务慢，perf record 里可能一片空白，那时要去查锁和 IO（第 23 节）。

## 20. 实验三：抓出 CPU 热点

造一个热点比例已知的程序，验证 perf 能不能量出来。保存为 `hotspot.cpp`：

```cpp
// hotspot.cpp —— 人造 CPU 热点：三个函数按 8:3:1 烧 CPU
#include <cstdio>
#include <cstdint>

volatile uint64_t sink = 0;          // volatile 防止循环被编译器整个优化掉

// noinline：禁止内联，保证 perf 报告里能看到三个独立函数名
__attribute__((noinline)) void busy_a(uint64_t n) {
    for (uint64_t i = 0; i < n * 8; ++i) sink += i;   // 8 份工作量
}
__attribute__((noinline)) void busy_b(uint64_t n) {
    for (uint64_t i = 0; i < n * 3; ++i) sink += i;   // 3 份工作量
}
__attribute__((noinline)) void busy_c(uint64_t n) {
    for (uint64_t i = 0; i < n; ++i) sink += i;       // 1 份工作量
}

int main() {
    const uint64_t n = 200'000'000ULL;   // 共 24 亿次循环，普通机器约几秒到十几秒
    busy_a(n);
    busy_b(n);
    busy_c(n);
    std::printf("sink=%llu\n", (unsigned long long)sink);
    return 0;
}
```

两个编译细节都是考点：

- **`volatile sink`**：不写 volatile，编译器发现循环结果没人用，`-O2` 下会把整个循环删掉，程序秒退，perf 采了个寂寞。
- **`noinline`**：不加的话 `-O2` 可能把三个函数内联进 main，报告里只剩 main 一个符号，热点"消失"了。真实项目里热点被内联进调用者是常态，这时用 `perf annotate` 看指令级分布，或临时 `-fno-inline` 重编一版定位。

实验步骤：

```bash
g++ -std=c++17 -O2 -g -Wall hotspot.cpp -o hotspot
perf record -F 99 -g ./hotspot
perf report --stdio        # 非交互输出，方便贴报告
```

预期：busy_a ≈ 66.7%、busy_b ≈ 25%、busy_c ≈ 8.3%（8:3:1），误差几个百分点内。程序只跑几秒、样本几百个，比例依然稳定——这就是大数定律在性能分析里的应用。想更准就 `-F 999` 或把 n 调大。

再下钻一层：

```bash
perf annotate busy_a       # 看 busy_a 内部哪条指令最热
```

会看到循环体里 `sink += i` 对应的 load/add/store 指令占了绝大多数样本——热点精确到指令。PMU 不可用的机器改用 `perf record -F 99 -e cpu-clock -g ./hotspot`（软件时钟事件），结论相同。

## 21. 火焰图：三步生成与正确读法

perf report 是文字树，函数一多就看得眼花。**火焰图（Flame Graph）**把成千上万条调用栈样本画成一张图，热点一眼可见。它是 Brendan Gregg 发明的可视化方法，如今是性能分析的事实标准。

**三步生成**（perf 数据 → 折叠栈 → SVG）：

```bash
# ① 采样（和第 20 节一样，-g 必须有）
perf record -F 99 -g ./hotspot

# ② 拿工具脚本（一次性准备）
git clone https://github.com/brendangregg/FlameGraph

# ③ 折叠 + 画图
perf script | ./FlameGraph/stackcollapse-perf.pl > out.folded
./FlameGraph/flamegraph.pl out.folded > cpu.svg
# 用浏览器打开 cpu.svg，可悬停看占比、点击放大
```

中间文件 out.folded 值得留：每行一条"折叠栈"，形如 `main;busy_a 660`（调用链 + 样本数）。可以 grep 过滤后再画，比如 `grep -v cpu_idle out.folded | ./FlameGraph/flamegraph.pl > nonidle.svg` 去掉空闲栈。较新版本的 perf 还内置了一步到位的 `perf script report flamegraph`（需要 perf 带相应脚本支持，老版本用上面的经典三步）。

**正确读法**（每条都是面试点）：

```text
        ┌──────────────────────┐ ┌────────┐
        │       busy_a         │ │ busy_b │   ← 顶层：采样瞬间真正在 CPU 上的函数
   ┌────┴──────────────────────┴─┴────────┴──┐
   │                 main                    │ ← 下层：调用者（祖先）
   └─────────────────────────────────────────┘
                 宽度 ≈ 样本占比
```

1. **每个方块是一个栈帧**，y 轴是栈深度：最底下是根（all/main），越往上越接近采样瞬间正在执行的函数。**顶端的方块才是真正烧 CPU 的函数**，下面都是它的调用链。
2. **x 轴不是时间！** 这是最大的误读。x 轴是样本总体，方块按函数名**字母序**排列以便合并同类栈，从左到右没有任何时间含义。
3. **宽度 = 样本占比**：一个方块的宽度代表"它自己+它的所有子孙"占的样本比例。找**宽的平台（plateau）**——又宽又平的顶部就是热点。
4. **颜色没有含义**：默认随机暖色，只为好看。某些配色方案（如 --color=java）才用颜色区分用户态/内核态/JIT。
5. 宽度大不代表单次执行慢，也可能是**调用次数多**——采样不知道调用次数，两种情况都要考虑。

**实战解读套路**：先看最宽的几座"山"，从山顶往下读调用链，回答三个问题——哪个函数在烧 CPU？谁在调它？这条路径合理吗？第 20 节的程序画出来就是一座 busy_a 占三分之二宽度的山，和 perf report 的数字互相印证。

**变体**：把图倒过来叫冰柱图（icicle），从根往下看责任链更顺；把样本换成"等待时间"就是 **off-CPU 火焰图**（用 bcc 的 offcputime 等工具采集），专治"CPU 不高但慢"——那时最宽的山是锁等待或 IO 等待，而不是计算函数。

## 22. 调用栈断裂：帧指针、DWARF 与 LBR

火焰图只有一层、perf report 里全是 `[unknown]`——这是性能分析最常见的翻车现场：**调用栈没展开**。原因和三种解法：

**原因**：x86-64 上 `-O1` 以上默认**省略帧指针**（rbp 被拿去当通用寄存器），perf 默认的 fp 展开法沿着 rbp 链走，链断了栈就断了。

| 展开方式 | 用法 | 代价 | 适用 |
|---------|------|------|------|
| 帧指针 fp | 编译加 `-fno-omit-frame-pointer`，perf 默认 | 损失一个寄存器，性能约 1% 内 | 最稳，能重编就选它 |
| DWARF | `perf record --call-graph dwarf` | 每个样本拷贝一段栈快照，perf.data 大很多 | 不能重编的第三方二进制 |
| LBR | `perf record --call-graph lbr` | 依赖 Intel 较新 CPU 的分支记录硬件 | 深度有限（几十层），开销小 |

三个补充认知：

1. **`-g` 和帧指针是两回事**：`-g` 给的是"地址→函数名/行号"的翻译表，帧指针给的是"一层层往上爬"的梯子。有 `-g` 没梯子，照样断栈；DWARF 展开则是用调试信息里的栈布局规则爬，所以 `--call-graph dwarf` 要求二进制带 `-g`。
2. **内联帧**：`-O2` 下被内联的函数没有独立栈帧，fp 法看不到它；DWARF 法配合调试信息能还原内联链。这也是"报告里函数消失"的另一半原因。
3. **栈太深被截断**：perf 默认栈快照大小有限（dwarf 法默认 8KB），深递归/深调用链会截断，`--call-graph dwarf,16384` 加大快照。

**踩坑**：Java/Python 等 JIT/解释型程序的栈不在原生帧里，需要额外的符号映射（如 perf-PID.map）才能画出有意义的火焰图。C/C++ 岗位偶尔被问到"Java 火焰图怎么画"，答"JIT 代码要导出符号映射给 perf"即可。

## 23. 组合拳：症状到工具的速查表

把全章串成一张排障决策表，面试被问"线上 XX 怎么查"直接按行回答：

| 症状 | 第一步 | 第二步 | 第三步 |
|------|--------|--------|--------|
| 进程崩了（SIGSEGV） | 找 core（第 8 节） | `gdb prog core` + `bt full` | 定位空指针/越界来源，修复 |
| 崩了没 core | 查 ulimit / core_pattern / 磁盘 | coredumpctl 或改 pattern | 复现一次拿到 core |
| 结果不对但不崩 | 条件断点/观察点抓变量变化 | `watch` 被改坏的字段 | 找到非法写入者 |
| 内存错误潜伏（越界/UAF） | ASan 重编跑用例 | valgrind 全身体检 | 按报告行号修复 |
| 内存持续上涨 | 区分泄漏 vs 缓存膨胀 | valgrind 四分类 / 堆快照对比 | 修 definitely lost 的根 |
| 进程卡死不动 | `gdb -p` + `thread apply all bt` | 看等锁帧交叉关系 | 统一锁序 / scoped_lock |
| CPU 飙高 | `perf top -p PID` 看大方向 | `perf record -F 99 -g` | 火焰图找宽平台 |
| CPU 不高但慢 | `strace -c -p PID` 看系统调用分布 | pidstat -w 看切换、查锁等待 | off-CPU 火焰图 |
| 偶发毛刺 | 多次 perf 采样对比 | perf sched 看调度延迟 | 查抢占/中断/锁竞争 |

两条贯穿性原则：

1. **先非侵入后侵入**：日志/监控 → perf 采样 → gcore 快照 → attach 单步。每一步都比上一步更打扰病人。
2. **先分类后动手**：正确性问题（gdb/valgrind/ASan）和性能问题（perf/火焰图）用药完全不同；性能问题里再分 on-CPU / off-CPU。**分类错了，工具再熟也白搭**。

## 24. 踩坑清单

1. **不带 `-g` 就调试**：gdb 只有地址没有行号，valgrind/perf 报告全是问号。调试版 `-g -O0`，性能版 `-O2 -g`，发布版 strip 前留符号。
2. **用 `-O0` 版本测性能**：热点分布和线上完全不同，结论无效。
3. **`-O2` 下变量 `<optimized out>` 以为 gdb 坏了**：是编译器优化掉了，降优化或改看寄存器/内存。
4. **ulimit -c 开了却找不到 core**：systemd 管道收走了，用 coredumpctl；容器里 pattern 指向宿主机程序，core 静默丢失。
5. **core 和二进制版本不一致**：重编一次地址就漂移，栈对不上。保留每次构建的带符号产物。
6. **线上直接 attach 热点服务**：全线程停住，上游雪崩。先摘流量，或 gcore 拍照。
7. **软件观察点监控大内存**：单步级检查慢上千倍。观察点盯小字段，别盯大数组。
8. **valgrind 跑 ASan 插桩程序**：两套检查机制打架，结果不可信。二选一。
9. **把 still reachable 当泄漏修**：给全局单例强加退出释放，引入析构顺序坑。先修 definitely lost。
10. **perf 硬件事件在云主机上 `<not supported>`**：PMU 没虚拟化，换 cpu-clock 等软件事件。
11. **火焰图只有一层**：帧指针被优化掉，加 `-fno-omit-frame-pointer` 或 `--call-graph dwarf`。
12. **把火焰图横轴当时间轴**：那是字母序合并后的样本分布，不是时序图。
13. **采样频率用 100 的整数倍**：和系统节拍锁步，样本偏科。用 99/997 这类频率。
14. **CPU 不高却拼命 perf record**：off-CPU 等待采样看不见，方向错了，去查锁/IO/网络。
15. **perf stat 一次开十几个事件**：多路复用放大估算，精度下降。一次 4 个以内，分批测。

## 25. 面试真题

**Q1：gdb 的断点是怎么实现的？**

三句话答案：gdb 通过 ptrace 系统调用获得对目标进程的控制权，把断点位置指令的首字节替换成 int3 陷阱指令（0xCC）。程序执行到 int3 触发 SIGTRAP 停下，gdb 借 waitpid 得知停因后检查现场。继续运行时 gdb 恢复原指令、单步执行、再埋回 int3，所以断点不需要改源码重编译。

**Q2：watch 和 break 有什么区别？为什么 watch 有时特别慢？**

三句话答案：break 停在"执行到某地址"，watch 停在"某内存被写入且值变化"，后者靠 x86 的 DR0~DR3 四个硬件调试寄存器实现，几乎零开销。硬件槽位只有 4 个，监控范围超出或槽位用尽时 gdb 退化为软件观察点。软件观察点靠逐条指令单步检查实现，会慢上千倍，所以观察点要盯小字段不盯大数组。

**Q3：线上程序段错误了，说说你的排查流程。**

三句话答案：先确认 core 是否生成（ulimit -c、core_pattern、systemd 用 coredumpctl 取），拿到后用同版本带符号二进制 `gdb prog core` 加载。第一条命令 `bt full` 看崩溃栈和各帧变量，定位崩溃行和非法地址的来源。core 分析完全离线不影响线上；没有 core 就按 core(5) 的清单排查生成条件，再复现一次。

**Q4：为什么程序崩了却没有 core 文件？**

三句话答案：最常见是 RLIMIT_CORE 为 0（ulimit -c 默认限制）或 core_pattern 配置成管道被 systemd-coredump/apport 收走了，文件不在当前目录。其次是目标目录不可写、磁盘满、二进制无读权限、setuid 程序等 core(5) 列出的条件。容器里还有专属坑：core_pattern 继承宿主机，管道程序在容器内不存在，core 静默丢失。

**Q5：valgrind 的原理是什么？为什么慢？**

三句话答案：valgrind 把程序机器码动态翻译到"合成 CPU"上执行，在每条访存指令前后插入检查代码，用影子状态记录每个字节的可访问性（A 位）和每个 bit 的值有效性（V 位）。malloc/free 被拦截替换，块周围设红区，所以越界和释放后使用在发生当下就被报告，不用等崩溃。全程逐指令检查的代价是慢 10~30 倍，只适合测试环境。

**Q6：valgrind 的泄漏四分类分别是什么意思？**

三句话答案：definitely lost 是没有任何指针指向的块，铁定泄漏；indirectly lost 是指针存在于其他 lost 块里的块，修好根节点就连带解决。possibly lost 是只剩指向块中间的指针，可能是泄漏也可能是 std::string 这类合法内部指针，需人工确认。still reachable 是退出时仍有指针指向的块，通常是全局单例或库缓存，一般不算 bug，长驻服务才关注其增长。

**Q7：valgrind 和 AddressSanitizer 怎么选？**

三句话答案：ASan 是编译期插桩加 1/8 影子内存，开销约 2 倍，还能查栈和全局越界，适合开发期常开和 CI；valgrind 是运行时翻译，不用重编译但慢 10~30 倍，独有未初始化值检查。自己的代码日常用 ASan，第三方二进制或要查未初始化值用 valgrind，上线前用 valgrind 做最后一轮全量体检。两者不能叠加使用。

**Q8：perf 的采样原理是什么？为什么常用 -F 99？**

三句话答案：perf 基于 PMU 硬件计数器，按频率模式让计数器周期性溢出触发中断，在中断里记录当前 IP 和调用栈，样本的函数分布近似 CPU 时间分布，开销只有百分之几。-F 99 指定每秒约 99 个样本。用 99 这种奇数是为了避开系统里 100Hz/1000Hz 的节拍造成锁步采样，保证样本无偏。

**Q9：火焰图怎么看？横轴是时间吗？**

三句话答案：不是时间，横轴是样本总体，方块按函数名字母序排列以便合并同类调用栈，宽度代表样本占比。纵轴是栈深度，顶端方块是采样瞬间真正在 CPU 上执行的函数，下面是它的调用链。找又宽又平的顶部平台就是热点，颜色默认随机无含义；宽度大可能是单次慢也可能是调用次数多。

**Q10：CPU 占用不高但服务很慢，怎么分析？**

三句话答案：这是 off-CPU 问题，线程在等锁、等 IO 或等网络而不是在计算，perf record 的 on-CPU 采样看不到等待时间。先用 `strace -c` 看系统调用分布、pidstat -w 看上下文切换，判断等待类型。再按方向深挖：锁竞争用 gdb 看线程栈或 off-CPU 火焰图，IO 用 iostat，网络用 ss/tcpdump。

**Q11：多线程程序死锁了，怎么用 gdb 定位？**

三句话答案：`gdb -p PID` attach 后 `thread apply all bt` 打印所有线程调用栈。死锁的特征是多个线程都停在 pthread_mutex_lock/__lll_lock_wait 这类等锁函数里，且各自等待的锁被对方持有，形成交叉等待。修复用统一加锁顺序或 C++17 的 std::scoped_lock 一次拿多把锁；线上 attach 会停全部线程，要先摘流量。

**Q12：IPC 是什么？怎么用它判断程序效率？**

三句话答案：IPC 是每 CPU 周期执行的指令数，perf stat 的 instructions 除以 cycles 得到，反映流水线饱满程度。IPC 低说明大量周期在等待：配合 cache-misses 高是访存瓶颈，配合 branch-misses 高是分支预测失败。它指示瓶颈类型而非绝对好坏，现代超标量 CPU 理论 IPC 可达 4 以上，小于 0.5 通常值得优化数据布局或分支。

## 26. 参考资料

本章知识点覆盖对照了以下公开资料，正文与全部示例代码为原创重写，未复制原文段落：

1. man7.org：ptrace(2) 手册页 —— https://man7.org/linux/man-pages/man2/ptrace.2.html
2. man7.org：core(5) 手册页 —— https://man7.org/linux/man-pages/man5/core.5.html
3. Perf 官方 Wiki 教程 —— https://perf.wiki.kernel.org/index.php/Tutorial
4. Brendan Gregg：CPU Flame Graphs —— https://brendangregg.com/FlameGraphs/cpuflamegraphs.html
5. Valgrind 官方手册：Memcheck —— https://valgrind.org/docs/manual/mc-manual.html

gdb 命令细节另对照了 GDB 官方文档（sourceware.org/gdb/documentation）与菜鸟教程 gdb 条目交叉核验。工具版本差异（glibc 等锁函数名、perf 默认频率、valgrind 默认选项）以本机 `man`、`--help` 输出为准。

## 27. 上一节 | 下一节

- 上一节：[8.2 高并发系统](../02-high-concurrency/README.md)
- 下一节：本章是学习路线图的最后一章。至此八个部分全部完成 🎉 —— 返回[总目录](../../../README.md)回顾整条路线，或从第一部分重新走一遍查漏补缺。

> 作者：青松与桑叶。调试和性能分析是"工程成熟度"的分水岭：会用工具的人查 bug 按分钟计，不会的人按天计。把这一章的三个实验亲手跑一遍，面试时你说的每一句"我查过"都有底气。系列至此完结，感谢一路跟下来的你。
