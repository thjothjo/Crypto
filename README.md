# Crypto

给 Surge 用的加密货币分流规则（`Crypto.list`），以及一套从当前配置复刻并优化过的 `surge/` 规则集。

`Crypto.list` 是在上游名单上核对过后增删的，不是 [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) 整仓的 fork。根目录这份文件会继续维护，原有订阅地址不会 404。

## Crypto.list

`Crypto.list` 把常见中心化交易所、链上合约交易前端、钱包、区块浏览器、行情数据站和跨链桥的域名送进你的 Crypto 策略。

规则只有 `DOMAIN`、`DOMAIN-KEYWORD`、`DOMAIN-SUFFIX` 三种。文件头里的计数与生效规则条数一致。以 `#` 开头的行是注释，不会参与匹配。

### 来源

- 上游项目：[blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)
- 原始文件：[rule/Surge/Crypto/Crypto.list](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Surge/Crypto/Crypto.list)（上游文件头 UPDATED 2025-06-06，201 条）
- 作者：blackmatrix7

### 订阅

优先用 jsDelivr（`main` 分支）：

https://cdn.jsdelivr.net/gh/thjothjo/Crypto@main/Crypto.list

备用：

https://raw.githubusercontent.com/thjothjo/Crypto/main/Crypto.list

`surge/Crypto.list` 与根目录内容同步，也可以用：

https://cdn.jsdelivr.net/gh/thjothjo/Crypto@main/surge/Crypto.list

```ini
[Rule]
RULE-SET,https://cdn.jsdelivr.net/gh/thjothjo/Crypto@main/Crypto.list,Crypto

[Proxy Group]
Crypto = select, Proxy, DIRECT
```

`RULE-SET` 的策略名必须已经存在。规则更新后，在 Surge 里对这条规则集重新下载。

## surge/ 规则集

`surge/` 目录复刻了当前 Surge 配置里用到的公开规则集，并做了大陆直连优化：能直连的国内域名不要再走进 Global / Proxy。

这里**没有**机场订阅、节点密码、设备 IP 或 MITM 证书。PayPal 用的是 blackmatrix7 的官方 Surge 列表，不是 Loon 版。

`China.list` 基于 blackmatrix7 的 **ChinaMaxNoIP_All.list**（约 11 万条）。同目录下那个只有几 KB 的 `ChinaMaxNoIP.list` 只是残缺摘要，不能当成完整国内列表用，所以本仓库不提供那份残缺文件。

### 订阅地址（jsDelivr）

格式：`https://cdn.jsdelivr.net/gh/thjothjo/Crypto@main/surge/<File>.list`

| 文件 | 建议策略组 |
| --- | --- |
| `Ads.list` | REJECT |
| `Reject.list` | REJECT |
| `AI.list` | AI |
| `Claude.list` | Claude |
| `Crypto.list` | Crypto |
| `Telegram.list` | Telegram |
| `Twitter.list` / `Facebook.list` / `TikTok.list` | Social |
| `Steam.list` / `Epic.list` | Game |
| `PayPal.list` | PayPal |
| `Emby.list` | Emby |
| `Spotify.list` | Spotify |
| `Bahamut.list` / `Netflix.list` / `PrimeVideo.list` / `HBO.list` | Streaming |
| `Direct.list` | DIRECT |
| `Google.list` | Google |
| `Github.list` | Global |
| `Microsoft.list` | Microsoft |
| `Apple.list` | Apple |
| `China.list` | DIRECT |
| `Proxy.list` | Global |

备用 raw 地址：

`https://raw.githubusercontent.com/thjothjo/Crypto/main/surge/<File>.list`

可直接替换的 `[Rule]` 片段见 [`surge/profile-snippet.conf`](surge/profile-snippet.conf)。把这段贴进配置前，先在 `[Proxy Group]` 里加一个名为 PayPal 的策略组，并确认其他策略组名已存在，同时保留你自己的局域网 / Tailscale / `FINAL` 规则。可直接贴的策略组示例（选项里保留 Global 和旧配置曾用过的 Google）：

```ini
[Proxy Group]
PayPal = select, Global, Google, DIRECT
```

### 推荐顺序（为什么这样排）

