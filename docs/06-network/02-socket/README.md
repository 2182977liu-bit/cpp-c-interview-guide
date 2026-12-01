# 6.2 Socket 编程
> 作者：青松与桑叶
> 本系列教程定位：保姆级、通俗易懂、每一步都可运行、中文原创

## 目录
- [1. 全景：一条连接是怎么用起来的](#1-全景一条连接是怎么用起来的)
- [2. 阻塞与非阻塞：同一套 API 两种性格](#2-阻塞与非阻塞同一套-api-两种性格)
- [3. 五种 IO 模型：同步异步的分界线](#3-五种-io-模型同步异步的分界线)
- [4. select：老前辈的三个硬伤](#4-select老前辈的三个硬伤)
- [5. poll：拆掉 1024 但没拆掉扫描](#5-poll拆掉-1024-但没拆掉扫描)
- [6. epoll：把注册和等待分开](#6-epoll把注册和等待分开)
- [7. LT 与 ET：水平触发与边缘触发](#7-lt-与-et水平触发与边缘触发)
- [8. 实验一：用管道亲眼看到 LT 和 ET 的区别](#8-实验一用管道亲眼看到-lt-和-et-的区别)
- [9. Reactor：事件循环的工程骨架](#9-reactor事件循环的工程骨架)
- [10. Proactor 与 io_uring：真异步的另一条路](#10-proactor-与-io_uring真异步的另一条路)
- [11. 实验二：阻塞服务器的独占困境](#11-实验二阻塞服务器的独占困境)
- [12. 实验三：ET 加非阻塞的 epoll 回显服务器](#12-实验三et-加非阻塞的-epoll-回显服务器)
- [13. 写事件与发送缓冲：EPOLLOUT 该什么时候关心](#13-写事件与发送缓冲epollout-该什么时候关心)
- [14. 观察命令速查](#14-观察命令速查)
- [15. 踩坑清单](#15-踩坑清单)
- [16. 面试真题](#16-面试真题)
- [17. 参考资料](#17-参考资料)
- [18. 上一节 | 下一节](#18-上一节--下一节)

---

## 1. 全景：一条连接是怎么用起来的

上一节讲了 TCP 协议本身，这一节讲**应用怎么把协议用起来**。Socket（套接字）就是内核开给应用的那扇窗：它是一个文件描述符，背后挂着内核里的连接状态、接收缓冲区、发送缓冲区。你调 `read`/`write`，本质是在用户缓冲区和内核缓冲区之间搬字节，真正的收发、重传、确认全由内核完成。

一条 TCP 连接的完整 API 流程，两端角色不同：

```
服务器                          客户端
socket()   创建套接字            socket()
bind()     绑定 IP+端口
listen()   变成监听套接字
accept()   取出已建好的连接  ←→  connect()  发起三次握手
read()/write() 收发数据      ←→  read()/write()
close()    关闭              ←→  close()
```

三个新手最容易混的点：

1. **监听套接字和连接套接字是两个 fd**。`listen` 之后那个 fd 只负责"接客"，每次 `accept` 返回一个**新的** fd 代表一条具体连接，监听 fd 本身永远不传数据。一个端口服务几十万条连接（6.1 讲的四元组），在代码层面就是"1 个监听 fd + N 个连接 fd"。
2. **三次握手由内核完成，不等 accept**。客户端 `connect` 返回成功时握手已经结束，连接躺在 accept 队列里；服务器应用就算卡在别处没调 `accept`，`ss` 里照样能看到 ESTABLISHED。实验二会亲手验证这一点。
3. **read/write 也可以用 send/recv**。后者多了 flags 参数（如 `MSG_NOSIGNAL` 防 SIGPIPE、`MSG_WAITALL` 等），对 TCP 来说基本等价。

## 2. 阻塞与非阻塞：同一套 API 两种性格

默认创建的 socket 是**阻塞**的：条件不满足时，调用把线程挂起睡眠，直到条件满足才返回。**非阻塞**则是条件不满足立刻返回 -1 并置 errno，线程继续干别的。同一个函数，两种性格：

| 调用 | 阻塞模式（条件不满足时） | 非阻塞模式（条件不满足时） |
|------|------------------------|--------------------------|
| `connect` | 睡到三次握手完成或超时 | 立刻返回 -1，errno=EINPROGRESS（握手在后台继续） |
| `accept` | 睡到 accept 队列有连接 | 立刻返回 -1，errno=EAGAIN |
| `read` | 接收缓冲区空时睡眠等数据 | 立刻返回 -1，errno=EAGAIN |
| `write` | 发送缓冲区满时睡眠等空间 | 能写多少写多少（部分写），一点写不下则 EAGAIN |

**EAGAIN 和 EWOULDBLOCK 在 Linux 上是同一个值**，含义是"现在不行，稍后再试"，它不是错误，是非阻塞编程的核心信号。POSIX 允许两者不同，可移植代码两个都判。

设置非阻塞有三种写法：

```c
// 写法一：经典 fcntl，先读旧标志再按位或，避免覆盖其他标志位
int fl = fcntl(fd, F_GETFL, 0);
fcntl(fd, F_SETFL, fl | O_NONBLOCK);

// 写法二：创建时一步到位（Linux 2.6.27+），省两次系统调用
int fd = socket(AF_INET, SOCK_STREAM | SOCK_NONBLOCK | SOCK_CLOEXEC, 0);

// 写法三：accept4 直接返回非阻塞的新连接（Linux 2.6.28+）
int cfd = accept4(lfd, NULL, NULL, SOCK_NONBLOCK | SOCK_CLOEXEC);
```

**大坑：Linux 上 accept 返回的新 socket 不继承监听 fd 的 O_NONBLOCK**。你把监听 fd 设成非阻塞，accept 出来的连接照样是阻塞的——man 手册明确写了这一点，可移植程序必须对新 fd 显式设置。用 `accept4` 就没这个烦恼。

非阻塞 `connect` 的完整判定流程是高频考点，每一步都不能省：

```c
int r = connect(fd, addr, len);
if (r == 0) { /* 立刻成功（本机回环常见） */ }
else if (errno == EINPROGRESS) {
    // 1. 把 fd 注册进 epoll，关注可写事件
    // 2. 等 epoll 报告可写（成功和失败都会变可写！）
    // 3. 用 getsockopt 取 SO_ERROR 判断真实结果
    int err = 0; socklen_t elen = sizeof(err);
    getsockopt(fd, SOL_SOCKET, SO_ERROR, &err, &elen);
    if (err == 0) { /* 连接成功 */ }
    else { /* err 就是失败原因，如 ECONNREFUSED */ }
}
```

为什么可写不等于成功？因为连接被拒绝（收到 RST）时 socket 同样会变为可读可写，只有 `SO_ERROR` 能告诉你真相。

## 3. 五种 IO 模型：同步异步的分界线

面试问"IO 模型有哪些"，标准答案是 UNP 的五分类。先记住一个总纲：**一次网络读 = 等数据到达 + 把数据从内核缓冲区拷到用户缓冲区**，两个阶段谁阻塞、谁干活，决定了模型归属。

| 模型 | 等数据阶段 | 拷贝阶段 | 同步/异步 |
|------|-----------|---------|----------|
| 阻塞 IO | 线程睡眠 | 线程自己等拷贝完成 | 同步 |
| 非阻塞 IO（轮询） | 反复调 read 问 EAGAIN，忙等 | 同上 | 同步 |
| IO 多路复用 | 阻塞在 select/poll/epoll_wait 上，一个线程盯一批 fd | 就绪后线程自己调 read | 同步 |
| 信号驱动 IO | 内核数据就绪时发 SIGIO | 信号处理函数里调 read | 同步 |
| 异步 IO | 内核等数据 | **内核拷完才通知你** | 异步 |

分界线就一条：**数据拷贝这一步是不是你自己调 read 完成的**。前四种无论等多花哨，最后都要应用自己调 read 搬数据，所以都是同步；只有异步 IO 是"你给缓冲区，内核全部干完喊你"。

两个常见追问：

- **非阻塞 IO 为什么没人单独用？** 纯轮询空转烧 CPU，延迟和开销都差，它的价值是作为 IO 多路复用的搭档（epoll + 非阻塞 fd）。
- **IO 多路复用阻塞在 epoll_wait 上，不是也阻塞吗？** 是，但它一次阻塞换来了"同时等成千上万个 fd"的能力，阻塞的是"没有任何事件"这个条件，而不是某一条连接。单线程服务万级连接靠的就是这个交换。

## 4. select：老前辈的三个硬伤

`select` 是最古老的 IO 多路复用：把要关注的 fd 塞进三个位图（读/写/异常），交给内核，内核挨个检查，有就绪的就返回。

```c
fd_set rfds;
FD_ZERO(&rfds);              // 清空位图
FD_SET(lfd, &rfds);          // 加入监听 fd
int n = select(maxfd + 1, &rfds, NULL, NULL, NULL);
if (FD_ISSET(lfd, &rfds)) { /* 监听 fd 可读：有新连接 */ }
```

它能用，但有三个硬伤，每个都是面试题：

1. **1024 上限**。glibc 的 `fd_set` 是定长位图，`FD_SETSIZE` 固定 1024。注意精确表述：限制的是 **fd 的数值**而不是连接数量——进程里只要有个 fd 编号 ≥1024（比如先打开了几千个文件再关掉），`FD_SET` 它就是越界写，未定义行为。内核本身支持更大，但 glibc 的位图尺寸焊死了，man 手册直白地说这个限制"不会改"。
2. **位图是"值-结果"参数，每次调用前后都要重填**。select 返回时会把位图改成"就绪集合"，你想继续监听就得整个重建；Linux 还会顺手改写 timeout 参数（剩多少时间写回去）。循环里忘了重置，第二轮监听的就是错误集合——经典事故。
3. **每次调用都是全量拷贝 + 全量扫描**。用户态到内核态要把整个位图拷进去，内核从 0 扫到 maxfd 逐个检查，返回再拷出来。1 万个连接里只有 10 个活跃，你也得为那 9990 个睡觉的连接付扫描费，O(n) 跑不掉。

还有一个隐蔽特性：**select 报告可读，read 仍可能阻塞**。man 手册举例：数据到了但校验和错误被内核丢弃，select 已经报了就绪。所以"多路复用说就绪"只是提示不是承诺，配非阻塞 fd 才稳妥——这也是 epoll 时代仍然坚持非阻塞的原因之一。

## 5. poll：拆掉 1024 但没拆掉扫描

`poll` 用 `pollfd` 数组代替位图：

```c
struct pollfd pfd[2];
pfd[0].fd = lfd;  pfd[0].events = POLLIN;   // 关注什么：输入
pfd[1].fd = cfd;  pfd[1].events = POLLIN;
int n = poll(pfd, 2, -1);
if (pfd[0].revents & POLLIN) { /* 实际就绪什么：输出 */ }
```

改进有两处：**没有 1024 限制**（数组要多大有多大，受进程 fd 上限约束）；**events 和 revents 分离**，你关注的事件写在 events 里不被改写，结果放在 revents 里，循环中不用重建数组。另外 `POLLERR`/`POLLHUP`/`POLLNVAL` 不用注册，出了必报。

但两个根本问题原封不动：每次调用仍要**把整个数组拷进内核**，内核仍要**线性扫描全部 fd**。连接多、活跃少的场景（长连接服务器的常态），poll 和 select 一样为大量空闲连接白付钱。这就是 epoll 出场的理由。

## 6. epoll：把注册和等待分开

epoll 的设计一句话：**关注列表注册一次常驻内核，等待时只取就绪的**。三个系统调用分工明确：

```c
int epfd = epoll_create1(EPOLL_CLOEXEC);   // 创建 epoll 实例（本身也是个 fd）
struct epoll_event ev;
ev.events = EPOLLIN;                        // 关注可读
ev.data.fd = lfd;                           // 携带的用户数据，原样带回
epoll_ctl(epfd, EPOLL_CTL_ADD, lfd, &ev);   // 注册：ADD/MOD/DEL 三种操作
struct epoll_event out[64];
int n = epoll_wait(epfd, out, 64, -1);      // 等待：只返回就绪的 n 个
```

内核里每个 epoll 实例维护两个列表（man 手册原文的 interest list 和 ready list）：

- **兴趣列表**：所有注册过的 fd，用**红黑树**组织，增删改 O(log n)。注册的 key 是"fd 编号 + 打开文件描述"的组合，所以重复 ADD 同一个 fd 会报 EEXIST。
- **就绪列表**：兴趣列表的子集，双向链表。谁来填？关键在**回调**：`epoll_ctl` 注册时会往对应 socket 的等待队列上挂一个回调函数，数据到达时内核协议栈处理软中断，顺手触发回调，把该 fd 的节点挂进就绪列表，并唤醒睡在 `epoll_wait` 上的线程。

于是 `epoll_wait` 醒来后只需要看就绪列表：有几个就绪拷几个给用户，**开销只和活跃连接数相关，和总连接数无关**。十万连接只有十个在说话，select/poll 每次扫十万，epoll 只处理十个——这就是"epoll 高效"的全部秘密。

顺手辟两个谣，面试说出来是加分项：

1. **"epoll 靠 mmap 共享内存传事件"是讹传**。epoll 的事件是老老实实从内核拷贝到用户空间的，没有共享内存。真正用 mmap 共享环形队列的是后来者 io_uring（第 10 节）。高效来源是"注册与等待分离 + 回调驱动就绪列表"，不是 mmap。
2. **"epoll 任何场景都碾压 select"也不对**。连接数少且几乎全活跃时（比如几十个 fd 的内部服务），select/poll 的全量扫描本来就便宜，epoll 反而多了红黑树维护和回调开销。epoll 的主场是**海量连接、低活跃比例**。

## 7. LT 与 ET：水平触发与边缘触发

epoll 支持两种事件通知模式，这是本章最核心的面试点：

- **LT（水平触发，默认）**：只要"条件成立"就一直报告。接收缓冲区里还有数据没读完？下次 `epoll_wait` 还会把这个 fd 给你。像一个唠叨的管家，事情没办完就一直提醒。
- **ET（边缘触发，注册时加 `EPOLLET`）**：只在"状态发生变化"时报告一次。新数据到达这个**事件**触发通知，之后哪怕缓冲区里还剩数据，只要没有新事件，就不再提醒。像只响一次的门铃。

man 手册的经典推演，值得背下来：管道里写进 2KB → `epoll_wait` 报告可读 → 你只读了 1KB → 再次 `epoll_wait`：

| 模式 | 第二次 epoll_wait 的结果 |
|------|------------------------|
| LT | 立刻再次报告可读（缓冲区还剩 1KB，条件仍成立） |
| ET | **阻塞等待**（没有新数据到达事件），尽管还有 1KB 没读 |

ET 模式下那 1KB 会一直躺在缓冲区里，直到对端发来新数据才被"顺带"想起——如果对端在等你回包，双方就永远僵住了。所以 ET 有两条铁律：

1. **fd 必须非阻塞**。ET 要求你把数据读干净，循环读的最后一次必然撞上"没数据了"，阻塞 fd 会在这次 read 上睡死，整个事件循环连同其他几万条连接一起饿死。
2. **就绪后必须循环读/写直到 EAGAIN**（对端关闭时 read 返回 0 也要处理）。字节流还有个偷懒判法：`read` 返回的字节数小于请求量，说明缓冲区已掏空，可以停；但数据报/终端类 fd 没有这个性质，统一"直到 EAGAIN"最稳。

怎么选？**LT 宽容、ET 苛刻**：LT 允许你一次读不完下次接着来，编程简单不易错，代价是同一事件可能反复通知；ET 通知次数少、`epoll_ctl` 交互少，性能上限更高，但漏读一次就是"连接卡死"事故。工程上 LT 是安全默认（Redis 用 LT），追求极致性能且代码有把握时用 ET（Nginx 用 ET）。muduo 用 LT 也照样扛住高并发——**模式选择远没有"正确处理部分读写"重要**。

配套两个高级标志：

- **EPOLLONESHOT**：事件报告一次后该 fd 自动"熄火"，必须 `epoll_ctl MOD` 重新武装才继续通知。多线程从同一个 epoll 取事件时，防止两个线程同时处理同一个 fd 的竞态，处理完由当前线程重新武装。
- **EPOLLRDHUP**：对端关闭写方向（发来 FIN）时报告，比"read 返回 0"更早一步感知半关闭，写服务器建议注册。另外 **EPOLLERR 和 EPOLLHUP 永远会上报**，不需要也不应该写进 events 里。

## 8. 实验一：用管道亲眼看到 LT 和 ET 的区别

把第 7 节的推演变成可运行的代码。管道不涉及网络，是观察触发模式最干净的环境：

```c
// lt_et_demo.c —— 复现 man 手册的 2KB/1KB 场景
// 编译：gcc -Wall -o lt_et_demo lt_et_demo.c
// 运行：./lt_et_demo lt   或   ./lt_et_demo et
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/epoll.h>

int main(int argc, char** argv) {
    int use_et = (argc > 1 && strcmp(argv[1], "et") == 0); // 命令行选模式
    int p[2];
    pipe(p);                          // p[0] 读端，p[1] 写端
    int epfd = epoll_create1(0);
    struct epoll_event ev, out[4];
    ev.events = EPOLLIN | (use_et ? EPOLLET : 0); // ET 模式加 EPOLLET 标志
    ev.data.fd = p[0];
    epoll_ctl(epfd, EPOLL_CTL_ADD, p[0], &ev);    // 注册读端

    char buf[2048];
    memset(buf, 'A', sizeof(buf));
    write(p[1], buf, 2048);           // 步骤一：写入 2KB
    int n = epoll_wait(epfd, out, 4, -1);
    printf("第一次 wait：%d 个事件\n", n);        // 两种模式都返回 1
    read(p[0], buf, 1024);            // 步骤二：故意只读 1KB，剩 1KB
    n = epoll_wait(epfd, out, 4, 1000); // 步骤三：再等 1 秒
    printf("第二次 wait：%d 个事件（%s 模式）\n", n, use_et ? "ET" : "LT");
    // LT：返回 1——还剩 1KB，条件仍成立，继续提醒
    // ET：返回 0——没有新写入事件，哪怕剩着数据也不提醒
    close(p[0]); close(p[1]); close(epfd);
    return 0;
}
```

预期输出：`lt` 模式第二次返回 1，`et` 模式第二次返回 0。一行标志之差，行为天壤之别——面试聊 ET 时把这个实验描述出来，比背定义有说服力得多。

## 9. Reactor：事件循环的工程骨架

有了 epoll，怎么组织一个服务器？答案几乎统一：**Reactor 模式**——"事件来了才反应"。骨架就是一个死循环：

```
for (;;) {
    events = epoll_wait(...);        // 等事件
    for (e : events) {
        if (e 是监听 fd)  accept 新连接并注册;
        else if (e 可读)  读数据 → 解析 → 处理 → 写回;
        else if (e 可写)  继续发没发完的数据;
    }
}
```

**Reactor = IO 多路复用（发现事件）+ 非阻塞 IO（处理事件）+ 分发机制（把事件派给对应的处理函数）**。注意它全程是同步 IO：epoll 只告诉你"可以读了"，读这个动作还是你自己做的。

按线程组织方式分三种形态，面试要能各举一个真实项目：

| 形态 | 结构 | 优点/瓶颈 | 代表 |
|------|------|----------|------|
| 单 Reactor 单线程 | 一个线程包办 accept + 读写 + 业务 | 无锁简单；业务稍重就卡住所有人 | Redis（6.0 前纯单线程） |
| 单 Reactor 多线程 | IO 仍一个线程，业务扔给线程池 | 业务不卡 IO；单 IO 线程是上限 | 常见自研服务器 |
| 主从 Reactor | mainReactor 只管 accept，把新连接分给多个 subReactor 线程各管一批连接的读写 | 吃满多核；实现最复杂 | Netty、muduo（多线程版） |

两个补充认知：

- **Nginx 是多进程版 Reactor**：每个 worker 进程有自己的 epoll 循环，共同监听同一个端口，靠内核负载均衡（新内核用 EPOLLEXCLUSIVE 避免惊群）。
- **惊群问题**：多个线程/进程等同一个事件，事件来了全被唤醒但只有一个能处理，白付上下文切换。epoll 有两层解法：多线程等同一个 epfd 时，**ET 模式的 fd 就绪只唤醒一个线程**（man 手册明确）；多个 epoll 实例监听同一个 listen fd 时（Nginx 场景），Linux 4.5+ 用 **EPOLLEXCLUSIVE** 标志保证只唤醒一个等待者。

Redis 单线程为什么快，也顺带有了答案：纯内存操作 + epoll 事件循环 + 无锁无切换，瓶颈在内存和网络而不在 CPU，多线程反而引入锁开销（6.0 引入的多线程也只用于网络读写解析，命令执行仍单线程）。

## 10. Proactor 与 io_uring：真异步的另一条路

Reactor 通知的是**就绪**（"你可以读了"），Proactor 通知的是**完成**（"我已经帮你读完放你缓冲区里了"）。一字之差，干活的人不同：

| | Reactor | Proactor |
|--|---------|----------|
| 通知语义 | 就绪通知：fd 可以读/写了 | 完成通知：IO 已经做完 |
| 谁执行读写 | 应用自己调 read/write | 内核/系统完成，应用只给缓冲区 |
| 同步/异步 | 同步 IO | 异步 IO |
| 代表 | epoll、kqueue + libevent/Netty/muduo | Windows IOCP、Linux io_uring |

为什么 Linux 网络服务器主流一直是 Reactor？历史原因：Linux 早期的异步接口（POSIX AIO）对 socket 支持残缺，glibc 的实现还是线程池模拟的假异步；而 epoll 足够好用，生态（libevent、libev、Netty 的 epoll transport）全部长在它上面。Windows 的 IOCP 是成熟的完成通知模型，所以 Boost.Asio 在 Windows 上是真 Proactor，在 Linux 上是用 epoll **模拟**出 Proactor 接口。

**io_uring（Linux 5.1+）改变了格局**，面试加分点：

- 应用和内核通过 **mmap 共享的两个环形队列**（提交队列 SQ / 完成队列 CQ）交换请求和结果，批量提交、批量收割，系统调用次数大幅减少，甚至可以配置成完全无系统调用轮询。
- 网络读写是**真异步**：提交"读这个 fd 到这个缓冲区"，内核完成后往 CQ 放结果，是货真价实的 Proactor。
- 代价是接口复杂、内核版本要求高，以及安全面上不少容器环境默认禁用它。新项目值得评估，存量 epoll 代码不必推倒重来。

一句话总结面试答法：**epoll 是就绪通知的同步 IO，配 Reactor；IOCP 和 io_uring 是完成通知的异步 IO，配 Proactor；Linux 主流是前者，后者是新趋势。**

## 11. 实验二：阻塞服务器的独占困境

先写一个"一次只能服务一个客户"的阻塞服务器，亲眼看到它的缺陷，才能理解后面 epoll 版本的价值。

```c
// blocking_echo_server.c —— 单线程阻塞回显服务器（反面教材）
// 编译：gcc -Wall -o block_server blocking_echo_server.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <errno.h>
#include <arpa/inet.h>
#include <sys/socket.h>

#define PORT 9001

int main(void) {
    int lfd = socket(AF_INET, SOCK_STREAM, 0);          // 默认阻塞
    int on = 1;
    setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &on, sizeof(on)); // 允许重用 TIME_WAIT 端口
    struct sockaddr_in addr;
    memset(&addr, 0, sizeof(addr));
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_ANY);           // 监听所有网卡
    addr.sin_port = htons(PORT);
    if (bind(lfd, (struct sockaddr*)&addr, sizeof(addr)) < 0) { perror("bind"); exit(1); }
    if (listen(lfd, 128) < 0) { perror("listen"); exit(1); }
    printf("监听 :%d，同一时刻只服务一个客户\n", PORT);
    for (;;) {
        int cfd = accept(lfd, NULL, NULL);              // 阻塞点一：等新连接
        if (cfd < 0) { if (errno == EINTR) continue; perror("accept"); exit(1); }
        printf("开始服务 fd=%d\n", cfd);
        char buf[4096];
        for (;;) {
            ssize_t n = read(cfd, buf, sizeof(buf));    // 阻塞点二：等这个客户的数据
            if (n > 0) {
                write(cfd, buf, n);                     // 回显；演示假设小数据一次写完
            } else if (n == 0) {                        // 对端发 FIN
                printf("客户离开 fd=%d\n", cfd);
                break;
            } else {
                if (errno == EINTR) continue;           // 被信号打断：重试
                perror("read"); break;
            }
        }
        close(cfd);                                     // 送走一个才接下一个
    }
    return 0;
}
```

```c
// blocking_client.c —— 发一条消息收一条回显，然后占住连接若干秒
// 编译：gcc -Wall -o block_client blocking_client.c
// 用法：./block_client [占住秒数]
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <errno.h>
#include <arpa/inet.h>
#include <sys/socket.h>

#define PORT 9001

int main(int argc, char** argv) {
    int hold = (argc > 1) ? atoi(argv[1]) : 0;
    int fd = socket(AF_INET, SOCK_STREAM, 0);
    struct sockaddr_in addr;
    memset(&addr, 0, sizeof(addr));
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);      // 127.0.0.1
    addr.sin_port = htons(PORT);
    if (connect(fd, (struct sockaddr*)&addr, sizeof(addr)) < 0) { perror("connect"); return 1; }
    printf("connect 成功：握手是内核完成的，不需要服务器 accept\n");
    write(fd, "hello", 5);
    struct timeval tv = {3, 0};                          // 3 秒收超时，避免永远干等
    setsockopt(fd, SOL_SOCKET, SO_RCVTIMEO, &tv, sizeof(tv));
    char buf[64];
    ssize_t n = read(fd, buf, sizeof(buf));
    if (n > 0) printf("收到回显：%.*s\n", (int)n, buf);
    else if (n < 0 && (errno == EAGAIN || errno == EWOULDBLOCK))
        printf("3 秒没等到回显：服务器正卡在别的客户身上\n");
    sleep(hold);                                         // 占着连接不放
    close(fd);
    return 0;
}
```

三个终端跑一遍：

1. 终端 A：`./block_server`
2. 终端 B：`./block_client 10` —— 立刻收到回显，然后占着连接 10 秒。
3. 终端 C（10 秒内）：`./block_client 8` —— **connect 成功，但 3 秒超时收不到回显**，随后继续占住连接 8 秒。

趁第二个客户还占着连接，再开一个终端执行 `ss -tnp | grep 9001`（只读），能看到两条 ESTABLISHED：第二条连接的握手早完成了，躺在 accept 队列里没人取。这就是 6.1 说的"全连接队列"在应用层的真实样子——**阻塞服务器不是连接建不上，是服务不过来**。10 秒后第一个客户离开，服务器这才 accept 第二条连接，可惜第二个客户早在第 3 秒就超时放弃了。

## 12. 实验三：ET 加非阻塞的 epoll 回显服务器

现在把同样的回显业务改成"一个线程同时服务所有连接"，把本章所有知识点串成一份完整代码：ET、非阻塞、accept 循环、读循环、部分写处理、EPOLLOUT 按需注册、半关闭处理。

```c
// epoll_echo_server.c —— ET + 非阻塞的单线程回显服务器
// 编译：gcc -Wall -o epoll_server epoll_echo_server.c
#define _GNU_SOURCE                    // accept4 需要
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <errno.h>
#include <fcntl.h>
#include <signal.h>
#include <arpa/inet.h>
#include <sys/socket.h>
#include <sys/epoll.h>

#define PORT 9002
#define MAX_EVENTS 64
#define MAX_FD 4096                    // 演示简化：用 fd 值直接索引连接状态

typedef struct {                       // 每条连接的发送侧状态
    char   out[8192];                  // 待发缓冲区：内核收不下的先存这里
    size_t len;                        // 待发字节数
} Conn;
static Conn conns[MAX_FD];
static int epfd;

// 调整某连接关注的事件（本例所有连接都是 ET）
static void arm(int fd, uint32_t events) {
    struct epoll_event ev;
    ev.events = events | EPOLLET;
    ev.data.fd = fd;
    epoll_ctl(epfd, EPOLL_CTL_MOD, fd, &ev);
}

static void close_conn(int fd) {
    epoll_ctl(epfd, EPOLL_CTL_DEL, fd, NULL); // 显式移除：不依赖 close 的隐式清理
    close(fd);
    conns[fd].len = 0;
    printf("连接关闭 fd=%d\n", fd);
}

// 把待发数据尽量写进内核；返回 0 正常（发完或注册了可写），-1 连接坏了
static int flush_out(int fd) {
    Conn* c = &conns[fd];
    while (c->len > 0) {
        ssize_t n = write(fd, c->out, c->len);
        if (n > 0) {                   // 部分写：挪掉已发出的部分
            memmove(c->out, c->out + n, c->len - n);
            c->len -= (size_t)n;
        } else if (n < 0 && errno == EINTR) {
            continue;                  // 信号打断：重试
        } else if (n < 0 && (errno == EAGAIN || errno == EWOULDBLOCK)) {
            arm(fd, EPOLLIN | EPOLLOUT | EPOLLRDHUP); // 内核发送缓冲满：等可写再续
            return 0;
        } else {
            return -1;                 // EPIPE 等：对端没了
        }
    }
    arm(fd, EPOLLIN | EPOLLRDHUP);     // 发完了：立刻摘掉 EPOLLOUT，防止空转
    return 0;
}

int main(void) {
    signal(SIGPIPE, SIG_IGN);          // 写已关闭的连接返回 EPIPE 而不是杀死进程
    int lfd = socket(AF_INET, SOCK_STREAM | SOCK_NONBLOCK | SOCK_CLOEXEC, 0);
    int on = 1;
    setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &on, sizeof(on));
    struct sockaddr_in addr;
    memset(&addr, 0, sizeof(addr));
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_ANY);
    addr.sin_port = htons(PORT);
    if (bind(lfd, (struct sockaddr*)&addr, sizeof(addr)) < 0) { perror("bind"); exit(1); }
    if (listen(lfd, 128) < 0) { perror("listen"); exit(1); }

    epfd = epoll_create1(EPOLL_CLOEXEC);
    struct epoll_event ev, events[MAX_EVENTS];
    ev.events = EPOLLIN | EPOLLET;     // 监听 fd 也用 ET：accept 必须循环取干净
    ev.data.fd = lfd;
    epoll_ctl(epfd, EPOLL_CTL_ADD, lfd, &ev);
    printf("epoll ET 回显服务器监听 :%d\n", PORT);

    for (;;) {
        int n = epoll_wait(epfd, events, MAX_EVENTS, -1);
        if (n < 0) { if (errno == EINTR) continue; perror("epoll_wait"); exit(1); }
        for (int i = 0; i < n; i++) {
            int fd = events[i].data.fd;
            uint32_t e = events[i].events;
            if (fd == lfd) {           // —— 新连接：一次取干净 ——
                for (;;) {
                    int cfd = accept4(lfd, NULL, NULL, SOCK_NONBLOCK | SOCK_CLOEXEC);
                    if (cfd < 0) {
                        if (errno == EINTR) continue;
                        break;         // EAGAIN：队列取空了，退出循环
                    }
                    if (cfd >= MAX_FD) { close(cfd); continue; } // 演示简化
                    conns[cfd].len = 0;
                    ev.events = EPOLLIN | EPOLLET | EPOLLRDHUP;
                    ev.data.fd = cfd;
                    epoll_ctl(epfd, EPOLL_CTL_ADD, cfd, &ev);
                    printf("新连接 fd=%d\n", cfd);
                }
                continue;
            }
            if (e & (EPOLLHUP | EPOLLERR)) { close_conn(fd); continue; }
            if (e & (EPOLLIN | EPOLLRDHUP)) {   // —— 可读：读到 EAGAIN ——
                int peer_closed = 0;
                for (;;) {
                    char buf[4096];
                    ssize_t r = read(fd, buf, sizeof(buf));
                    if (r > 0) {
                        Conn* c = &conns[fd];
                        if (c->len + (size_t)r > sizeof(c->out)) { peer_closed = 1; break; }
                        memcpy(c->out + c->len, buf, r);  // 回显业务：收到的就是要发的
                        c->len += (size_t)r;
                    } else if (r == 0) { peer_closed = 1; break; } // 对端关闭
                    else if (errno == EINTR) continue;
                    else break;        // EAGAIN：这一轮的数据读干净了
                }
                if (peer_closed) { close_conn(fd); continue; }
                if (flush_out(fd) < 0) { close_conn(fd); continue; }
            }
            if (e & EPOLLOUT) {        // —— 可写：续发上次没发完的 ——
                if (flush_out(fd) < 0) close_conn(fd);
            }
        }
    }
    return 0;
}
```

配套的并发验证客户端：先建 N 条连接、全部发完再统一收——如果服务器是串行服务的，这种模式必然有人收不到：

```c
// multi_client.c —— 同时开 N 条连接验证并发服务
// 编译：gcc -Wall -o multi_client multi_client.c
// 用法：./multi_client [连接数，默认3]
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

#define PORT 9002

int main(int argc, char** argv) {
    int n = (argc > 1) ? atoi(argv[1]) : 3;
    if (n < 1 || n > 100) n = 3;
    int fds[100];
    struct sockaddr_in addr;
    memset(&addr, 0, sizeof(addr));
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);
    addr.sin_port = htons(PORT);
    for (int i = 0; i < n; i++) {      // 第一步：全部连上
        fds[i] = socket(AF_INET, SOCK_STREAM, 0);
        if (connect(fds[i], (struct sockaddr*)&addr, sizeof(addr)) < 0) {
            perror("connect"); return 1;
        }
    }
    for (int i = 0; i < n; i++) {      // 第二步：每条都发消息（不等回显）
        char msg[32];
        int len = snprintf(msg, sizeof(msg), "hello-%d", i);
        write(fds[i], msg, len);
    }
    struct timeval tv = {3, 0};
    for (int i = 0; i < n; i++) {      // 第三步：统一收回显
        setsockopt(fds[i], SOL_SOCKET, SO_RCVTIMEO, &tv, sizeof(tv));
        char buf[64];
        ssize_t r = read(fds[i], buf, sizeof(buf));
        if (r > 0) printf("连接 %d 回显：%.*s\n", i, (int)r, buf);
        else       printf("连接 %d 没收到回显！\n", i);
    }
    for (int i = 0; i < n; i++) close(fds[i]);
    return 0;
}
```

运行 `./epoll_server`，再跑 `./multi_client 50`：50 条连接**全部立刻收到回显**。对照实验二的阻塞版本，同样的业务、同样的单线程，差别只在 IO 组织方式——这就是面试说"我用 epoll 写过并发服务器"时该有的底气。

三个值得注意的实现细节：

1. 待发缓冲区是**应用层的**。内核发送缓冲满时 EAGAIN，数据不能丢也不能阻塞等，只能先存应用层、注册 EPOLLOUT 等通知——所有严肃的网络库（muduo、Netty）都有这个 output buffer。
2. `flush_out` 发完立刻摘掉 EPOLLOUT。原因见下一节。
3. 本例对"对端关闭时还有未发完数据"选择了直接关闭，严格的服务器应先发完再 `shutdown(SHUT_WR)`（半关闭，6.1 第 6 节），这里为控制篇幅做了简化。

## 13. 写事件与发送缓冲：EPOLLOUT 该什么时候关心

读事件好理解：有数据才可读。写事件反直觉：**发送缓冲区几乎总是有空间，所以"可写"几乎总是成立**。这带来一条重要纪律：

**平时不注册 EPOLLOUT，只在写不动的时候注册，写完立刻摘掉。**

如果 LT 模式下长期挂着 EPOLLOUT，`epoll_wait` 每次都立刻返回"可写"，事件循环变成每秒几十万次的空转，CPU 直接打满——这是 epoll 新手最经典的事故。正确流程：

1. 要发数据时直接 `write`，能写多少写多少（非阻塞下部分写是常态，返回值小于请求量不是错误）。
2. 没写完（部分写或 EAGAIN）：剩余数据存进应用层发送缓冲，`epoll_ctl MOD` 加上 EPOLLOUT。
3. 收到可写事件：继续发缓冲区里的存货。
4. 存货发完：MOD 摘掉 EPOLLOUT，回到只关注可读的常态。

读侧对称的纪律是 6.1 讲过的部分读：**read 返回值小于请求量同样不是错误**，TCP 是字节流，一次 read 只拿到半个消息很正常，应用层缓冲区攒够一帧再解析（长度前缀分帧）。

顺带一个高频小题：**epoll_wait 返回的 events 数组里，同一个 fd 的可读可写会合并成一个 epoll_event**（events 字段按位或），不会拆成两条——处理代码要用位与逐个判断，别写 if-else 互斥。

## 14. 观察命令速查

| 命令 | 用途 | 风险 |
|------|------|------|
| `ss -tlnp` | 看监听端口与对应进程 | 只读 |
| `ss -tnp \| grep 9002` | 看某端口的连接与状态 | 只读 |
| `ls /proc/<pid>/fd \| wc -l` | 进程当前 fd 数量（怀疑泄漏先看这个） | 只读 |
| `cat /proc/<pid>/fdinfo/<epfd>` | **直接看 epoll 实例注册了哪些 fd、什么事件**（man 手册官方入口） | 只读 |
| `cat /proc/sys/fs/epoll/max_user_watches` | 单用户可注册的 epoll 监听总数上限 | 只读 |
| `ulimit -n` | 本 shell 的 fd 上限 | 只读 |
| `strace -f -e trace=network,epoll_wait,epoll_ctl -p <pid>` | 跟踪进程的网络与 epoll 系统调用 | 慎用：显著拖慢目标进程，生产高峰别挂 |

`fdinfo` 那条特别值得记住：排查"epoll 为什么不通知"时，先看 interest 列表里到底有没有这个 fd、events 掩码对不对，比猜代码快得多。

## 15. 踩坑清单

1. **select 循环里忘了重建 fd_set / timeout**：两者都会被内核改写，第二轮监听的是残缺集合。
2. **fd 数值 ≥1024 还塞给 select**：glibc 位图越界写，未定义行为，且这种 bug 在连接数涨上去之后才爆。
3. **以为"select/epoll 说就绪"就保证 read 不阻塞**：校验和错误丢弃等场景会假就绪，配非阻塞才稳。
4. **以为 accept 出的新 fd 继承监听 fd 的非阻塞**：Linux 明确不继承，用 accept4 或显式 fcntl。
5. **ET 配阻塞 fd**：读干净前的最后一次 read 睡死，整个事件循环陪葬。
6. **ET 只 read 一次不循环**：剩的数据没有新事件就不再通知，连接表现为"卡死"，对端还在傻等回包。
7. **ET 监听 fd 只 accept 一次**：同时到达多条连接时，剩下的躺在 accept 队列里没人取。
8. **LT 长期注册 EPOLLOUT**：可写几乎恒成立，epoll_wait 永不睡眠，CPU 100% 空转。
9. **把 EAGAIN 当错误关连接**：它只是"稍后再试"，是非阻塞编程的正常信号。
10. **read 返回 0 不处理**：对端已发 FIN，你不 close 就是 CLOSE_WAIT 堆积（6.1 的排障题原样重现）。
11. **不处理 SIGPIPE**：对端关闭后继续 write，默认信号直接杀死进程，"服务器莫名消失"常见根因。用 `signal(SIGPIPE, SIG_IGN)` 或 `send` 带 `MSG_NOSIGNAL`。
12. **EINTR 不重试**：epoll_wait/accept/read 都可能被信号打断，返回 -1 不等于出事，continue 就完了。
13. **非阻塞 connect 只等可写不查 SO_ERROR**：连接被拒绝同样变可写，不查就把失败当成功用。
14. **dup/fork 过的 fd 直接 close**：epoll 的 key 是"fd+打开文件描述"，只要还有副本引用同一打开文件描述，事件照报。先 EPOLL_CTL_DEL 再 close 才干净。
15. **一批事件里前面的处理关闭了后面的 fd**：epoll_wait 返回的数组是快照，处理第 47 个事件时关掉的连接可能出现在第 13 个位置，fd 还可能已被新连接复用。给连接状态加"已销毁"标记或延迟清理，别直接按 fd 操作（man 手册专门警告过这个坑）。
16. **fd 耗尽（EMFILE）时 LT 监听 fd 疯狂报可读**：accept 失败但连接还在队列里，事件循环空转。工程解法是"预留空闲 fd"：启动时占一个 fd，EMFILE 时关掉它、accept 后立刻 close 这条连接、再重新占位，让对端快速感知失败而不是干等。

## 16. 面试真题

**1. select、poll、epoll 的区别？**

select 用定长位图，fd 数值受 1024 限制，集合被内核改写每次要重建；poll 换成数组解除数量限制、events/revents 分离不用重建，但两者每次调用都要全量拷贝加 O(n) 扫描。epoll 把注册（epoll_ctl，红黑树常驻内核）和等待（epoll_wait，只取就绪列表）分开，数据到达靠回调挂入就绪链表，开销只随活跃连接数增长，还支持 ET 边缘触发。

**2. epoll 为什么高效？是不是用了 mmap？**

高效来自三点：兴趣列表红黑树常驻内核避免每次全量传 fd；socket 等待队列上挂回调，数据到达直接把节点挂进就绪链表；epoll_wait 只拷贝就绪事件，O(活跃数) 而非 O(总数)。不是 mmap，事件是正常内核到用户的拷贝，"epoll 靠 mmap 共享内存"是流传很广的错误说法；真正用共享环形队列的是 io_uring。

**3. epoll 一定比 select 快吗？**

不一定。连接数少且几乎全活跃时，select/poll 的全量扫描本来就很便宜，epoll 反而多出红黑树维护与回调成本。epoll 的优势场景是海量连接、低活跃比例（长连接网关、推送服务），此时 select 为大量空闲连接白付 O(n)，epoll 只处理活跃的少数。选型看场景，不是无脑 epoll。

**4. LT 和 ET 的区别？怎么选？**

LT 只要条件成立就反复通知（缓冲区有数据就一直报可读），ET 只在状态变化时通知一次（新数据到达才报）。ET 必须配非阻塞 fd 并循环读写到 EAGAIN，否则剩余数据无人处理连接卡死；LT 编程宽容不易错。工程默认 LT（Redis、muduo），追求更少通知次数且有把握时用 ET（Nginx），正确处理部分读写比选模式更重要。

**5. 为什么 ET 必须用非阻塞 fd、必须读到 EAGAIN？**

ET 只通知一次，不读干净剩余数据就再也没人提醒，所以必须循环读；循环读的尽头必然是"暂时没数据"，阻塞 fd 会在这次 read 上睡死，单线程事件循环里所有连接一起饿死。非阻塞让这次 read 立刻返回 EAGAIN 作为"读干净了"的退出信号。字节流也可用"返回量小于请求量"判断掏空，但统一读到 EAGAIN 最通用。

**6. 非阻塞 connect 的完整流程？**

connect 立刻返回 -1 且 errno=EINPROGRESS，握手在后台继续；把 fd 注册进 epoll 等可写事件；可写后必须 getsockopt 取 SO_ERROR，为 0 才是真成功，非 0 就是失败原因。关键陷阱是连接被拒绝时 socket 同样变可写，只等可写不查 SO_ERROR 会把失败当成功。

**7. 什么是 Reactor 模式？有哪些形态？**

Reactor 是"IO 多路复用发现事件 + 非阻塞 IO 处理事件 + 按事件类型分发"的事件循环骨架，本质是同步 IO。三种形态：单 Reactor 单线程（Redis）简单但业务重就卡；单 Reactor 加业务线程池，IO 线程仍是上限；主从 Reactor（Netty、muduo）mainReactor 管 accept、subReactor 们管读写，吃满多核。Nginx 是多进程变体，每 worker 一个 epoll 循环。

**8. Reactor 和 Proactor 的区别？为什么 Linux 主流是 Reactor？**

Reactor 是就绪通知，应用自己调 read/write，属同步 IO；Proactor 是完成通知，内核做完 IO 才通知，属异步 IO，代表是 Windows IOCP 和 Linux io_uring。Linux 早期 AIO 对 socket 支持残缺，epoll 足够好且生态全在它上面，所以主流一直是 Reactor。io_uring（5.1+）用共享环形队列提供真异步，是新趋势，答出来是加分项。

**9. 五种 IO 模型哪些是同步哪些是异步？分界线是什么？**

阻塞、非阻塞轮询、IO 多路复用、信号驱动都是同步，只有异步 IO 是异步。分界线在数据拷贝阶段：前四种最后都要应用自己调 read 把数据从内核搬到用户缓冲区，这一步由应用完成就是同步；异步 IO 是内核连拷贝都做完才通知应用。多路复用虽然阻塞在 epoll_wait，但一次阻塞换来同时等万个 fd，这是它和阻塞 IO 的本质区别。

**10. EPOLLOUT 为什么不能一直注册？部分写怎么处理？**

发送缓冲区几乎总有空间，可写几乎恒成立，LT 下长期注册 EPOLLOUT 会让 epoll_wait 永不睡眠、CPU 空转打满。正确做法：直接 write，部分写或 EAGAIN 时把剩余数据存应用层发送缓冲并注册 EPOLLOUT，可写事件来了续发，发完立刻摘掉。非阻塞下 write 返回值小于请求量是常态不是错误，必须按返回值挪动缓冲区指针。

**11. EPOLLONESHOT 有什么用？**

事件报告一次后该 fd 自动停止通知，必须 epoll_ctl MOD 重新武装。用于多线程从同一个 epoll 取事件的场景：保证同一 fd 同一时刻只被一个线程处理，处理完由该线程重新注册，避免两个线程并发读写同一连接的竞态。它是"事件级"的互斥，比给每条连接加锁更轻。

**12. epoll 的惊群问题怎么解决？**

惊群指一个事件唤醒多个等待者但只有一个能处理，白付上下文切换。多线程等同一个 epfd 时，ET 模式的 fd 就绪只唤醒一个线程（man 手册明确）；多进程各有 epoll 监听同一个 listen fd 时（Nginx），Linux 4.5+ 给监听 fd 加 EPOLLEXCLUSIVE 保证只唤醒一个等待者。老方案是应用层 accept 互斥锁（Nginx 的 accept_mutex）。

**13. close 一个 fd 后，epoll 还会报它的事件吗？**

正常情况不会：close 会把 fd 从所有 epoll 兴趣列表移除。但 epoll 的 key 是"fd 编号+打开文件描述"，如果这个 fd 被 dup 或 fork 复制过，只要还有副本引用同一打开文件描述，事件就继续上报。所以严肃代码在 close 前先显式 EPOLL_CTL_DEL；另外 epoll_wait 返回的事件数组是快照，本批处理中关闭的连接可能还出现在数组后面，需要销毁标记防误操作。

## 17. 参考资料

本章知识点覆盖对照了以下公开资料，正文与示例代码为作者原创重写，未整段复制原文：

- Linux 手册 epoll(7)：兴趣/就绪列表、LT 与 ET 语义及 2KB/1KB 推演、EPOLLET 使用铁律、EPOLLONESHOT、惊群、close 与 dup 的移除语义、事件快照陷阱、max_user_watches —— https://man7.org/linux/man-pages/man7/epoll.7.html
- Linux 手册 socket(2)：SOCK_STREAM 语义、SOCK_NONBLOCK/SOCK_CLOEXEC、SIGPIPE 行为 —— https://man7.org/linux/man-pages/man2/socket.2.html
- Linux 手册 select(2)：FD_SETSIZE 1024 限制的准确含义、值-结果参数、Linux 改写 timeout、假就绪现象 —— https://man7.org/linux/man-pages/man2/select.2.html
- Linux 手册 accept(2)：非阻塞 EAGAIN、accept4 标志、Linux 新 socket 不继承 O_NONBLOCK、就绪提示后连接可能已消失、EMFILE —— https://man7.org/linux/man-pages/man2/accept.2.html
- 卡码笔记计算机基础题库：IO 模型有哪些、poll 为什么更高效等高频考点覆盖对照 —— https://notes.kamacoder.com/base/

## 18. 上一节 | 下一节

- 上一节：[6.1 TCP/IP 基础](../01-tcp-ip/README.md)
- 下一节：6.3 HTTP 与 HTTPS（待写）

> 作者：青松与桑叶。Socket 编程的面试题看着杂，其实一条线就能串起来：阻塞语义决定了一次只能伺候一个客户，多路复用把"等"合并成一次，epoll 把"等"的成本降到只随活跃数增长，ET 再省掉重复通知，Reactor 把这一切组织成事件循环。能把"epoll 为什么快"讲到回调和就绪列表、把"ET 为什么必须非阻塞"讲到饿死事故，面试官就知道你不是背表的，是真写过的。
