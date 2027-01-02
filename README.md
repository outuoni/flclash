# FlClash 扩展脚本（自用版）

写法参考 [AIsouler/MyClash](https://github.com/AIsouler/MyClash) 新版：`const main` 箭头入口、策略组内显式列节点、smart 测速参数补齐、不写新版核心不支持的键。策略组、分流规则、默认选择不变；规则走自有 stash-rule，图标走自有 mini-icon。两份广告集例外：adrules 走上游 mrs、AdGuardSDNS 走本仓库 adguard.txt（domain 格式），classical 版共 34 万条在 iOS 扩展里超内存会被系统杀（killed / 隧道起不来），换格式后策略不变。

## 选哪份

新版 FlClash（Concord 内核）用前四份，旧版 mihomo 内核用后两份：

1. smart 全量：地区组和自动选择都自动测速
   https://raw.githubusercontent.com/outuoni/flclash/main/smart.js
2. manual 手动：地区组手动选，自动选择自动测速
   https://raw.githubusercontent.com/outuoni/flclash/main/manual.js
3. concord 全量：同 smart，Concord 写法
   https://raw.githubusercontent.com/outuoni/flclash/main/concord.js
4. concord-lite 精简：同 concord，部分服务组默认关
   https://raw.githubusercontent.com/outuoni/flclash/main/concord-lite.js
5. mihomo 全量：旧版内核，地区组 url-test
   https://raw.githubusercontent.com/outuoni/flclash/main/mihomo.js
6. mihomo-lite 精简：同 mihomo，部分服务组默认关
   https://raw.githubusercontent.com/outuoni/flclash/main/mihomo-lite.js

## 怎么导入

1. FlClash → 配置 → 订阅 → 扩展 → 扩展脚本，填上面链接或粘贴脚本全文，保存
2. 回到配置页刷新订阅，再启动
3. 关掉 App 里的 DNS 覆写，脚本里已经写好 DNS，两个一起开会打架
4. 脚本更新后不用重新导入，刷新订阅就会拉新版；没生效就删掉扩展脚本重新填一次链接

## 开关

脚本顶部 OPTIONS、ENABLE 可以改：隐藏地区组、QUIC 拦截、订阅1/2/3 分组、各服务组开关，改完保存再刷新订阅。
