# 第四章 SIP 协议复习梳理

> 资料来源：`4SIP协议2026.pdf` 与 `2026交换原理复习提纲.pdf`  
> 学习方式：按复习提纲知识点拆成模块，先理解，再记忆，再看可能考点。

---

# 模块 1：SIP 的定位与协议栈关系

对应 PDF：第 3-11 页。  
对应复习提纲：SIP 协议栈；SIP 与 UDP、TLS、TCP、SDP 的关系；SDP、RTP、RTCP 的作用。

## 1. 先通俗理解：SIP 是“打电话前后的控制员”

VoIP 是把语音、视频这些业务放到 IP 网络上传输。

但是两个人要真正通话，不是直接一上来就传语音数据，还要先解决几个问题：

1. 我怎么找到你？
2. 你现在能不能接？
3. 我们用什么媒体格式通话？
4. 用音频还是视频？
5. 通话结束时怎么释放？

这些“建立、修改、释放会话”的事情，就是 SIP 做的。

一句话说：

> SIP 不负责搬运语音视频本身，它负责把这场通信“约起来、谈好、结束掉”。

## 2. SIP 的正式定义

SIP 全称是：

> Session Initiation Protocol，会话初始化协议。

它是 IETF 提出的应用层控制协议，主要用于：

1. 建立会话；
2. 修改会话；
3. 释放会话；
4. 配合 SDP 完成媒体协商；
5. 配合 RTP/RTCP 完成实时媒体通信。

## 3. SIP 与其他协议的关系

PDF 第 11 页这张图很关键：

![SIP协议结构](figures/ch04/page-11.png)

可以这样理解：

1. **SIP：会话控制**  
   负责“我要和谁通话、什么时候开始、什么时候结束”。

2. **SDP：媒体协商**  
   负责“我们用什么 IP、端口、编码格式传音视频”。

3. **RTP：媒体传输**  
   负责真正传语音、视频数据。

4. **RTCP：媒体控制反馈**  
   负责统计质量，比如丢包率、时延、抖动等。

5. **UDP/TCP/TLS：承载 SIP 消息**  
   SIP 消息本身可以跑在 UDP、TCP 或 TLS 之上。TLS 主要用于安全传输。

## 4. 容易混淆点

不要把 SIP 和 RTP 混在一起。

| 协议 | 作用 |
|---|---|
| SIP | 控制会话，建立、修改、释放通话 |
| SDP | 描述媒体能力和媒体地址 |
| RTP | 真正传输音频、视频 |
| RTCP | 对 RTP 传输质量进行反馈 |
| UDP/TCP/TLS | 承载 SIP 信令 |

## 5. 本模块核心结论

SIP 是 VoIP/IMS 中的核心信令协议，但它只管“信令控制”，不直接传语音视频。真正传媒体靠 RTP，媒体参数靠 SDP 描述。

## 6. 本模块必记

1. SIP 是应用层信令控制协议。
2. SIP 负责会话的建立、修改和释放。
3. SDP 负责媒体协商。
4. RTP/RTCP 负责媒体传输和质量反馈。
5. SIP 可运行在 UDP、TCP、TLS 之上。

## 7. 本模块可能考点

1. 简述 SIP 与 SDP、RTP/RTCP 的关系。
2. SIP 是否负责传输语音数据？为什么？
3. SIP 协议栈中 UDP、TCP、TLS 的作用是什么？
4. VoIP 中为什么既需要 SIP，又需要 RTP？

## 8. 一句话总结

> SIP 管“通话怎么建立和控制”，SDP 管“媒体怎么谈”，RTP 管“语音视频怎么传”。

---

# 模块 2：SIP 核心组件与功能实体

对应 PDF：第 13-26 页。  
对应复习提纲：用户代理、代理服务器、注册服务器、重定向服务器的功能。

## 1. 先整体理解：SIP 系统里有哪些角色？

SIP 不是只有两台手机直接互相发消息。实际网络中通常有终端，也有服务器帮助完成查找、注册、转发和重定向。

PDF 第 13 页给的是 SIP 系统组成：

![SIP系统组成](figures/ch04/page-13.png)

可以先把 SIP 网络理解成这样：

1. **用户代理 UA**：真正打电话的人或终端。
2. **注册服务器 Registrar**：记录“这个用户现在在哪里”。
3. **代理服务器 Proxy**：帮忙转发 SIP 请求和响应。
4. **重定向服务器 Redirect**：告诉你“你应该去找谁/找哪个地址”。
5. **位置服务器 Location Server**：保存用户地址映射信息，常和注册服务器、代理服务器配合使用。

一句话：

> UA 是用户，Registrar 管登记，Proxy 管转发，Redirect 管指路，Location Server 管地址表。

## 2. 用户代理 UA：真正发起或接收呼叫的一方

PDF 第 14 页：

![SIP用户代理](figures/ch04/page-14.png)

UA，全称 User Agent，用户代理。

它不是单纯指“人”，而是指用户使用的 SIP 终端或软件，比如：

1. SIP 电话；
2. 手机里的 VoIP 客户端；
3. 软电话软件；
4. IMS 终端。

UA 内部又分成两个逻辑角色：

| 角色 | 全称 | 作用 |
|---|---|---|
| UAC | User Agent Client | 发起请求的一方 |
| UAS | User Agent Server | 接收请求并返回响应的一方 |

注意：UAC 和 UAS 是“逻辑角色”，不是固定设备。

同一个终端在一次呼叫中可能是 UAC，在另一次呼叫中可能是 UAS。

例如：

1. A 主动给 B 打电话：A 是 UAC，B 是 UAS。
2. B 回拨 A：B 变成 UAC，A 变成 UAS。

## 3. 注册服务器 Registrar：记录用户当前位置

注册服务器负责接收用户的 `REGISTER` 请求。

通俗理解：

> 用户上线后，要告诉网络：“我是 sip:1001@example.com，我现在在这个 IP 和端口上。”

Registrar 会把这个信息登记下来，通常写入 Location Server。

例如：

| 用户标识 | 当前联系地址 |
|---|---|
| sip:1001@test.com | sip:1001@192.168.1.10:5060 |
| sip:1002@test.com | sip:1002@192.168.1.20:5060 |

所以注册服务器解决的是：

> 我知道这个用户是谁，但我现在要知道他在哪。

## 4. 代理服务器 Proxy Server：帮忙转发 SIP 消息

PDF 第 15 页：

![SIP代理服务器](figures/ch04/page-15.png)

Proxy Server 的核心作用是：

1. 接收 SIP 请求；
2. 查询目标用户或目标域；
3. 将请求继续转发给下一个节点；
4. 把响应再沿路径转发回来。

它类似“中间转发员”。

例如 A 给 B 打电话：

```text
A UA -> A域Proxy -> B域Proxy -> B UA
```

B 返回响应时：

```text
B UA -> B域Proxy -> A域Proxy -> A UA
```

后面讲 `Via` 头字段时会看到，Proxy 转发时会把自己的路径信息加进去，这样响应可以原路返回。

## 5. 重定向服务器 Redirect Server：只告诉地址，不代替转发

PDF 第 16 页：

![SIP重定向服务器](figures/ch04/page-16.png)

Redirect Server 和 Proxy 很容易混。

区别是：

| 服务器 | 是否转发请求 | 核心作用 |
|---|---|---|
| Proxy Server | 转发 | 帮你把请求送过去 |
| Redirect Server | 不转发 | 告诉你应该去哪里找 |

