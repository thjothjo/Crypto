# Crypto

给 Surge 用的加密货币分流规则（`Crypto.list`）。在上游名单上核对过后增删，不是 [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) 整仓的 fork。

## 这是什么

`Crypto.list` 把常见中心化交易所、链上合约交易前端、钱包、区块浏览器、行情数据站和跨链桥的域名送进你的 Crypto 策略。

规则只有 `DOMAIN`、`DOMAIN-KEYWORD`、`DOMAIN-SUFFIX` 三种。文件头里的 `DOMAIN`、`DOMAIN-KEYWORD`、`DOMAIN-SUFFIX`、`TOTAL` 与生效规则条数一致。以 `#` 开头的行是注释，不会参与匹配。

## 来源

- 上游项目：[blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)
- 原始文件：[rule/Surge/Crypto/Crypto.list](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Surge/Crypto/Crypto.list)（上游文件头 UPDATED 2025-06-06，201 条）
- 作者：blackmatrix7

本仓库只维护这一份 Surge 列表，不跟踪 ios_rule_script 里的其他规则或脚本。

## 在 Surge 里使用

订阅地址（`main` 分支）：

https://raw.githubusercontent.com/thjothjo/Crypto/main/Crypto.list

在配置的 `[Rule]` 段加入。末尾的 `Crypto` 要换成你已经建好的策略或策略组名：

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/thjothjo/Crypto/main/Crypto.list,Crypto

[Proxy Group]
Crypto = select, Proxy, DIRECT
```

`RULE-SET` 的策略名必须已经存在。规则更新后，在 Surge 里对这条规则集重新下载。

## 维护

优先使用注册域名的 `DOMAIN-SUFFIX`。上游原有的 `DOMAIN-KEYWORD`（binance、huobi、metamask、okx）仍然保留，没有再加容易误伤的宽泛关键词。

已经确认停运、证书过期，或域名改成无关网站的条目会注释在文件末尾，不参与匹配。站点还能打开的会保留，包括官方提现页或停运说明页仍在线的交易所。

## English

Maintained Surge rule list for crypto venues, wallets, explorers, data sites, and bridges. It starts from blackmatrix7's [`rule/Surge/Crypto/Crypto.list`](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Surge/Crypto/Crypto.list) (upstream header UPDATED 2025-06-06) and is not a fork of the ios_rule_script monorepo.

Subscribe:

https://raw.githubusercontent.com/thjothjo/Crypto/main/Crypto.list

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/thjothjo/Crypto/main/Crypto.list,Crypto
```

Replace `Crypto` with an existing policy or policy group. Header counts match the active rules. Lines starting with `#` are comments and are not matched.