1. **Ads / Reject 最先**：广告照样拦截，即使域名也出现在国内列表里。
2. **AI、Claude、Crypto、Telegram、Social、Game、PayPal、流媒体先于 Direct/China**：国际服务继续走自己的策略组。TikTok 国际站（`tiktok.com` 等）仍走 Social；更具体的 AI 主机（例如 `abtestvm-sg.bytedance.com`）仍走 AI；PayPal 的 `.cn` 品牌域仍走独立的 PayPal 组。
3. **Direct.list 放在 Google.list 前面**：`googleapis.cn`、`gstatic.cn` 必须直连。如果 Google 列表先匹配，`DOMAIN-KEYWORD,google` 会把 `googleapis.cn` 吃掉。
4. **China.list 放在 Proxy.list / Global 前面**：这是关键修复。原先若把残缺的 ChinaMax 放在 Proxy / Microsoft / Google 后面，列表里的国内域（含大量 `.cn`）会先被 Proxy 命中，走进全局代理。
5. 片段末尾保留 `GEOIP,CN,DIRECT` 和 `FINAL,Global`，作为 IP 层兜底。

### 做了哪些优化

- 从 Google / Microsoft / Prime Video / Proxy 等代理类列表中撤下应直连的大陆域名，写入 `Direct.list`，并靠 `China.list` 的 `DOMAIN-SUFFIX,cn` 兜底。
- 字节系国内域：`DOMAIN-SUFFIX,bytedance.com`、`douyin.com`、`douyinstatic.com`、`douyinvod.com` 走 DIRECT；**不会**把 `tiktok.com` 改成直连。
- Steam 国内下载 CDN `steamcontent.tnkjmec.com` 改为直连。
- 微软中国云（Azure / Office / 21Vianet 的 `.cn`）、Bing 国内与小冰、Office CDN 改为直连，不再走进 Microsoft 组。
- `China.list` 去掉了容易误伤的规则：`DOMAIN-SUFFIX,ms`（会误伤 `aka.ms`）、`DOMAIN-SUFFIX,in.th`、`DOMAIN-KEYWORD,stripe`、过宽的 `USER-AGENT` / `PROCESS-NAME`（如 `TikTok*`、`Microsoft*`）。`DOMAIN-KEYWORD,weibo` 改成 `DOMAIN-SUFFIX,weibo.com`，避免 `freeweibo.com` 被强制直连。
- 同时出现在 ChinaMax 和 Proxy 里的国际站点（Springer、Wiley、`un.org`、`kwai.com`、原神国际站等）从 `China.list` 撤下，仍留在 `Proxy.list`，继续走代理。

不确定、因而没有改动的条目，写在各文件头的 `NOTE` 里，并在推荐顺序下靠「更具体的列表在前」来消解冲突。

## 维护

优先使用注册域名的 `DOMAIN-SUFFIX`。没有再加容易误伤的宽泛 `DOMAIN-KEYWORD`。

已经确认停运、证书过期，或域名改成无关网站的条目会注释在 `Crypto.list` 末尾，不参与匹配。站点还能打开的会保留，包括官方提现页或停运说明页仍在线的交易所。

## English

Maintained Surge rule list for crypto venues, plus a `surge/` directory of the public rule-sets used by the current profile, cleaned so mainland-China hosts go DIRECT instead of Global.

Root `Crypto.list` stays available at:

https://cdn.jsdelivr.net/gh/thjothjo/Crypto@main/Crypto.list

Fallback: https://raw.githubusercontent.com/thjothjo/Crypto/main/Crypto.list

The `surge/` files are meant to be used as `RULE-SET` sources. Prefer jsDelivr:

https://cdn.jsdelivr.net/gh/thjothjo/Crypto@main/surge/<File>.list

A drop-in `[Rule]` fragment, with the policy-group names above and the rationale for rule order, is in [`surge/profile-snippet.conf`](surge/profile-snippet.conf). PayPal uses the official Surge list (not the Loon edition) and a dedicated `PayPal` policy group; add `PayPal = select, Global, Google, DIRECT` under `[Proxy Group]` before pasting the rules. `China.list` is based on blackmatrix7's full `ChinaMaxNoIP_All.list`, not the short stub named `ChinaMaxNoIP.list`.

```ini
[Rule]
RULE-SET,https://cdn.jsdelivr.net/gh/thjothjo/Crypto@main/Crypto.list,Crypto
```

Replace `Crypto` with an existing policy or policy group. Header counts match the active rules. Lines starting with `#` are comments and are not matched.