通俗理解：

1. Proxy 像快递员：它帮你把包裹送过去。
2. Redirect 像问路的人：它告诉你地址，但不帮你送。

在 SIP 中，Redirect Server 通常返回一个新的联系地址，主叫侧或代理服务器再根据这个地址重新发送请求。

## 6. SIP 网络布局与交互过程

PDF 第 17 页给了网络布局：

![SIP网络布局](figures/ch04/page-17.png)

PDF 第 18-25 页连续展示了一次跨域呼叫的大致流程，可以简化成：

1. 主叫 UA 发起呼叫请求，先发给自己所在域的代理服务器。
2. 主叫域 Proxy 如果不知道被叫位置，就查询 Redirect Server 或 Location Server。
3. Redirect Server 返回被叫所在域或被叫联系地址。
4. 主叫域 Proxy 把 SIP 邀请消息转发给被叫域 Proxy。
5. 被叫域 Proxy 再把请求发给被叫 UA。
6. 被叫 UA 返回响应。
7. 响应沿代理服务器路径返回主叫 UA。
8. 媒体通道协商好后，双方通过 RTP/RTCP 传输语音或视频。

第 26 页强调一点：

> SIP 信令可以经过代理服务器，但媒体流通常在主被叫之间直接传输。

也就是：

```text
SIP信令：A -> Proxy -> Proxy -> B
媒体流：A <---------- RTP/RTCP ----------> B
```

## 7. 本模块核心结论

SIP 系统不是只有两个终端，而是由 UA 和多种服务器协作完成呼叫控制。

最重要的是分清：

1. **UA**：发起或接收 SIP 请求；
2. **Registrar**：登记用户当前位置；
3. **Proxy**：转发 SIP 消息；
4. **Redirect**：返回新的联系地址，不负责转发；
5. **Location Server**：保存用户位置映射。

## 8. 本模块必记

1. UA 包含 UAC 和 UAS 两种逻辑角色。
2. UAC 发请求，UAS 收请求并返回响应。
3. Registrar 处理 `REGISTER`，保存用户注册信息。
4. Proxy Server 负责转发 SIP 请求和响应。
5. Redirect Server 返回重定向地址，不转发请求。
6. Location Server 保存用户地址映射信息。
7. SIP 信令走代理，媒体流一般用 RTP/RTCP 端到端传输。

## 9. 本模块可能考点

1. 说明 SIP 中 UA、UAC、UAS 的区别。
2. 注册服务器的作用是什么？
3. 代理服务器和重定向服务器有什么区别？
4. SIP 呼叫中为什么需要 Location Server？
5. SIP 信令路径和媒体传输路径是否一定相同？为什么？

## 10. 一句话总结

> SIP 组件分工是：UA 发起/接收，Registrar 登记位置，Proxy 负责转发，Redirect 负责指路，Location Server 保存地址。

---

# 模块 3：SIP 消息类型与基本结构

对应 PDF：第 28-38 页。  
对应复习提纲：SIP 消息基本结构；请求消息 `INVITE`、`ACK`、`OPTIONS`、`BYE`、`CANCEL`、`REGISTER`；响应消息 `1XX`-`6XX`。

## 1. 先通俗理解：SIP 消息就是“打电话过程中的信令话术”

SIP 通话不是只有一句“我要打电话”。它会有一系列消息：

1. 我要呼叫你；
2. 我正在找你；
3. 你可以接；
4. 我确认收到；
5. 通话结束；
6. 用户上线注册；
7. 查询对方能力。

这些控制消息都叫 **SIP 消息**。

SIP 消息分两大类：

| 类型 | 方向 | 作用 |
|---|---|---|
| 请求消息 Request | UAC -> UAS | 主动发起某种操作 |
| 响应消息 Response | UAS -> UAC | 对请求给出处理结果 |

一句话：

> 请求是“我要做什么”，响应是“我处理得怎么样”。

## 2. SIP 呼叫建立的三个阶段

PDF 第 28 页：

![SIP呼叫建立三个阶段](figures/ch04/page-28.png)

SIP 呼叫建立大致可以分成三个阶段：

1. **呼叫准许阶段**  
   用户先注册、认证，网络知道你是谁、在哪里。

2. **呼叫建立阶段**  
   通过 `INVITE`、`100 Trying`、`180 Ringing`、`200 OK`、`ACK` 等消息建立会话。

3. **媒体通信阶段**  
   SIP 信令完成后，真正的语音、视频通过 RTP/RTCP 传输。

所以 SIP 主要参与前两个阶段，媒体阶段主要靠 RTP/RTCP。

## 3. SIP 请求消息：UAC 发给 UAS

PDF 第 29 页列出了常见请求消息：

![SIP请求消息](figures/ch04/page-29.png)

复习提纲要求掌握这 6 个：

| 请求方法 | 作用 | 通俗理解 |
|---|---|---|
| `INVITE` | 发起呼叫，建立会话 | “我想和你通话” |
| `ACK` | 对最终响应进行确认 | “好，我确认收到” |
| `OPTIONS` | 查询对方能力 | “你支持什么功能？” |
| `BYE` | 释放已经建立的会话 | “通话结束” |
| `CANCEL` | 取消尚未完成的请求 | “刚才那个呼叫先别处理了” |
| `REGISTER` | 用户向注册服务器登记位置 | “我上线了，我现在在这里” |

### 容易混淆：BYE 和 CANCEL

| 消息 | 使用时机 |
|---|---|
| `BYE` | 会话已经建立后，用来挂断 |
| `CANCEL` | 会话还没建立成功时，用来取消请求 |

举例：

1. A 打给 B，B 已接通，后来 A 挂断：用 `BYE`。
2. A 打给 B，B 还没接，A 又不想打了：用 `CANCEL`。

## 4. SIP 响应消息：UAS 发回 UAC

PDF 第 30 页：

![SIP响应消息](figures/ch04/page-30.png)

SIP 响应消息按状态码分成 6 类：

| 状态码 | 类型 | 含义 |
|---|---|---|
| `1XX` | 临时响应 | 请求正在处理，请等待 |
| `2XX` | 成功响应 | 请求成功 |
| `3XX` | 重定向 | 需要去其他地址继续找 |
| `4XX` | 客户端错误 | 请求本身有问题 |
| `5XX` | 服务器错误 | 服务器处理失败 |
| `6XX` | 全局失败 | 整体上无法完成请求 |

常见例子：

| 响应 | 含义 |
|---|---|
| `100 Trying` | 正在尝试处理 |
| `180 Ringing` | 被叫正在振铃 |
| `200 OK` | 请求成功 |
| `486 Busy Here` | 被叫忙 |
| `404 Not Found` | 用户不存在或找不到 |
| `603 Decline` | 被叫拒绝 |

一句话记忆：

> 1 等待，2 成功，3 换地方，4 你错了，5 服务器错了，6 全局失败。

## 5. SIP 消息基本结构

PDF 第 32 页是重点：

![SIP消息结构](figures/ch04/page-32.png)

SIP 消息由三部分组成：

```text
起始行
消息头
空行
消息体
```

| 部分 | 作用 |
|---|---|
| 起始行 | 表明这是哪类消息 |
| 消息头 | 描述路由、身份、会话、序号等信息 |
| 消息体 | 可选，常用于携带 SDP |

## 6. 请求消息的起始行

请求消息的第一行叫 **请求行 Request-Line**：

```text
方法 Request-URI SIP/2.0
```

例如：

