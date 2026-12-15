# Clash Verge Rev 订阅更新后 DNS 覆写不生效？先看运行时配置

订阅刷新后节点突然超时，先确认订阅已更新、内核正在运行，再区分**节点服务器域名解析失败**、**目标网站解析失败**和**路由未走预期策略组**。界面开关和订阅原文只说明部分状态，最终以当前配置和日志为准。

## 先做一次可回退的对照

1. 记录 Clash Verge Rev 和 Mihomo 的版本、当前配置、问题发生时间，以及原来的 DNS 覆写状态。保留原配置，别急着删除订阅或更换整段 DNS。
2. 用同一个节点、同一个可访问的 HTTPS 地址发起请求，在「连接」里核对实际出口，在「日志」里定位同一时间的错误。可复用[本地代理端口的 curl 测试](timeout.md#测本地代理入口)。
3. 只调整一个变量，例如将 DNS 覆写恢复到此前可用的状态，再重新加载配置并发起新连接。保持节点、目标、代理模式和接入网络一致。对照结束后恢复原设置，或者保留已确认可用的配置。

| 看到的现象 | 先查什么 |
| --- | --- |
| 刷新失败，节点列表为空或未变化 | 先处理[订阅更新失败](subscription-update.md)，确认正在使用刷新后的配置。 |
| 日志中的解析错误指向节点服务器域名 | 查看实际生效的 `proxy-server-nameserver` 和 `proxy-server-nameserver-policy`，与订阅原有的 DNS 规则对照。 |
| 节点已连接，日志提示目标网站域名解析失败 | 检查目标域名匹配到的 `nameserver-policy` 和当前解析路径。 |
| DNS 无报错，但连接走了 DIRECT 或非预期出口 | 检查规则命中和策略组，使用同一目标发起新连接复测。 |

## 为什么不能只看 DNS 覆写开关？

Clash Verge Rev v2.5.10 的发布说明记录了一项界面状态修正：订阅 DNS 变更后，实际覆写关闭但开关仍显示开启。另有用户在 v2.5.10 报告了不同的节点域名解析冲突。前者是已发布的界面修复，后者是用户报告，不能据此认为所有 DNS 超时都由同一问题引起。 [v2.5.10 发布说明](https://github.com/clash-verge-rev/clash-verge-rev/releases/tag/v2.5.10) · [上游 Issue #8821](https://github.com/clash-verge-rev/clash-verge-rev/issues/8821)

Mihomo 的 `proxy-server-nameserver` 用于解析代理节点的域名。未配置时，节点解析沿用常规 DNS 配置。单独设置节点域名的 `proxy-server-nameserver-policy` 时，文档要求 `proxy-server-nameserver` 非空。对照时先记录这些字段是否存在及命中范围，避免把某一订阅的解析设置照搬给另一订阅。 [Mihomo DNS 字段说明](https://wiki.metacubex.one/en/config/dns/#proxy-server-nameserver-policy)

整理日志时只分享版本、错误类型与脱敏后的字段。订阅 URL、服务器地址、密码和令牌应遮盖。已经订阅烤肉云、需要重新获取或导入配置的读者，可查看[产品指南的导入步骤](https://github.com/miamia0824/kaorouyun-clash-guide#获取和导入订阅)。

[返回排障索引](../README.md)
