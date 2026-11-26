# surge-rules

公开的规则集，给 Surge 和 Clash（mihomo）远程引用。**这里只放规则文件**，不放配置、节点、账号、密码或证书。

仓库必须保持 `public`：规则集是客户端匿名拉取的，设为私有后会拉取失败。

## 文件

| 文件 | 规则数 | 说明 |
|---|---|---|
| `crypto-rules.list` | 267 | 交易所、钱包、链上服务的域名规则。macOS、iOS、Clash 共用这一份，不再分平台 |
| `surge-original-crypto-list.txt` | 251 | 最初的规则来源，留档对照 |

规则按类别分段：Forum、Exchange、各交易所（Binance / OKX / Huobi / Gate / Mexc / Hyperliquid …）、Analysis、Pool、Metamask、NFT、IPFS、Lightning、Token、Dapp 等。绝大多数是 `DOMAIN-SUFFIX`，少量 `DOMAIN-KEYWORD` 和 `PROCESS-NAME`。

## 引用方法

一定要用 **raw** 地址。`github.com/.../blob/...` 返回的是 HTML 页面，不是规则文本。

### Surge

```
[Rule]
RULE-SET,https://raw.githubusercontent.com/d1trade/surge-rules/main/crypto-rules.list,Crypto
```

`Crypto` 换成你自己的策略组名。这一行要放在通用的代理 / 直连规则集之前，否则同一个域名会先被前面的规则匹配走。

### Clash（mihomo）

列表是 Surge 的文本格式，mihomo 用 `format: text` 可以直接读：

```yaml
rule-providers:
  Crypto:
    type: http
    behavior: classical
    format: text
    url: "https://raw.githubusercontent.com/d1trade/surge-rules/main/crypto-rules.list"
    path: ./rule-providers/Crypto.list
    interval: 86400

rules:
  - RULE-SET,Crypto,Crypto
```

## 注意

- 以前按平台分成的 `crypto-rules-macosx.list` 和 `crypto-rules-ios.list` 已合并为 `crypto-rules.list`，旧文件名不再存在。还在引用旧地址的配置需要改成新地址，否则规则集会拉取失败。
- 列表里的 `PROCESS-NAME,Binance.exe` 这类规则是 Windows 进程名，只在 Windows 上的 Clash 里有意义；Surge iOS 会忽略所有 `PROCESS-NAME` 规则。
- 修改规则后，客户端要等下一次规则集更新才会生效（Surge 可以在「外部资源」里手动更新）。