```text
INVITE sip:1002@test.com SIP/2.0
```

含义是：

1. `INVITE`：我要发起呼叫；
2. `sip:1002@test.com`：目标用户；
3. `SIP/2.0`：协议版本。

## 7. 响应消息的起始行

响应消息的第一行叫 **状态行 Status-Line**：

```text
SIP/2.0 状态码 原因短语
```

例如：

```text
SIP/2.0 200 OK
```

含义是：

1. `SIP/2.0`：协议版本；
2. `200`：成功；
3. `OK`：原因短语。

## 8. 消息头和消息体

SIP 消息头用于说明“这条消息是谁发的、发给谁、属于哪次呼叫、怎么返回”。

常见头字段包括：

1. `Call-ID`
2. `From`
3. `To`
4. `Contact`
5. `Expires`
6. `Via`
7. `CSeq`

这些字段下一模块会重点讲。

消息体是可选的，最常见的是携带 SDP，例如在 `INVITE` 或 `200 OK` 中协商媒体地址、端口和编码。

## 9. 本模块核心结论

SIP 消息分成请求和响应。请求表示“我要做什么”，响应表示“处理结果是什么”。每条 SIP 消息都由起始行、消息头和可选消息体组成。

## 10. 本模块必记

1. SIP 请求消息方向：UAC -> UAS。
2. SIP 响应消息方向：UAS -> UAC。
3. 请求消息重点：`INVITE`、`ACK`、`OPTIONS`、`BYE`、`CANCEL`、`REGISTER`。
4. 响应消息重点：`1XX`、`2XX`、`3XX`、`4XX`、`5XX`、`6XX`。
5. SIP 消息结构：起始行、消息头、消息体。
6. `BYE` 是结束已建立会话，`CANCEL` 是取消未完成请求。
7. 消息体常用于携带 SDP。

## 11. 本模块可能考点

1. SIP 请求消息和响应消息的方向分别是什么？
2. `INVITE`、`ACK`、`BYE`、`CANCEL`、`REGISTER` 分别有什么作用？
3. `BYE` 和 `CANCEL` 有什么区别？
4. SIP 响应码 `1XX`-`6XX` 分别表示什么？
5. SIP 消息由哪几部分组成？
6. 请求行和状态行的格式分别是什么？

## 12. 一句话总结

> SIP 消息就是会话控制的“话术”：请求负责发起动作，响应负责反馈结果，消息结构由起始行、消息头和消息体组成。

---

# 模块 4：SIP 常用头字段与逐跳转发机制

对应 PDF：第 35-48 页。  
对应复习提纲：SIP 常用头字段 `Call-ID`、`From`、`To`、`Contact`、`Expires` 等；结合消息示例理解。

## 1. 先通俗理解：SIP 头字段像“快递单 + 通话档案”

一条 SIP 消息不能只写一句：

```text
INVITE sip:1002@test.com SIP/2.0
```

它还必须说明：

1. 这是谁发的；
2. 发给谁；
3. 属于哪一次通话；
4. 响应应该怎么返回；
5. 这个用户当前联系方式是什么；
6. 这条请求是第几次请求。

这些信息都放在 **SIP 消息头字段** 里。

一句话：

> 起始行说明“我要干什么”，头字段说明“我是谁、找谁、怎么回、属于哪次通话”。

## 2. 常用头字段总表

| 头字段 | 作用 | 通俗理解 |
|---|---|---|
| `Call-ID` | 标识一次呼叫/会话相关消息 | 这通电话的编号 |
| `From` | 请求发起方 | 谁发起的 |
| `To` | 请求目标方 | 发给谁 |
| `Contact` | 当前可直接联系的地址 | 以后可以直接找我这个地址 |
| `Expires` | 有效期 | 这个注册或联系地址多久有效 |
| `Via` | 记录转发路径 | 响应按这条路返回 |
| `CSeq` | 请求序号和方法 | 第几条请求，是什么方法 |

## 3. `Call-ID`：标识一次呼叫

`Call-ID` 可以理解为“一通电话的编号”。

同一次呼叫相关的 SIP 消息通常会带有相同的 `Call-ID`，这样终端和服务器才能知道：

> 这些消息属于同一场通话或同一组会话控制过程。

后面讲 Dialog 时还会补充：真正标识一个 SIP 对话，不只靠 `Call-ID`，还要结合本地 tag 和远端 tag。

## 4. `From` 和 `To`：谁发起，发给谁

`From` 表示请求发起者：

```text
From: A <sip:1001@test.com>;tag=abc
```

`To` 表示请求目标：

```text
To: B <sip:1002@test.com>
```

注意：

1. `From` 里通常会带 `tag`。
2. 初始 `INVITE` 的 `To` 里一开始可能还没有 `tag`。
3. 被叫返回最终响应后，`To` 中会加入 `tag`。
4. `Call-ID + From tag + To tag` 后面会构成 Dialog 的重要标识。

## 5. `Contact`：真正可联系地址

`From` 和 `To` 更像“用户身份”，比如：

```text
sip:1001@test.com
```

但 `Contact` 更像“当前实际地址”，比如：

```text
sip:1001@192.168.1.74:5060
```

通俗说：

> `From/To` 是你的账号名，`Contact` 是你现在实际在线的位置。

在注册和呼叫过程中，`Contact` 很重要，因为后续请求可能要根据它找到真实终端。

## 6. `Expires`：有效期

`Expires` 常见于注册消息中。

例如用户注册时告诉服务器：

> 我的这个联系地址有效 3600 秒。

如果超时不刷新，注册信息就可能失效。

注销时也可能通过 `Expires: 0` 表示：

> 这个联系方式立即失效。

## 7. `CSeq`：请求序号 + 请求方法

`CSeq` 全称是 Command Sequence。

它一般长这样：

```text
CSeq: 1 INVITE
```

它包含两部分：

1. 序号：第几次请求；
2. 方法：这条请求是什么类型。

作用：

1. 区分请求先后；
2. 帮助识别重传；
3. 让响应能对应到具体请求。

## 8. `Via`：最关键的逐跳返回路径

`Via` 是这个模块最重要的字段。

它的作用是：

> 每经过一个代理服务器，就把自己的地址加到 `Via` 头字段中；响应返回时，再按 `Via` 记录原路返回。

可以把 `Via` 理解成“沿途盖章”。

请求经过的路径越多，`Via` 越多。

## 9. 看 PDF 中的消息示例

### 9.1 REGISTER 请求示例

PDF 第 35 页：

![REGISTER请求示例](figures/ch04/page-35.png)

`REGISTER` 里重点看：

1. `Request-URI`：注册服务器域名；
2. `Via`：请求经过的传输路径；
3. `From/To`：注册用户身份；
4. `Call-ID`：本次注册相关消息编号；
5. `CSeq`：请求序号和方法；
6. `Contact`：用户当前实际联系地址；
7. `Expires`：注册有效期。

### 9.2 INVITE 请求示例

PDF 第 36 页：

![INVITE请求示例](figures/ch04/page-36.png)

`INVITE` 里重点看：

1. 起始行是 `INVITE sip:... SIP/2.0`；
2. `Via` 记录转发路径；
3. `From` 表示主叫；
4. `To` 表示被叫；
5. `Call-ID` 标识这次呼叫；
6. `Contact` 表示主叫可联系地址；
7. 消息体里可能携带 SDP，用于媒体协商。

### 9.3 200 OK 响应示例

PDF 第 37 页：

