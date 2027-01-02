# FlClash 扩展脚本（自用版）

规则全部走自有仓库 stash-rule，图标全部走自有仓库 mini-icon。DNS/TUN 覆写默认开，IPv6 默认关（防 WebRTC 泄露）。写法参考 [AIsouler/MyClash](https://github.com/AIsouler/MyClash) 新版：`const main` 箭头入口、策略组内显式列节点、smart 测速参数补齐、不写新版核心不支持的键。策略组、分流规则、默认选择不变。两份广告集例外：adrules 走上游 mrs、AdGuardSDNS 走本仓库 adguard.txt（domain 格式），classical 版共 34 万条在 iOS 扩展里超内存会被系统杀（killed / 隧道起不来），换格式后策略不变。

## 选哪份

| 版本 | 适合 | 链接 |
|---|---|---|
| concord 全量 | SwiftFlClash（Concord 内核），smart 智能选择，37 组 | https://raw.githubusercontent.com/outuoni/flclash/main/concord.js |
| concord 精简 | SwiftFlClash，smart 智能选择，31 组 | https://raw.githubusercontent.com/outuoni/flclash/main/concord-lite.js |
| mihomo 全量 | 普通 mihomo 核心 FlClash，url-test 自动选择，37 组 | https://raw.githubusercontent.com/outuoni/flclash/main/mihomo.js |
| mihomo 精简 | 普通 mihomo 核心，31 组 | https://raw.githubusercontent.com/outuoni/flclash/main/mihomo-lite.js |
| smart 自动版 | 地区组 smart 自动选，地区组和自动选择都自动测速，37 组 | https://raw.githubusercontent.com/outuoni/flclash/main/smart.js |
| manual 手动版 | 地区组手动选，自动选择自动测速，37 组 | https://raw.githubusercontent.com/outuoni/flclash/main/manual.js |

精简版关掉：苹果、微软、Spotify、国外媒体、国内媒体、Paypal。
保留：Muse、Ai、ChatGPT、gemini、谷歌、游戏平台、Tiktok、Telegram、Twitter、Facebook、YouTube、国内直连、GitHub、广告拦截、兜底分流、11 个地区组、低/高倍率/家宽组。

## 导入方法

1. FlClash → 配置 → 订阅 → 扩展 → 扩展脚本，填上面对应版本的远程链接，或粘贴脚本全文，保存
2. 回到配置页刷新订阅，再启动，策略组和规则自动生成
3. 关掉 App 里的 DNS 覆写，脚本里已经写好 DNS，两个一起开会打架
4. 脚本更新后不用重新导入，刷新订阅就会拉新版；没生效就删掉扩展脚本重新填一次链接

## 开关

脚本顶部 `OPTIONS` 改 true/false 生效：

- `隐藏地区组`：默认关。开后 11 个地区组不在策略页显示
- `屏蔽国外QUIC`：默认关。开后国外 UDP 443 拒绝，强制走 TCP
- `过滤低倍率` / `过滤高倍率`：默认关。开后剔掉对应倍率节点
- `覆写DNS_TUN`：默认开。DNS fake-ip、国内/国外 DNS 分流、TUN 开启；IPv6 始终关

策略组开关在脚本顶部 `ENABLE`：改 false 不生成该组，对应规则自动去掉。
