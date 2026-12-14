# Clash Verge Rev 与 VLESS 连接故障排查

先确定故障发生在订阅获取、本地代理入口、节点连接还是目标服务，再改变一项设置复测。保存脱敏后的错误摘要、客户端及内核版本、测试时间和网络环境，便于区分偶发超时与持续故障。

![Clash 与 VLESS 排障：检查订阅、验证本地入口、核对实际出口](assets/overview.svg)

## 按症状排查

| 症状 | 先检查 |
| --- | --- |
| 全部节点显示 Timeout | [测试本地代理端口，再检查节点与探测目标](docs/timeout.md) |
| 延迟正常，网页打不开 | [对照实际网站的 HTTP 响应和代理命中记录](docs/timeout.md#网页打不开但节点有延迟) |
| 刷新订阅失败，或节点数为零 | [按账号状态、地址和客户端格式排查](docs/subscription-update.md) |
| 手机和电脑延迟不同 | 统一目标、节点和测试时段，记录客户端版本、Wi-Fi 与有线接入差异。 |
| 晚高峰变慢 | [用相同目标采样首字节时间、失败率和晚高峰波动](docs/latency-testing.md) |

## 首次配置

1. 从项目发布页获取适合系统版本的客户端，确认订阅格式。
2. 从服务账户复制个人订阅链接，在客户端导入并启用配置。避免在截图、日志或工单中公开链接。
3. 选中节点及实际使用的策略组，先用 [本地代理入口测试](docs/timeout.md) 验证路径，再按需要配置系统代理或 TUN。

上游入口：[Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev) · [Hiddify](https://github.com/hiddify/hiddify-app) · [v2rayNG](https://github.com/2dust/v2rayNG) · [sing-box](https://github.com/SagerNet/sing-box)。

如果排查确认需要选择或替换订阅，先用同一目标和时段比较连接成功率，并按设备确认订阅格式。正在评估烤肉云，可查看[注册与套餐核对](https://github.com/miamia0824/kaorouyun-clash-guide#需要开通订阅时)；已有账户可查看[客户端导入步骤](https://github.com/miamia0824/kaorouyun-clash-guide#获取和导入订阅)。