![200OK响应示例](figures/ch04/page-37.png)

响应消息和请求消息的最大区别是：

1. 起始行变成状态行；
2. 例如 `SIP/2.0 200 OK`；
3. 响应会沿着 `Via` 路径返回；
4. `To` 中通常会补上被叫侧的 `tag`。

## 10. `Via` 的逐跳转发过程

PDF 第 40-45 页展示了 `INVITE` 和 `200 OK` 的逐跳过程。

### 第一步：Client A 发 INVITE 给 Server1

PDF 第 40 页：

![ClientA发送INVITE](figures/ch04/page-40.png)

此时 `Via` 中有 Client A 的地址。

### 第二步：Server1 转发 INVITE，并添加自己的 Via

PDF 第 41 页：

![Server1转发INVITE](figures/ch04/page-41.png)

Server1 转发时，会把自己的 `Via` 加进去。

### 第三步：Server2 再转发 INVITE，再添加自己的 Via

PDF 第 42 页：

![Server2转发INVITE](figures/ch04/page-42.png)

此时 `Via` 形成一个栈：

```text
Via: Server2
Via: Server1
Via: ClientA
```

注意规律：

> 后经过的代理，Via 加在更上面。

### 第四步：Client B 返回 200 OK

PDF 第 43 页：

![ClientB返回200OK](figures/ch04/page-43.png)

`200 OK` 响应会带着这些 `Via` 信息返回。

### 第五步：响应逐跳返回，每个代理删除自己的 Via

PDF 第 44-45 页：

![响应逐跳返回](figures/ch04/page-45.png)

响应返回时：

1. Server2 看到最上面的 `Via` 是自己，就删除这一层，然后转发给 Server1；
2. Server1 再删除自己的 `Via`，然后转发给 Client A；
3. 最后 Client A 收到响应。

一句话：

> 请求时逐跳加 Via，响应时逐跳删 Via。

## 11. ACK 的路径

PDF 第 46-48 页展示了 `ACK` 的转发。

![ACK转发](figures/ch04/page-46.png)

`ACK` 是 Client A 对 `200 OK` 的确认。

它本身也是一个 SIP 请求消息，所以也会有自己的起始行、头字段和转发路径。

## 12. 本模块核心结论

SIP 头字段是理解 SIP 消息流程的关键。

尤其是：

1. `Call-ID`：标识一次呼叫；
2. `From/To`：表示主叫和被叫；
3. `Contact`：表示真实可联系地址；
4. `Expires`：表示有效期；
5. `CSeq`：表示请求序号和方法；
6. `Via`：保证响应能按请求路径原路返回。

## 13. 本模块必记

1. `Call-ID` 是呼叫标识。
2. `From` 是请求发起方。
3. `To` 是请求目标方。
4. `Contact` 是当前真实联系地址。
5. `Expires` 是有效期。
6. `CSeq` 是请求序号和方法。
7. `Via` 用于记录转发路径。
8. 请求转发时添加 `Via`，响应返回时删除 `Via`。

## 14. 本模块可能考点

1. `Call-ID` 的作用是什么？
2. `From`、`To`、`Contact` 有什么区别？
3. `Expires` 常用于什么场景？
4. `CSeq` 的作用是什么？
5. `Via` 字段如何保证响应原路返回？
6. 为什么代理服务器转发 SIP 请求时要添加 `Via`？

## 15. 一句话总结

> SIP 头字段就是消息的“身份、路径和会话信息”，其中 `Via` 负责记录转发路径，保证响应能原路返回。

---

# 模块 5：SDP、RTP、RTCP

对应 PDF：第 49-54 页。  
对应复习提纲：SDP 对媒体地址、媒体编码的描述；RTP、RTCP 的功能。

## 1. 先整体理解：SIP 不传语音，SDP/RTP/RTCP 才和媒体有关

SIP 负责控制会话，不负责直接传输语音和视频。

那语音视频到底怎么传？这里要靠三个东西：

| 协议 | 作用 |
|---|---|
| SDP | 描述媒体参数 |
| RTP | 传输实时音频、视频 |
| RTCP | 反馈媒体传输质量 |

通俗理解：

1. SIP：我要和你通话。
2. SDP：我们用什么 IP、端口、编码格式通话。
3. RTP：真正传语音、视频数据。
4. RTCP：统计传得好不好。

一句话：

> SIP 管“约通话”，SDP 管“谈参数”，RTP 管“传内容”，RTCP 管“看质量”。

## 2. SIP 呼叫建立中的媒体协商位置

PDF 第 49 页：

![SIP呼叫建立与媒体协商](figures/ch04/page-49.png)

SIP 呼叫建立中，媒体协商通常发生在 `INVITE` 和 `200 OK` 中。

典型过程：

```text
A -> B: INVITE + A的SDP
B -> A: 200 OK + B的SDP
A -> B: ACK
A <-> B: RTP/RTCP媒体传输
```

也就是说：

1. 主叫在 `INVITE` 中带上自己的媒体能力；
2. 被叫在 `200 OK` 中返回自己接受的媒体参数；
3. 双方协商完成后，开始用 RTP/RTCP 传输媒体。

## 3. SDP 是什么？

SDP 全称：

> Session Description Protocol，会话描述协议。

它不是传输协议，而是“描述格式”。

它描述的是：

1. 媒体类型：音频、视频；
2. 媒体地址：IP 地址；
3. 媒体端口：用哪个端口收发；
4. 传输协议：如 RTP/AVP；
5. 编码格式：如 PCMU、H.264、H.265；
6. 会话名称、时间等信息。

一句话：

> SDP 不负责传媒体，它只告诉对方“我这边媒体怎么收、怎么发”。

## 4. SDP 协议结构

PDF 第 50 页：

![SDP协议结构](figures/ch04/page-50.png)

SDP 是按行描述的，每一行一般是：

```text
字段名=字段值
```

常见字段如下：

| 字段 | 含义 | 通俗理解 |
|---|---|---|
| `v=` | 协议版本 | SDP 版本 |
| `o=` | 会话所有者 | 谁创建了这个会话 |
| `s=` | 会话名称 | 这次会话叫什么 |
| `c=` | 连接信息 | 媒体 IP 地址 |
| `t=` | 时间信息 | 会话时间 |
| `m=` | 媒体描述 | 媒体类型、端口、协议、格式 |
| `a=` | 属性 | 编码、方向等补充信息 |

最重要的是：

1. `c=`：媒体地址；
2. `m=`：媒体类型、端口和编码；
3. `a=`：编码格式的具体说明。

## 5. SDP 示例怎么看？

PDF 第 51 页：

![SDP示例](figures/ch04/page-51.png)

假设看到类似：

```text
c=IN IP4 192.168.1.74
m=audio 4000 RTP/AVP 0 8 96
a=rtpmap:0 PCMU/8000
a=rtpmap:8 PCMA/8000
```

可以这样读：

1. `c=IN IP4 192.168.1.74`  
   媒体流发到 `192.168.1.74`。

2. `m=audio 4000 RTP/AVP 0 8 96`  
   这是音频流，端口是 `4000`，用 RTP，支持 0、8、96 这些载荷类型。

3. `a=rtpmap:0 PCMU/8000`  
   载荷类型 0 对应 PCMU 编码，采样率 8000Hz。

所以考试如果问：

> SDP 如何描述媒体地址和媒体编码？

可以答：

