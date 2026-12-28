# clash-config

Subconverter 订阅转换模板与规则快照。

## 文件说明

- `MyClash_Region.ini`：subconverter 外部配置（`/sub?...&config=<本文件 raw 链接>`）。
- `base/Clash_Base.yaml`：`clash_rule_base` 基础模板。包含本地 `config.yaml` 中的
  `dns`（`fake-ip` + 国内 DoH/DoT/明文 DNS 列表、`fake-ip-filter`）、`sniffer`
  以及基础端口/模式等设置。subconverter 会把转换出的节点、策略组、规则写入该模板，
  从而解决之前转换结果缺少 DNS 配置导致的 DNS 泄露问题。
- `rules/*.yaml`：从本地 `config.yaml` 的 `rule-providers` 下载/转换得到的规则快照，
  由 `MyClash_Region.ini` 直接引用，不再依赖上游规则地址。

## 规则文件类型

- `clash-domain:`：MetaCubeX geosite YAML（域名后缀/域名）。
- `clash-classic:`：Surge/Clash 经典规则 YAML（`payload:` 列表）；IP 规则统一带
  `no-resolve`，避免规则匹配阶段触发本地 DNS 解析。

## 更新规则

本地 `config.yaml` 的规则更新后，需要重新生成 `rules/` 并同步 `MyClash_Region.ini`
中的 `ruleset=` 行（顺序与本地 `rules` 保持一致）。

## 使用方式

```
/sub?target=clash&insert=true&url=<URLEncode后的订阅链接>&config=https%3A%2F%2Fraw.githubusercontent.com%2Fnagenanrenjj%2Fclash-config%2Fmain%2FMyClash_Region.ini
```
