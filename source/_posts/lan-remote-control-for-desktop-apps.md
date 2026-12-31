---
title: "给桌面应用做局域网手机远控：relay、配对与防火墙"
author: "学姐大人"
date: 2026-11-19
categories:
  - "开发工具"
tags:
  - "remote-control"
  - "websocket"
  - "electron"
  - "lan"
  - "security"
---

桌面应用原本只有云端远控：手机扫码，经厂商 relay 连回桌面。一旦本地分支屏蔽了官方账号，这条路就断了。可行的替代是**在桌面进程里内置一个局域网 relay**，让手机浏览器直接连过来。

看起来是「起个 HTTP 服务」，实际做下来，难点在协议边界、配对语义和「不要替用户改防火墙」这三件事。

<!-- more -->

## 一、先摸清云端远控的架构

不要一上来就写 relay，先读现有实现：

- 手机页面通过 relay 挂到桌面**已存在的 Window Host** 上；手机只负责收发界面消息；
- 桌面侧启动链路：生成一次性内部票据（绑定 `windowId + workspaceKey + remoteSessionId`）→ 读账号 JWT（没有就停在 `auth-required`，不注册、不建连、不显示二维码）→ `POST /api/v1/remote/device` 换 `device_sid` → 每次连接前申请一次性 `role=device` token（60 秒、用后作废）→ 连 `ws2?token&mid` 并发 `auth_init`；
- 二维码只包含 `/remote/v4?app_version=&sid=&mid=&name=`，**不含 JWT、token、hash**；
- 手机侧选可 bridge 的 workspace 后发 `workspace-bridge-open`，桌面校验 `workspaceKey`、`remoteSessionId` 已连接、远程身份与 Host 绑定一致，目标必须在该窗口已打开，然后建 `MessagePort` attachment。

这套设计里有两个可以直接复用的原则：**票据一次性、身份与窗口绑定**。自建 relay 不需要照抄云端协议，但这两条要保留。

## 二、本地 relay：三个端点就够

桌面进程内起一个 HTTP + WS 服务：

- `GET /` 或固定路径 → 返回打包进应用的手机页面（静态资源）；
- `POST /api/v1/remote/device` → 设备注册，返回 `device_sid`；
- `GET /ws` → WebSocket，`auth_init` 后进入 `pair` / `data` 状态机。

监听 `0.0.0.0` 一次覆盖所有网卡（Wi-Fi + ZeroTier 虚拟网卡），来源只接受 RFC1918、`100.64/10` 与 loopback。固定端口（这次用 `47821`）比动态端口好排查，但要在设置页显示当前可用地址。

手机页面用 `vite build --base=/remote/v4/` 构建、同源托管，避免跨域与「页面里写死别的 relay 地址」的问题。构建产物直接打进桌面包，随应用版本走。

## 三、传输层：分片与流控不能省

WebSocket 单帧有大小限制，而任务输出可能很大。协议里要显式定义：

- 单逻辑消息最多 16 MiB / 64 片，单物理帧（含外层 JSON）≤ 1 MiB；
- 每片带 `messageSeq / fragmentIndex / fragmentCount / CRC32`，接收端按序号重组并校验；
- `rpc-frame-ack` 用累积 ACK；
- 1 MiB / 256 KiB 高低水位做流控，重放上限 32 MiB / 45 秒；手机端 buffer 超 500 ops 或 1 MiB 就清空转 resync。

这些数字不是拍脑袋：没有分片，大消息会直接断连；没有累积 ACK，重连后无法判断从哪里续。

## 四、配对语义：一次性 vs 可替换

第一版把配对码做成「用后即焚」，结果验收「第二台手机替换第一台」直接失败——回看二维码时码已经失效。

正确的语义取决于产品形态：

- 如果一台桌面只允许一台手机，配对码应该在**远控生命周期内可重复使用**，停止远控时统一撤销；
- 如果要做「替换设备」，再加一个「刷新二维码」动作：生成新的随机 6 位码，同时断开已配对手机，旧码立即失效。

错误提示也要区分：码错了是「配对码无效」，远控停了是「配对已失效，请重新扫码」，地址变了是「地址不可用」。用户看到的文案决定他下一步做什么。

## 五、防火墙：提示，不要代改

这是这次最容易做错的地方。

一开始在启动时调 `firewall-cmd --state` 做检测，结果在 Fedora 45 上**每次启动都弹管理员密码**——firewalld 2.5.2 把这个查询归到 `org.fedoraproject.FirewallD1.config`，默认策略是 `auth_admin_keep`。用户每次开应用都要输密码，体验直接崩。

最终做法是**删掉全部防火墙探测**：

- 设置页与对话框里给出按平台的手动命令（`firewall-cmd --add-port=47821/tcp`、`ufw allow 47821/tcp`）；
- 连接失败时提示「检查防火墙是否放行该端口」，而不是尝试自己改；
- 不申请提权、不写系统配置。