> 通过 `c=` 描述媒体连接地址，通过 `m=` 描述媒体类型、端口、传输协议和载荷类型，通过 `a=rtpmap` 描述载荷类型对应的具体编码。

## 6. RTP：真正传输媒体流

PDF 第 53 页：

![RTP协议](figures/ch04/page-53.png)

RTP 全称：

> Real-time Transport Protocol，实时传输协议。

它负责在 IP 网络上传输实时音频和视频。

RTP 的特点：

1. 面向实时媒体；
2. 常运行在 UDP 之上；
3. 每个 RTP 包里有序号；
4. 每个 RTP 包里有时间戳；
5. 可以标识媒体载荷类型；
6. 便于接收端进行排序、同步和播放。

通俗理解：

> RTP 就是真正搬运语音、视频数据的协议。

注意：RTP 本身不保证可靠传输，不像 TCP 那样丢了就重传。因为实时语音视频更怕延迟，少量丢包通常比长时间等待更能接受。

## 7. RTCP：媒体质量反馈

PDF 第 54 页：

![RTCP协议](figures/ch04/page-54.png)

RTCP 全称：

> Real-time Transport Control Protocol，实时传输控制协议。

它和 RTP 配套使用。

RTP 负责传媒体，RTCP 负责反馈质量，比如：

1. 丢包率；
2. 时延；
3. 抖动；
4. 接收统计；
5. 发送者/接收者报告；
6. 会话参与者信息。

通俗理解：

> RTP 是送货，RTCP 是质检报告。

## 8. SDP、RTP、RTCP 的关系

可以这样记：

```text
SIP消息中携带SDP
SDP协商媒体参数
RTP按协商结果传输媒体
RTCP反馈传输质量
```

更完整一点：

```text
SIP: 建立会话
SDP: 描述媒体
RTP: 传输媒体
RTCP: 控制反馈
```

## 9. 容易混淆点

### 9.1 SDP 会不会传输媒体？

不会。SDP 只是描述媒体参数，不传音频视频。

### 9.2 RTP 会不会建立呼叫？

不会。RTP 只传媒体流，不负责呼叫建立。

### 9.3 RTCP 会不会代替 RTP？

不会。RTCP 是控制和反馈，不能代替 RTP 传输主要媒体数据。

### 9.4 SIP 和 SDP 是什么关系？

SDP 通常作为 SIP 消息体出现，例如放在 `INVITE` 或 `200 OK` 中。

## 10. 本模块核心结论

一次 SIP 多媒体通信中：

1. SIP 建立、修改、释放会话；
2. SDP 描述媒体地址、端口和编码；
3. RTP 传输真实音频、视频；
4. RTCP 反馈媒体传输质量。

## 11. 本模块必记

1. SDP 是会话描述协议，不负责传媒体。
2. SDP 用 `c=` 描述媒体地址。
3. SDP 用 `m=` 描述媒体类型、端口、协议和载荷类型。
4. SDP 用 `a=rtpmap` 描述具体编码。
5. RTP 负责实时音视频传输。
6. RTCP 负责传输质量控制和反馈。
7. SIP 消息中可以携带 SDP。
8. RTP/RTCP 通常在媒体协商完成后工作。

## 12. 本模块可能考点

1. SDP 的作用是什么？
2. SDP 如何描述媒体地址和媒体编码？
3. RTP 的功能是什么？
4. RTCP 的功能是什么？
5. SIP、SDP、RTP、RTCP 之间是什么关系？
6. 为什么 RTP 一般不强调可靠重传？

## 13. 一句话总结

> SIP 负责建立会话，SDP 负责说明媒体怎么传，RTP 负责真正传媒体，RTCP 负责反馈媒体质量。

---

# 模块 6：SIP 典型消息流程

对应 PDF：第 56-69 页。  
对应复习提纲：SIP 消息流程；正常通话、对方忙、音频增加视频、视频编码切换，结合实验理解。

## 1. 先整体理解：这一模块考“消息顺序”

前面学的是：

1. SIP 有哪些消息；
2. SIP 消息长什么样；
3. 每个字段有什么作用；
4. SDP/RTP/RTCP 怎么配合。

这一模块要把它们串起来，看完整流程。

PDF 第 56 页列出了这一组流程：

![SIP消息流程举例](figures/ch04/page-56.png)

重点掌握：

1. 注册流程；
2. 注销流程；
3. 基本呼叫建立；
4. 正常释放；
5. 被叫忙；
6. 被叫无应答；
7. 音频通话中增加视频；
8. 视频编码切换。

一句话：

> 这一模块不是背单个消息，而是背消息出现的先后顺序。

## 2. 注册流程 REGISTER

PDF 第 57 页：

![注册流程](figures/ch04/page-57.png)

注册流程的目的：

> UA 告诉注册服务器：我是谁，我现在在哪里。

典型流程可以理解为：

```text
UA -> Registrar: REGISTER
Registrar -> UA: 401 Unauthorized
UA -> Registrar: REGISTER + 认证信息
Registrar -> UA: 200 OK
```

为什么会有 `401 Unauthorized`？

不是单纯失败，而是服务器要求终端进行认证。服务器下发认证挑战，终端再带着认证信息重新注册。

注册成功后，服务器记录：

```text
用户AOR -> 当前Contact地址
```

例如：

```text
sip:1001@test.com -> sip:1001@192.168.1.74:5060
```

## 3. 注销流程

PDF 第 58 页：

![注销流程](figures/ch04/page-58.png)

注销仍然使用 `REGISTER`，不是单独发一个 `UNREGISTER`。

关键点：

```text
Expires: 0
```

表示：

> 这个注册联系地址立即失效。

所以注销流程本质是：

```text
UA -> Registrar: REGISTER, Expires: 0
Registrar -> UA: 200 OK
```

## 4. 基本呼叫建立过程

PDF 第 59 页：

![基本呼叫建立过程](figures/ch04/page-59.png)

典型呼叫建立流程：

```text
A -> Proxy: INVITE
Proxy -> B: INVITE
B -> Proxy: 100 Trying
Proxy -> A: 100 Trying
B -> Proxy: 180 Ringing
Proxy -> A: 180 Ringing
B -> Proxy: 200 OK
Proxy -> A: 200 OK
A -> Proxy: ACK
Proxy -> B: ACK
A <-> B: RTP/RTCP
```

每个关键消息的含义：

| 消息 | 作用 |
|---|---|
| `INVITE` | 发起呼叫，通常携带主叫 SDP |
| `100 Trying` | 正在处理，避免主叫超时 |
| `180 Ringing` | 被叫振铃 |
| `200 OK` | 被叫同意接听，通常携带被叫 SDP |
| `ACK` | 主叫确认收到 `200 OK` |
| `RTP/RTCP` | 开始传输媒体 |

一句话：

> 正常呼叫建立就是 `INVITE -> 100 -> 180 -> 200 -> ACK -> RTP`。

## 5. 正常呼叫释放

PDF 第 60 页：

![正常呼叫释放](figures/ch04/page-60.png)

通话已经建立后，一方挂机，用 `BYE`。

流程：

```text
A -> B: BYE
B -> A: 200 OK
```

注意：

1. `BYE` 用于释放已经建立的会话；
2. `BYE` 需要 `200 OK` 响应；
3. `BYE` 之后 RTP/RTCP 媒体流停止。

和 `CANCEL` 的区别再次强调：

| 消息 | 场景 |
|---|---|
| `BYE` | 已经接通后挂断 |
| `CANCEL` | 还没接通时取消呼叫 |

