# surge-profile

这是一个“信息分享型”的 Surge 规则/配置模板仓库：为 `iOS` 与 `macOSx` 分别提供 `crypto` 规则集，并在对应的 `surge-profile-empty.ini` 中引用它们。

## 重要说明（不要忽略）
- 该仓库需要保持 `public`。否则 Surge 在拉取规则集时可能找不到对应的 rules（仓库被设为 `private` 后常见会导致拉取失败）。
- `surge-*-empty.ini` 里不会给出你的“上游代理服务器”地址：`[Proxy]` 段落里的 `[...]` 占位符需要你自己补齐/替换；本仓库只负责规则与分流结构。

## 使用方式：按平台导入 Surge Profile（URL 方式）
在 Surge App 里选择“从 URL 导入/安装配置文件”，导入下面任意一个（根据你的设备平台选择）：

### iOS：导入 `surge-iOS-empty.ini`
`https://raw.githubusercontent.com/yxfund/surge-profile/main/surge-iOS-empty.ini`

### macOSx：导入 `surge-macOS-empty.ini`
`https://raw.githubusercontent.com/yxfund/surge-profile/main/surge-macOS-empty.ini`

导入后你需要检查并配置：
- `[Proxy]`：把 `Snell / trojan / Dedicated` 对应的 `[...]` 占位符替换为你自己的代理信息
- `[Proxy Group]`：通常无需改；但如果你删改了节点命名/代理名称，要同步调整组内引用

## 规则集（rulesets）说明
这两份 `surge-profile-empty.ini` 的核心差异主要在两点：
1. **引用的 crypto ruleset 不同**（iOS 用 iOS 列表，macOSx 用 macOSx 列表）
2. **“Dedicated 分流（Claude / Discord 等）”策略不同**（iOS 没有 `PROCESS-NAME` 能力，macOSx 用进程名）

### 共同的 rulesets（两端都基本一致）
两份 profile 的 `[Rule]` 段落都会引用这些 rulesets（映射到不同的策略组）：
- 广告/基础拦截：
  - `AdBlock`：`AdBlock.list`
- 特殊/直连规则：
  - `DIRECT`：`Special.list`
- anti-ip-attribution：
  - `"Anti IP"`：`anti-ip-attribution` 生成的 `surge.list`
- 媒体与常见业务：
  - `YouTube`（YouTube 与 YouTube Music）
  - `Telegram`
  - `AI`（AI Suite）
  - `Douyin`
  - `Speedtest`
- 代理/国内分流：
  - `Proxy`（Provider/Proxy.list）
  - `Domestic`（Provider/Domestic.list 与 Provider/Domestic IPs）
- 兜底与网络：
  - `LAN,DIRECT`
  - `GEOIP,CN,Domestic`
  - `FINAL,Others,dns-failed`

### iOS：rulesets 差异点
1. `Crypto` 规则集引用 iOS 列表：
   - `RULE-SET, https://github.com/yxfund/surge-profile/blob/main/crypto-rules-ios.list, Crypto`
2. `Dedicated`（Claude/Discord 等）不使用 `PROCESS-NAME`，而是改用域名兜底分流：
   - 例如 `anthropic.com / claude.ai / claudeusercontent.com` 走 `Dedicated`
   - `discord.*` 域名也走 `Dedicated`
   - 同时 `x.com` 走 `Dedicated`

### macOSx：rulesets 差异点
1. `Crypto` 规则集引用 macOSx 列表：
   - `RULE-SET, https://github.com/yxfund/surge-profile/blob/main/crypto-rules-macosx.list, Crypto`
2. `Dedicated` 分流优先使用 `PROCESS-NAME`（并要求放在规则最顶部以保证优先级）：
   - `PROCESS-NAME,Claude` -> `Dedicated`
   - `PROCESS-NAME,curl` -> `Dedicated`
   - `PROCESS-NAME,Discord` -> `Dedicated`
3. 对 `Claude/Discord` 等域名也做了兜底（当进程名抓不到时仍能命中）：
   - `anthropic.com / claude.ai / claudeusercontent.com`
   - `discord.*`
   - `x.com`

## surge profile（profile 模板）结构说明
无论是 iOS 还是 macOSx，这两份模板都遵循同样的结构：
- `[General]`：包含日志级别、DNS 劫持/测试等通用参数
- `[Proxy]`：`Direct / Reject / Snell / trojan / Dedicated` 节点声明
  - 其中 `Snell / trojan / Dedicated` 默认以 `[...]` 形式占位，需你自行替换上游地址与参数
- `[Proxy Group]`：把节点组织成 `Proxy / Crypto / YouTube / Domestic ...` 等策略组
- `[Rule]`：按优先级依次匹配 rulesets + 兜底规则

### iOS vs macOSx：`[General]` 的关键差异
- `network-framework`：
  - iOS：`network-framework = true`
  - macOSx：`network-framework = false`
- `wifi-assist`（iOS 专属）：
  - iOS：`wifi-assist = true`（蜂窝网络弱/切换时的节能与可靠性相关逻辑）
  - macOSx：模板里不包含该项（按平台默认行为处理）

如果你希望我把 README 再补充得更“可落地”（比如：列出你导入后应当优先替换哪些具体占位符、以及如何在 Surge 里验证规则命中），告诉我你使用的具体 Surge 版本/偏好（HTTP 还是 SOCKS、是否需要链式 Dedicated 等）。
