# 6.1 TCP/IP 基础
> 作者：青松与桑叶
> 本系列教程定位：保姆级、通俗易懂、每一步都可运行、中文原创

## 目录
- [1. 一句话认识 TCP：可靠的字节流](#1-一句话认识-tcp可靠的字节流)
- [2. TCP vs UDP：别背表，要会选型](#2-tcp-vs-udp别背表要会选型)
- [3. 三次握手：同步两个序列号](#3-三次握手同步两个序列号)
- [4. 为什么是三次：防的是"幽灵连接"](#4-为什么是三次防的是幽灵连接)
- [5. 半连接队列与全连接队列：握手发生在哪](#5-半连接队列与全连接队列握手发生在哪)
- [6. 四次挥手：两个方向各自说再见](#6-四次挥手两个方向各自说再见)
- [7. 11 个状态走一遍：每个异常状态都是线索](#7-11-个状态走一遍每个异常状态都是线索)
- [8. TIME_WAIT：被误解最深的状态](#8-time_wait被误解最深的状态)
- [9. 粘包与拆包：流是没有边界的](#9-粘包与拆包流是没有边界的)
- [10. 可靠性是怎么做到的：确认、重传、两个窗口](#10-可靠性是怎么做到的确认重传两个窗口)
- [11. 实验一：亲手制造 CLOSE_WAIT 和 TIME_WAIT（C）](#11-实验一亲手制造-close_wait-和-time_waitc)
- [12. 实验二：复现粘包并用长度分帧修复（C）](#12-实验二复现粘包并用长度分帧修复c)
- [13. 观察命令速查](#13-观察命令速查)
- [14. 踩坑清单](#14-踩坑清单)
- [15. 面试真题](#15-面试真题)
- [16. 参考资料](#16-参考资料)
- [17. 上一节 | 下一节](#17-上一节--下一节)

---

## 1. 一句话认识 TCP：可靠的字节流

TCP 干的事可以用一句话概括：**在不可靠的 IP 网络上，假装出一条可靠的、有序的、双向的字节流水管**。IP 层会丢包、乱序、重复，TCP 用序列号、确认、重传把这些烂摊子全部收拾掉，让应用层看到的就是一根"写进去什么顺序、读出来就是什么顺序"的管子。

三个关键词值得逐个掰开：

1. **面向连接**：读写之前必须先握手建立连接，双方内核各自维护一份连接状态（序列号、窗口、定时器等）。
2. **字节流**：TCP 只保证字节顺序，**不保留消息边界**。你调两次 `write` 各写 5 字节，对端可能一次 `read` 读出 10 字节——这不是 bug，是语义本身（man 手册原话：TCP does not preserve record boundaries）。第 9 节的粘包问题全部源于这一条。
3. **全双工**：两个方向的数据流互相独立，各自有自己的序列号空间。所以关闭连接时两个方向要**分别关**，这就是四次挥手的根源。

一条 TCP 连接由**四元组**唯一标识：`源 IP + 源端口 + 目的 IP + 目的端口`。服务器只监听一个端口（比如 80），却能同时服务几十万条连接，靠的就是四元组里客户端那一半各不相同。面试常问"一个端口能建多少连接"，答案的关键就在这：限制不在服务器端口数，而在四元组组合数与文件描述符、内存等资源。

还有一个容易混淆的尺寸概念：

| 名词 | 含义 | 典型值 |
|------|------|--------|
| MTU | 链路层一帧最多装多少 IP 包字节 | 以太网 1500 |
| MSS | TCP 一个段最多装多少**数据**字节（握手时双方协商） | 1500 − 20(IP) − 20(TCP) = 1460 |

MSS 是"防止 IP 分片"的产物：TCP 主动把段切小，让每段装进一个链路帧，避免 IP 分片带来的"丢一片重传整包"的放大效应。

## 2. TCP vs UDP：别背表，要会选型

| 维度 | TCP | UDP |
|------|-----|-----|
| 连接 | 面向连接（三次握手） | 无连接，拿起就发 |
| 可靠性 | 确认 + 重传 + 排序 + 去重 | 不保证送达、不保证顺序 |
| 消息边界 | 无（字节流） | 有（一个 sendto 对应一个 datagram） |
| 流量/拥塞控制 | 有（滑动窗口 + 拥塞窗口） | 无，发多快全凭应用 |
| 头部开销 | 20~60 字节 | 8 字节 |
| 通信模式 | 只能一对一 | 一对一、一对多（组播/广播） |
| 典型应用 | HTTP、SSH、数据库协议、文件传输 | DNS 查询、音视频流、游戏帧同步、QUIC 的底座 |

选型思路比表格重要：**需要"每个字节都不能错"就用 TCP；需要"迟到的数据不如不要"就考虑 UDP**。语音通话里重传一个 300ms 前的音节毫无意义，宁可丢掉；而转账报文丢一个字节就是事故。再补一个加分点：UDP 不是"不可靠所以没用"，而是"把可靠性留给应用层自己定制"——QUIC（HTTP/3 的底座）就是在 UDP 上自建了比 TCP 更灵活的重传与多路复用，绕开了内核 TCP 的队头阻塞和握手延迟。

顺带纠正一个高频口误：**UDP 没有粘包问题**，因为它保留报文边界；但 UDP 有"报文过大被 IP 分片、丢一片全丢"的问题，所以 UDP 应用一般把单包控制在 MTU 以内。

## 3. 三次握手：同步两个序列号

先记住握手的本质：**双方各自把自己的初始序列号（ISN）告诉对方，并各自拿到对方的确认**。全双工有两个方向，每个方向都需要"发 ISN + 收确认"两步，共四步；中间两步（服务器的确认 + 服务器的 ISN）合并成一个报文，四步变三步——这就是"三次"的由来。

设客户端 ISN 为 x，服务器 ISN 为 y，完整过程（含双方状态变化）：

```
客户端                                服务器
CLOSED                                CLOSED → LISTEN（listen 之后）
  │ ① SYN=1, seq=x                      │
  │ ────────────────────────────────→  │ 收到 SYN
SYN_SENT                              SYN_RCVD
  │ ② SYN=1, ACK=1, seq=y, ack=x+1      │
  │ ←────────────────────────────────  │
收到 SYN+ACK                            │
  │ ③ ACK=1, seq=x+1, ack=y+1           │
  │ ────────────────────────────────→  │ 收到 ACK
ESTABLISHED                           ESTABLISHED
```

逐个细节抠：

- **SYN 报文不携带数据，但要消耗一个序列号**，所以确认号是 x+1 而不是 x。FIN 同理。纯 ACK 不消耗序列号——否则就要"确认的确认"，无穷无尽。
- **ack 的含义是"期望收到的下一个字节"**，同时隐含"这之前的字节我全收到了"（累积确认）。
- 第三次握手的 ACK **可以携带数据**（不携带就不消耗序列号）。甚至第一次的 SYN 也能带数据——TCP Fast Open 用 Cookie 验证过身份后允许 SYN 带数据，省一个 RTT。
- **客户端在发出第三次握手时就进入 ESTABLISHED，服务器要收到它才进入**。这个时间差意味着客户端可能先发数据、服务器后"就绪"，是正常的。
- **ISN 不是从 0 或 1 开始，而是随机生成**。两个原因：① 防止上一条同四元组连接的迟到报文混进新连接（序列号对不上就被丢弃）；② 安全——ISN 可预测的话，攻击者能在看不到流量的情况下伪造报文注入连接（序列号预测攻击）。

抓包验证（只读，需要 root，实验环境见第 11 节）：

```bash
# 只读：抓回环口 9000 端口的包，-nn 不做域名/端口名解析
tcpdump -i lo -nn 'tcp port 9000'
# 握手三个包的标志位依次是 [S]、[S.]、[.]（S=SYN，.=ACK）
```

## 4. 为什么是三次：防的是"幽灵连接"

流行的答案是"确认双方收发能力都正常"，这个说法能帮助记忆，但**协议设计的真正动机是防止历史重复 SYN 建立无效连接**。RFC 9293 写得很直白：三次握手的首要目的是防止旧的重复连接请求造成混乱。

推演一遍两次握手的事故现场：

1. 客户端发了一个 SYN，在网络里堵住了，迟迟不到；
2. 客户端超时重发了新 SYN，正常建连、传数据、关连接，一切结束；
3. **那个堵在路上的旧 SYN 这时才晃到服务器**；
4. 若只有两次握手：服务器回 SYN+ACK 后直接认为连接建立，开始傻等数据——客户端根本不想连，服务器白白挂着一条"幽灵连接"浪费资源；
5. 三次握手下：客户端收到莫名其妙的 SYN+ACK，发现确认号对不上自己当前的连接，会回 RST 拒绝，服务器不会建立连接。

反方向也要能答：**为什么不是四次？** 因为服务器的"确认客户端 ISN"和"发送自己 ISN"没有必须分开的理由，合并成一个 SYN+ACK 即可，拆成四个包只会白白多一次延迟。

再补一个面试追问：**双方同时发起连接（同时打开）会怎样？** 不会建出两条连接——双方都从 SYN_SENT 收到对方 SYN 后进入 SYN_RCVD，互回 SYN+ACK 后各自 ESTABLISHED，四元组相同，最终就是一条连接。RFC 明确要求实现必须支持同时打开。

## 5. 半连接队列与全连接队列：握手发生在哪

握手是内核完成的，应用调 `accept` 只是"取货"。内核里有两个队列：

| 队列 | 存什么 | 大小由谁定 | 满了会怎样 |
|------|--------|-----------|-----------|
| 半连接队列（SYN queue） | 收到 SYN、回了 SYN+ACK、还没收到第三次 ACK 的连接（SYN_RCVD） | `net.ipv4.tcp_max_syn_backlog` | 默认丢弃新 SYN（客户端表现为连接超时）；开启 syncookies 后改为无状态放行 |
| 全连接队列（accept queue） | 三次握手已完成（ESTABLISHED）、等应用 `accept` 取走的连接 | `listen(fd, backlog)` 的 backlog，且被 `net.core.somaxconn` 封顶 | 默认丢弃握手完成的 ACK，服务器重传 SYN+ACK，客户端表现为"偶发连接慢/超时" |

几个必须校准的认知：

- **Linux 2.2 之后，`listen` 的 backlog 指的是全连接队列长度**，不再是半连接。老教材的说法已过时。
- backlog 会被 somaxconn **静默截断**：somaxconn 在 Linux 5.4 起默认 4096，之前默认 128。你在老内核上 `listen(fd, 1024)`，实际生效的是 128，应用还以为自己调大了。
- 全连接队列溢出的默认行为很隐蔽：`tcp_abort_on_overflow=0` 时内核**丢掉第三次握手的 ACK 装作没收到**，服务器过会儿重传 SYN+ACK。客户端此时已经 ESTABLISHED，发数据过去又触发服务器重传 SYN+ACK——现象是"连接建立了但第一个请求特别慢"，而不是干脆的拒绝。把这个参数设为 1 会直接回 RST，客户端立刻收到"连接被重置"的错误而不是默默慢等，一般只在确认服务端无法更快 accept 时才考虑（慎用）。
- **SYN flood 攻击**打的就是半连接队列：攻击者用伪造源 IP 狂发 SYN 不回 ACK，队列被 SYN_RCVD 占满，正常用户进不来。**syncookies**（`tcp_syncookies=1`，默认开启）是兜底方案：队列满时不再保存状态，而是把连接信息编码进 SYN+ACK 的 ISN 里发出去，客户端回 ACK 时凭确认号反解验证——不占队列就淹不死。代价是部分 TCP 选项信息丢失，所以它是"被攻击时的应急"，不是常态调优手段。

观察命令（只读）：

```bash
ss -lnt                 # LISTEN 行：Recv-Q=当前全连接队列长度，Send-Q=队列上限
nstat -az | grep -i -E 'ListenOverflows|ListenDrops'   # 全连接队列溢出计数（只读）
```

## 6. 四次挥手：两个方向各自说再见

FIN 的准确含义不是"我要断开连接"，而是"**我这个方向没有数据要发了**"。全双工的两条流水管要各自关，所以正常关闭是四个包：

```
主动关闭方（客户端）                  被动关闭方（服务器）
ESTABLISHED                           ESTABLISHED
  │ ① FIN, seq=u                        │
  │ ────────────────────────────────→  │ 内核立刻回 ACK；应用 read 返回 0
FIN_WAIT_1                            CLOSE_WAIT（等应用调 close）
  │ ② ACK, ack=u+1                      │
  │ ←────────────────────────────────  │
FIN_WAIT_2                            （应用处理完剩余数据……）
  │ ③ FIN, seq=w                        │ 应用调 close，这才发 FIN
  │ ←────────────────────────────────  │
TIME_WAIT（等 2MSL）                   LAST_ACK
  │ ④ ACK, ack=w+1                      │
  │ ────────────────────────────────→  │
CLOSED（2MSL 后）                      CLOSED（收到 ACK 立刻关）
```

为什么通常是四次而握手是三次？因为**②的 ACK 由内核立刻发出，③的 FIN 要等应用层调 close**，两者之间隔着应用的处理时间，合并不了。握手时服务器的 SYN+ACK 都是内核行为，所以能合并。追问"能不能三次挥手"——能：如果被动方应用收到 FIN 后立刻 close，且延迟确认机制把 ACK 捎带上，②③就合成一个 FIN+ACK，抓包看到的就是三个包。

三个容易忽略的点：

- **CLOSE_WAIT 的长短完全由应用决定**。内核能做的只是回 ACK；应用不 close，这个状态可以挂到天荒地老。所以线上大量 CLOSE_WAIT 几乎百分百是**自己的代码忘了关连接**（异常路径漏 close、连接池归还逻辑有 bug），调内核参数没用。
- **主动关闭方在 FIN_WAIT_2 还能收数据**——它只关了自己的发送方向。这就是"半关闭"：`shutdown(fd, SHUT_WR)` 只发 FIN 关写方向，读方向继续可用；`close(fd)` 则是两个方向一起放弃并释放描述符。经典用法：客户端发完请求后 `shutdown(SHUT_WR)`，告诉服务器"请求发完了"，然后继续读响应。
- **同时关闭**：双方几乎同时调 close，互发 FIN、互回 ACK，都会经过一个特殊状态 **CLOSING**，然后**双方都进 TIME_WAIT**。面试问"TIME_WAIT 一定在客户端吗"，标准答案是否定的：**谁主动关闭谁进 TIME_WAIT**，服务器先 close（比如空闲超时踢连接）就是服务器进；同时关闭则两边都进。

## 7. 11 个状态走一遍：每个异常状态都是线索

TCP 状态机共 11 个状态（CLOSED 是"无连接"的虚拟状态）。按用途分组记：

| 分组 | 状态 | 一句话含义 |
|------|------|-----------|
| 建立 | CLOSED / LISTEN / SYN_SENT / SYN_RCVD / ESTABLISHED | 没连接 / 等连接 / 发了 SYN 等回应 / 双方 SYN 已交换等最后 ACK / 正常传数据 |
| 主动关闭 | FIN_WAIT_1 / FIN_WAIT_2 / TIME_WAIT | 发了 FIN 等 ACK / FIN 被确认、等对方 FIN / 等 2MSL 后消失 |
| 被动关闭 | CLOSE_WAIT / LAST_ACK | 收到 FIN、等应用 close / 发了 FIN 等最后一个 ACK |
| 特殊 | CLOSING | 同时关闭时，自己的 FIN 还没被确认就收到了对方 FIN |

面试真正值钱的是**把状态当排障线索**：

| 观察到什么 | 大概率说明什么 | 该查谁 |
|------------|----------------|--------|
| 大量 SYN_SENT（客户端） | SYN 没回应：对端没监听、防火墙丢包、半连接队列满 | 网络路径、服务端队列 |
| 大量 SYN_RCVD（服务器） | 第三次 ACK 回不来：SYN flood 或客户端网络异常 | syncookies 计数、来源 IP 分布 |
| 大量 CLOSE_WAIT（本端） | **本端应用收到 FIN 却不 close**，代码 bug | 自己的异常处理路径、连接池 |
| 大量 FIN_WAIT_1（本端） | FIN 发出去没人 ACK：对端挂了或网络断了 | 对端存活、链路 |
| 大量 FIN_WAIT_2（本端） | 对端应用不 close（对端在 CLOSE_WAIT） | 对端代码；本端孤儿连接由 tcp_fin_timeout 兜底 |
| 大量 TIME_WAIT（本端） | 本端在高频主动关闭短连接 | 改长连接/连接池，见第 8 节 |

一个精确的兜底细节：应用已经 `close` 的 FIN_WAIT_2 连接叫**孤儿连接**（没有文件描述符引用它），内核用 `tcp_fin_timeout`（默认 60 秒）限时，超时就强制关掉——这是防 DoS 的工程妥协，严格说违反协议。**还挂着描述符的 FIN_WAIT_2 不受这个参数管**，因为应用可能还在读。

## 8. TIME_WAIT：被误解最深的状态

TIME_WAIT 是主动关闭方发出最后一个 ACK 后停留的状态，RFC 9293 要求停留 **2MSL**（MSL = 报文最大生存时间）。它有两个不可省略的作用：

1. **保证最后一个 ACK 丢失时能补救**。如果 ACK 丢了，对端会重传 FIN；TIME_WAIT 期间还能再回 ACK 并重置计时。若直接 CLOSED，对端重传的 FIN 会收到 RST，对端以错误而非正常关闭收场。
2. **让旧连接的迷路报文在网络中自然死亡**。等满 2MSL（一个报文最多活 MSL，一来一回正好 2MSL），保证同四元组的新连接不会收到上一条连接的迟到数据。

Linux 的现实参数：

- **时长固定 60 秒**（内核编译常量 `TCP_TIMEWAIT_LEN`），**不是** `tcp_fin_timeout`！后者管的是孤儿 FIN_WAIT_2，这是全网传播最广的错误知识点之一，面试官特别爱用它钓鱼。
- TIME_WAIT 本身很轻（不占应用描述符，内核只留一个精简结构），真正的痛点有两个：① **客户端**高频短连接时，本地临时端口（`ip_local_port_range`，默认约 2.8 万个）被 TIME_WAIT 占住，四元组不能立即复用，报 `EADDRNOTAVAIL`——瓶颈在主动发起方；② 服务器主动关连接时积累过多 TIME_WAIT 占内存，内核用 `tcp_max_tw_buckets` 设上限，超了直接销毁并打警告（这是防 DoS 的保险丝，**不要主动调小**）。

治理手段按优先级排（面试要能说出"为什么这个顺序"）：

| 手段 | 原理 | 适用与代价 |
|------|------|-----------|
| 改长连接 / 连接池 | 不频繁关连接，从源头消灭 TIME_WAIT | 根治方案，HTTP keep-alive、数据库连接池都是这个思路 |
| `tcp_tw_reuse` | **仅对主动发起连接的一方**：新 connect 可复用处于 TIME_WAIT 超过一定时间的四元组，靠双方时间戳（PAWS）判定安全 | 需要两端都开 `tcp_timestamps`；现代内核取值 0/1/2，默认 2（仅回环生效），复用延迟由 `tcp_tw_reuse_delay` 控制（默认 1000ms）。它救的是客户端端口耗尽，救不了服务器被动积累的 TIME_WAIT |
| 调大 `tcp_max_tw_buckets` | 提高保险丝阈值，容纳更多 TIME_WAIT | 只是扩容不是消除，配合内存评估 |
| `SO_REUSEADDR` | 允许 bind 处于 TIME_WAIT 的**本地监听端口**，服务重启不用等 60 秒 | 这是服务器重启场景的标准操作，跟"复用 TIME_WAIT 连接"完全是两回事 |
| ~~`tcp_tw_recycle`~~ | 快速回收 TIME_WAIT，按"来源 IP"检查时间戳递增 | **Linux 4.12 已删除**。NAT 后面多台机器共享一个 IP、时间戳各不相同，会被误判丢 SYN，造成"部分用户随机连不上"。老教程让你开它，千万别照做 |

一句话总结面试答法：**TIME_WAIT 不是病，是协议的正确性保障；要治的是"高频主动短连接"这个行为，而不是状态本身。**

## 9. 粘包与拆包：流是没有边界的

先给粘包正名：**TCP 没有"包"的概念，粘包不是 TCP 的 bug，而是应用层没做分帧**。发送端两次 `write("hello")`、`write("world")`，TCP 看到的只是 10 个字节，它有权按任何方式切段发送：

- **粘**：Nagle 算法把小包攒成大包、接收端应用读得慢导致缓冲区里攒了多条消息 → 一次 `read` 读出 "helloworld"；
- **拆**：消息大于 MSS 被切成多段、接收缓冲区一次只腾出一部分 → 一次 `read` 只读出 "hel"。

接收端唯一能假设的是**字节顺序不变**，不能假设"一次 read 对应一次 write"。解决思路只有一条：**应用层自己定义消息边界（分帧）**，三种主流方案：

| 分帧方式 | 做法 | 例子 | 优缺点 |
|----------|------|------|--------|
| 定长消息 | 每条固定 N 字节，不足补齐 | 某些二进制私有协议 | 简单但浪费带宽 |
| 分隔符 | 用特殊字节序列标记结尾 | HTTP 头部的 `\r\n\r\n`、Redis RESP 的 `\r\n` | 可读性好；正文出现分隔符要转义，扫描成本 O(n) |
| 长度前缀 | 先发 4 字节长度，再发消息体 | 大量 RPC 协议、Kafka | 最通用；长度字段用网络字节序，必须校验上限防恶意超大值 |

工程上还有两个必须配套的动作：

1. **读满再解析**：`read` 返回多少就处理多少，长度头没读够 4 字节就继续读，消息体没读够 N 字节就继续读（第 12 节的 `read_all`）。写同理，`write` 也可能部分写。
2. **理解 Nagle 与延迟确认的连环坑**：Nagle 规定"有未确认数据在途时，小包先攒着"；延迟确认规定"ACK 等一等（最多约 40ms），说不定能捎带数据"。应用把一个请求拆成两次小 `write`（先头后体）时，第二段被 Nagle 扣住等 ACK，ACK 又被对端延迟确认扣住——**凭空多出约 40ms 延迟**。解法：合并成一次 write（最优），或 `TCP_NODELAY` 关掉 Nagle（低延迟场景标配，Redis、Nginx 都开）。反向工具 `TCP_CORK` 则是"主动攒满再发"，适合发文件前拼头部。

## 10. 可靠性是怎么做到的：确认、重传、两个窗口

面试问"TCP 怎么保证可靠"，按机制链条答，别报菜名：

1. **序列号 + 累积确认**：每个字节都有编号，ACK 表示"该编号之前的全收到了"。乱序的先缓存重排，重复的丢弃。SACK 扩展允许额外报告"中间哪些片段收到了"，避免重传整窗。
2. **超时重传（RTO）**：发出数据启动定时器，超时未确认就重发。RTO 由 RTT 的平滑均值和波动动态算出（不是定值），每次超时指数退避。已建立连接默认重传 `tcp_retries2=15` 次才放弃，总耗时约 15 分钟——所以"对端拔网线"后你的 write 可能十几分钟后才报错，需要应用层心跳或 `TCP_USER_TIMEOUT` 来快速失败。
3. **快速重传**：收到 3 个重复 ACK 不等超时立刻重传那一段，比 RTO 快得多。
4. **流量控制（rwnd）**：接收方在 ACK 里通告自己缓冲区还剩多少（接收窗口），发送方不超发——保护的是**对端**。窗口字段 16 位不够用，窗口缩放选项把它扩到最大约 1GB。
5. **拥塞控制（cwnd）**：慢启动指数涨、拥塞避免线性涨、丢包就砍——保护的是**网络**。实际发送上限 = min(rwnd, cwnd)，两个窗口一个管对端一个管路上，缺一不可。

连接建立相关的超时也值得记：主动方 SYN 默认重传 6 次（`tcp_syn_retries`，初始 RTO 1 秒、先线性后指数退避），connect 彻底失败约 2 分钟；被动方 SYN+ACK 默认重传 5 次（`tcp_synack_retries`），约 1 分钟后放弃。这解释了"connect 一个不通的地址要卡很久"——要快失败用非阻塞 connect 加自己的超时，或 `TCP_SYNCNT` 限制 SYN 重试次数。

最后是**保活**：TCP keepalive 默认关闭，开启后（`SO_KEEPALIVE`）空闲 7200 秒才发第一个探测，之后每 75 秒一次、9 次无响应判死——默认要两个多小时才发现对端消失，所以生产系统几乎都靠**应用层心跳**。别和 HTTP 的 Keep-Alive 混为一谈：前者是传输层探测对端死活的报文，后者是应用层"一条连接复用多个请求"的约定，名字像，毫无关系。

## 11. 实验一：亲手制造 CLOSE_WAIT 和 TIME_WAIT（C）

设计思路：客户端连上后发 5 字节就主动 `close`；服务器 accept 后**故意睡 20 秒不读不关**。这 20 秒里，服务器停在 CLOSE_WAIT、客户端停在 FIN_WAIT_2；服务器醒来 close 后，客户端进入 TIME_WAIT。全程用 `ss` 观察，把第 6、7 节的状态图变成亲眼所见。

服务器 `tcp_states_server.c`：

```c
// 编译：gcc -Wall -o states_server tcp_states_server.c
// 运行：./states_server   （只监听回环地址，不影响外部网络）
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

int main(void) {
    int lfd = socket(AF_INET, SOCK_STREAM, 0);            // 创建 TCP 套接字
    if (lfd < 0) { perror("socket"); return 1; }

    int on = 1;                                           // 允许重启后立刻重绑端口
    setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &on, sizeof(on));

    struct sockaddr_in addr;
    memset(&addr, 0, sizeof(addr));
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);        // 127.0.0.1，仅本机可达
    addr.sin_port = htons(9000);
    if (bind(lfd, (struct sockaddr *)&addr, sizeof(addr)) < 0) {
        perror("bind"); return 1;
    }
    if (listen(lfd, 128) < 0) { perror("listen"); return 1; }
    printf("监听 127.0.0.1:9000，等待连接...\n");

    int cfd = accept(lfd, NULL, NULL);                    // 握手由内核完成，这里只是取货
    if (cfd < 0) { perror("accept"); return 1; }
    printf("已连接。故意不读不关睡 20 秒——现在去 ss 里看 CLOSE_WAIT\n");
    sleep(20);                                            // 对端 FIN 早已到达，应用装死

    char buf[64];
    ssize_t n = read(cfd, buf, sizeof(buf));              // 先读出客户端发的 5 字节
    printf("第一次 read 返回 %zd\n", n);
    n = read(cfd, buf, sizeof(buf));                      // 数据读完，读到 FIN
    printf("第二次 read 返回 %zd（0 = 对端已关闭发送方向）\n", n);

    close(cfd);                                           // 应用终于 close，内核这才发 FIN
    printf("已 close：本端经 LAST_ACK 后关闭\n");
    close(lfd);
    return 0;
}
```

客户端 `tcp_states_client.c`：

```c
// 编译：gcc -Wall -o states_client tcp_states_client.c
// 运行：./states_client   （先启动服务器）
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

int main(void) {
    int fd = socket(AF_INET, SOCK_STREAM, 0);
    if (fd < 0) { perror("socket"); return 1; }

    struct sockaddr_in addr;
    memset(&addr, 0, sizeof(addr));
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);
    addr.sin_port = htons(9000);
    if (connect(fd, (struct sockaddr *)&addr, sizeof(addr)) < 0) {
        perror("connect"); return 1;                      // 触发三次握手
    }
    printf("ESTABLISHED，发 5 字节后立刻主动关闭\n");
    write(fd, "hello", 5);
    close(fd);                                            // 主动关闭：发出 FIN
    // TIME_WAIT 属于内核，进程退出它也在；这里睡着只是为了方便演示观察
    printf("已 close：本端 FIN_WAIT_1 → FIN_WAIT_2，服务器 close 后进入 TIME_WAIT\n");
    sleep(70);                                            // Linux TIME_WAIT 固定 60 秒
    return 0;
}
```

第三个终端里观察（全部只读）：

```bash
# 前 20 秒内执行：应看到服务器侧 CLOSE-WAIT、客户端侧 FIN-WAIT-2
ss -tan | grep 9000

# 20 秒后（服务器 close 之后）执行：应看到客户端侧 TIME-WAIT
ss -tan state time-wait
```

预期时间线：0 秒双方 ESTABLISHED → 客户端 close 后服务器 CLOSE-WAIT / 客户端 FIN-WAIT-2 → 20 秒服务器 close，瞬间经过 LAST-ACK → 客户端 TIME-WAIT 持续到约 80 秒 → 消失。两个细节：① 客户端 close 后连接成了孤儿，FIN_WAIT_2 受 `tcp_fin_timeout`（60 秒）兜底，本实验服务器 20 秒就 close，不会触发；② 如果反过来让服务器先 close，你会看到 TIME_WAIT 出现在服务器一侧——亲手验证"谁主动关谁进 TIME_WAIT"。

## 12. 实验二：复现粘包并用长度分帧修复（C）

服务器两种模式：`raw` 连发 "hello"、"world" 两条裸消息；`framed` 每条前面加 4 字节网络序长度头。客户端 `raw` 模式天真地读两次，`framed` 模式按协议严格读满再解析。

服务器 `sticky_server.c`：

```c
// 编译：gcc -Wall -o sticky_server sticky_server.c
// 运行：./sticky_server raw   或   ./sticky_server framed
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdint.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

// write 可能部分写，循环保证写满 n 字节
static int write_all(int fd, const void *buf, size_t n) {
    const char *p = buf;
    while (n > 0) {
        ssize_t w = write(fd, p, n);
        if (w < 0) return -1;
        p += w;
        n -= (size_t)w;
    }
    return 0;
}

int main(int argc, char **argv) {
    int framed = (argc > 1 && strcmp(argv[1], "framed") == 0);

    int lfd = socket(AF_INET, SOCK_STREAM, 0);
    int on = 1;
    setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &on, sizeof(on));
    struct sockaddr_in addr;
    memset(&addr, 0, sizeof(addr));
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);
    addr.sin_port = htons(9001);
    if (bind(lfd, (struct sockaddr *)&addr, sizeof(addr)) < 0) { perror("bind"); return 1; }
    if (listen(lfd, 128) < 0) { perror("listen"); return 1; }
    printf("模式：%s，监听 127.0.0.1:9001\n", framed ? "framed" : "raw");

    int cfd = accept(lfd, NULL, NULL);
    if (cfd < 0) { perror("accept"); return 1; }

    const char *m1 = "hello";
    const char *m2 = "world";
    if (!framed) {
        write_all(cfd, m1, 5);            // 第一条消息
        write_all(cfd, m2, 5);            // 紧跟着第二条，内核可能合并成一个段
    } else {
        uint32_t len = htonl(5);          // 长度头：网络字节序（大端）
        write_all(cfd, &len, 4);
        write_all(cfd, m1, 5);
        len = htonl(5);
        write_all(cfd, &len, 4);
        write_all(cfd, m2, 5);
    }
    close(cfd);
    close(lfd);
    return 0;
}
```

客户端 `sticky_client.c`：

```c
// 编译：gcc -Wall -o sticky_client sticky_client.c
// 运行：./sticky_client raw   或   ./sticky_client framed（与服务器模式对应）
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdint.h>
#include <errno.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

// 读满 n 字节才返回：处理部分读与被信号打断的情况
static int read_all(int fd, void *buf, size_t n) {
    char *p = buf;
    while (n > 0) {
        ssize_t r = read(fd, p, n);
        if (r == 0) return -1;                    // 对端提前关闭：消息被截断
        if (r < 0) {
            if (errno == EINTR) continue;         // 被信号打断，重试
            return -1;
        }
        p += r;
        n -= (size_t)r;
    }
    return 0;
}

int main(int argc, char **argv) {
    int framed = (argc > 1 && strcmp(argv[1], "framed") == 0);

    int fd = socket(AF_INET, SOCK_STREAM, 0);
    struct sockaddr_in addr;
    memset(&addr, 0, sizeof(addr));
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);
    addr.sin_port = htons(9001);
    if (connect(fd, (struct sockaddr *)&addr, sizeof(addr)) < 0) {
        perror("connect"); return 1;
    }
    usleep(300 * 1000);                           // 故意等 300ms，让两条消息都进接收缓冲区

    if (!framed) {
        char buf[64];
        for (int i = 1; i <= 2; i++) {            // 天真假设：一次 read 对应一条消息
            ssize_t n = read(fd, buf, sizeof(buf) - 1);
            if (n > 0) {
                buf[n] = '\0';
                printf("第 %d 次 read 拿到 %zd 字节：\"%s\"\n", i, n, buf);
            } else {
                printf("第 %d 次 read 返回 %zd（0 = 对端已关闭）\n", i, n);
            }
        }
    } else {
        for (int i = 1; i <= 2; i++) {
            uint32_t net_len;
            if (read_all(fd, &net_len, 4) < 0) {  // 先读满 4 字节长度头
                fprintf(stderr, "读长度头失败\n"); return 1;
            }
            uint32_t len = ntohl(net_len);        // 转回主机字节序
            if (len == 0 || len > 1024) {         // 必须校验长度上限，防恶意报文
                fprintf(stderr, "非法长度 %u\n", len); return 1;
            }
            char buf[1025];
            if (read_all(fd, buf, len) < 0) {     // 再读满 len 字节消息体
                fprintf(stderr, "读消息体失败\n"); return 1;
            }
            buf[len] = '\0';
            printf("第 %d 条消息（%u 字节）：\"%s\"\n", i, len, buf);
        }
    }
    close(fd);
    return 0;
}
```

运行方式（两个终端）：

```bash
# 终端 1                          # 终端 2
./sticky_server raw               ./sticky_client raw
# 典型输出：
# 第 1 次 read 拿到 10 字节："helloworld"   ← 两条消息粘在一起
# 第 2 次 read 返回 0（0 = 对端已关闭）     ← 第二次 read 什么都没了

./sticky_server framed            ./sticky_client framed
# 输出永远正确：
# 第 1 条消息（5 字节）："hello"
# 第 2 条消息（5 字节）："world"
```

如实说明：粘包是**概率现象**，取决于内核合段时机与应用读取时机；本实验用"客户端先睡 300ms"把概率放大到回环环境下几乎必现，但不保证任何环境下都粘。这恰恰是要点——**依赖运气的协议就是错的协议**，framed 模式无论粘不粘、拆不拆都正确。

## 13. 观察命令速查

以下命令全部只读，可放心在生产机执行（tcpdump 需要 root）：

```bash
ss -tan                          # 所有 TCP 连接及状态（-t TCP，-a 全部，-n 数字端口）
ss -tan state time-wait          # 只看 TIME_WAIT
ss -tan state close-wait         # 只看 CLOSE_WAIT（查自己应用的漏 close）
ss -s                            # 各状态连接数汇总
ss -lnt                          # 监听队列：Recv-Q 当前排队数 / Send-Q 上限
cat /proc/net/sockstat           # TCP 总量：inuse/orphan/tw/alloc/mem
nstat -az | grep -i Listen       # 全连接队列溢出/丢弃计数（连续观察是否增长）
tcpdump -i any -nn 'tcp port 9000'                    # 抓指定端口
tcpdump -i lo -nn 'tcp[tcpflags] & (tcp-syn|tcp-fin) != 0'   # 只抓握手挥手包

# 只读查看内核参数当前值
sysctl net.ipv4.tcp_tw_reuse net.ipv4.tcp_fin_timeout net.core.somaxconn
```

改参数的命令一律慎用：`sysctl -w` 立即生效但不持久，写 `/etc/sysctl.conf` 才是长久之计；生产机改任何网络参数前先弄清第 5、8 节讲的语义，别照抄网上的"优化模板"。

## 14. 踩坑清单

1. **把 `tcp_fin_timeout` 当 TIME_WAIT 时长**：它管的是孤儿 FIN_WAIT_2；Linux TIME_WAIT 固定 60 秒，改不了（除非改内核源码重编）。
2. **照老教程开 `tcp_tw_recycle`**：4.12 内核已删除；老内核上开它会让 NAT 后的部分用户随机连不上，是著名生产事故源。
3. **把 `SO_REUSEADDR` 当 TIME_WAIT 连接复用**：它只解决"服务器重启时 bind 报 EADDRINUSE"，跟四元组复用无关。
4. **看到 CLOSE_WAIT 多就去调内核**：这是应用没 close 的 bug，查代码异常路径和连接池，内核参数救不了。
5. **把粘包当 TCP 的缺陷**：字节流本来就没有边界，分帧是应用层协议的责任。
6. **假设一次 read 对应一次 write**：必须循环读满协议规定的字节数，`read`/`write` 都可能只完成一部分。
7. **以为 write 返回成功 = 对端收到**：只代表数据进了本机发送缓冲区；对端收到要靠应用层确认，掉电丢数据别怪 TCP。
8. **对端关闭后继续 write**：第一次 write 可能"成功"（对端回 RST），第二次触发 SIGPIPE 默认杀死进程。用 `send(MSG_NOSIGNAL)` 或忽略 SIGPIPE，处理 EPIPE。
9. **把 listen 的 backlog 当半连接队列**：Linux 2.2 起是全连接队列；半连接队列由 `tcp_max_syn_backlog` 控制。
10. **只调大 backlog 不看 somaxconn**：会被静默截断，老内核默认 128，白调。
11. **短连接风暴打下游**：每次请求新建连接又主动关闭，客户端临时端口被 TIME_WAIT 占满报 EADDRNOTAVAIL。上连接池/长连接，而不是搜"TIME_WAIT 优化脚本"。
12. **混淆 TCP keepalive 和 HTTP Keep-Alive**：前者是传输层死活探测（默认 2 小时才探测，基本没用），后者是应用层连接复用；生产判活靠应用层心跳。
13. **一个请求拆两次小 write**：Nagle + 延迟确认组合拳凭空多 40ms。合并写或开 TCP_NODELAY。
14. **用默认阻塞 connect 连不通的地址**：SYN 重试 6 次约 2 分钟才报错。客户端要快速失败：非阻塞 connect + 自己的超时，或 TCP_SYNCNT。
15. **序列号细节答错**：SYN 和 FIN 各消耗一个序列号，纯 ACK 不消耗；第三次握手的 ACK 可以带数据。

## 15. 面试真题

**1. 描述三次握手的过程和状态变化。**

客户端发 SYN（seq=x）进入 SYN_SENT；服务器回 SYN+ACK（seq=y，ack=x+1）进入 SYN_RCVD；客户端回 ACK（ack=y+1）进入 ESTABLISHED，服务器收到后也进入 ESTABLISHED。本质是双向同步初始序列号并各自获得确认，中间两步合并所以是三次。SYN 不带数据但消耗一个序列号。

**2. 为什么是三次握手，两次不行吗？**

核心是防止网络里滞留的旧 SYN 突然到达服务器，让服务器建立一条客户端根本不想要的"幽灵连接"白白浪费资源。三次握手下客户端能通过确认号识别出这是过期请求并回 RST 拒绝；两次握手服务器无法区分新旧请求。同时三次恰好完成双向 ISN 同步，四次只是徒增延迟。

**3. 为什么挥手是四次？什么情况下能抓到三次？**

FIN 只表示"我没有数据要发了"，全双工两个方向要分别关；被动方的 ACK 由内核立刻发，而它的 FIN 要等应用调 close，中间隔着应用处理时间，所以通常合不了、成四次。如果被动方应用立刻 close 且延迟确认把 ACK 捎上，FIN 和 ACK 合并，抓包就是三次。

**4. ISN 为什么是随机的，不从 0 开始？**

一是防止上一条同四元组连接的迟到报文序列号恰好落在新连接窗口内造成数据错乱，随机化让新旧空间几乎不可能重叠。二是安全：ISN 可预测的话攻击者可以盲伪造报文注入连接（序列号预测攻击）。所以 ISN 由时钟加随机因素生成。

**5. 说说半连接队列和全连接队列，SYN flood 怎么防？**

半连接队列存 SYN_RCVD 状态连接，大小由 tcp_max_syn_backlog 定；全连接队列存握手完成等 accept 的连接，大小是 listen backlog 与 somaxconn 的较小值。SYN flood 用伪造源 IP 塞满半连接队列；syncookies 在队列满时把状态编码进 ISN 不占队列，从而免疫，代价是丢部分 TCP 选项。全连接队列溢出默认丢 ACK 让服务器重传 SYN+ACK，表现为偶发首请求慢。

**6. TIME_WAIT 有什么作用？为什么等 2MSL？Linux 里多久？**

两个作用：最后一个 ACK 丢失时对端重传 FIN 还能补 ACK，保证对端正常关闭；让旧连接的迷路报文在网络中死透，不污染同四元组的新连接。一来一回最坏各活一个 MSL，所以等 2MSL。Linux 固定 60 秒，是内核常量，tcp_fin_timeout 管的不是它。

**7. 线上 TIME_WAIT 太多怎么办？**

先分清角色：客户端端口耗尽才是真痛点，根治靠长连接/连接池减少主动关闭。其次可开 tcp_tw_reuse（仅对主动 connect 方生效，需双方时间戳，现代内核默认仅回环），服务器侧可适当调大 tcp_max_tw_buckets。绝不开已删除的 tcp_tw_recycle（NAT 丢包事故），也不调小 buckets 保险丝。

**8. 大量 CLOSE_WAIT 怎么排查？**

CLOSE_WAIT 表示对端已发 FIN 而本端应用没调 close，几乎必然是自己代码的 bug：异常路径漏关、连接池归还缺陷、线程卡死没走到 close。用 ss 找到对端地址定位是哪个下游，再顺着代码找该连接的关闭路径。调内核参数没有用，这一步答出来就赢过大多数候选人。

**9. FIN_WAIT_2 是什么？谁该为它负责？**

主动关闭方的 FIN 被确认、等对端 FIN 的中间态，此时还能收数据（半关闭合法状态）。堆积说明对端应用迟迟不 close（对端在 CLOSE_WAIT），责任在对端代码。本端应用已 close 的孤儿 FIN_WAIT_2 由 tcp_fin_timeout（默认 60 秒）兜底回收；还持有描述符的不受此限制。

**10. 什么是粘包？怎么解决？**

TCP 是字节流不保留消息边界，发送端多次 write 可能被合并读取（粘）或一条消息被分多次读取（拆），这是语义不是 bug。解决靠应用层分帧：定长、分隔符或长度前缀，配合"读满再解析"的循环。UDP 保留报文边界所以没有粘包，但有分片丢包放大问题。

**11. TCP 和 UDP 怎么选？**

要求每个字节可靠有序（支付、文件、数据库协议）用 TCP；实时性优先、迟到数据无意义（音视频、游戏状态同步）或需要组播用 UDP。UDP 把可靠性留给应用自定义，QUIC 就是在 UDP 上自建重传与多路复用来绕开内核 TCP 的限制。头部开销 20+ 对 8 字节只是次要因素。

**12. TCP 怎么保证可靠性？**

序列号加累积确认解决乱序去重，超时重传（RTO 随 RTT 动态计算、指数退避）和 3 个重复 ACK 触发的快速重传解决丢包，SACK 避免整窗重传。接收窗口 rwnd 做流量控制保护对端，拥塞窗口 cwnd 做慢启动/拥塞避免保护网络，实际发送量取两者较小值。校验和兜住比特错误。

**13. shutdown 和 close 有什么区别？**

shutdown(SHUT_WR) 只关写方向发 FIN，读方向继续可用，实现半关闭——发完请求后仍可收响应；close 释放描述符、两个方向一起放弃（多进程共享时只减引用计数）。对端关闭后继续 write 会触发 SIGPIPE/EPIPE，本端 close 后再用该描述符则是 EBADF；shutdown 写方向后对端 read 返回 0。需要"请求发完了但还要读响应"的协议用 shutdown。

## 16. 参考资料

本章知识点覆盖对照了以下公开资料，正文与示例代码为作者原创重写，未整段复制原文：

- Linux 手册 tcp(7)：字节流语义、内核参数（syncookies/tw_reuse/fin_timeout/重试次数）、TCP_NODELAY 与 TCP_CORK —— https://man7.org/linux/man-pages/man7/tcp.7.html
- RFC 9293（TCP 协议标准）：状态机、三次握手与同时打开、关闭流程、TIME-WAIT 2MSL 要求 —— https://www.rfc-editor.org/rfc/rfc9293.html
- Linux 手册 listen(2)：backlog 语义变迁、somaxconn 封顶、半连接队列参数 —— https://man7.org/linux/man-pages/man2/listen.2.html
- Linux 内核文档 IP Sysctl：tcp_tw_reuse 取值与默认、tw_reuse_delay、max_tw_buckets、fin_timeout 的孤儿语义 —— https://docs.kernel.org/networking/ip-sysctl.html
- 卡码笔记：三次握手详细流程与"为什么不是两次"高频考点对照 —— https://notes.kamacoder.com/base/tcp-three-way-handshake.html

## 17. 上一节 | 下一节

- 上一节：[5.4 死锁与并发控制](../../05-os/04-deadlock/README.md)
- 下一节：6.2 Socket 编程（待写）

> 作者：青松与桑叶。TCP 题的满分答法不是背流程图，而是抓住两条主线：握手挥手的一切细节都源于"全双工 + 双向序列号同步"，粘包的一切坑都源于"字节流没有边界"；再能把 CLOSE_WAIT 指向应用代码、把 TIME_WAIT 指向连接模式而不是内核参数，面试官就知道你是真写过网络程序的人。