## 6. 被叫忙流程

PDF 第 61 页：

![被叫忙呼叫释放](figures/ch04/page-61.png)

被叫忙时，流程大致是：

```text
A -> B: INVITE
B -> A: 100 Trying
B -> A: 486 Busy Here
A -> B: ACK
```

其中：

| 消息 | 含义 |
|---|---|
| `486 Busy Here` | 被叫忙 |
| `ACK` | 对非 2XX 最终响应进行确认 |

注意：

> 被叫忙不是用 BYE，因为通话还没建立。

## 7. 被叫无应答流程

PDF 第 62-63 页：

![被叫无应答流程](figures/ch04/page-62.png)

无应答常见有两种情况：

1. 主叫侧等不下去了，主动取消；
2. 系统等待超时后释放。

典型会看到 `CANCEL`：

```text
A -> B: INVITE
B -> A: 100 Trying
B -> A: 180 Ringing
A -> B: CANCEL
B -> A: 200 OK
B -> A: 487 Request Terminated
A -> B: ACK
```

这里有两个响应要分清：

| 响应 | 对应什么 |
|---|---|
| `200 OK` | 对 `CANCEL` 的成功响应 |
| `487 Request Terminated` | 原来的 `INVITE` 被终止 |

一句话：

> `CANCEL` 取消的是之前还没完成的 `INVITE`。

## 8. Re-INVITE：音频通话中增加视频

PDF 第 64 页：

![ReINVITE增加视频](figures/ch04/page-64.png)

场景：

> A 和 B 已经建立音频通话，现在想增加视频。

这时不会重新建立一场全新的通话，而是在已有会话中发送 `Re-INVITE`。

流程大致是：

```text
已建立音频通话
A -> B: Re-INVITE + 视频SDP
B -> A: 100 Trying
B -> A: 200 OK + 确认视频SDP
A -> B: ACK
A <-> B: 音频 + 视频 RTP/RTCP
```

关键点：

1. `Re-INVITE` 本质还是 `INVITE`；
2. 但它发生在已有会话中；
3. 它常用于修改媒体参数；
4. 例如增加视频、改变媒体地址、改变媒体能力。

## 9. UPDATE：视频编码切换

PDF 第 67 页：

![UPDATE视频编码切换](figures/ch04/page-67.png)

场景：

> 当前视频使用 H.264，现在想切换成 H.265。

可以使用 `UPDATE` 携带新的 SDP。

流程大致是：

```text
当前 H.264 视频通信
A -> B: UPDATE + H.265 SDP
B -> A: 200 OK + 确认 H.265
双方切换到 H.265
```

PDF 第 68-69 页还给了具体 `UPDATE` 和 `200 OK` 示例。

![UPDATE示例](figures/ch04/page-68.png)

重点理解：

1. `UPDATE` 可以用于会话参数更新；
2. 这里用于视频编码从 H.264 切到 H.265；
3. 新的媒体能力仍然通过 SDP 表达；
4. 收到 `200 OK` 后，双方按新参数通信。

## 10. 本模块核心结论

SIP 流程题的核心不是死记全部字段，而是抓住“场景对应消息序列”。

| 场景 | 核心消息 |
|---|---|
| 注册 | `REGISTER -> 200 OK`，可能先有 `401 Unauthorized` |
| 注销 | `REGISTER` + `Expires: 0` |
| 正常呼叫 | `INVITE -> 100 -> 180 -> 200 -> ACK -> RTP` |
| 正常释放 | `BYE -> 200 OK` |
| 被叫忙 | `INVITE -> 486 Busy Here -> ACK` |
| 无应答取消 | `INVITE -> 180 -> CANCEL -> 200 OK -> 487 -> ACK` |
| 增加视频 | `Re-INVITE + 视频SDP -> 200 OK -> ACK` |
| 编码切换 | `UPDATE + 新SDP -> 200 OK` |

## 11. 本模块必记

1. 注册用 `REGISTER`。
2. 注销不是 `UNREGISTER`，而是 `REGISTER + Expires: 0`。
3. 正常呼叫建立核心序列：`INVITE -> 100 Trying -> 180 Ringing -> 200 OK -> ACK`。
4. 通话建立后释放用 `BYE`。
5. 未接通前取消用 `CANCEL`。
6. 被叫忙常见响应是 `486 Busy Here`。
7. `Re-INVITE` 用于已有会话中的媒体修改。
8. `UPDATE` 可用于更新会话参数，如视频编码切换。
9. 增加视频、切换编码，本质都要通过 SDP 表达新媒体能力。

## 12. 本模块可能考点

1. 画出 SIP 正常呼叫建立流程。
2. 画出 SIP 正常呼叫释放流程。
3. 被叫忙时返回什么响应？
4. `BYE` 和 `CANCEL` 的区别是什么？
5. 注销为什么仍然使用 `REGISTER`？
6. 音频通话中增加视频为什么使用 `Re-INVITE`？
7. 视频编码从 H.264 切换到 H.265 时，`UPDATE` 携带什么信息？
8. `CANCEL` 后为什么还会出现 `487 Request Terminated`？

## 13. 一句话总结

> SIP 流程题要抓“场景到消息序列”的映射：接通用 `INVITE-200-ACK`，挂断用 `BYE`，未接通取消用 `CANCEL`，媒体修改用 `Re-INVITE` 或 `UPDATE`。

---

# 模块 7：SDL 规范描述语言与状态机基础

对应 PDF：第 70-73 页。  
对应复习提纲：SDL 规范描述语言、状态机、代码示例。

## 1. 先通俗理解：SDL 是“画协议行为流程图”的规范语言

SIP 协议不是只有固定流程，它还要处理很多情况：

1. 收到请求；
2. 收到响应；
3. 定时器超时；
4. 传输错误；
5. 重发消息；
6. 状态切换；
7. 通知上层业务。

如果只用文字描述，很容易乱。

所以可以用一种标准化图形语言来描述：

> 当前处于什么状态，收到什么事件，执行什么动作，然后进入什么新状态。

这就是 SDL 要解决的问题。

一句话：

> SDL 是用规范图形描述系统行为和状态变化的语言。

## 2. SDL 是什么？

PDF 第 71 页：

![SDL定义](figures/ch04/page-71.png)

SDL 全称：

> Specification and Description Language，规范描述语言。

它是 ITU-T Z.100 标准中的一种规范化语言，常用于描述通信系统、协议系统和事件驱动系统。

它适合描述 SIP 这种协议，因为 SIP 本质上就是：

```text
状态 + 事件 + 动作 + 状态转移
```

例如：

```text
当前状态：Calling
收到事件：200 OK
执行动作：停止定时器，通知上层，进入 Terminated
```

## 3. 状态机的四个核心要素

理解 SDL 前，先理解状态机。

一个状态机至少包括四个东西：

| 要素 | 含义 | SIP 中的例子 |
|---|---|---|
| 状态 State | 当前处于哪个阶段 | Init、Calling、Proceeding |
| 输入 Input/Event | 收到什么事件 | 收到 1XX、收到 200 OK、Timer 超时 |
| 动作 Action/Output | 执行什么操作 | 发送 INVITE、发送 ACK、通知 TU |
| 下一状态 Next State | 转移到哪个状态 | Calling、Completed、Terminated |

一句话：

> 状态机就是“在某个状态下，遇到某个事件，做某些动作，然后去下一个状态”。

## 4. SDL 常用图形符号

PDF 第 72 页：

![SDL图形符号](figures/ch04/page-72.png)