理由很简单：改防火墙是用户的系统级决策，应用没有资格静默代劳；而一次查询就可能触发提权弹窗，代价比收益大。

**另一个真实教训：端口迁移后防火墙规则没跟着改。** 远控端口从 `47821` 改到 `47825` 后，应用已监听 `0.0.0.0:47825`、本机访问正常，但手机连不上——`firewalld` 的 `work` 区域只放行了旧端口。**改端口是个连带动作**：`firewall-cmd --permanent --add-port=47825/tcp && firewall-cmd --reload` 再删掉旧端口；而 `trusted` 区域（如 ZeroTier 网段）`target: ACCEPT` 默认全放行，无需单独加。这条坑的隐蔽在于「本机通」会让人误判服务没问题，实际卡在上游的防火墙上。

## 六、验证：同源、零外部请求

本地静态托管的验证要看到「真的什么都没发出去」：

- 手机页面加载后，Chrome DevTools 里 62 个请求全部命中本机地址，零外部请求、零 404；
- 未登录状态下没有发出任何 `/api/v1/remote/*` 或云端 relay 请求——证明登录门禁在 token/设备请求之前；
- 指定 ZeroTier 地址后，二维码与手机连接都走该网卡；
- 关闭远控时 relay 撤销、已配对连接断开。

还要补一条：`verify:pre-push` 通过不代表测试真的跑了。这次门禁里 `test:engineering:affected` 因「选中全量」被脚本主动跳过，得单独补跑 relay 与设置分区的 16 个用例。

## 七、移动端浏览器：非安全上下文没有 `crypto.randomUUID()`

远控手机端通过 `http://192.168.x.x:47825` 这种局域网地址访问，属于**非安全上下文**（HTTP + 局域网 IP 不在浏览器的安全来源白名单里），`crypto.randomUUID()`、`crypto.subtle` 等都不可用。一个基于 UUID 的「草稿会话 ID」「请求信封 ID」如果直接调 `crypto.randomUUID()`，桌面好好的、手机上一创建会话就抛错，界面只显示「草稿会话创建失败，请重试」，主机端压根收不到请求。**解法是统一走带降级实现的 `createUuid()`**（`crypto.randomUUID` 不存在时用 `Math.random`／计数器兜底），把所有前端可达路径的裸调用换掉。

同理，手机远控缺 TPS 这类「实时速率」显示，通常是**遥测链路只给桌面端装配了 supervisor、远程可重放连接又被门禁挡掉**。补法是新增一条**只读、只带状态／chunk 长度／完成指标、不带正文**的信号（`generationRateSignal`），由 Host 直接下发，UI 在移动端只订阅这条信号，而不是把整套桌面遥测搬过去。

## 八、本地 relay 的 Host / Origin 与角色分离

**`Access-Control-Allow-Origin: *` 加不校验 Host，就是给 DNS rebinding 留门。** 桌面应用在 `127.0.0.1:47825` 起的本地 relay，HTTP 请求不检查 `Host`、WS 不校验 `Origin`、`OPTIONS` 返回通配 CORS、`readBody` 还先于鉴权无限累加 chunk——恶意网页可以读 `/api/v1/remote/token`、暴力配对，甚至打满内存。修法：强校验 `Host` 为本机 IPv4 字面量或 `localhost`+端口、带 `Origin` 的请求与 WS 必须同源、`POST /api/v1/remote/*` 强制 `Content-Type: application/json`、`readBody` 设 64KiB 上限且只在路由匹配后才读。

**角色 token 不能互相冒充。** 手机配对码/手机 token 能当桌面 `device` 用还会踢掉桌面——`deviceSessionToken` 与 `terminalSessionTokens` 要严格分离，`pairCode` 只允许 `role === "terminal"`；比较用 `timingSafeEqual`；`refreshPairing()` 轮换码时不要清掉未过期的 `pairFailures` 封锁（否则可借刷新绕过限流）。

**`close()` 在 Keep-Alive 下会挂死。** WS/HTTP 服务器关闭时要清定时器、`terminate()` 所有连接并 `server.closeAllConnections?.()`；启动要真正按需（本地模式不要顺手 `startNotifications()`），状态查询失败要清缓存的 promise 否则毒化后续调用。

**手机走 `http://` 局域网地址没有 `crypto.subtle`。** 除了 `crypto.randomUUID` 之外，`crypto.subtle.digest` 同样不可用——附件校验要内置纯 JS SHA-256 降级，`navigator.clipboard` 也要可选链兜底。


## 总结

给桌面应用做局域网远控，核心是三件事：

- **协议边界**：分片、CRC、累积 ACK、流控，缺一个都会在大消息或弱网下暴露；
- **配对语义**：一次性还是可替换，取决于产品，不取决于实现方便；
- **系统边界**：防火墙、提权、系统配置属于用户，应用只给提示，不代改。

最后一句：**先读现有远控的架构，再决定自建哪一层**。这次能两天做完，是因为云端协议的「一次性票据 + 身份绑定窗口」可以直接复用，而不是从零设计一套。
