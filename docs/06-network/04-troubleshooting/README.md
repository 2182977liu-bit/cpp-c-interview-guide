# 6.4 网络排障
> 作者：青松与桑叶
> 本系列教程定位：保姆级、通俗易懂、每一步都可运行、中文原创

## 目录
- [1. 全景：排障就是找到包死在哪一跳](#1-全景排障就是找到包死在哪一跳)
- [2. ss 快速上手：先看状态与队列](#2-ss-快速上手先看状态与队列)
- [3. Recv-Q/Send-Q 的两副面孔](#3-recv-qsend-q-的两副面孔)
- [4. ss 进阶：定时器与 TCP 内部信息](#4-ss-进阶定时器与-tcp-内部信息)
- [5. 内核计数器：让内核自己交代](#5-内核计数器让内核自己交代)
- [6. tcpdump 快速上手：抓到第一个包](#6-tcpdump-快速上手抓到第一个包)
- [7. 过滤表达式：只抓关心的包](#7-过滤表达式只抓关心的包)
- [8. 读懂 tcpdump 的输出行](#8-读懂-tcpdump-的输出行)
- [9. 连接失败谱系：RST、黑洞与不可达](#9-连接失败谱系rst黑洞与不可达)
- [10. 实验一：自带超时的 connect 探测工具](#10-实验一自带超时的-connect-探测工具)
- [11. 超时时间线：内核什么时候放弃](#11-超时时间线内核什么时候放弃)
- [12. 重传与丢包：怎么确认、怎么分类](#12-重传与丢包怎么确认怎么分类)
- [13. 零窗口：接收端吃不下了](#13-零窗口接收端吃不下了)
- [14. 实验二：亲手制造一次零窗口](#14-实验二亲手制造一次零窗口)
- [15. CLOSE_WAIT 与 TIME_WAIT：两种积压两种命](#15-close_wait-与-time_wait两种积压两种命)
- [16. accept 队列溢出：偶发连接超时的元凶](#16-accept-队列溢出偶发连接超时的元凶)
- [17. RST 谱系：谁杀了这条连接](#17-rst-谱系谁杀了这条连接)
- [18. 案例：接口偶发超时的分层排查](#18-案例接口偶发超时的分层排查)
- [19. 抓包工程实践：双端抓包与文件管理](#19-抓包工程实践双端抓包与文件管理)
- [20. 观察命令速查](#20-观察命令速查)
- [21. 踩坑清单](#21-踩坑清单)
- [22. 面试真题](#22-面试真题)
- [23. 参考资料](#23-参考资料)
- [24. 上一节 | 下一节](#24-上一节--下一节)

---

## 1. 全景：排障就是找到包死在哪一跳

前三节学的是"网络怎么正常工作"：6.1 讲 TCP 状态机，6.2 讲 socket API，6.3 讲 HTTP 语义。这一节反过来：**网络不正常的时候，怎么找到问题**。面试官问"线上接口偶尔超时，你怎么查"，考的不是背命令，而是你有没有一套分层定位的思路。

一个请求从你的进程到对方进程，要过这么多关：

```
应用代码 → DNS 解析 → 路由/网卡 → 网络路径 → 对端网卡
        → 对端内核（队列/防火墙）→ 对端应用（accept/读/处理/写）
```

任何一关都可能把包"吃掉"或把请求"卡住"。排障的本质就是**逐关排除，找到包死在哪一跳**。每一关都有对应的观察工具：

| 层次 | 要回答的问题 | 工具 | 开销 |
|------|--------------|------|------|
| 应用层 | 请求走到哪一步了 | 日志、`curl -w` 分段计时 | 低 |
| socket 层 | 连接什么状态、队列积压没、归哪个进程 | `ss`、`lsof` | 零（只读） |
| 内核 TCP 层 | 有没有重传、丢包、队列溢出 | `nstat`、`/proc/net/snmp` | 零（只读） |
| 线上字节 | 到底发了什么、收了什么 | `tcpdump`、Wireshark | 中（抓包有成本） |
| 路径连通 | 通不通、走哪条路 | `ping`、`traceroute`/`mtr` | 低 |

两条原则先记住：

1. **先看便宜的证据，再上贵的手段**。`ss` 和 `nstat` 是只读零开销的，先跑；抓包有 CPU 和磁盘成本，生产环境要加过滤、限数量、写文件轮转（第 19 节）。
2. **先定位层次，再深挖细节**。连不上（connect 失败）和连上了但响应慢（read 超时）是完全不同的两类问题，排查路径从第一步就分岔（第 18 节）。

本章命令全部标注「只读」或「慎用」。只读的随便跑；慎用的（改内核参数、改防火墙、杀连接）会改变系统状态，生产环境先想清楚再动手。

## 2. ss 快速上手：先看状态与队列

`ss` 是 socket 统计工具，取代老的 `netstat`：它直接走内核的 sock_diag 接口，连接数巨大时也比逐行解析 `/proc/net/tcp` 快得多。6.1 用它看过 TIME_WAIT，这里系统过一遍。

最常用的几条（全部只读）：

```bash
ss -lntup        # 监听中的 TCP/UDP + 端口数字显示 + 所属进程（看服务起没起来）
ss -tan          # 所有 TCP 连接，含各种状态（看连接分布）
ss -s            # 汇总统计：各状态总数、orphan 数、TIME_WAIT 数（连接太多时先看这个）
ss -tanp state close-wait          # 只看 CLOSE_WAIT 连接及其进程（第 15 节）
ss -tan state time-wait | wc -l    # 数 TIME_WAIT（6.1 的老朋友）
```

选项拆开记：`-l` 只看监听（默认不显示监听套接字），`-a` 监听和已连接都看，`-n` 不做服务名解析（直接显示 9000 而不是把它翻译成服务名），`-t`/`-u` 选 TCP/UDP，`-p` 显示进程。

`ss` 还支持**状态过滤 + 表达式过滤**，这是它比 netstat 强的地方：

```bash
# 只看连到本机 9000 端口、处于 ESTABLISHED 的连接，并显示定时器
ss -o state established '( dport = :9000 or sport = :9000 )'

# 只看 SYN-SENT：本机正在连谁、连不上的连接卡在这里
ss -tan state syn-sent
```

状态名就是 6.1 的状态机：`established`、`syn-sent`、`syn-recv`、`fin-wait-1`、`fin-wait-2`、`time-wait`、`close-wait`、`last-ack`、`listening`、`closing`。还有几个集合别名：`connected`（除 listening/closed 外全部）、`synchronized`（connected 里再去掉 syn-sent）、`bucket`（time-wait 和 syn-recv 这类轻量 mini-socket）。

表达式支持 `dst`/`src`（地址）、`dport`/`sport`（端口，可比较大小）、`and`/`or`/`not` 组合。**表达式整体要用引号包住**，否则 shell 会把括号和 `>` 吃掉——这和 tcpdump 的坑一模一样（第 7 节）。

一个实用判断链：服务连不上 → `ss -lnt` 看端口在不在监听 → 不在，查进程；在，看监听地址是 `127.0.0.1` 还是 `0.0.0.0`（绑了回环地址，外部当然连不进来）→ 都对，再往防火墙和队列查（第 16 节）。

## 3. Recv-Q/Send-Q 的两副面孔

`ss` 输出里最有排障价值的两列是 `Recv-Q` 和 `Send-Q`，但**它们在监听套接字和已连接套接字上含义完全不同**，面试高频，先钉死：

| 套接字类型 | Recv-Q | Send-Q |
|------------|--------|--------|
| LISTEN（监听） | accept 队列里已完成握手、还没被 accept 取走的连接数 | accept 队列的最大长度（backlog 与 somaxconn 取小） |
| 已连接（ESTABLISHED 等） | 已到达内核接收缓冲区、应用还没 read 走的字节数 | 已发出去、还没收到对端 ACK 的字节数 |

两种积压对应两种病：

- **监听行 Recv-Q 持续逼近 Send-Q**：accept 太慢或 backlog 太小，队列要满了。满了之后新连接的握手包会被丢弃，客户端表现为"偶尔连接超时"——第 16 节专门讲。
- **已连接行 Recv-Q 持续很大**：对端在发，本端应用不读（或读得慢）。继续发展就是零窗口，对端被迫停发——第 13、14 节专门讲。
- **已连接行 Send-Q 持续很大**：本端在发，对端不收（对端应用不读，或网络丢包严重导致 ACK 回不来）。配合 `ss -ti` 的重传计数区分这两种原因（第 4、12 节）。

```bash
# 只读：看 9000 端口相关连接的队列与内存
ss -tnm '( sport = :9000 or dport = :9000 )'
```

`-m` 会追加一行 `skmem:(r...,rb...,t...,tb...,w...,d...)`：`r` 是接收队列实际占用的内存、`rb` 是接收缓冲上限，`t`/`tb` 是发送侧对应值，`w` 是已排队还没发到 IP 层的发送内存，`d` 是这个 socket 上丢过的包数。`r` 逼近 `rb`，就是"应用不读"的实锤。

**一句话记忆：LISTEN 行数的是"连接"，已连接行数的是"字节"；Recv-Q 大怪本端应用不读，Send-Q 大怪对端不收或网络丢包。**

## 4. ss 进阶：定时器与 TCP 内部信息

`ss -o` 显示每条连接的定时器，格式 `timer:(名字,到期时间,已重传次数)`。名字只有五种，每种都指向一类问题：

| 定时器名 | 含义 | 看到它说明什么 |
|----------|------|----------------|
| `on` | 重传定时器（含早期重传、TLP 探测） | 有数据发出去没被确认，正在重传——网络丢包或对端异常 |
| `keepalive` | 保活定时器 | 连接空闲，内核在周期性探测对端还活着没 |
| `timewait` | TIME_WAIT 倒计时 | 正常，主动关闭方的 2MSL 等待（6.1） |
| `persist` | 零窗口探测定时器 | 对端通告了零窗口，本端在反复探测窗口开没开——对端应用不读 |
| `unknown` | 以上都不是 | 一般无异常 |

`ss -i` 显示 TCP 内部参数，相当于把内核里这条连接的"仪表盘"搬出来（示意输出）：

```
ESTAB 0 0 10.0.0.8:52344 10.0.0.9:9000
     cubic wscale:7,7 rto:204 rtt:0.98/0.49 mss:1448 pmtu:1500
     cwnd:10 ssthresh:7 retrans:0/3 bytes_acked:10240 segs_out:20 segs_in:15
     send 118.2Mbps lastsnd:46572 lastrcv:46572 lastack:46572
```

排障最该盯的几个字段：

- **`rtt:均值/偏差`**（毫秒）：这条连接的往返时延。同机房突然从 0.5ms 涨到几十 ms，路径或对端有问题。
- **`rto`**（毫秒）：当前重传超时。它由 RTT 算出来；发生超时重传后指数退避，实际 RTO = `rto << backoff`（`backoff` 字段就是退避次数）。`rto` 异常大说明这条连接经历过多次超时。
- **`retrans:当前/累计`**：斜杠前是还没被确认的重传段数，斜杠后是这条连接累计重传数。累计值持续增长 = 这条连接在持续丢包。
- **`cwnd`**：拥塞窗口。丢包后被砍小，吞吐上不去时看它是不是被压到个位数。
- **`lastsnd`/`lastrcv`/`lastack`**（毫秒）：距上次发包/收包/收 ACK 多久了。判断"连接是不是早就没动静了"比翻日志快。
- **`pmtu`**：路径 MTU。怀疑大包卡死（第 18 节 MTU 黑洞）时看它。

组合技（只读）：

```bash
ss -tino state established '( dport = :9000 )'  # 到 9000 的连接：内部参数 + 定时器
```

看到 `timer:(on,...,5)` + `retrans:2/17` + `backoff:3`，不用抓包就能下结论：这条连接正在经历严重丢包，已经退避重传多轮。

## 5. 内核计数器：让内核自己交代

`ss` 看的是"每条连接"，内核还维护一份"全局账本"：TCP/IP 各层收发了多少包、丢了多少、重传了多少、队列溢出多少次。账本在 `/proc/net/snmp` 和 `/proc/net/netstat` 里，用 `nstat` 读最方便（iproute2 自带）：

```bash
nstat -az | grep -E 'ListenOverflows|ListenDrops|SynRetrans|RetransSegs'  # 只读：绝对值
nstat -n     # 只读：不输出，把当前值记为基线
# ……复现问题（比如压测一轮）……
nstat        # 只读：显示距上次基线的增量——问题期间发生了什么，一目了然
```

`nstat` 默认输出的是**距上次运行的增量**，不是绝对值；排障时先 `nstat -n` 清基线再复现问题，看增量才干净。这是和 `ss` 互补的视角：ss 告诉你"这条连接现在什么样"，nstat 告诉你"这段时间内核总共遭遇了什么"。

高频排障计数器（名字以 nstat 输出为准，TcpExt 前缀是 Linux 扩展）：

| 计数器 | 含义 | 指向的问题 |
|--------|------|------------|
| `TcpRetransSegs` | 重传的段数 | 丢包（配合下面几个分类） |
| `TcpExtTCPSynRetrans` | SYN/SYN+ACK 的重传数 | 连接建立阶段就不通：防火墙、队列溢出、对端没起 |
| `TcpExtTCPFastRetrans` | 快速重传触发的重传 | 零星丢包（收到重复 ACK/SACK 触发，恢复快） |
| `TcpExtTCPSlowStartRetrans` | 超时进入 Loss 状态后的重传 | 严重丢包（RTO 超时，恢复慢） |
| `TcpExtTCPLostRetransmit` | 重传包又丢了 | 路径质量极差 |
| `TcpExtListenOverflows` | accept 队列满导致的丢包 | 应用 accept 慢/backlog 小（第 16 节） |
| `TcpExtListenDrops` | LISTEN 状态下的一切丢包 | ListenOverflows 的超集，内存不足等也计入 |
| `TcpExtTCPToZeroWindowAdv` | 接收窗口从非零降到零的次数 | 本端应用消费不过来（第 13 节） |
| `TcpExtTCPAbortOnTimeout` | 定时器耗尽、内核放弃连接 | 对端长时间失联（第 11、17 节） |
| `TcpEstabResets` | ESTABLISHED/CLOSE_WAIT 收到 RST | 连接被对端或中间设备杀掉（第 17 节） |
| `TcpExtSyncookiesSent` | 发出的 SYN cookie 数 | 半连接队列满过（SYN 洪水或突发连接潮） |

两个容易算错的点：

1. **ListenOverflows 涨，ListenDrops 一定跟着涨**（前者是后者的子集）；反过来 ListenDrops 单独涨，可能是内存分配失败等其他原因，别一律当成队列溢出。
2. **重传率的分母别用 TcpOutSegs**。OutSegs 包含大量纯 ACK，会把重传率稀释得失真；内核文档推荐用 `TcpExtTCPOrigDataSent`（只数携带原始数据的包，不含重传）做分母：`重传率 ≈ TcpRetransSegs / TcpExtTCPOrigDataSent`。经验上超过 1% 就值得查，超过 3% 业务大概率已经能感知到卡顿。

## 6. tcpdump 快速上手：抓到第一个包

计数器和 ss 都是"间接证据"，`tcpdump` 给的是**直接证据：线上真实流动的字节**。它把网卡上匹配过滤条件的包抓下来解析打印，或存成 pcap 文件事后分析。

先跑通最小流程（抓包需要 root 或相应 capability；读已保存的文件不需要特权）：

```bash
sudo tcpdump -D                          # 只读：列出可抓包的接口
sudo tcpdump -ni eth0 -c 10              # 抓 eth0 上 10 个包就退出（慎用：生产抓包有开销）
sudo tcpdump -ni lo 'tcp port 9000'      # 抓回环上的 9000 端口（本机实验用这个）
sudo tcpdump -ni eth0 -w cap.pcap 'host 10.0.0.9 and tcp port 9000'   # 存文件
tcpdump -nr cap.pcap                     # 只读：离线读文件，不需要 root
```

选项逐个说：

- **`-i 接口`**：不指定时 tcpdump 自动挑一个编号最小、已启用的接口，**且排除回环**——本机 127.0.0.1 的实验必须显式 `-i lo`，否则一个包都抓不到，这是新手第一大坑。`-i any` 是 Linux 的伪接口，抓所有常规接口（但不启用混杂模式）。
- **`-n`**：不做名字解析。tcpdump 的 `-n` 同时关掉地址和端口的反解（注意和 ss 不同，ss 的 `-n` 只管服务名）。不加它，tcpdump 会对每个 IP 做 DNS 反查，输出又慢又可能制造额外的 DNS 流量污染现场。
- **`-c 数量`**：抓够就退，生产环境必加，防止刷屏和失控。
- **`-w 文件` / `-r 文件`**：写 pcap / 读 pcap。生产排障的标准姿势是 `-w` 落盘 + 拿回本地用 Wireshark 分析，而不是在终端里边抓边读。
- **`-s 长度`**：每包最多抓多少字节（snaplen），现代版本默认 262144，足够抓全包；`-s 0` 等价于默认值。早期版本默认值很小，截断的包会显示 `[|tcp]` 这类标记。只关心头部时可以调小省空间，但别把要分析的层截掉。
- **`-A` / `-X`**：按 ASCII / 十六进制+ASCII 打印包内容，看明文协议（HTTP）利器；HTTPS 抓到的是密文，别指望看出请求内容。
- **`-e`**：连链路层头（MAC 地址）一起打印，查 ARP/二层问题时用。
- **`-v`/`-vv`**：更详细，`-v` 会显示 IP 头的 TTL、ID、总长度——判断包走的路径、是否分片时有用。
- **`-Q in|out|inout`**：只抓入向/出向/双向（Linux 支持），排除自己发出的包干扰时好用。

结束时 tcpdump 打印三个计数：`captured`（抓到并处理的）、`received by filter`（到达过滤器的）、`dropped by kernel`（**抓包缓冲区不足被内核丢掉的**）。第三个数大了说明抓包本身在丢包——加大 `-B` 缓冲（单位 KiB）、调小 `-s`、用 `-w` 少做打印解析。注意：**这是"抓包丢包"，不是"业务丢包"**，两者别混为一谈（第 21 节踩坑）。

## 7. 过滤表达式：只抓关心的包

tcpdump 的过滤表达式（BPF 语法）在**内核里**执行，不匹配的包根本不会拷贝到用户态——过滤越精准，抓包开销越小。生产环境永远带过滤条件，裸抓全量流量是大忌。

基本积木（原语）可以按方向、协议、地址、端口组合：

```bash
sudo tcpdump -ni eth0 'host 10.0.0.9'                    # 与该 IP 相关的所有包
sudo tcpdump -ni eth0 'src host 10.0.0.9 and port 53'    # 从该 IP 来的 53 端口流量
sudo tcpdump -ni eth0 'net 10.0.0.0/24'                  # 整个网段
sudo tcpdump -ni eth0 'tcp portrange 8000-9000'          # 端口范围
sudo tcpdump -ni eth0 'icmp'                             # 只看 ICMP（ping、不可达消息）
sudo tcpdump -ni eth0 'tcp and not port 22'              # 排除自己的 SSH 流量
```

进阶：按 TCP 标志位过滤。TCP 头第 13 字节是标志位，`tcp[tcpflags]` 是它的别名，`tcp-syn`、`tcp-fin`、`tcp-rst`、`tcp-push`、`tcp-ack` 等是各标志的掩码：

```bash
# 只看握手和挥手包（SYN 或 FIN 置位），快速浏览连接的建立与关闭
sudo tcpdump -ni eth0 'tcp[tcpflags] & (tcp-syn|tcp-fin) != 0'

# 只看纯 SYN（第 13 字节恰好等于 2，即只有 SYN 位）——观察连接请求与 SYN 重传
sudo tcpdump -ni eth0 'tcp[13] == 2'

# 只看 RST——谁在杀连接（第 17 节）
sudo tcpdump -ni eth0 'tcp[tcpflags] & tcp-rst != 0'
```

`tcp[13] == 2` 和 `tcp[tcpflags] & tcp-syn != 0` 的区别值得琢磨：前者要求**只有** SYN 位（排除 SYN+ACK），后者只要求 SYN 置位（SYN+ACK 也命中）。原理就是把第 13 字节和掩码做与运算——手册里用二进制一位位推了一遍，理解一次就再也不用背。

再来一个手册级的例子，只抓 80 端口**携带数据**的包（排除纯 ACK/SYN/FIN）：

```bash
sudo tcpdump -ni eth0 'tcp port 80 and (((ip[2:2] - ((ip[0]&0xf)<<2)) - ((tcp[12]&0xf0)>>2)) != 0)'
```

拆开读：`ip[2:2]` 是 IP 总长度，`ip[0]&0xf` 取 IP 头长度（单位 4 字节，左移 2 位换算成字节），`tcp[12]&0xf0` 右移 2 位得到 TCP 头长度（高 4 位是头长，单位也是 4 字节）。总长减两个头长就是载荷长度，不等于 0 即有数据。

**引号是铁律**：表达式里的 `&`、`(`、`)`、`>`、`|` 都是 shell 特殊字符，不加引号会被 shell 先解释掉。最稳的写法是把整个表达式用单引号包住放在命令末尾；手册还推荐用 `--` 把选项和表达式隔开（`tcpdump -ni eth0 -- 'tcp port 9000'`），彻底避免表达式被当成选项。

## 8. 读懂 tcpdump 的输出行

抓到包只是开始，读懂每一行才是排障能力。TCP 包的输出格式：

```
时间戳 IP 源IP.源端口 > 目的IP.目的端口: Flags [标志], seq 起:止, ack 号, win 窗口, options [选项], length 载荷长度
```

一次典型的"连接→发数据→关闭"（示意输出，回环 9000 端口）：

```
14:02:11.336401 IP 127.0.0.1.52344 > 127.0.0.1.9000: Flags [S], seq 768512, win 65535, options [mss 65496,sackOK,nop,wscale 7], length 0
14:02:11.336452 IP 127.0.0.1.9000 > 127.0.0.1.52344: Flags [S.], seq 947648, ack 768513, win 65535, options [mss 65496,sackOK,nop,wscale 7], length 0
14:02:11.336470 IP 127.0.0.1.52344 > 127.0.0.1.9000: Flags [.], ack 1, win 512, length 0
14:02:11.337001 IP 127.0.0.1.52344 > 127.0.0.1.9000: Flags [P.], seq 1:21, ack 1, win 512, length 20
14:02:11.337050 IP 127.0.0.1.9000 > 127.0.0.1.52344: Flags [.], ack 21, win 512, length 0
14:02:11.338000 IP 127.0.0.1.52344 > 127.0.0.1.9000: Flags [F.], seq 21, ack 1, win 512, length 0
```

逐个字段拆解：

- **Flags**：`S`=SYN、`F`=FIN、`P`=PSH、`R`=RST、`U`=URG、`.`=ACK（纯确认用点表示）、`W`/`E` 是拥塞相关的 CWR/ECE。组合着写：`[S.]` 就是 SYN+ACK，`[R.]` 是 RST+ACK，`[P.]` 是带数据的 PSH+ACK。6.1 的状态机在这里变成了肉眼可见的字节。
- **seq 起:止**：本包数据覆盖的序号区间，**含头不含尾**。`seq 1:21` 表示 20 字节载荷。关键细节：**tcpdump 默认显示相对序号**——每个方向看到的第一个包显示真实序号（如 768512），之后显示相对偏移，于是序号直接可读成"这是这条流的第几个字节"。想看真实序号加 `-S`。
- **ack 号**：期望对方下一个字节的序号，即"你发的前 N 个字节我都收到了"。SYN 和 FIN 各占一个序号，所以握手后 ack 是 1 而不是 0。
- **win**：对端通告的接收窗口。注意这是报文里的**原始字段值**，如果握手协商了窗口缩放（`wscale 7`），真实窗口要再左移对应位数——拿 win 原始值直接当字节数会差一百多倍。
- **length**：TCP 载荷字节数。纯 ACK、SYN、FIN 通常是 0；**length 0 的包不携带应用数据**，看到满屏 length 0 别以为"没流量"，那可能是零窗口探测或保活。

排障时的读法：

1. **找重传**：同一方向、相同 seq 区间的包出现两次以上就是重传。加 `-ttt` 显示相邻两行的时间差，重传间隔 200ms 上下是 RTO 重传，1s、2s、4s 递增是 SYN 重传（第 11 节）。
2. **找零窗口**：某方向持续 `win 0`，配合对端发来的 length 1 或 0 的小探测包——第 13 节。
3. **找 RST**：`Flags [R]` 或 `[R.]` 出现在谁的方向上，谁就是杀连接的一方（或中间设备冒充它）。
4. **看时间戳**：`-tttt` 显示完整日期时间（便于和对端抓包对时），`-ttt` 显示行间隔（找停顿用）。默认时间戳是内核给包打戳的时刻，不是网卡收到包的物理时刻，中间有中断调度延迟，纳秒级较真时要知道这点。

## 9. 连接失败谱系：RST、黑洞与不可达

"连不上"三个字背后是三种完全不同的死法，errno 和抓包特征一一对应。这张表是面试和实战的双重高频：

| 应用看到的错误 | 线上特征 | 典型原因 | 失败速度 |
|----------------|----------|----------|----------|
| `ECONNREFUSED`（Connection refused） | SYN 发出，立刻收到 RST | 目标端口没人监听；防火墙 REJECT 规则 | 毫秒级，立刻 |
| `ETIMEDOUT`（Connection timed out） | SYN 反复重传（1s、2s、4s……），始终无回应 | 防火墙 DROP（静默丢弃）；对端宕机；accept 队列满（第 16 节） | 分钟级，内核默认约 127 秒 |
| `EHOSTUNREACH`/`ENETUNREACH` | 收到 ICMP 不可达消息，或本机直接没有路由 | 路由缺失、中间路由器拒绝转发 | 较快 |
| DNS 解析失败（`getaddrinfo` 报错） | 根本没有 TCP 包发出 | resolv.conf 配错、DNS 服务器挂了 | 取决于解析器超时 |

三个推论：

1. **refused 是"有人明确拒绝你"，timed out 是"没人理你"**。前者说明包到达了某个会回 RST 的协议栈（网络是通的！），后者说明包进了黑洞。排查方向完全不同：refused 查对端进程和 REJECT 规则，timed out 查 DROP 规则、路由、对端存活和队列。
2. **失败速度本身就是证据**。毫秒级失败几乎必然是 RST 或本地路由问题；卡了很久才失败是超时类。实验一就把"失败耗时"打印出来当诊断依据。
3. **ping 得通不代表 TCP 通**。ping 走 ICMP，防火墙可以放行 ICMP 却 DROP 你的 TCP 端口；反过来 ping 不通也不代表主机死了（很多生产环境禁 ping）。连通性结论必须用目标协议+目标端口验证。

## 10. 实验一：自带超时的 connect 探测工具

6.2 讲过非阻塞 connect + poll 的写法，这里把它做成一个实用的排障小工具：给任意 host:port 做连接探测，**自定义超时**，打印 DNS 耗时、连接耗时和失败原因分类。它同时回答两个问题：目标通不通？失败属于第 9 节谱系里的哪一类？

```c
/* conn_probe.c —— 连接探测：自定义超时 + 失败原因分类
 * 编译：gcc -Wall -o conn_probe conn_probe.c
 * 用法：./conn_probe <host> <port> [超时毫秒，默认3000]
 * 场景一：./conn_probe 127.0.0.1 9000        （先 nc -l 9000，应立刻成功）
 * 场景二：./conn_probe 127.0.0.1 9001        （没人监听，应毫秒级 refused）
 * 场景三：./conn_probe 10.255.255.1 9000 2000（黑洞地址，通常 2 秒整超时；
 *         若本机没有路由则立刻失败，同样符合第 9 节谱系）
 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <errno.h>
#include <unistd.h>
#include <fcntl.h>
#include <poll.h>
#include <time.h>
#include <sys/socket.h>
#include <netdb.h>

/* 单调时钟毫秒数：测耗时不受系统改时间影响 */
static long long now_ms(void)
{
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return (long long)ts.tv_sec * 1000 + ts.tv_nsec / 1000000;
}

int main(int argc, char **argv)
{
    if (argc < 3) {
        fprintf(stderr, "用法: %s <host> <port> [超时毫秒]\n", argv[0]);
        return 1;
    }
    const char *host = argv[1];
    const char *port = argv[2];
    int timeout_ms = (argc > 3) ? atoi(argv[3]) : 3000;

    /* 第一步：DNS。单独计时，把"解析慢"和"连接慢"分开 */
    struct addrinfo hints, *res = NULL;
    memset(&hints, 0, sizeof(hints));
    hints.ai_family = AF_UNSPEC;          /* IPv4/IPv6 都行 */
    hints.ai_socktype = SOCK_STREAM;      /* TCP */
    long long t0 = now_ms();
    int rc = getaddrinfo(host, port, &hints, &res);
    if (rc != 0) {
        fprintf(stderr, "DNS 解析失败: %s（还没到 TCP，先查解析）\n",
                gai_strerror(rc));
        return 1;
    }
    printf("DNS 解析耗时 %lld ms\n", now_ms() - t0);

    int fd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
    if (fd < 0) { perror("socket"); freeaddrinfo(res); return 1; }

    /* 第二步：非阻塞 connect。阻塞式 connect 的超时由内核说了算（约127秒），
     * 非阻塞 + poll 才能把超时握在自己手里 */
    int flags = fcntl(fd, F_GETFL, 0);
    fcntl(fd, F_SETFL, flags | O_NONBLOCK);

    t0 = now_ms();
    rc = connect(fd, res->ai_addr, res->ai_addrlen);
    freeaddrinfo(res);                    /* 地址已用完，尽早释放 */

    if (rc == 0) {                        /* 回环上常见：立刻成功 */
        printf("connect 立刻成功（耗时 %lld ms）\n", now_ms() - t0);
        close(fd);
        return 0;
    }
    if (errno != EINPROGRESS) {           /* 立刻失败：如本机无路由 */
        printf("connect 立刻失败（%lld ms）: %s\n",
               now_ms() - t0, strerror(errno));
        close(fd);
        return 1;
    }

    /* 第三步：poll 等可写，超时自己定 */
    struct pollfd pfd;
    pfd.fd = fd;
    pfd.events = POLLOUT;
    pfd.revents = 0;
    rc = poll(&pfd, 1, timeout_ms);
    long long elapsed = now_ms() - t0;

    if (rc == 0) {
        printf("自定义超时 %d ms 到期：SYN 无回应（黑洞/丢包）。\n"
               "若交给内核默认重试，要等约 127 秒才报 ETIMEDOUT\n", timeout_ms);
        close(fd);
        return 1;
    }
    if (rc < 0) { perror("poll"); close(fd); return 1; }

    /* 第四步：可写（或出错）后，用 SO_ERROR 取真实结果。
     * 注意 poll 返回 POLLERR/POLLHUP 时也算"就绪"，必须查 SO_ERROR */
    int soerr = 0;
    socklen_t len = sizeof(soerr);
    if (getsockopt(fd, SOL_SOCKET, SO_ERROR, &soerr, &len) < 0) {
        perror("getsockopt"); close(fd); return 1;
    }
    if (soerr == 0) {
        printf("连接成功，三次握手耗时 %lld ms\n", elapsed);
        close(fd);
        return 0;
    }
    printf("连接失败（%lld ms）: %s\n", elapsed, strerror(soerr));
    if (soerr == ECONNREFUSED)
        printf("→ 收到 RST：端口没人监听，或防火墙 REJECT（网络本身是通的）\n");
    else if (soerr == ETIMEDOUT)
        printf("→ 内核 SYN 重试耗尽（tcp_syn_retries），全程无回应\n");
    else if (soerr == EHOSTUNREACH || soerr == ENETUNREACH)
        printf("→ ICMP 不可达或本机无路由\n");
    close(fd);
    return 1;
}
```

动手验证三个场景（nc 监听是普通操作，不影响系统配置）：

```bash
# 终端 A：起一个监听
nc -l 9000
# 终端 B：
./conn_probe 127.0.0.1 9000     # 期待：立刻成功
./conn_probe 127.0.0.1 9001     # 期待：毫秒级 Connection refused + RST 解释
./conn_probe 10.255.255.1 9000 2000   # 期待：2000ms 后自定义超时（无路由则立刻失败）
```

第三个场景同时开抓包（`sudo tcpdump -ni any 'tcp[13] == 2'`，慎用），能亲眼看到 SYN 在 0 秒发出、1 秒时第一次重传——而我们的工具 2 秒就抽身了（close 之后内核也不再替这条连接重传），不等内核默认的 127 秒。**这就是所有网络库"连接超时"参数的底层实现**。

想改内核侧的放弃时间还有两个开关（本节只介绍，不建议随手改）：`TCP_SYNCNT` 套接字选项限制本条连接的 SYN 重试次数；`TCP_USER_TIMEOUT` 限制已建立连接上数据未被确认的最长时间（第 11 节）。

## 11. 超时时间线：内核什么时候放弃

"为什么我的请求卡了两分钟才报错？"——因为应用没设超时，落到了内核默认值手里。把内核的放弃时间线背下来，很多"诡异耗时"立刻有了答案：

| 阶段 | 内核参数（net.ipv4.*） | 默认值 | 实际放弃时间 |
|------|------------------------|--------|--------------|
| 主动连接：SYN 重试 | `tcp_syn_retries` | 6 次 | 约 127 秒 |
| 被动连接：SYN+ACK 重试 | `tcp_synack_retries` | 5 次 | 约 1 分钟量级 |
| 已建立连接：数据重传 | `tcp_retries2` | 15 次 | 约 13～30 分钟（随 RTO 浮动） |
| 保活探测 | `tcp_keepalive_time/intvl/probes` | 7200s / 75s / 9 次 | 空闲 2 小时后开始探测，再约 11 分钟判死 |
| 孤儿 FIN_WAIT_2 | `tcp_fin_timeout` | 60 秒 | 60 秒后强制关闭 |

几个关键细节：

1. **SYN 重传是指数退避**：初始 RTO 1 秒，之后 2s、4s、8s……所以"偶发 1 秒/3 秒延迟尖刺"常常就是丢了一个 SYN 后第一次/第二次重传赶上了（第 16 节的 accept 队列溢出正是这个机制）。
2. **`tcp_retries1`（默认 3）不是放弃阈值**：重传超过 3 次后内核开始让网络层参与（尝试更新路由），真正放弃看 `tcp_retries2`。面试别把两者说反。
3. **保活默认关闭**，要 `SO_KEEPALIVE` 打开才生效；而且默认 2 小时太迟钝——NAT、负载均衡的连接跟踪超时往往只有几分钟，轮不到内核保活，连接早就被中间设备清了（表现为闲置后第一次请求 RST 或黑洞）。所以长连接服务要么调小保活三参数（`TCP_KEEPIDLE`/`TCP_KEEPINTVL`/`TCP_KEEPCNT` 可以按套接字设置），要么应用层心跳。
4. **`TCP_USER_TIMEOUT` 是"快速失败"的正解**：毫秒级上限，数据超过这个时间没被确认（或因为对端零窗口一直发不出去），内核直接关连接、应用拿到 `ETIMEDOUT`。它只在已同步状态（ESTABLISHED 等）生效，不改变重传节奏本身，和保活同时开时以它为准；设在监听套接字上会被 accept 出来的连接继承。

工程结论一句话：**应用超时必须显著小于内核放弃时间，且每一层（连接、读、写、整体）都要有自己的超时**。依赖内核默认值，等于把故障发现时间交给 127 秒和 13 分钟这两个数字。改 `net.ipv4.tcp_syn_retries` 之类的全局参数是慎用操作，影响整机所有连接，优先用套接字选项按连接控制。

## 12. 重传与丢包：怎么确认、怎么分类

丢包是网络排障的头号常客。先分清 TCP 的两种重传触发机制，再谈怎么观察：

| 机制 | 触发条件 | 速度 | 对应计数器 |
|------|----------|------|------------|
| 快速重传 | 收到 3 个重复 ACK，或 SACK 指出缺口，或 TLP 探测发现尾丢 | 快（约 1 个 RTT 量级） | `TcpExtTCPFastRetrans`、`TcpExtTCPLossProbes` |
| 超时重传（RTO） | 重传定时器到期还没等到确认 | 慢（RTO 起步，指数退避） | 进入 Loss 状态后计入 `TcpExtTCPSlowStartRetrans` |

快速重传说明"丢了个别包，后续包还在到"（接收端才能发出重复 ACK）；RTO 超时说明"一段时间内什么都没了"，严重得多——拥塞窗口直接打回慢启动。同样是重传，两者的业务影响差一个量级。

观察手段按成本从低到高：

```bash
# 1）只读：全局重传率（先 nstat -n 清基线，压测一轮后看增量）
nstat | grep -E 'RetransSegs|OrigDataSent|SynRetrans|FastRetrans|SlowStartRetrans'

# 2）只读：单条连接的重传与退避
ss -tin state established '( dport = :9000 )'    # 看 retrans、rto、backoff

# 3）慎用：抓包实锤，同方向同 seq 出现两次即重传
sudo tcpdump -nttt -i eth0 'tcp port 9000'
```

抓包里还能读出更细的信息：重传间隔约等于当前 RTO；重传后收到对端的 DSACK 选项，说明原包其实到了、这次重传是多余的（网络乱序而非丢包，内核有 `TcpExtTCPDSACKRecv` 等计数器佐证）。

两个"丢包不一定在网络"的反直觉点：

1. **包可能还没出本机就被判"丢"**：包在本机 qdisc/驱动队列里排太久，TCP 以为丢了想重传，发现原包还没发走，放弃重传并计入 `TcpExtTCPSpuriousRtxHostQueues`——这个计数器涨，查本机发送队列而不是网络。
2. **接收端内存压力也会丢**：乱序包要暂存（`TcpExtTCPOFOQueue`），内存不够就丢（`TcpExtTCPOFODrop`）；接收队列修剪失败计入 `TcpExtRcvPruned`。这些丢包发生在对端内核，抓包看是"发出去了但永远等不到 ACK"，和对端配合 `nstat` 才能定位。

所以标准结论流程是：**发送端抓包确认发出 → 接收端抓包确认收到与否 → 两端计数器对照**，三段里哪段断了，问题就在哪段（第 19 节双端抓包）。

## 13. 零窗口：接收端吃不下了

6.1 讲过流量控制：接收窗口 rwnd 是接收端告诉发送端"我还能吃多少"。把链条推到极端：

```
接收端应用不 read（或读得慢）
→ 内核接收缓冲区被塞满
→ 通告窗口一路缩小，最终 win 0
→ 发送端停发数据（不是网络坏了，是对方明确说"别发了"）
→ 发送端 persist 定时器周期性发零窗口探测包
→ 接收端应用终于读走数据，缓冲区腾出空间
→ 发出窗口更新（win 恢复非零），发送端继续
```

三个要点：

1. **零窗口是流量控制问题，不是拥塞控制问题**。cwnd（拥塞窗口）管"网络受得了多少"，rwnd 管"接收端受得了多少"，发送量取两者较小值。零窗口时网络可能好得很，纯粹是接收端应用消费不动——排查方向是进程在干什么（死锁？慢查询？线程池满？），而不是查网络。
2. **persist 探测是防死锁的**：窗口更新包本身也可能丢。如果发送端傻等窗口更新、接收端以为对方知道窗口开了，双方就永远僵住。所以发送端必须周期性探测，这也是 `ss -o` 里 `timer:(persist,...)` 的来历。
3. **`TCP_USER_TIMEOUT` 同样覆盖零窗口场景**：手册明确写了"缓冲数据因零窗口一直发不出去"也计入它的超时上限——对端长期不读，本端可以据此快速失败而不是无限等。

观察组合拳（全部只读）：

```bash
ss -tnm '( sport = :9000 or dport = :9000 )'   # 接收端 Recv-Q 顶满、skmem 的 r≈rb
ss -tno '( sport = :9000 or dport = :9000 )'   # 发送端 timer:(persist,...)
nstat -az | grep ZeroWindow                     # ToZeroWindowAdv 涨过几次
```

内核还有个容易误读的计数器 `TcpExtTCPWantZeroWindowAdv`：按内存算"想"通告零窗口，但 TCP 不允许窗口往回缩（已通告的右边界不能收回），所以实际通告值可能仍非零。"想归零"和"真归零"（`TCPToZeroWindowAdv`）是两回事，面试提到能加分。

下一节亲手造一次零窗口，把上面所有观察点跑一遍。

## 14. 实验二：亲手制造一次零窗口

一个文件两种角色：server 接受连接后**故意不读**，client 拼命发直到发不动。缓冲区故意调小，让零窗口几秒内出现。

```c
/* zero_window.c —— 亲手制造 TCP 零窗口
 * 编译：gcc -Wall -o zero_window zero_window.c
 * 终端 A：./zero_window server   （accept 后永不 read）
 * 终端 B：./zero_window client   （狂发数据，5 秒发不动即判定零窗口）
 * 终端 C（观察，只读/慎用分开标注）：
 *   ss -tnm '( sport = :9000 or dport = :9000 )'        只读
 *   ss -tno '( sport = :9000 or dport = :9000 )'        只读
 *   sudo tcpdump -ni lo 'tcp port 9000'                 慎用：抓包
 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <errno.h>
#include <unistd.h>
#include <fcntl.h>
#include <poll.h>
#include <arpa/inet.h>
#include <sys/socket.h>

#define PORT  9000
#define CHUNK 4096

static int run_server(void)
{
    int lfd = socket(AF_INET, SOCK_STREAM, 0);
    if (lfd < 0) { perror("socket"); return 1; }
    int one = 1;
    setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &one, sizeof(one));

    /* 调小接收缓冲（内核实际分配约为设定值的 2 倍）。
     * 必须在 listen 之前设置，才能影响握手时的窗口协商 */
    int rcvbuf = 32 * 1024;
    setsockopt(lfd, SOL_SOCKET, SO_RCVBUF, &rcvbuf, sizeof(rcvbuf));

    struct sockaddr_in addr;
    memset(&addr, 0, sizeof(addr));
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);
    addr.sin_port = htons(PORT);
    if (bind(lfd, (struct sockaddr *)&addr, sizeof(addr)) < 0) {
        perror("bind"); return 1;
    }
    if (listen(lfd, 8) < 0) { perror("listen"); return 1; }
    printf("server: 监听 127.0.0.1:%d，accept 后故意不 read\n", PORT);

    int cfd = accept(lfd, NULL, NULL);
    if (cfd < 0) { perror("accept"); return 1; }
    printf("server: 连接已建立，数据将堆满内核接收缓冲区直到窗口归零\n");
    for (;;) sleep(3600);   /* 就是不读。Ctrl-C 退出 */
    return 0;
}

static int run_client(void)
{
    int fd = socket(AF_INET, SOCK_STREAM, 0);
    if (fd < 0) { perror("socket"); return 1; }
    int sndbuf = 32 * 1024;   /* 发送缓冲也调小，更快看到停发 */
    setsockopt(fd, SOL_SOCKET, SO_SNDBUF, &sndbuf, sizeof(sndbuf));

    struct sockaddr_in addr;
    memset(&addr, 0, sizeof(addr));
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);
    addr.sin_port = htons(PORT);
    if (connect(fd, (struct sockaddr *)&addr, sizeof(addr)) < 0) {
        perror("connect（先启动 server）"); return 1;
    }

    /* 非阻塞发送：写不进去时用 poll 等，最多等 5 秒 */
    int flags = fcntl(fd, F_GETFL, 0);
    fcntl(fd, F_SETFL, flags | O_NONBLOCK);

    char buf[CHUNK];
    memset(buf, 'A', sizeof(buf));
    long long total = 0;
    unsigned long writes = 0;
    for (;;) {
        ssize_t n = send(fd, buf, sizeof(buf), 0);
        if (n > 0) {
            total += n;
            if (++writes % 16 == 0)   /* 每 64KB 汇报一次进度 */
                printf("client: 已发送 %lld KB\n", total / 1024);
            continue;
        }
        if (n < 0 && errno == EAGAIN) {
            /* 发送缓冲满了：等可写。对端零窗口时这里会一直等 */
            struct pollfd pfd;
            pfd.fd = fd;
            pfd.events = POLLOUT;
            pfd.revents = 0;
            int rc = poll(&pfd, 1, 5000);
            if (rc == 0) {
                printf("client: 连续 5 秒一个字节都发不动，共发送 %lld KB\n",
                       total / 1024);
                printf("client: 对端接收窗口为零（应用不读）。去看 ss 和 tcpdump！\n");
                close(fd);
                return 0;
            }
            continue;   /* 窗口开了一条缝，继续发 */
        }
        perror("send");
        close(fd);
        return 1;
    }
}

int main(int argc, char **argv)
{
    if (argc == 2 && strcmp(argv[1], "server") == 0) return run_server();
    if (argc == 2 && strcmp(argv[1], "client") == 0) return run_client();
    fprintf(stderr, "用法: %s server|client\n", argv[0]);
    return 1;
}
```

预期现象（三个终端对照着看）：

1. client 先顺利发出几十到一百多 KB（约等于对端接收缓冲 + 本端发送缓冲之和，内核会把设定值翻倍），然后停住，5 秒后打印"发不动"退出。
2. server 侧 `ss -tnm`：这条连接 **Recv-Q 顶到缓冲上限**，skmem 的 `r` 逼近 `rb`——数据全堆在内核里，应用一个字节没读。
3. client 侧 `ss -tno`：出现 **`timer:(persist,...)`**——内核在按退避节奏发零窗口探测。
4. tcpdump 里：server 发出的包 **`win 0`**，client 方向周期性出现 length 0/1 的小探测包。回环上没有真实网络，照样零窗口——再次证明这是端到端流量控制，与网络质量无关。

改造练习：把 server 的 `sleep` 循环改成每秒 `read(cfd, buf, 4096)`，重跑一遍，观察 client 的发送变成"一顿一顿"的节奏——消费速度决定发送速度，这就是流量控制在微观上的样子。

## 15. CLOSE_WAIT 与 TIME_WAIT：两种积压两种命

`ss -tan` 里看到成片的 CLOSE_WAIT 或 TIME_WAIT，面试必问，实战常见。两者长得像，性质完全相反：

| 对比项 | CLOSE_WAIT | TIME_WAIT |
|--------|------------|-----------|
| 出现在哪端 | **被动关闭方**（对方先发 FIN） | **主动关闭方**（自己先发 FIN） |
| 状态含义 | 对方已关，内核回了 ACK，等本端应用调 close() | 四次挥手走完，等 2MSL（Linux 固定 60s）防旧包串场 |
| 是不是病 | **是，纯代码 bug**：应用没关连接 | 不是病，协议要求；量大才需要治理 |
| 会不会自愈 | 不会，内核不替你 close，可以挂到天荒地老 | 会，60 秒自动消失 |
| 治理方向 | 改代码 | 改架构（长连接/连接池），或客户端侧 tw_reuse |

**CLOSE_WAIT 堆积的排查路径**（这是"你的程序有 bug"的铁证）：

```bash
ss -tanp state close-wait        # 只读：看是哪个进程、哪个对端
lsof -p <PID> | grep -c TCP      # 只读：该进程打开的 TCP fd 总数，对照 ulimit -n
```

然后去代码里找这三类漏洞：① 读到 EOF（read 返回 0）后没走 close 的分支；② 异常/超时路径提前 return，漏了清理；③ epoll 没处理 `EPOLLHUP`/`EPOLLRDHUP`，对端关了这边毫无反应。连接池场景还要查"归还连接前没检查连接已死"。**调任何内核参数都救不了 CLOSE_WAIT**，因为卡住的是"应用不调 close"这一步，内核无权代劳。

**TIME_WAIT 量大**的治理（6.1 讲过它存在的两个理由：可靠地结束连接、让旧连接的迷途包自然消亡）：

1. 首选**减少主动关闭次数**：HTTP 长连接、数据库/Redis 连接池，从源头消灭短连接风暴。
2. 客户端侧可开 `net.ipv4.tcp_tw_reuse`（慎用，全局参数）：允许在时间戳保护下复用 TIME_WAIT 端口发起**新的 outgoing 连接**，对服务端监听侧无意义。
3. **`tcp_tw_recycle` 永远不要开**：它靠时间戳快速回收，NAT 后面多个客户端时间戳不单调，会莫名其妙丢 SYN。这个参数已在内核 4.12 被整个删除，老博客还在推荐它，见到就绕道。
4. TIME_WAIT 本身占内存极小（mini-socket），真正的危害是**客户端本地端口耗尽**（connect 报 `EADDRNOTAVAIL`）和超过 `tcp_max_tw_buckets` 后被直接销毁（失去 2MSL 保护）。服务端几万个 TIME_WAIT 通常不痛不痒，别一看到数字大就慌。

## 16. accept 队列溢出：偶发连接超时的元凶

6.1 讲过监听套接字的两条队列：半连接队列（SYN 队列，`tcp_max_syn_backlog`）和 accept 队列（`min(backlog, somaxconn)`）。现在看它们满了会发生什么——这是"平时都好好的，高峰期偶尔连接超时"的最常见内核级原因。

**accept 队列满**（内核 4.10 及以后的默认行为，`tcp_abort_on_overflow=0`）：

```
客户端 SYN 到达 → accept 队列已满 → 内核直接丢弃这个 SYN（不回 RST！）
→ 客户端以为 SYN 丢了，1 秒后重传 → 还满，再丢 → 3 秒后再重传……
→ 表现一：队列偶尔腾出位置，连接成功但多了 1s/3s/7s 的延迟尖刺
→ 表现二：一直满，客户端 SYN 重试耗尽，报 ETIMEDOUT
```

注意这个反直觉点：**队列满丢的是握手包，客户端看到的是"连接超时"而不是"连接拒绝"**——因为默认不回 RST，和第 9 节的黑洞死法一模一样。服务端应用日志里更是干干净净：连接根本没到 accept，应用完全不知情。

确认三连（前两条只读）：

```bash
ss -lnt                          # 监听行 Recv-Q 逼近 Send-Q = 队列吃紧
nstat | grep -E 'ListenOverflows|ListenDrops'   # 问题期间增量 > 0 = 实锤
# 慎用（可选）：把溢出行为改成回 RST，客户端立刻报 refused 而不是干等
# sysctl -w net.ipv4.tcp_abort_on_overflow=1
```

治理按优先级：① **应用 accept 提速**——accept 循环里别做重活，拿到 fd 扔给工作线程；② 调大 `listen(fd, backlog)` 和 `net.core.somaxconn`（两者取小，只调一边没用）；③ 突发连接潮场景检查有没有短连接风暴（回到第 15 节的长连接治理）。`tcp_abort_on_overflow=1` 只是把"慢死"改成"快死"，让客户端快速重试别的实例，不解决容量问题。

顺带两个相关知识点：

- **老内核行为不同**：4.10 之前队列满时不丢 SYN，而是完成握手把连接留在半连接队列里反复重试 SYN+ACK，客户端看起来"连上了"但服务端迟迟不 accept。看老文章对不上现象时先查内核版本。
- **半连接队列满**是另一回事：突发大量 SYN（或 SYN 洪水攻击）时触发，内核默认开 syncookie 兜底（`tcp_syncookies=1`），`TcpExtSyncookiesSent` 计数器会涨。syncookie 是应急手段不是调优手段，手册明确不建议拿它当常规配置。

## 17. RST 谱系：谁杀了这条连接

`Connection reset by peer` 是线上最让人头疼的错误之一，因为 RST 的来源太多。把内核的 `TcpExtTCPAbortOn*` 计数器当"尸检报告"用，能大幅缩小范围：

| 场景 | 本机计数器 | 特征 |
|------|------------|------|
| 目标端口没人监听 | `TcpOutRsts` | SYN → 立刻 RST（第 9 节的 refused） |
| `SO_LINGER` 设 `{1, 0}` 后 close | `TcpExtTCPAbortOnData` | 不走四次挥手，直接 RST，缓冲区里没发完的数据全扔 |
| close 时接收缓冲还有没读的数据 | `TcpExtTCPAbortOnClose` | 内核认为"你都没读完就关"，发 RST 通知对方别发了 |
| 孤儿连接超过 `tcp_max_orphans` 或 TCP 内存超 `tcp_mem` 上限 | `TcpExtTCPAbortOnMemory` | 批量 RST，常伴随内存压力 |
| FIN_WAIT_2 且设了负的 `TCP_LINGER2` | `TcpExtTCPAbortOnLinger` | 不等对方 FIN 直接 RST 清理 |
| 重传/保活定时器耗尽 | `TcpExtTCPAbortOnTimeout` | **注意：不发 RST**，本端静默放弃，应用拿 ETIMEDOUT；对端若还活着，下次发包才会收到 RST |
| 进程崩溃/被 kill -9 | 视缓冲状态落入上面几类 | 内核替死进程关 fd，有未读数据就 RST |
| 防火墙/负载均衡清理空闲连接 | 本机没有计数器（不是本机干的） | 闲置一段时间后第一个包触发 RST 或黑洞，两端都以为连接还活着 |

排查 `reset by peer` 的标准动作：

1. **抓包看 RST 从哪个方向来**（`'tcp[tcpflags] & tcp-rst != 0'`）。是对端 IP 发来的，还是中间设备伪造的？看 RST 包的 TTL 和正常数据包是否一致——TTL 突变往往说明 RST 来自路径中间的设备而不是真正的对端。
2. **对端跑 `nstat | grep Abort`**：哪个 AbortOn 计数器在涨，对照上表定位对端的行为（没读就关？linger 0？内存压力？）。
3. **两端都没有异常计数**：嫌疑落到中间设备。查负载均衡/防火墙的空闲超时配置，和客户端保活/心跳间隔对比——心跳间隔必须小于中间设备的空闲超时（第 11 节）。
4. `TcpEstabResets` 统计的是"本端在 ESTABLISHED/CLOSE_WAIT 收到 RST"，它是受害者计数；`TcpOutRsts` 是本端发出（或试图发出）的 RST，是加害者计数。方向别搞反。

一个经典案例串起全流程：服务 A 通过 LVS 连服务 B，空闲 15 分钟后第一个请求必现 reset。抓包发现 RST 的 TTL 与 B 正常回包不同 → RST 是 LVS 发的 → LVS 会话表空闲超时 10 分钟 → A 的连接池没做保活也没做借出前探活 → 治理：连接池心跳间隔调到 5 分钟，或借出前检查连接有效性。

## 18. 案例：接口偶发超时的分层排查

把前面所有工具串成一条完整决策链。场景：线上服务调用下游接口，P99 偶尔飙到几秒甚至超时。

**第一步：用 curl 把耗时拆到层**（只读，对 HTTP 接口）：

```bash
curl -o /dev/null -s --connect-timeout 3 \
  -w 'dns:%{time_namelookup} connect:%{time_connect} tls:%{time_appconnect} 首字节:%{time_starttransfer} 总:%{time_total}\n' \
  https://downstream.example.com/api/ping
```

五个时间点分别对应：DNS 解析完成、TCP 握手完成、TLS 握手完成、收到响应第一个字节、全部完成。**哪一段的差值大，问题就在哪一层**：

| 慢的段 | 嫌疑 | 下一步 |
|--------|------|--------|
| dns | 解析器/DNS 服务器 | 查 resolv.conf、换 DNS 对比、看是否 AAAA 查询拖慢 |
| connect | SYN 黑洞/重传、accept 队列溢出 | 第 9/16 节：抓 SYN + 对端 `ListenOverflows` |
| tls | 握手丢包、对端 TLS 计算慢、证书链拉取 | 6.3 的 openssl 观察 + 抓握手包 |
| 首字节（connect 正常） | **对端应用处理慢**：慢查询、锁、GC、线程池满 | 对端 ss 看 Recv-Q 积压、查应用日志/耗时打点 |
| 总耗时（首字节正常） | 响应体大、带宽、传输中丢包重传 | 第 12 节：重传率 + 抓包看传输段 |

**第二步：区分偶发与必现**。必现的多是确定性问题（配置、路由、防火墙规则）；偶发的指向容量与竞争（队列溢出、丢包重传、GC 停顿、连接池耗尽、中间设备会话表满）。偶发问题要拿"问题时刻"的增量证据：先 `nstat -n` 清基线，复现后看增量，别拿开机以来的累计值吓自己。

**第三步：双端抓包定位丢包段**（第 19 节）。发送端抓到请求发出、接收端没抓到 → 断在中间路径；接收端抓到了但迟迟不回 → 断在对端应用；接收端回了但发送端没收到 → 回程路径问题。三选一，责任方立刻清楚。

**第四步：别忘了 MTU 黑洞这个冷门**。症状高度特征化：小请求都正常，大请求（超过路径 MTU）必卡死；握手正常、小响应正常，大响应传输中断。原因是 DF 置位的包超过路径 MTU 被丢，而本该通知发送端的 ICMP "需要分片"消息被防火墙拦了，PMTU 发现机制失灵。验证：`ss -ti` 看 pmtu 值；用不同大小的 ping 包测试（`ping -M do -s 1472 目标`，1472+28=1500）。治理：放行 ICMP type 3 code 4，或开 `net.ipv4.tcp_mtu_probing`（慎用）让 TCP 自己探测黑洞。

面试把这个案例讲成"分层拆耗时 → 偶发/必现分流 → 增量计数器 → 双端抓包"四步，比罗列二十个命令有说服力得多。

## 19. 抓包工程实践：双端抓包与文件管理

生产抓包不是 `-i eth0` 一把梭，有几条工程纪律：

**1. 过滤收窄，落盘优先。**

```bash
# 慎用：只抓与对端的 9000 端口流量，写文件，抓满 2000 个包自动停
sudo tcpdump -ni eth0 -c 2000 -w /tmp/cap.pcap 'host 10.0.0.9 and tcp port 9000'
```

**2. 长时间蹲守用轮转，防止撑爆磁盘。**

```bash
# 慎用：每个文件 100MB（-C 单位是百万字节），最多 10 个循环覆盖（环形缓冲）
sudo tcpdump -ni eth0 -C 100 -W 10 -w /tmp/cap.pcap 'tcp port 9000'

# 或按时间轮转：每小时一个文件，文件名必须带 strftime 时间格式，否则互相覆盖
sudo tcpdump -ni eth0 -G 3600 -w '/tmp/cap-%Y%m%d-%H%M%S.pcap' 'tcp port 9000'

# -z 让轮转出的旧文件自动压缩，进一步省磁盘
sudo tcpdump -ni eth0 -G 3600 -z gzip -w '/tmp/cap-%H%M%S.pcap' 'tcp port 9000'
```

蹲守偶发问题的标准姿势就是环形缓冲长期开着，问题一出现立刻停抓，最近 N 个文件里就是现场。

**3. 双端同时抓，用序号对齐。**两端各抓各的，过滤条件都收窄到同一条流（host+port）。分析时拿同一个 seq 的包在两端文件里找：发送端有、接收端没有 → 去程丢；两端都有但时间差大 → 路径延迟；接收端有回包、发送端没有 → 回程丢。前提是两端时钟对齐（NTP），`-tttt` 打完整时间戳方便对照；时钟没对齐时改用"相对时序 + seq/ack 因果关系"推理。TTL 和 IP ID 也能辅助判断包是否走了同一条路径、RST 是否来自中间设备（第 17 节）。

**4. 抓包过滤 ≠ 显示过滤。**tcpdump 的表达式是 BPF **抓包过滤**，不匹配的包根本不落盘；Wireshark 的 `tcp.analysis.retransmission`、`tcp.stream eq 3` 是**显示过滤**，在已抓到的包里筛。生产上用前者控开销，分析时用后者提效率。Wireshark 的 Follow TCP Stream 能把一条流的字节按方向重组展示，配合 6.3 的报文知识直接读 HTTP 明文；HTTPS 则只能看握手（SNI、证书、套件）和时序，看不到内容——这是 6.3 讲的安全属性在排障上的直接推论。

**5. 校验和报错先别慌。**网卡开着校验和卸载（checksum offload）时，出向包的校验和由网卡硬件在发出前才填，tcpdump 在协议栈里抓到的出向包校验和还是错的，`-v` 会报 bad checksum。这是抓包位置造成的假象，不是真错包；加 `-K` 跳过校验和验证即可。入向包的校验和报错才值得认真对待。

## 20. 观察命令速查

| 目的 | 命令 | 性质 |
|------|------|------|
| 服务监听与进程 | `ss -lntup` | 只读 |
| 连接状态分布 | `ss -tan` / `ss -s` | 只读 |
| 队列与 socket 内存 | `ss -tnm '( sport = :9000 )'` | 只读 |
| 单连接重传/RTT/定时器 | `ss -tino state established '( dport = :9000 )'` | 只读 |
| CLOSE_WAIT 定位进程 | `ss -tanp state close-wait` | 只读 |
| 全局计数器增量 | `nstat -n` 清基线 → 复现 → `nstat` | 只读 |
| 计数器绝对值 | `nstat -az` / `cat /proc/net/snmp` | 只读 |
| HTTP 分段耗时 | `curl -w '...' --connect-timeout 3` | 只读 |
| 路由查询 | `ip route get 10.0.0.9` | 只读 |
| 连通性（ICMP） | `ping -c 4 目标` | 只读 |
| 路径逐跳 | `traceroute 目标` / `mtr 目标` | 只读 |
| 离线读抓包文件 | `tcpdump -nr cap.pcap` | 只读 |
| 进程系统调用跟踪 | `strace -p <PID> -e trace=network` | 慎用：会拖慢目标进程 |
| 在线抓包 | `sudo tcpdump -ni eth0 -c 1000 -w ... '过滤'` | 慎用：有 CPU/磁盘开销 |
| 强杀连接 | `ss -K dst 10.0.0.9 dport = 9000` | 慎用：直接断业务连接 |
| 改内核参数 | `sysctl -w net.ipv4.xxx=...` | 慎用：影响整机 |
| 改防火墙 | `iptables -A/-D ...` | 慎用：影响整机 |

## 21. 踩坑清单

1. **本机实验忘 `-i lo`**：tcpdump 默认接口选择排除回环，抓 127.0.0.1 的流量一个包都看不到。
2. **过滤表达式不加引号**：`&`、`(`、`)` 被 shell 吃掉，报错或抓错。整段单引号包住最稳。
3. **不加 `-n`**：DNS 反解拖慢输出，还制造额外 DNS 流量污染现场。
4. **把 `dropped by kernel` 当业务丢包**：那是抓包缓冲区不够丢的"观察样本"，不是业务包丢了；加 `-B`、调小 `-s`、少打印多落盘。
5. **出向包 bad checksum 就断言网卡坏了**：校验和卸载的正常假象，`-K` 跳过（第 19 节）。
6. **拿 win 原始值当真实窗口**：协商了 wscale 时要左移对应位数，否则差一百多倍。
7. **Recv-Q/Send-Q 含义混用**：LISTEN 行数连接、已连接数字节，读错方向结论全反（第 3 节）。
8. **想调内核参数治 CLOSE_WAIT**：那是应用不 close 的代码 bug，内核救不了。
9. **开 `tcp_tw_recycle`**：NAT 下丢 SYN 的元凶，4.12 已删除，老博客的"优化建议"别照抄。
10. **应用不设超时**：落到内核默认的约 127 秒（连接）和 13～30 分钟（数据重传），故障发现慢到不可接受。
11. **nstat 增量当绝对值**（或反过来）：排障先 `nstat -n` 清基线再看增量；开机以来的累计值说明不了"现在"。
12. **重传率分母用 OutSegs**：纯 ACK 稀释指标，用 `TCPOrigDataSent` 才真实（第 5 节）。
13. **`-w` 长期抓包不轮转**：磁盘写满引发二次事故。`-C -W` 环形缓冲或 `-G` 定时轮转。
14. **ping 不通就断言主机挂了**：ICMP 和 TCP 是两套放行策略，用目标协议+端口验证才算数。
15. **只抓一端就下"网络丢包"结论**：双端对照才能定位丢包段，单端抓包只能证明"我发了/我没收到"。
16. **把 `ss -K` 当查询命令**：它是强杀连接的操作，和只读的 ss 查询完全两回事。

## 22. 面试真题

**1. 线上接口偶尔超时，说说你的排查思路。**

先分层拆耗时定位慢在哪段：DNS、TCP 连接、TLS、首字节、传输，curl -w 或打点就能拆；connect 段慢查 SYN 重传和 accept 队列溢出，首字节慢查对端应用处理。再分偶发与必现：偶发指向队列、丢包、GC、连接池这类容量竞争问题，用 nstat 清基线后拿问题时刻的增量证据。最后双端抓包用 seq 对齐，定位丢包/延迟发生在去程、对端还是回程。

**2. 服务器上出现大量 CLOSE_WAIT，什么原因，怎么查？**

CLOSE_WAIT 是对方发了 FIN、本端内核回了 ACK、但本端应用迟迟不调 close，纯代码 bug，内核不会自动清理。用 ss -tanp state close-wait 定位进程，去代码里找读 EOF 不关、异常路径漏清理、epoll 漏处理 EPOLLHUP/RDHUP 三类漏洞。调内核参数没用，必须改代码；TIME_WAIT 才是协议正常状态，两者别混。

**3. TIME_WAIT 太多怎么办？能开 tw_recycle 吗？**

TIME_WAIT 是主动关闭方的 2MSL 正常等待，量大说明短连接风暴，首选长连接和连接池从源头治理。客户端侧可开 tcp_tw_reuse 在时间戳保护下复用端口发起新连接；tw_recycle 绝对不能开，NAT 后多客户端时间戳不单调会丢 SYN，内核 4.12 已删除该参数。服务端几万 TIME_WAIT 占内存很小，真正要防的是客户端本地端口耗尽。

**4. ss 里 Recv-Q 和 Send-Q 分别什么意思？**

分两副面孔：LISTEN 行是 accept 队列当前长度和上限，Recv-Q 逼近 Send-Q 说明 accept 慢或 backlog 小，要溢出。已连接行是字节数：Recv-Q 是到了内核没被应用 read 走的，大了怪本端应用消费慢，发展下去零窗口；Send-Q 是发了没被 ACK 的，大了怪对端不收或网络丢包，配合 ss -ti 的 retrans 区分。

**5. 怎么确认 TCP 在丢包重传？快速重传和超时重传有什么区别？**

三层证据：nstat 看 RetransSegs 与 TCPOrigDataSent 的比值、SynRetrans/FastRetrans/SlowStartRetrans 分类增量；ss -ti 看单连接 retrans、rto、backoff；抓包看同方向同 seq 出现两次。快速重传由重复 ACK/SACK/TLP 触发，约一个 RTT 就恢复，说明零星丢包；RTO 超时重传说明一段时间毫无确认，拥塞窗口打回慢启动，严重得多。

**6. 什么是零窗口？怎么定位？**

接收端应用不读数据，内核接收缓冲塞满，通告窗口归零，发送端被迫停发并启动 persist 定时器探测——是流量控制问题不是网络问题。定位：接收端 ss 看 Recv-Q 顶满、skmem 的 r≈rb，发送端 ss -o 看到 timer:(persist)，nstat 的 ToZeroWindowAdv 上涨，抓包见 win 0。根因去查接收端进程为什么不消费：死锁、慢查询、线程池满。

**7. 客户端偶发连接超时，服务端日志却没有任何记录，可能是什么？**

典型 accept 队列溢出：队列满时内核默认直接丢 SYN 不回 RST，连接根本到不了 accept，应用无感知；客户端按 1s、2s、4s 退避重传 SYN，赶上队列腾位就成功但多了秒级尖刺，赶不上就超时。确认用 ss -lnt 看监听行 Recv-Q/Send-Q 加 nstat 的 ListenOverflows/ListenDrops 增量。治理是 accept 提速加调大 backlog 与 somaxconn，tcp_abort_on_overflow=1 只是把慢死改快死。

**8. Connection refused 和 Connection timed out 有什么本质区别？**

refused 是 SYN 收到了 RST：包到达了对端协议栈但端口没人监听或被 REJECT，毫秒级失败，网络本身是通的；timed out 是 SYN 进了黑洞无任何回应，防火墙 DROP、对端宕机或队列溢出，内核默认重试约 127 秒才放弃。前者查对端进程和拒绝规则，后者查丢弃规则、路由和存活。失败速度本身就是诊断证据。

**9. 内核默认的连接和重传超时是多久？应用怎么快速失败？**

主动连接 SYN 重试 tcp_syn_retries=6 约 127 秒；已建立连接数据重传 tcp_retries2=15 约 13～30 分钟；保活默认关闭且开启后要空闲 2 小时才探测。应用层用非阻塞 connect+poll/epoll 自定连接超时，读写字节层面自定 IO 超时；内核侧 TCP_SYNCNT 限 SYN 次数、TCP_USER_TIMEOUT 限数据未确认时长（含零窗口发不出去），都比改全局 sysctl 精准。

**10. RST 都是哪些情况产生的？怎么定位是谁发的？**

端口未监听、SO_LINGER{1,0} 关闭、close 时还有未读数据、孤儿连接超限、进程崩溃、防火墙/负载均衡清理空闲会话都会产生 RST；注意重传耗尽是静默放弃不发 RST。定位先抓包看 RST 方向和 TTL（TTL 与正常包不同说明来自中间设备），再对端 nstat 对照 AbortOnData/Close/Memory/Linger 计数器，两端都干净就查中间设备空闲超时与心跳配置。

**11. tcpdump 怎么只抓 SYN 包？为什么表达式要加引号？**

抓纯 SYN 用 'tcp[13] == 2'（第 13 字节恰好只有 SYN 位），SYN 和 SYN+ACK 都要就用 'tcp[tcpflags] & tcp-syn != 0'，本质是按位与掩码运算。表达式里 &、括号、尖括号都是 shell 特殊字符，必须整体引号包住防止被 shell 先解释。BPF 过滤在内核执行，不匹配的包不拷贝到用户态，过滤越准抓包开销越小。

**12. 抓包显示 dropped by kernel，是网络丢包了吗？**

不是。那是 tcpdump 的抓包缓冲区不足，内核抓包机制丢弃了"观察样本"，业务包该到还是到了；网络丢包要看 TCP 重传计数和双端抓包对照。缓解抓包丢包用 -B 加大缓冲、-s 减小快照、-w 落盘少解析、过滤收窄。把这两个"丢包"混为一谈是排障大坑。

**13. 小包正常、大包卡死，可能是什么问题？**

高度怀疑 PMTU 黑洞：DF 置位的大包超过路径 MTU 被丢，本该回传的 ICMP 需要分片消息又被防火墙拦掉，PMTU 发现失灵，TCP 反复重传同样大的包。验证用 ping -M do -s 1472 测 1500 字节通路、ss -ti 看 pmtu；治理放行 ICMP type 3 code 4 或开 tcp_mtu_probing。特征是握手和小响应都正常，只有大传输卡死。

## 23. 参考资料

本章知识点覆盖对照了以下公开资料，正文与示例代码为作者原创重写，未整段复制原文：

- tcpdump(8) 手册：接口选择与 any/回环、-n/-c/-w/-r/-s/-A/-X/-Q/-ttt、三个结束计数与抓包丢包、-C/-W/-G/-z 轮转、BPF 表达式与 tcp[13] 标志位过滤、输出格式（Flags/相对 seq/ack/win/length）、校验和卸载假象 —— https://man7.org/linux/man-pages/man8/tcpdump.8.html
- ss(8) 手册：-l/-a/-n/-p/-s/-m/-o/-i/-K、五种定时器名与格式、TCP 内部字段（rto/backoff/rtt/retrans/cwnd/lastsnd 等）、skmem 字段、状态过滤与表达式语法 —— https://man7.org/linux/man-pages/man8/ss.8.html
- Linux 内核文档《SNMP counter》：ListenOverflows/ListenDrops 关系与 4.10 行为分界、TCPSynRetrans/TCPOrigDataSent 与重传率分母、AbortOnData/Close/Memory/Timeout/Linger 的触发条件与实验、零窗口三计数器、OFO/prune、SpuriousRtxHostQueues、syncookie —— https://docs.kernel.org/networking/snmp_counter.html
- tcp(7) 手册：tcp_syn_retries/synack_retries/retries1/retries2 默认值与时长、保活三参数、tcp_fin_timeout、tcp_abort_on_overflow 与 syncookies 定位、tw_reuse/tw_recycle、TCP_USER_TIMEOUT/TCP_SYNCNT/TCP_KEEP* 套接字选项 —— https://man7.org/linux/man-pages/man7/tcp.7.html
- 卡码笔记计算机基础题库：TCP 三次握手四次挥手、TIME_WAIT 作用、TCP 可靠性与拥塞控制、TCP Keepalive 与 HTTP Keep-Alive 区别等高频考点覆盖对照 —— https://notes.kamacoder.com/base/

## 24. 上一节 | 下一节

- 上一节：[6.3 HTTP 与 HTTPS](../03-http/README.md)
- 下一节：7.1 MySQL 索引与事务（待写）

> 作者：青松与桑叶。网络排障的面试题看着是考命令，其实考的是"证据链"：ss 看状态和队列，nstat 看内核账本，tcpdump 看线上字节，三层证据互相印证，才能把"偶尔超时"拆成"SYN 被 accept 队列丢了"或"对端应用不读导致零窗口"这样可验证的结论。背命令的人遇到新场景就慌，有分层思路的人换什么场景都是同一套打法：先定位哪一跳，再拿那一层的证据。