常见符号可以这样记：

| 符号类型 | 作用 |
|---|---|
| 状态 | 表示当前系统所处阶段 |
| 输入 | 表示收到某个事件或消息 |
| 输出 | 表示发送某个消息或结果 |
| 判断 | 表示根据条件选择不同分支 |
| 任务/动作 | 表示执行内部操作 |
| 连接 | 表示流程跳转或连接 |

不用死背图形长相，但要理解：

> SDL 图不是普通流程图，它重点描述“状态驱动的事件处理”。

## 5. 为什么 SIP 适合用状态机描述？

因为 SIP 协议里大量行为都依赖“当前状态”。

例如同样收到 `200 OK`，在不同状态下含义可能不同。

再比如：

1. 初始状态收到 `INVITE` 请求：发送出去，进入 Calling。
2. Calling 状态收到 `1XX`：说明对方正在处理，进入 Proceeding。
3. Calling 状态收到 `2XX`：呼叫成功，通知上层。
4. Calling 状态收到 `3XX-6XX`：呼叫失败，需要发送 ACK。
5. Calling 状态 Timer B 超时：说明请求失败。

所以 SIP 不能只背“收到什么消息做什么”，还要看：

> 当前处于哪个状态。

## 6. ICT Init 状态例子

PDF 第 73 页：

![ICT Init状态事件处理](figures/ch04/page-73.png)

这个例子是 **ICT Init state** 下的事件处理。

ICT 是：

> Invite Client Transaction，INVITE 客户端事务。

先不用急着完全掌握 ICT，下一模块会重点讲。这里先看 SDL 的表达方式。

这个图表达的是：

```text
状态：Init
事件：从 TU 收到 Invite Request
动作：
1. 设置 Timer A
2. 设置 Timer B
3. 发送 INVITE
下一状态：Calling
```

可以翻译成状态机表：

| 当前状态 | 输入事件 | 执行动作 | 下一状态 |
|---|---|---|---|
| Init | Invite Req From TU | 设置 Timer A/B，发送 INVITE | Calling |

其中 TU 可以先理解为：

> Transaction User，上层事务使用者，也就是调用事务层的上层 SIP 逻辑。

## 7. SDL 和代码之间的关系

SDL 图可以转成代码逻辑。

例如刚才的 Init 状态可以写成伪代码：

```c
if (state == INIT && event == INVITE_REQ_FROM_TU) {
    set_timer_A();
    set_timer_B();
    send_INVITE();
    state = CALLING;
}
```

所以 SDL 的价值是：

1. 先用图形把协议逻辑说清楚；
2. 再根据图形实现代码；
3. 避免不同状态下事件处理混乱。

## 8. 本模块核心结论

SDL 是一种规范化图形语言，适合描述 SIP 这类事件驱动协议。

SIP 状态机的基本套路是：

```text
当前状态 + 输入事件 -> 执行动作 + 下一状态
```

## 9. 本模块必记

1. SDL 全称是 Specification and Description Language。
2. SDL 是 ITU-T Z.100 标准中的规范描述语言。
3. SDL 常用于描述通信协议和状态机。
4. 状态机核心是状态、事件、动作、下一状态。
5. SIP 事务适合用状态机描述。
6. ICT Init 状态收到 Invite Req 后，会设置定时器、发送 INVITE、进入 Calling。
7. SDL 图可以转换成代码中的状态机逻辑。

## 10. 本模块可能考点

1. SDL 是什么？
2. 为什么 SIP 协议适合用状态机描述？
3. 状态机包含哪些核心要素？
4. SDL 图中的状态、输入、输出、判断分别表示什么？
5. ICT Init 状态收到 Invite Req 后执行什么动作？
6. 如何把 SDL 状态机理解成代码逻辑？

## 11. 一句话总结

> SDL 就是把协议行为写成“状态 + 事件 + 动作 + 下一状态”的规范图形语言，特别适合描述 SIP 事务状态机。

---

# 模块 8：SIP 对话与事务状态机

对应 PDF：第 75-87 页。  
对应复习提纲：SIP 的对话 Dialog；事务 Transaction；重点掌握 ICT，了解 IST、NICT、NIST。

## 1. 先通俗理解：Dialog 是“一整通电话”，Transaction 是“一次请求-响应”

这一模块最容易混的是两个词：

| 概念 | 通俗理解 |
|---|---|
| Dialog | 一整段会话关系，比如一通电话 |
| Transaction | 一次请求到最终响应的处理过程 |

举例：

```text
A 打给 B
```

这整个通话关系叫 **Dialog**。

但里面会有多个事务：

1. `INVITE -> 200 OK`：一个事务；
2. `ACK`：特殊确认消息；
3. `BYE -> 200 OK`：又一个事务；
4. 如果中途 `Re-INVITE` 修改媒体，又是一个事务。

一句话：

> Dialog 比 Transaction 大；一个 Dialog 里可以包含多个 Transaction。

## 2. SIP 对话 Dialog

PDF 第 75 页：

![SIP对话与事务](figures/ch04/page-75.png)

Dialog 表示两个 UA 之间建立起来的一段 SIP 会话关系。

复习提纲要求记住 Dialog 的标识：

```text
Call-ID value + local tag + remote tag
```

也就是三元组：

| 字段 | 含义 |
|---|---|
| `Call-ID` | 呼叫编号 |
| `local tag` | 本端 tag |
| `remote tag` | 对端 tag |

注意：

> 只靠 `Call-ID` 不足以完整标识 Dialog，还要加上本地 tag 和远端 tag。

可以这样理解：

```text
Call-ID：这是哪一通电话
local tag：我这边是谁
remote tag：对面是谁
```

## 3. SIP 事务 Transaction

PDF 第 76 页：

![SIP事务](figures/ch04/page-76.png)

Transaction 的定义：

> 从 UAC 发出请求，到 UAS 回送最终响应，称为一个事务。

这里“最终响应”指的是：

```text
2XX、3XX、4XX、5XX、6XX
```

`1XX` 是临时响应，不结束事务。

举例：

```text
INVITE -> 100 Trying -> 180 Ringing -> 200 OK
```

这里：

1. `100 Trying` 是临时响应；
2. `180 Ringing` 是临时响应；
3. `200 OK` 是最终响应；
4. 到 `200 OK` 才算事务走到最终响应。

## 4. 四类 SIP 事务

RFC3261 中定义了四类事务，PDF 第 76 页也列出来了：

| 缩写 | 全称 | 通俗理解 |
|---|---|---|
| ICT | Invite Client Transaction | 发起 INVITE 的客户端事务 |
| IST | Invite Server Transaction | 接收 INVITE 的服务端事务 |
| NICT | Non-Invite Client Transaction | 发起非 INVITE 请求的客户端事务 |
| NIST | Non-Invite Server Transaction | 接收非 INVITE 请求的服务端事务 |

复习提纲要求：

1. **掌握 ICT**；
2. **了解 IST、NICT、NIST**。

所以重点放在 ICT。

## 5. ICT 是什么？

PDF 第 77 页：

![ICT状态机](figures/ch04/page-77.png)

ICT 是：

> INVITE 客户端事务。

它对应的是：

```text
UAC 发送 INVITE 请求，并等待各种响应
```

比如 A 给 B 打电话，A 这一侧处理 `INVITE` 的事务，就是 ICT。

ICT 要处理很多情况：

