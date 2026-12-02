# 6.3 HTTP 与 HTTPS
> 作者：青松与桑叶
> 本系列教程定位：保姆级、通俗易懂、每一步都可运行、中文原创

## 目录
- [1. 全景：HTTP 是 TCP 上的一份字节格式约定](#1-全景http-是-tcp-上的一份字节格式约定)
- [2. 报文结构：一条起始行、一堆头部、一个空行](#2-报文结构一条起始行一堆头部一个空行)
- [3. 正文长度怎么定：粘包的应用层答案](#3-正文长度怎么定粘包的应用层答案)
- [4. 方法与状态码：语义比背诵重要](#4-方法与状态码语义比背诵重要)
- [5. 无状态与身份：Cookie 与 Session](#5-无状态与身份cookie-与-session)
- [6. 长连接：从一请求一连接到默认复用](#6-长连接从一请求一连接到默认复用)
- [7. 管线化与队头阻塞：HTTP/1.1 没填上的坑](#7-管线化与队头阻塞http11-没填上的坑)
- [8. HTTP/2 与 HTTP/3：换帧格式、换传输层](#8-http2-与-http3换帧格式换传输层)
- [9. chunked：边生成边发送](#9-chunked边生成边发送)
- [10. 实验一：用 C 手写一个 HTTP 客户端](#10-实验一用-c-手写一个-http-客户端)
- [11. 缓存全景：强缓存与协商缓存](#11-缓存全景强缓存与协商缓存)
- [12. 强缓存：Cache-Control 指令家族](#12-强缓存cache-control-指令家族)
- [13. 协商缓存：304 的省钱之道](#13-协商缓存304-的省钱之道)
- [14. 缓存实战模式：HTML 与指纹静态资源](#14-缓存实战模式html-与指纹静态资源)
- [15. 实验二：支持协商缓存的迷你服务器](#15-实验二支持协商缓存的迷你服务器)
- [16. HTTPS：给 HTTP 上三道锁](#16-https给-http-上三道锁)
- [17. 证书与信任链：中间人为什么不容易](#17-证书与信任链中间人为什么不容易)
- [18. TLS 握手全流程：1.2 与 1.3](#18-tls-握手全流程12-与-13)
- [19. 观察命令速查](#19-观察命令速查)
- [20. 踩坑清单](#20-踩坑清单)
- [21. 面试真题](#21-面试真题)
- [22. 参考资料](#22-参考资料)
- [23. 上一节 | 下一节](#23-上一节--下一节)

---

## 1. 全景：HTTP 是 TCP 上的一份字节格式约定

前两节把地基打好了：6.1 讲 TCP 怎么把字节可靠地送到对端，6.2 讲 socket API 怎么收发这些字节。但 TCP 只保证"字节按序到达"，不保证"一条消息一次到达"，更不知道字节是什么意思。**HTTP 就是通信双方对"这串字节怎么切、怎么解释"的约定**：请求长什么样、响应长什么样、正文从哪开始到哪结束，全写死在规范里（现行规范是 RFC 9110 语义 + RFC 9111 缓存 + RFC 9112 报文格式）。

先把层次关系钉死，面试画图就画这个：

```
HTTP    ← 应用层：约定报文格式与语义（本节主角）
TLS     ← 可选的安全层：HTTPS 时插在 HTTP 和 TCP 之间
TCP     ← 传输层：可靠字节流（6.1）
IP      ← 网络层：尽力而为的分组投递
```

三个立刻能用的推论：

1. **HTTP 不关心传输细节**。重传、拥塞控制、粘包拆包都是 TCP 的事，HTTP 只管"我发的字节序列符合格式"。所以用 6.2 的裸 socket 就能手写 HTTP 客户端——本章实验一就干这个。
2. **HTTPS 不是新协议**，是"HTTP over TLS"：同样的报文，先经 TLS 加密再交给 TCP。默认端口从 80 变成 443，报文格式一个字都没改。
3. **HTTP/3 是例外**：它把底下的 TCP 换成了基于 UDP 的 QUIC，但 HTTP 语义（方法、状态码、头部）依然不变。换的是"运输公司"，不是"包裹格式"。

HTTP 还是**无状态**的：协议本身不记得上一个请求是谁发的，每个请求自包含。这让它天然好扩展（任何一台服务器都能处理任何请求），代价是"登录态"这类需求要靠 Cookie 等机制自己补（第 5 节）。

## 2. 报文结构：一条起始行、一堆头部、一个空行

HTTP/1.1 是**纯文本协议**，报文用肉眼就能读。请求和响应共用一个骨架，只有第一行不同：

```
起始行 CRLF
头部字段1 CRLF
头部字段2 CRLF
...
CRLF            ← 空行：头部结束的标志
[正文]           ← 可选，长度由第 3 节的规则决定
```

一个真实的最小请求（每行结尾都是 `\r\n`，不是 `\n`）：

```http
GET /index.html HTTP/1.1
Host: example.com
User-Agent: my-client/1.0
Accept: */*

```

对应的响应：

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1256
Cache-Control: max-age=604800

<!doctype html>...（1256 字节的正文）
```

逐个部件拆开：

| 部件 | 请求里叫 | 响应里叫 | 内容 |
|------|---------|---------|------|
| 起始行 | 请求行：`方法 路径 HTTP/1.1` | 状态行：`HTTP/1.1 状态码 原因短语` | 三段用单个空格分隔 |
| 头部 | `字段名: 值` | 同左 | 元数据，一行一个 |
| 空行 | 必须有 | 必须有 | 告诉解析器"头部完了" |
| 正文 | 可选（POST 的表单等） | 可选（页面、图片等） | 真正的数据 |

几个规范层面的硬细节，都是面试和排障的常客：

- **行尾是 CRLF（`\r\n`）**。手写客户端时只写 `\n`，宽容的服务器可能收，严格的直接 400。解析方按规范可以兼容裸 LF，但发送方必须发 CRLF。
- **HTTP/1.1 请求必须带 Host 头**。一台服务器一个 IP 上挂几十个域名（虚拟主机），全靠 Host 区分你要哪个站。缺 Host、带两个 Host，服务器都必须回 400。HTTP/1.0 没有这个要求，所以老协议一个 IP 基本只能服务一个站。
- **字段名不区分大小写**（`Content-Length` 和 `content-length` 等价），但 HTTP/2 强制全小写，写代码时统一小写最省心。
- **起始行和第一个头部之间不允许有空行或空白行**。规范特意强调这点，因为宽松的解析会被"请求走私"攻击利用（第 3 节末尾）。
- 请求行里的路径叫 origin-form：只有路径和查询串（`/where?q=now`），域名在 Host 里。发给代理时才用完整 URL 的 absolute-form。
- 规范建议实现至少支持 8000 字节的请求行；URL 超长服务器回 414。所谓"GET 有长度限制"是浏览器和服务器的实现限制，不是协议规定。

## 3. 正文长度怎么定：粘包的应用层答案

6.1 说过 TCP 是字节流，没有消息边界。HTTP 作为应用层协议，必须自己回答"正文到哪结束"，否则长连接上第二个响应会和第一个粘在一起。RFC 9112 给了一套**按优先级排列**的判定规则，整理成表：

| 优先级 | 情形 | 正文长度怎么定 |
|-------|------|--------------|
| 1 | HEAD 的响应、1xx/204/304 响应 | 一律没有正文，头部空行即结束 |
| 2 | CONNECT 的 2xx 响应 | 之后连接变隧道，忽略长度类头部 |
| 3 | 同时有 Transfer-Encoding 和 Content-Length | TE 优先，CL 必须被忽略/剔除（走私风险，见下） |
| 4 | 有 Transfer-Encoding 且最后一层是 chunked | 读到 0 长度块为止（第 9 节） |
| 5 | 没有 TE 但 Content-Length 非法 | 不可恢复错误：请求回 400，响应丢弃并关连接 |
| 6 | 有合法的 Content-Length | 正文就是这个十进制字节数 |
| 7 | 请求走到这里 | 没有正文（长度为 0） |
| 8 | 响应走到这里 | 读到服务器关闭连接为止（HTTP/1.0 遗留） |

用大白话总结成三条主线：

1. **定长**：`Content-Length: 1256`，读满 1256 字节就停，后面的字节属于下一个报文。
2. **分块**：`Transfer-Encoding: chunked`，每块自带长度，读到 0 块结束。适合正文长度事先不知道的场景。
3. **关连接兜底**：什么长度信息都没有的响应，只能"读到对端关闭"。这没法区分"发完了"和"断网了"，而且连接没法复用，所以现代服务器都应避免。

**为什么"TE 和 CL 同时出现"要单独列一条？** 因为这是请求走私（request smuggling）的经典入口：前端代理按 CL 切报文、后端服务器按 TE 切，同一段字节被切出两种结果，攻击者就能把半个请求"走私"进下一个用户的请求里。规范要求 TE 覆盖 CL，且服务器处理完这种请求后必须关连接。自己写解析器时，遇到两者并存直接拒绝最安全。

再呼应一次 6.2：**`read` 返回的字节数和 HTTP 报文边界毫无关系**。一次 read 可能读到半个头部，也可能读到一个半报文。正确姿势是攒进缓冲区，先找 `\r\n\r\n` 切出头部，再按上表算出正文长度，读够了才算收到一条完整消息，多出来的字节留给下一条。这就是"应用层解决粘包"的标准答案。

## 4. 方法与状态码：语义比背诵重要

方法表达"想对资源做什么"，核心是两个语义属性：

- **安全（safe）**：只读，不改变服务器状态。
- **幂等（idempotent）**：执行一次和执行 N 次，服务器状态相同。

| 方法 | 语义 | 安全 | 幂等 | 典型用途 |
|------|------|------|------|---------|
| GET | 取资源的表示 | ✅ | ✅ | 打开页面、拉列表 |
| HEAD | 只要 GET 的头部，不要正文 | ✅ | ✅ | 探测文件大小、是否存在 |
| POST | 提交数据给资源处理 | ❌ | ❌ | 提交表单、下单 |
| PUT | 用请求正文整体替换目标资源 | ❌ | ✅ | 上传覆盖一个文件 |
| DELETE | 删除目标资源 | ❌ | ✅ | 删一条记录 |
| OPTIONS | 询问支持的方法/跨域预检 | ✅ | ✅ | CORS preflight |

幂等不是学术概念，是**工程决策依据**：6.2 讲过连接随时可能断，断了要不要自动重试？幂等方法（GET/PUT/DELETE）可以放心重试；POST 不行——重试可能下两次单。这就是支付接口要做"幂等号"的原因（8.2 会展开）。

**GET 和 POST 的区别**，面试别再背"GET 参数在 URL、POST 在正文"这种表象了，规范层面的答案：

1. 语义不同：GET 安全且幂等，可以被缓存、被预取、被浏览器重放；POST 不安全不幂等，浏览器刷新会提示"重新提交表单"。
2. "GET 不能带正文"不是协议禁令，只是语义未定义、实现普遍不支持，实践中别这么用。
3. 长度限制、"GET 一个 TCP 包 POST 两个包"都是特定实现的行为（后者和 `Expect: 100-continue` 有关），不是协议区别。安全性上两者明文时都不安全，真正的安全靠 HTTPS。

状态码按首位数字分五类：1xx 信息、2xx 成功、3xx 重定向、4xx 客户端错、5xx 服务器错。高频的这张表要能脱口而出：

| 码 | 含义 | 面试/排障要点 |
|----|------|--------------|
| 200 | 成功 | 强缓存命中时开发者工具显示 200（from cache），别和协商缓存的 304 混 |
| 201/204 | 已创建 / 无内容 | REST 里 POST 成功常回 201，DELETE 成功常回 204 |
| 301/308 | 永久重定向 | 301 历史上允许把 POST 改写成 GET；308 严格保持方法和正文 |
| 302/307 | 临时重定向 | 同上，307 严格保持方法；浏览器实现普遍把 302 的 POST 改 GET |
| 304 | 未修改 | 协商缓存命中，无正文，让客户端继续用本地副本（第 13 节） |
| 400/401/403/404 | 报文语法错 / 未认证 / 无权限 / 不存在 | 401 是"你是谁"，403 是"知道你是谁但不让" |
| 405/408/413/414/429 | 方法不支持 / 请求超时 / 正文太大 / URI 太长 / 请求过多 | 429 常配 Retry-After，限流的标准表达 |
| 500/502/503/504 | 内部错 / 网关收到非法响应 / 不可用 / 网关等上游超时 | 502：上游回了坏东西或拒连；504：上游压根没按时回。排障方向完全不同 |

**502 和 504 的区分**值得单独记：Nginx 反代后端时，后端进程挂了/端口拒连 → 502；后端活着但处理太慢超过 proxy_read_timeout → 504。看到 502 查后端存活，看到 504 查后端慢查询，这是线上排障的第一分岔口。

## 5. 无状态与身份：Cookie 与 Session

HTTP 无状态，但"登录后购物车还在"显然需要状态。补状态的标准件：

- **Cookie**：服务器用 `Set-Cookie: sid=abc123; HttpOnly; Secure` 让浏览器存一小段数据，之后浏览器对同域请求自动带 `Cookie: sid=abc123`。它是**客户端侧的存储与携带机制**。
- **Session**：服务器在内存/Redis 里为每个用户建一份会话数据，用一个会话 ID 索引。ID 通常就放在 Cookie 里。它是**服务器侧的状态存储**。

两者不是对立关系，而是配合关系：Cookie 运 ID，Session 存数据。对比着记：

| 维度 | Cookie（存数据本身） | Session（存服务器） |
|------|--------------------|-------------------|
| 数据位置 | 客户端 | 服务器内存/Redis |
| 容量 | 单个约 4KB，个数有限 | 服务器说了算 |
| 安全 | 用户可见可改，敏感信息不能放 | 数据不出服务器，但要防会话 ID 被偷 |
| 服务器压力 | 无状态，天然好水平扩展 | 要解决多机共享（集中式 Redis 或会话粘滞） |

现代 API 常用 **Token（如 JWT）**替代 Session：把"用户是谁、有效期"签名后整个发给客户端，服务器不存状态，验签即可。代价是难以主动吊销（发出去的 Token 到期前一直有效）。面试答 Cookie/Session 区别时，把"一个在客户端一个在服务器、Session 通常借 Cookie 运 ID、分布式下 Session 要集中存储"三点说全，再补一句 Token 的取舍就是加分项。

安全属性顺手记：`HttpOnly` 禁止 JS 读（防 XSS 偷 Cookie）、`Secure` 只走 HTTPS、`SameSite` 限制跨站携带（防 CSRF）。

## 6. 长连接：从一请求一连接到默认复用

HTTP/1.0 的默认行为是**一请求一连接**：建 TCP → 发请求 → 收响应 → 关连接。一个网页几十个子资源，就要几十次三次握手 + 慢启动，浪费巨大（6.1 讲过握手 1 个 RTT、慢启动要好几个 RTT 才能跑满带宽）。

演进三步：

1. HTTP/1.0 时代部分实现用 `Connection: keep-alive` 显式协商复用，属于民间扩展，代理兼容性一堆坑。
2. **HTTP/1.1 默认就是长连接**，不用写任何头。想关闭才写 `Connection: close`。
3. 判定规则（RFC 9112）：最近一条消息里有 `close` 选项 → 响应完就关；否则 1.1 及以后 → 保持；1.0 且带 `keep-alive` 且双方愿意 → 保持；其余 → 关。

**长连接成立的前提是每条消息长度自界定**（第 3 节的定长或 chunked）。靠"关连接"界定长度的响应天然没法复用连接——这就是为什么规范说服务器应尽量避免 close-delimited 响应。

还有一条容易踩的硬规则：**服务器必须读完请求正文再复用连接，客户端必须读完响应正文再发下一个请求**，读不完就干脆关连接。否则残留的正文会被当成下一条消息的开头，整个连接错位。用连接池写客户端时"收到状态码就归还连接、正文没读"是经典事故源。

最后分清两个 keep-alive，面试高频陷阱：

| | HTTP Keep-Alive | TCP Keepalive |
|--|----------------|---------------|
| 层次 | 应用层 | 传输层（6.1 的 SO_KEEPALIVE） |
| 目的 | 复用连接省握手 | 探测死连接、保活 |
| 形式 | Connection 头/默认行为 | 内核定时发探测包 |

一个管"别关，我还要用"，一个管"你还在吗"，完全是两回事。

## 7. 管线化与队头阻塞：HTTP/1.1 没填上的坑

长连接解决了"重复建连"，但同一条连接上仍是**一问一答**：发请求 A → 等响应 A 完 → 才能发请求 B。想快只能开多条 TCP 连接，浏览器的做法是对同一域名开 6 条左右并发连接——治标，每条连接照样慢启动、照样占服务器资源。

HTTP/1.1 其实给过一版方案：**管线化（pipelining）**——不等响应，连续把 A、B、C 三个请求发出去。但规范同时要求：**响应必须按请求的顺序返回**。于是：

- 响应 A 是个要算 3 秒的大报表，B、C 早就处理完了也得排队等 A 发完。这就是 **HTTP 层队头阻塞（Head-of-Line blocking）**。
- 非幂等请求（POST）不能安全重试，断连后管线里的请求状态难恢复。
- 中间代理对管线化支持参差不齐，行为诡异。

结果：主流浏览器全部禁用或从未默认启用管线化，它成了纸面特性。**队头阻塞的根因是"响应顺序被锁死"**，HTTP/1.1 的文本框架里没有"请求编号"这个概念，无法乱序交付，这个坑在 1.1 框架内填不上。

面试把这条因果链讲顺：长连接省握手 → 但串行等待 → 管线化允许并发发送却要求按序响应 → 队头阻塞 → 浏览器退回多连接 → 需要协议层重做帧格式 → HTTP/2。

## 8. HTTP/2 与 HTTP/3：换帧格式、换传输层

HTTP/2（2015 年标准化，前身是 Google 的 SPDY）语义完全不变，把"文本一行行"换成**二进制帧**：

- **流（stream）与多路复用**：每个请求/响应分配一个流 ID，帧上带着 ID 交错发送，接收端按 ID 重组。响应不用按请求顺序交付，HTTP 层队头阻塞消失，一条连接就够。
- **HPACK 头部压缩**：维护动态表，重复的头部只传索引，Cookie 这类大头部收益明显。
- **服务器推送**：设计过"客户端还没要就把资源推过去"，实践中命中率差、浪费带宽，Chrome 已移除支持，面试提一句"基本废弃"即可。

但 HTTP/2 还跑在 TCP 上，于是**TCP 层队头阻塞**浮出水面：TCP 只认字节流顺序，一个 TCP 段丢了，内核必须等重传补齐才能把后续字节交给应用——哪怕后续字节属于完全不同的流。丢包率高的弱网下，HTTP/2 单连接有时反而不如 1.1 的 6 条连接（6 条里 5 条没丢照常跑）。

HTTP/3 的答案是**换传输层**：QUIC 跑在 UDP 上，自己实现可靠传输，且**以流为单位**做丢包重传——流 A 丢包只阻塞流 A，流 B 照常交付。附带红利：

- QUIC 内置 TLS 1.3，传输握手和加密握手合并，首连 1-RTT。
- 连接用 Connection ID 标识而不是四元组，Wi-Fi 切 4G 连接不断（连接迁移）。

三代对比一张表收拢：

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|--|----------|--------|--------|
| 格式 | 文本 | 二进制帧 | 二进制帧（QUIC 帧） |
| 传输层 | TCP | TCP | QUIC over UDP |
| 并发 | 多连接（约 6 条） | 单连接多流 | 单连接多流 |
| HTTP 层队头阻塞 | 有（按序响应） | 无 | 无 |
| TCP 层队头阻塞 | 有（多连接摊薄） | 有（单连接放大） | 无（流独立重传） |
| 头部压缩 | 无 | HPACK | QPACK |
| 加密 | 可选 TLS | 事实上强制 TLS | 内置 TLS 1.3 |

注意"HTTP/2 解决了队头阻塞"是半句话，**必须补上"只解决了 HTTP 层的，TCP 层的还在，HTTP/3 才彻底解决"**——这正是面试官等你往下说的地方。

## 9. chunked：边生成边发送

`Transfer-Encoding: chunked` 解决一个实际矛盾：动态页面/大文件流式输出时，服务器**开始发送时还不知道正文总长**，没法给 Content-Length。总不能全生成完攒在内存里再发。

格式很简单，每块自带十六进制长度：

```
HTTP/1.1 200 OK
Content-Type: text/plain
Transfer-Encoding: chunked

5\r\n
hello\r\n
6\r\n
 world\r\n
0\r\n
\r\n
```

解读：第一块 0x5=5 字节（`hello`），第二块 0x6=6 字节（` world`），最后 `0\r\n\r\n` 表示结束。0 块后面还可以带 trailer 头部（比如生成完才算出的校验和），再一个空行收尾。

要点：

- 块长是**十六进制**，手写解析器用 `strtol(line, NULL, 16)`，别按十进制读。
- 每块数据后面跟的 CRLF 不属于数据本身，是格式的一部分，解析时要吃掉。
- chunked 是 HTTP/1.1 引入的，1.0 对端不认识；HTTP/2 和 HTTP/3 有自己的帧长度机制，**禁止**再用 Transfer-Encoding 头。
- 服务器对"长度未知"的响应，要么 chunked 要么关连接兜底，二选一。curl 看到 chunked 响应会自动解码，加 `--raw` 才能看到原始块结构。

和定长的取舍：长度已知优先 Content-Length（有些老网关见到 chunked 会回 411）；流式生成、代理转发未知长度内容时用 chunked。

## 10. 实验一：用 C 手写一个 HTTP 客户端

把 6.2 的 socket 四步曲用起来：连上 80 端口，按格式发一段字节，收响应打印。全程没有任何 HTTP 库，你会发现 HTTP 真的只是"格式约定"。

```c
// http_get.c —— 手写 HTTP/1.1 请求报文，接收并原样打印响应
// 编译：gcc -Wall -o http_get http_get.c
// 运行：./http_get example.com /
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <netdb.h>
#include <sys/socket.h>

int main(int argc, char *argv[]) {
    const char *host = argc > 1 ? argv[1] : "example.com";
    const char *path = argc > 2 ? argv[2] : "/";

    // 1. 域名解析：getaddrinfo 同时兼容 IPv4/IPv6
    struct addrinfo hints, *res;
    memset(&hints, 0, sizeof(hints));
    hints.ai_family   = AF_UNSPEC;
    hints.ai_socktype = SOCK_STREAM;          // TCP
    int rc = getaddrinfo(host, "80", &hints, &res);
    if (rc != 0) { fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(rc)); return 1; }

    // 2. 建立 TCP 连接：connect 内部完成三次握手（6.1）
    int fd = socket(res->ai_family, res->ai_socktype, 0);
    if (fd < 0 || connect(fd, res->ai_addr, res->ai_addrlen) < 0) {
        perror("socket/connect"); freeaddrinfo(res); return 1;
    }
    freeaddrinfo(res);

    // 3. 按 RFC 9112 拼请求报文：请求行 + 头部 + 空行
    //    行尾必须 \r\n；HTTP/1.1 必须带 Host；
    //    Connection: close 让服务器响应完就关连接，
    //    我们才能偷懒用"读到关闭"界定正文（第 3 节规则 8）
    char req[1024];
    int n = snprintf(req, sizeof(req),
        "GET %s HTTP/1.1\r\n"
        "Host: %s\r\n"
        "User-Agent: hand-written/1.0\r\n"
        "Accept: */*\r\n"
        "Connection: close\r\n"
        "\r\n", path, host);

    // 4. 循环发送直到发完：write 可能部分写（6.2 的纪律）
    int off = 0;
    while (off < n) {
        ssize_t w = write(fd, req + off, (size_t)(n - off));
        if (w <= 0) { perror("write"); close(fd); return 1; }
        off += (int)w;
    }

    // 5. 循环接收并原样打印：状态行、头部、空行、正文全都肉眼可见
    char buf[4096];
    ssize_t r;
    long total = 0;
    while ((r = read(fd, buf, sizeof(buf))) > 0) {
        fwrite(buf, 1, (size_t)r, stdout);
        total += r;
    }
    fprintf(stderr, "\n[共收到 %ld 字节，连接已关闭]\n", total);
    close(fd);
    return 0;
}
```

运行与观察：

```bash
gcc -Wall -o http_get http_get.c
./http_get example.com /          # 只读：向 example.com 发一个 GET
```

你会看到 `HTTP/1.1 200 OK`、一串头部、一个空行、一段 HTML。动手改两处再跑，体会规则：

1. 把 `Host` 头那行删掉 → 服务器回 `400 Bad Request`（第 2 节的硬规则）。
2. 把 `Connection: close` 改成 `Connection: keep-alive` → 程序收完正文后**卡在 read 上不退出**：服务器按约定保持连接等你发下一个请求，而你用"读到关闭"界定正文的策略失效了。这就是为什么正经客户端必须按 Content-Length/chunked 解析正文，而不是等对端关闭。

进阶练习：把第 5 步改成"先攒缓冲区找 `\r\n\r\n`，解析 Content-Length，读满即止"，你就写出了一个支持长连接的客户端雏形。

## 11. 缓存全景：强缓存与协商缓存

缓存是 HTTP 最值钱的设计之一：响应可以被存下来复用，客户端不用发请求、服务器不用干活。按位置分两大类：

- **私有缓存**：绑定单个用户，典型是浏览器缓存，可以存个性化内容。
- **共享缓存**：位于客户端和服务器之间、服务多个用户，典型是 CDN 和反向代理。**绝不能把 A 用户的个性化响应发给 B**，所以个性化响应要标 `Cache-Control: private`。

缓存的核心问题是"存的副本还能不能用"。HTTP 把答案拆成两段，这就是面试必考的**强缓存与协商缓存**：

```
浏览器要用一个资源
    │
    ├─ 本地有副本吗？没有 → 正常请求，200 + 正文
    │
    ├─ 副本还"新鲜"吗？（max-age 没到期）
    │       是 → 【强缓存命中】不发任何请求，直接用
    │             （开发者工具显示 200 from disk/memory cache）
    │
    └─ 过期了 → 【协商缓存】带上验证器问服务器：
                "我这份是 X 版本，还能用吗？"
                    ├─ 服务器：没变 → 304，无正文，副本续期
                    └─ 服务器：变了 → 200 + 新正文
```

一句话区分：**强缓存省掉整个请求（0 次网络往返），协商缓存省掉正文（1 次往返但只传几百字节头部）**。先走强缓存，不命中才走协商缓存，顺序不能反。

"新鲜"怎么算：响应的**存活时间（age）**从生成时刻起算，小于 `max-age` 就新鲜。经过共享缓存时响应会带 `Age: 86400` 头，告诉你它已在缓存里待了一天，剩余新鲜期 = max-age − Age。

还有个冷知识叫**启发式缓存**：响应没给任何缓存指令、但有 Last-Modified 时，缓存可以自行推断一个有效期，规范建议取 `(Date − Last-Modified) × 10%`。一个一年没改过的文件可能被浏览器自作主张缓存一个多月——"我没配缓存怎么还被缓存了"的悬案多半是它。根治办法：所有响应都显式给 Cache-Control。

## 12. 强缓存：Cache-Control 指令家族

HTTP/1.0 用 `Expires: Wed, 09 Dec 2026 22:22:22 GMT` 指定绝对过期时刻，缺点是依赖客户端时钟——用户把系统时间拨快一年，缓存全废；拨慢一年，永远不过期。HTTP/1.1 改用相对时长 `Cache-Control: max-age=3600`（从响应生成起 3600 秒内新鲜）。两者同时存在时 **max-age 优先**。

Cache-Control 高频指令一张表：

| 指令 | 含义 | 典型场景 |
|------|------|---------|
| `max-age=N` | N 秒内新鲜，可直接复用 | 静态资源 |
| `s-maxage=N` | 只对共享缓存生效的时长，覆盖 max-age | CDN 缓存 1 小时、浏览器只缓存 1 分钟 |
| `no-cache` | **可以存**，但每次复用前必须向服务器验证 | HTML 主文档 |
| `no-store` | 彻底禁止存储，任何缓存都不许留 | 极敏感数据（慎用，见下） |
| `private` | 只允许私有缓存存 | 登录后的个性化页面 |
| `public` | 允许共享缓存存（即使带 Authorization 头） | 明确可公开的内容 |
| `must-revalidate` | 过期后必须验证成功才能用，不许拿过期副本凑合 | 对过期副本零容忍的业务 |
| `immutable` | 有效期内连刷新都不用验证 | 带指纹的静态资源 |

**最大的误区：no-cache 不是"不缓存"**。它是"缓存可以存，但用之前必须问一嘴"，配合 ETag 就是"每次都走协商缓存"——既保证最新，又能在没变化时享受 304 的省流量。真正寸草不生的是 no-store。

而且 MDN 明确提醒：**别随手 no-store**。它会连带失去浏览器前进/后退缓存（bfcache）等一整套能力。想"永远最新"，`no-cache` 就够了；想"不与其他用户共享"，加 `private`；两个诉求都要，就 `no-cache, private`。网上流传的 `no-store, no-cache, max-age=0, must-revalidate` 大杂烩是对古董代理的防御性写法，现代环境没必要。

`max-age=0, must-revalidate` 与 `no-cache` 语义等价，前者也是历史兼容产物，新代码直接用 no-cache。

## 13. 协商缓存：304 的省钱之道

强缓存过期后，副本不是作废，而是进入"待验证"状态。客户端发**条件请求**，带上手里副本的验证器：

**第一代：Last-Modified / If-Modified-Since（比时间）**

```http
HTTP/1.1 200 OK
Last-Modified: Tue, 01 Dec 2026 22:00:00 GMT
Cache-Control: max-age=3600
（正文）
```

一小时后过期，客户端问：

```http
GET /index.html HTTP/1.1
Host: example.com
If-Modified-Since: Tue, 01 Dec 2026 22:00:00 GMT
```

服务器对比文件修改时间：没变 → `304 Not Modified`（**没有正文**，只有头部），客户端副本续期继续用；变了 → 200 + 新正文 + 新 Last-Modified。

**第二代：ETag / If-None-Match（比版本指纹）**

Last-Modified 有三个天生缺陷：秒级精度（1 秒内改两次识别不出）；文件内容没变但 mtime 变了（重新部署、touch）会误判"变了"；多台服务器同一文件的 mtime 难一致。ETag 换成服务器自定义的版本标识（通常是内容哈希）：

```http
响应：ETag: "33a64df5"
请求：If-None-Match: "33a64df5"
```

值相同 → 304；不同 → 200。按内容哈希生成 ETag 就没有 mtime 的所有毛病。还支持弱验证器 `W/"33a64df5"`，表示"语义等价即可，字节可以不同"。

**优先级**：两个验证器同时带上时，规范要求 **If-None-Match 优先**——ETag 更精确。RFC 9110 同时建议服务器 200 时尽量两个都给：ETag 管缓存，Last-Modified 还有爬虫调度、CMS 展示等用途。

304 响应还有个容易被忽略的细节：它虽然没正文，但会带上新的 Cache-Control/ETag 等头部，**等于给旧副本重新发了一轮缓存指令**，副本的新鲜期从这一刻重新起算。

## 14. 缓存实战模式：HTML 与指纹静态资源

把前面的指令组合起来，现代网站的标准缓存架构就两种模式：

**模式一：主文档（HTML）—— no-cache + 验证器**

```http
Cache-Control: no-cache
ETag: "AAPuIbAOdvAGEETbgAAAAAAABAAE"
Last-Modified: Tue, 01 Dec 2026 20:20:20 GMT
```

HTML 的 URL 没法变（用户就访问这个地址），所以不能长缓存，否则发了新版用户拿不到。no-cache 保证每次都验证：没更新吃 304，更新了立刻拿新 HTML。登录后个性化的页面再加 `private`。

**模式二：子资源（JS/CSS/图片）—— 指纹 URL + 超长 max-age**

```html
<script src="bundle.v123.js"></script>
<link rel="stylesheet" href="build.a1b2c3.css">
```

```http
Cache-Control: max-age=31536000, immutable
```

内容一变就换文件名（版本号或内容哈希，术语叫 cache busting），URL 变了缓存自然失效。于是每个 URL 对应的内容**永远不变**，放心缓存一年，immutable 连刷新时的验证都省掉。

两种模式咬合的逻辑：**HTML 永远最新（no-cache），HTML 里引用的指纹 URL 永远可缓存（一年）**。发版只改 HTML 里的引用，用户下次拿 HTML 时自然引到新版资源。"为什么 index.html 不能设长缓存"这个面试题，答案就在这套咬合里。

浏览器刷新行为对照（排障必备）：

| 操作 | 请求特征 | 效果 |
|------|---------|------|
| 地址栏回车/点链接 | 正常走强缓存→协商缓存 | 该命中就命中 |
| 普通刷新（F5） | 请求带 `max-age=0` + 验证器 | 跳过强缓存，协商缓存仍可能 304 |
| 强制刷新（Ctrl+F5） | 请求带 `Cache-Control: no-cache` | 全部绕过，源站 200 |

"我明明发了新版怎么还是旧的"排查顺序：先看响应是不是 from cache（强缓存没过期的旧副本），再看 CDN/代理层（s-maxage、CDN 自己的缓存规则），最后才怀疑源站。

## 15. 实验二：支持协商缓存的迷你服务器

写一个百来行的静态文件服务器，亲手实现 Last-Modified/304，把第 13 节的协议跑起来。

```c
// mini_httpd.c —— 支持 If-Modified-Since/304 的迷你静态服务器（教学版）
// 编译：gcc -Wall -o mini_httpd mini_httpd.c
// 运行：./mini_httpd 8080     （服务当前目录下的文件，只读，短连接）
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <string.h>
#include <strings.h>
#include <unistd.h>
#include <time.h>
#include <sys/stat.h>
#include <sys/socket.h>
#include <netinet/in.h>

// 循环发送，处理部分写（6.2 的纪律）
static int write_all(int fd, const char *buf, size_t len) {
    size_t off = 0;
    while (off < len) {
        ssize_t w = write(fd, buf + off, len - off);
        if (w <= 0) return -1;
        off += (size_t)w;
    }
    return 0;
}

// 把 time_t 格式化成 HTTP 日期（GMT）。程序未调 setlocale，
// 默认 C 语言环境下 %a/%b 输出固定英文缩写，符合规范
static void http_date(time_t t, char *out, size_t cap) {
    struct tm tm;
    gmtime_r(&t, &tm);
    strftime(out, cap, "%a, %d %b %Y %H:%M:%S GMT", &tm);
}

// 发送只有头部没有正文的响应（304/400/404/405）
static void send_head_only(int fd, int code, const char *reason,
                           const char *extra) {
    char buf[512];
    // 注意：304 不能带 Content-Length: 0——规范要求要么省略该头，
    // 要么等于原本 200 响应的正文长度。304 无正文由状态码本身保证
    int n = snprintf(buf, sizeof(buf),
        "HTTP/1.1 %d %s\r\n"
        "%s"
        "Connection: close\r\n"
        "%s\r\n", code, reason,
        code == 304 ? "" : "Content-Length: 0\r\n",
        extra ? extra : "");
    write_all(fd, buf, (size_t)n);
}

static void handle(int fd) {
    // 1. 攒请求直到出现空行（GET 没有正文，头部收完即完整）
    char req[8192];
    size_t used = 0;
    while (used < sizeof(req) - 1) {
        ssize_t r = read(fd, req + used, sizeof(req) - 1 - used);
        if (r <= 0) return;
        used += (size_t)r;
        req[used] = '\0';
        if (strstr(req, "\r\n\r\n")) break;   // 找到头部结束标志
    }
    if (!strstr(req, "\r\n\r\n")) { send_head_only(fd, 400, "Bad Request", NULL); return; }

    // 2. 解析请求行（教学简化：不做 URL 解码）
    char method[16], target[512];
    if (sscanf(req, "%15s %511s", method, target) != 2) {
        send_head_only(fd, 400, "Bad Request", NULL); return;
    }
    if (strcmp(method, "GET") != 0 && strcmp(method, "HEAD") != 0) {
        send_head_only(fd, 405, "Method Not Allowed", "Allow: GET, HEAD\r\n"); return;
    }
    // 3. 路径安全检查：拒绝 ..，防止目录穿越
    if (strstr(target, "..")) { send_head_only(fd, 400, "Bad Request", NULL); return; }
    const char *path = (strcmp(target, "/") == 0) ? "index.html" : target + 1;

    struct stat st;
    if (stat(path, &st) < 0 || !S_ISREG(st.st_mode)) {
        send_head_only(fd, 404, "Not Found", NULL); return;
    }

    // 4. 生成 Last-Modified，并检查请求是否带 If-Modified-Since
    char lm[64];
    http_date(st.st_mtime, lm, sizeof(lm));
    char extra[256];
    snprintf(extra, sizeof(extra),
        "Last-Modified: %s\r\nCache-Control: no-cache\r\n", lm);

    const char *ims = strcasestr(req, "If-Modified-Since:");
    if (ims) {
        ims += strlen("If-Modified-Since:");
        while (*ims == ' ') ims++;
        struct tm tm;
        memset(&tm, 0, sizeof(tm));
        // 按 HTTP 日期格式解析；timegm 把 UTC 的 tm 转回 time_t
        if (strptime(ims, "%a, %d %b %Y %H:%M:%S GMT", &tm)) {
            time_t since = timegm(&tm);
            // 文件修改时间不晚于客户端副本时间 → 没变，304 无正文
            if (st.st_mtime <= since) {
                send_head_only(fd, 304, "Not Modified", extra);
                printf("[304] %s\n", path);
                return;
            }
        }
    }

    // 5. 200：头部带 Content-Length（定长界定正文，第 3 节规则 6）
    char hdr[768];
    int n = snprintf(hdr, sizeof(hdr),
        "HTTP/1.1 200 OK\r\n"
        "Content-Type: %s\r\n"
        "Content-Length: %lld\r\n"
        "Connection: close\r\n"
        "%s\r\n",
        strstr(path, ".html") ? "text/html; charset=utf-8" : "application/octet-stream",
        (long long)st.st_size, extra);
    if (write_all(fd, hdr, (size_t)n) < 0) return;
    printf("[200] %s (%lld 字节)\n", path, (long long)st.st_size);

    if (strcmp(method, "HEAD") == 0) return;   // HEAD 只要头部
    FILE *fp = fopen(path, "rb");
    if (!fp) return;
    char buf[4096];
    size_t got;
    while ((got = fread(buf, 1, sizeof(buf), fp)) > 0)
        if (write_all(fd, buf, got) < 0) break;
    fclose(fp);
}

int main(int argc, char *argv[]) {
    int port = argc > 1 ? atoi(argv[1]) : 8080;
    int lfd = socket(AF_INET, SOCK_STREAM, 0);
    int on = 1;
    setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &on, sizeof(on));
    struct sockaddr_in addr;
    memset(&addr, 0, sizeof(addr));
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_ANY);
    addr.sin_port = htons((uint16_t)port);
    if (bind(lfd, (struct sockaddr *)&addr, sizeof(addr)) < 0 ||
        listen(lfd, 16) < 0) { perror("bind/listen"); return 1; }
    printf("mini_httpd 监听 %d 端口，服务当前目录（Ctrl+C 退出）\n", port);
    for (;;) {
        int cfd = accept(lfd, NULL, NULL);     // 教学版：串行处理短连接
        if (cfd < 0) continue;
        handle(cfd);
        close(cfd);                            // Connection: close 说到做到
    }
}
```

跑起来，用 curl 把协商缓存的完整剧本演一遍：

```bash
gcc -Wall -o mini_httpd mini_httpd.c
echo '<h1>hello cache</h1>' > index.html
./mini_httpd 8080 &                          # 后台起服务（本机回环，无外部影响）

# 第一幕：首次请求，200，记下响应里的 Last-Modified 值
curl -sv http://127.0.0.1:8080/index.html -o /dev/null 2>&1 | grep -i last-modified

# 第二幕：带上刚才的值发条件请求 → 304，无正文（把日期换成上一步输出）
curl -sv -H 'If-Modified-Since: Wed, 02 Dec 2026 14:00:00 GMT' \
     http://127.0.0.1:8080/index.html -o /dev/null 2>&1 | grep '< HTTP'

# 第三幕：只改 mtime 不改内容，再发同样的条件请求 → 又变 200！
touch index.html
curl -sv -H 'If-Modified-Since: Wed, 02 Dec 2026 14:00:00 GMT' \
     http://127.0.0.1:8080/index.html -o /dev/null 2>&1 | grep '< HTTP'

kill %1                                      # 收工，关掉后台服务
```

第三幕就是 Last-Modified 的盲区现场：内容一个字节没变，重新部署（mtime 更新）却让所有客户端白白重传正文。**解法就是换 ETag**——把第 4 步改成对文件内容算哈希（比如逐块读文件算个简单校验和）作为 ETag，比对 If-None-Match，touch 就不再触发误判。这个改造留作练习，做完你对两代验证器的理解就焊死了。

对照观察：`python3 -m http.server 8081` 起的官方教学服务器同样支持 If-Modified-Since，可以用同样的 curl 剧本验证行为一致。

## 16. HTTPS：给 HTTP 上三道锁

明文 HTTP 在链路上裸奔，任何一跳（恶意 Wi-Fi、被入侵的路由器、无良运营商）都能干三件事：**窃听**（看你的密码）、**篡改**（给页面塞广告/木马）、**冒充**（假装自己是银行网站）。HTTPS 用 TLS 层对号入座上三道锁：

| 威胁 | TLS 的对策 | 靠什么实现 |
|------|-----------|-----------|
| 窃听 | 机密性：对称加密 | AES-GCM / ChaCha20-Poly1305 |
| 篡改 | 完整性：认证加密（AEAD） | 密文附带校验标签，改一个比特就解密失败 |
| 冒充 | 身份认证：证书 | CA 签名的证书 + 握手时的签名验证 |

**为什么是"混合加密"而不是纯对称或纯非对称？** 这是 HTTPS 面试题的核心：

- 纯对称加密：加解密快，但密钥怎么安全地告诉对方？密钥本身明文传就等于没加密——**密钥分发问题**。
- 纯非对称加密（RSA/ECC）：公钥可以公开，解决了分发，但运算比对称慢几个数量级，不适合加密大量应用数据。
- 混合：**握手阶段用非对称手段协商出一个只有双方知道的会话密钥，数据传输阶段用这个对称密钥加密**。非对称只干"交换钥匙"这一件小事，对称干"搬货"的重活。

现代握手协商密钥用的是 **ECDHE（椭圆曲线临时 Diffie-Hellman）**：双方各生成临时密钥对，交换公钥参数后各自算出同一个共享秘密，**秘密本身从未在链路上传输过**。窃听者拿到全部握手报文也算不出来（椭圆曲线离散对数难题）。

ECDHE 还带来**前向保密（Forward Secrecy）**：临时私钥用完即扔，会话密钥不落盘。就算服务器私钥某天泄露，攻击者拿录下来的历史流量也解不开——因为历史会话的密钥材料早就销毁了。对比老式 RSA 密钥交换：客户端用服务器公钥加密预主密钥发过去，一旦服务器私钥泄露，**录下来的所有历史流量全部可解**。所以 TLS 1.3 直接删掉了 RSA 密钥交换，只保留 (EC)DHE。面试说"HTTPS 用非对称加密传输数据"是错的，说"RSA 密钥交换没有前向保密"是对的。

## 17. 证书与信任链：中间人为什么不容易

加密只解决"别人看不懂"，不解决"对面是谁"。中间人可以两边分别协商密钥，左手骗你右手骗服务器，两边加密它都能解——**没有身份认证的加密防不住中间人**。证书就是补这块的。

证书本质是一份**被 CA（证书颁发机构）数字签名的声明**："域名 example.com 的公钥是 XXX"。客户端验证四件事：

1. **签名链**：服务器证书由中间 CA 签名，中间 CA 证书由根 CA 签名，根证书预装在操作系统/浏览器信任库里。逐级验签直到可信根，任何一环签名不对就报警。服务器要把"自己的证书 + 中间证书"一起发下来（证书链配置不全是常见线上事故：PC 浏览器正常、部分手机报错，因为有的客户端不会自动补中间证书）。
2. **域名匹配**：证书 SAN 字段里列的域名必须覆盖正在访问的域名。
3. **有效期**：过期证书直接拒绝。
4. **吊销状态**：证书可能在到期前因私钥泄露被吊销，靠 CRL/OCSP 查询（现代浏览器多用自家的吊销推送机制）。

中间人想冒充，必须拿出一张"域名匹配 + 被信任 CA 签名"的证书，而正规 CA 签发前要验证域名控制权——攻击者拿不到。**那 Charles/Fiddler 为什么能抓 HTTPS？** 因为你亲手把它们的自签根证书装进了信任库，等于亲手给中间人发了通行证。这也解释了公司内网审计代理的原理，以及"别乱装根证书"为什么是安全铁律。

两个握手细节顺手记：

- **SNI**：一台服务器多个 HTTPS 域名，握手时还没有 HTTP 的 Host 头可用，所以 ClientHello 里带 SNI 字段说明要访问哪个域名，服务器据此选证书。传统 SNI 是明文的（加密 SNI 的 ECH 还在推进）。
- **ALPN**：同在 ClientHello 里，协商应用层协议用 `h2` 还是 `http/1.1`，TLS 握手顺带把 HTTP 版本也定了，不用额外往返。

## 18. TLS 握手全流程：1.2 与 1.3

先记住总账：**HTTPS 首连 = TCP 三次握手（1 RTT）+ TLS 握手（1.2 是 2 RTT，1.3 是 1 RTT）+ HTTP 请求响应（1 RTT）**。这就是"HTTPS 比 HTTP 慢"的量化来源，也是 1.3 优化的靶子。

**TLS 1.2（ECDHE）握手，2 个往返：**

```
客户端                                服务器
ClientHello ────────────────────────→  版本、客户端随机数、密码套件列表、
                                       SNI、ALPN、支持的椭圆曲线
            ←──────────────────────── ServerHello（选定套件、服务器随机数）
            ←──────────────────────── Certificate（证书链）
            ←──────────────────────── ServerKeyExchange（ECDHE 参数 + 用私钥签名）
            ←──────────────────────── ServerHelloDone
验证证书链/域名/有效期；
验证 ECDHE 参数上的签名（防中间人换参数）；
算出共享秘密 → 会话密钥
ClientKeyExchange（客户端 ECDHE 公钥）→
ChangeCipherSpec + Finished ────────→  （Finished 用新密钥加密，校验握手未被篡改）
            ←──────────────────────── ChangeCipherSpec + Finished
应用数据（HTTP 报文，对称加密）←────→
```

要点：客户端随机数 + 服务器随机数 + ECDHE 共享秘密一起派生出会话密钥——双方各贡献随机性，保证每次会话密钥都不同且任何一方都无法单独预定。服务器对 ECDHE 参数的**签名**是身份认证真正落地的地方：证书证明"公钥属于这个域名"，签名证明"这次握手确实出自私钥持有者"。

**TLS 1.3 握手，1 个往返：**

```
客户端                                服务器
ClientHello + key_share ────────────→  直接把 ECDHE 公钥猜着带上
                                       （套件精简到只剩几种，猜得起）
            ←──────────────────────── ServerHello + key_share
            ←──────────────────────── {Certificate, CertVerify, Finished}（已加密）
验证证书与签名，算出密钥
Finished ───────────────────────────→
应用数据 ←──────────────────────────→  （客户端此时即可发 HTTP 请求）
```

1.3 快的本质：1.2 要等服务器告知曲线参数才能发自己的 ECDHE 公钥，1.3 砍掉不安全套件后客户端**直接把公钥随第一条消息带上**，省一个往返。附带改进：证书等握手消息也加密了（1.2 证书明文可见）；废弃 RSA 密钥交换、CBC 模式等一众不安全算法。

**会话恢复**：再次连接同一服务器，用上次派生的密钥材料（1.2 的 session ticket / 1.3 的 PSK）跳过完整握手。1.3 更进一步支持 **0-RTT**：恢复会话时第一条消息就捎上应用数据。代价是 0-RTT 数据**可被重放**（攻击者录下来原样重发），所以只能用于幂等请求——又绕回第 4 节的语义：GET 可以，POST 下单不行。

用命令亲眼看一遍（全部只读）：

```bash
# 看证书链、协商出的 TLS 版本与套件（-servername 即 SNI）
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | grep -E 'Protocol|Cipher|subject=|issuer='

# 对比 1.2 与 1.3 的握手（服务器支持时）
openssl s_client -connect example.com:443 -servername example.com -tls1_2 </dev/null 2>/dev/null | grep Protocol
openssl s_client -connect example.com:443 -servername example.com -tls1_3 </dev/null 2>/dev/null | grep Protocol

# curl 视角：TLS 版本、套件、ALPN 协商结果、证书信息一屏看全
curl -vI https://example.com 2>&1 | grep -E 'SSL|ALPN|subject|expire'
```

## 19. 观察命令速查

全部只读，任意 Linux 环境可粘贴执行（需要 curl/openssl，多数发行版自带或一条包管理命令可装）：

```bash
# 看完整请求/响应报文（> 是请求，< 是响应，* 是连接信息）
curl -v http://example.com -o /dev/null

# 只要响应头（HEAD 请求，验证第 4 节"HEAD 无正文"）
curl -I http://example.com

# 强制 HTTP/1.1 / HTTP/2 对比（ALPN 协商结果在 verbose 输出里）
curl -vI --http1.1 https://example.com -o /dev/null
curl -vI --http2   https://example.com -o /dev/null

# 看 chunked 原始块结构（curl 默认自动解码，--raw 保留原样）
curl -s --raw -D - http://example.com -o /dev/null | head -20

# 手工发条件请求，观察 304（值先用 curl -I 拿到的 ETag 替换）
curl -v -H 'If-None-Match: "替换成真实ETag"' https://example.com -o /dev/null

# 观察缓存命中：连续两次请求同一资源，看 Age 头变化（经过共享缓存时）
curl -sI https://developer.mozilla.org/favicon.ico | grep -iE 'age|cache|etag'

# 看本机 HTTP 连接状态（6.2 的 ss 继续用）
ss -tanp | grep -E ':80|:443' | head
```

## 20. 踩坑清单

1. **把一次 read 当一条 HTTP 消息**。TCP 是字节流，必须按"找空行切头部 + 按长度读正文"解析，多读的字节留给下一条（第 3 节）。
2. **手写报文用 `\n` 不用 `\r\n`**。严格服务器直接 400，宽容服务器让你误以为没问题，换个环境就炸。
3. **忘了 Host 头**。HTTP/1.1 必带，虚拟主机全靠它路由；缺失或重复都是 400。
4. **Content-Length 按字符数算**。它是字节数，UTF-8 中文一个字 3 字节，strlen 算的是字节没错，但 wchar/字符串长度函数算的是字符，别用错。
5. **同时发 Content-Length 和 Transfer-Encoding**。请求走私高危特征，解析端应拒绝，发送端绝不要这么写。
6. **连接复用前没读完正文**。残留字节被当成下一条消息，整个连接错位。读不完就关连接，别归还连接池。
7. **把 no-cache 理解为不缓存**。它是"存但每次验证"；真不缓存是 no-store，而 no-store 会连带失去 bfcache 等能力，别滥用。
8. **给 HTML 设长 max-age**。URL 不变的主文档长缓存 = 发版后用户拿不到新页面。长缓存只配指纹 URL 的子资源。
9. **依赖 Expires 绝对时间**。客户端时钟不可信，用 max-age。
10. **多机部署用默认 inode 系 ETag**。Apache 默认 ETag 含 inode，同一文件在不同机器 inode 不同，协商缓存跨机永不命中。用内容哈希做 ETag。
11. **拿 touch/重新部署当内容更新**。mtime 变了内容没变，Last-Modified 体系全体误判重传；内容哈希 ETag 免疫。
12. **服务器证书链配不全**。少发中间证书，部分客户端验链失败。用 openssl s_client 看下发链是否完整。
13. **代码里跳过证书校验**。curl -k、SSL_VERIFY_NONE 之类只该出现在临时调试里，上线等于对中间人敞开大门。
14. **还在用 RSA 密钥交换/老套件**。无前向保密，私钥一泄历史流量全裸。TLS 1.3 + ECDHE 是底线。
15. **0-RTT 里发非幂等请求**。0-RTT 数据可被重放，POST 下单可能下两次。只放 GET 类安全请求。
16. **混淆 HTTP Keep-Alive 和 TCP Keepalive**。前者应用层连接复用，后者传输层死连接探测，面试说混直接扣分。

## 21. 面试真题

**1. HTTP/1.0、1.1、2、3 的区别？**

1.0 默认一请求一连接；1.1 默认长连接、加了 Host 头、chunked、更完善的缓存指令，但同一连接上响应必须按序返回，存在 HTTP 层队头阻塞。2 换二进制帧、单连接多流复用、HPACK 头部压缩，解决 HTTP 层队头阻塞但 TCP 层的还在；3 换成 QUIC over UDP，按流独立重传彻底消除队头阻塞，还内置 TLS 1.3 和支持连接迁移。

**2. GET 和 POST 的区别？**

本质是语义：GET 安全且幂等，可缓存可重试可预取；POST 不安全不幂等，用于提交处理。参数位置、长度限制、"几个 TCP 包"都是实现行为不是协议规定，GET 不能带正文也只是语义未定义而非禁令。安全性上明文都不安全，靠 HTTPS 保障。

**3. HTTPS 的工作原理？为什么既用对称又用非对称？**

HTTPS 是 HTTP over TLS，TLS 提供机密性、完整性、身份认证。纯对称有密钥分发难题，纯非对称太慢，所以混合：握手用 ECDHE 非对称手段协商出会话密钥（秘密不上链路），数据传输用对称加密。身份靠 CA 签名的证书链 + 握手签名验证，防中间人。

**4. 什么是前向保密？为什么 TLS 1.3 删掉 RSA 密钥交换？**

前向保密指服务器长期私钥泄露后，历史会话流量依然解不开。ECDHE 每次会话用临时密钥对，用完即销毁，录下来的流量没有密钥材料可解；RSA 密钥交换的预主密钥是用服务器公钥加密传输的，私钥一泄全部历史可解。所以 1.3 只保留 (EC)DHE，顺带把握手从 2-RTT 压到 1-RTT。

**5. 强缓存和协商缓存的流程与区别？**

先判新鲜度：副本 age 小于 max-age 走强缓存，不发请求直接用（200 from cache）；过期走协商缓存，带 If-None-Match/If-Modified-Since 问服务器，没变回 304 无正文续期副本，变了回 200 新正文。区别一句话：强缓存省整个请求零往返，协商缓存省正文一次往返。控制头分别是 Cache-Control/Expires 和 ETag/Last-Modified。

**6. no-cache 和 no-store 的区别？**

no-cache 允许存储但每次复用前必须向服务器验证，配合 ETag 能享受 304；no-store 彻底禁止任何缓存存储。想永远最新用 no-cache 就够，no-store 会失去 bfcache 等浏览器能力，只在真正敏感数据上用；个性化内容防共享用 private。

**7. ETag 和 Last-Modified 谁优先？为什么有了 ETag 还要 Last-Modified？**

同时存在时 If-None-Match 优先，因为 ETag 是内容级指纹更精确。Last-Modified 有秒级精度、mtime 与内容脱钩、多机难一致三个缺陷，但它还有爬虫调度、CMS 展示等生态用途，所以 RFC 建议 200 时两个都给。ETag 要用内容哈希生成，避免 inode 系默认值跨机失效。

**8. 什么是队头阻塞？HTTP/2 和 HTTP/3 分别怎么解决？**

队头阻塞是前面的数据卡住后面的：1.1 响应必须按请求序返回，慢响应堵死后续（HTTP 层）；TCP 丢一个段，内核必须等重传才能上交后续字节，哪怕属于别的流（TCP 层）。HTTP/2 用流 ID 乱序交付解决 HTTP 层，但仍跑在 TCP 上；HTTP/3 的 QUIC 按流独立做丢包恢复，两层都解决。

**9. HTTP 怎么解决粘包？**

TCP 无消息边界，HTTP 用自界定长度：Content-Length 定长读满即止，或 Transfer-Encoding: chunked 每块自带十六进制长度读到 0 块，两者都没有的响应读到关连接（无法复用，应避免）。解析时先找 \r\n\r\n 切头部再按长度收正文，多余字节留给下一条。TE 与 CL 并存是走私风险，必须 TE 优先并关连接。

**10. TLS 1.3 为什么比 1.2 快？0-RTT 有什么风险？**

1.2 客户端要等服务器选定参数后才发 ECDHE 公钥，2-RTT；1.3 精简套件后客户端第一条消息直接带 key_share，1-RTT，证书也加密了。会话恢复时 1.3 支持 0-RTT，第一条消息捎带应用数据，但 0-RTT 可被攻击者录制重放，只能用于幂等请求，下单类 POST 禁用。

**11. Cookie 和 Session 的区别？**

Cookie 是客户端存储与自动携带机制，Session 是服务器端会话状态存储，两者常配合：Cookie 运会话 ID、Session 存数据。Cookie 容量小用户可见可改，Session 数据不出服务器但分布式下要集中存储（Redis）或会话粘滞。Token/JWT 把状态签名后放客户端，服务器无状态易扩展，代价是难主动吊销。

**12. 301、302、307、308 的区别？**

301/302 是永久/临时重定向，历史实现普遍把 POST 改写成 GET 再跳转；307/308 是严格版临时/永久，必须保持原方法和正文。搜索引擎权重转移看永久性（301/308），API 场景要保方法就用 307/308。另外 304 不是重定向，是协商缓存命中让客户端用本地副本。

**13. 从输入 URL 到页面展示，HTTP 层面发生了什么？**

DNS 解析拿 IP → TCP 三次握手 →（HTTPS 再 TLS 握手协商密钥）→ 发 GET → 服务器/CDN 按缓存规则响应（强缓存则前面网络步骤都省了）→ 浏览器解析 HTML 发现子资源，按 HTTP 版本用多连接或多流并发拉取 → 子资源命中指纹长缓存直接本地读。能把缓存命中分支和 TLS 握手插在哪说清楚，比背全流程更加分。

## 22. 参考资料

本章知识点覆盖对照了以下公开资料，正文与示例代码为作者原创重写，未整段复制原文：

- RFC 9112（HTTP/1.1）：报文格式与解析、CRLF 与 Host 硬规则、正文长度判定优先级、TE 覆盖 CL 与请求走私、长连接判定规则与"读完正文才能复用"、管线化按序响应 —— https://www.rfc-editor.org/rfc/rfc9112.html
- MDN《HTTP 缓存》：私有/共享缓存、存活时间与 Age、启发式缓存、max-age 与 Expires、no-cache/no-store/private 语义、ETag 与 If-None-Match 优先、immutable 与缓存破坏、刷新与强制刷新行为 —— https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Guides/Caching
- MDN《HTTP 的发展》：0.9/1.0/1.1 演进、1.1 新特性清单、HTTP/2 二进制分帧与多路复用、HTTP/3 QUIC 按流重传 —— https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Guides/Evolution_of_HTTP
- Cloudflare《TLS 握手期间会发生什么》：握手目标四件事、RSA 与临时 DH 握手步骤对比、TLS 1.3 的 1-RTT 与 0-RTT 会话恢复、密码套件概念 —— https://www.cloudflare.com/zh-cn/learning/ssl/what-happens-in-a-tls-handshake/
- 卡码笔记计算机基础题库：HTTP1.0/1.1/2.0 区别、HTTPS 工作原理、强缓存和协商缓存、Cookie 和 Session、GET 与 POST、状态码、TCP Keepalive 与 HTTP Keep-Alive 等高频考点覆盖对照 —— https://notes.kamacoder.com/base/

## 23. 上一节 | 下一节

- 上一节：[6.2 Socket 编程](../02-socket/README.md)
- 下一节：6.4 网络排障（待写）

> 作者：青松与桑叶。HTTP 的面试题看着散，其实就三条主线：报文怎么切（长度规则、chunked、粘包）、请求怎么省（长连接、多路复用、强缓存协商缓存）、安全怎么保（混合加密、证书链、前向保密）。每条主线都能落到"为什么这么设计"：按序响应催生队头阻塞，mtime 不可靠催生 ETag，RSA 无前向保密催生 ECDHE。能把"设计动机"讲出来的人，面试官从来不担心他只是背过。