1. INVITE 发出去后没回应，要不要重发；
2. 收到 `1XX` 临时响应怎么办；
3. 收到 `2XX` 成功响应怎么办；
4. 收到 `3XX-6XX` 失败响应怎么办；
5. 定时器超时怎么办；
6. 传输层错误怎么办。

## 6. ICT 的核心状态

ICT 可以先记这几个核心状态：

| 状态 | 含义 |
|---|---|
| Init | 初始状态，还没真正发出 INVITE |
| Calling | 已发送 INVITE，等待响应 |
| Proceeding | 收到 1XX 临时响应，继续等待最终响应 |
| Completed | 收到 3XX-6XX 失败最终响应，已发送 ACK |
| Terminated | 事务结束 |

一句话：

> ICT 从 Init 开始，发出 INVITE 后进入 Calling，收到临时响应进入 Proceeding，收到最终响应后结束或进入 Completed。

## 7. Init 状态：收到上层 INVITE 请求

PDF 第 78 页：

![ICT Init状态](figures/ch04/page-78.png)

Init 状态下：

```text
事件：Invite Req From TU
动作：
1. 设置 Timer A
2. 设置 Timer B
3. 发送 INVITE
下一状态：Calling
```

也就是：

```text
Init + 上层要求发INVITE -> 发出INVITE -> Calling
```

其中：

| 定时器 | 作用 |
|---|---|
| Timer A | 控制 INVITE 重传 |
| Timer B | 控制 INVITE 总体超时 |

## 8. Calling 状态：等待响应

PDF 第 79 页：

![ICT Calling状态](figures/ch04/page-79.png)

Calling 状态下常见分支：

| 事件 | 动作 | 下一步 |
|---|---|---|
| Timer A 超时 | 重发 INVITE，Timer A 加倍 | 继续 Calling |
| Timer B 超时 | 通知超时 | Terminated |
| 传输错误 | 通知传输错误 | Terminated |
| 收到 `1XX` | 通知上层，停止重传 | Proceeding |
| 收到 `2XX` | 通知上层成功 | Terminated |
| 收到 `3XX-6XX` | 发送 ACK，启动 Timer D | Completed |

重点理解：

1. `1XX` 只是临时响应，不结束事务；
2. `2XX` 表示 INVITE 成功；
3. `3XX-6XX` 表示 INVITE 未成功，需要发送 ACK 确认失败响应；
4. Timer A 负责重传 INVITE；
5. Timer B 负责总超时。

## 9. Completed 状态：等待清理

如果 ICT 收到 `3XX-6XX`，会发送 `ACK`，然后进入 Completed。

为什么不直接结束？

因为网络中可能有失败响应的重传。如果再次收到同样的 `3XX-6XX`，ICT 还要能再次发送 ACK。

最后 Timer D 超时后，进入 Terminated。

可以这样记：

```text
3XX-6XX -> ACK -> Completed -> Timer D -> Terminated
```

## 10. ICT 代码实现思路

PDF 第 80-83 页给了代码示例：

![ICT代码示例](figures/ch04/page-80.png)

代码本质就是：

```c
switch (current_state) {
    case STATE_INIT:
        if (event == INVITE_REQ_FROM_TU) {
            set_timer_A();
            set_timer_B();
            send_INVITE();
            current_state = STATE_CALLING;
        }
        break;

    case STATE_CALLING:
        if (event == TIMER_A_TIMEOUT) {
            retransmit_INVITE();
        } else if (event == RCV_1XX) {
            current_state = STATE_PROCEEDING;
        } else if (event == RCV_2XX) {
            current_state = STATE_TERMINATED;
        } else if (event == RCV_3XX_6XX) {
            send_ACK();
            current_state = STATE_COMPLETED;
        }
        break;
}
```

所以代码题不用怕，本质还是：

> 当前状态 + 事件 -> 动作 + 下一状态。

## 11. IST、NICT、NIST 简要了解

PDF 第 84-86 页：

![IST状态机](figures/ch04/page-84.png)

![NICT状态机](figures/ch04/page-85.png)

![NIST状态机](figures/ch04/page-86.png)

这三类提纲只要求了解：

| 类型 | 处理对象 | 角色 |
|---|---|---|
| IST | 收到 INVITE 的服务端 | 被叫侧/服务器侧处理 INVITE |
| NICT | 发出非 INVITE 请求的客户端 | 如发 REGISTER、BYE、OPTIONS |
| NIST | 收到非 INVITE 请求的服务端 | 如接收 REGISTER、BYE、OPTIONS |

区别核心在两点：

1. 是不是 `INVITE`；
2. 是客户端事务还是服务端事务。

## 12. Dialog 和 Transaction 的关系

PDF 第 87 页：

![SIP事务关系](figures/ch04/page-87.png)

关系可以这样理解：

```text
一个 Dialog
  包含多个 Transaction
```

例如一次完整通话：

```text
INVITE事务：建立会话
Re-INVITE事务：修改媒体
UPDATE事务：更新参数
BYE事务：释放会话
```

所以：

| 概念 | 生命周期 |
|---|---|
| Transaction | 较短，一次请求到最终响应 |
| Dialog | 较长，贯穿一次会话关系 |

## 13. 本模块核心结论

1. Dialog 是一段完整会话关系。
2. Dialog 由 `Call-ID + local tag + remote tag` 标识。
3. Transaction 是一次请求到最终响应的过程。
4. `1XX` 是临时响应，不结束事务。
5. `2XX-6XX` 是最终响应。
6. 四类事务：ICT、IST、NICT、NIST。
7. ICT 是重点：发出 INVITE 后根据响应和定时器进行状态转移。

## 14. 本模块必记

1. Dialog 标识三元组：`Call-ID value + local tag + remote tag`。
2. Transaction：从 UAC 发出请求，到 UAS 回送最终响应。
3. `1XX` 是临时响应。
4. `2XX-6XX` 是最终响应。
5. ICT 是 INVITE 客户端事务。
6. IST 是 INVITE 服务端事务。
7. NICT 是非 INVITE 客户端事务。
8. NIST 是非 INVITE 服务端事务。
9. ICT 中 Timer A 管重传，Timer B 管超时。
10. ICT 收到 `3XX-6XX` 要发送 ACK，并进入 Completed。

## 15. 本模块可能考点

1. Dialog 由哪三个字段标识？
2. Transaction 的定义是什么？
3. Dialog 和 Transaction 有什么区别？
4. `1XX` 响应是否结束事务？
5. 四类 SIP 事务分别是什么？
6. ICT 的含义是什么？
7. ICT 中 Timer A 和 Timer B 分别有什么作用？
8. ICT 收到 `1XX`、`2XX`、`3XX-6XX` 分别如何处理？
9. 为什么 ICT 收到 `3XX-6XX` 后要发送 ACK？
10. 如何把 ICT 状态机转成代码逻辑？

## 16. 一句话总结

> Dialog 是一整段会话，Transaction 是一次请求到最终响应；ICT 重点掌握“发 INVITE 后根据响应、定时器和错误进行状态转移”。

---

# 本章收束

第四章 SIP 信令的主线可以压缩成一句话：

> SIP 负责会话控制，SDP 描述媒体，RTP/RTCP 传输和反馈媒体；SIP 消息通过请求、响应、头字段、流程和事务状态机共同完成一次通信。

复习时建议按这条线回忆：

```text
协议定位 -> 功能实体 -> 消息结构 -> 头字段 -> SDP/RTP/RTCP -> 消息流程 -> SDL -> Dialog/Transaction
```
