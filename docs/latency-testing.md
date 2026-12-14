# Clash Verge Rev 节点测速：首字节时间、失败率和晚高峰

固定访问目标、客户端版本、接入网络与实际出口，逐一切换候选节点。面板测速反映探测请求，真实业务还需要自己的目标。

## 小请求采样

在客户端设置查看实际混合端口，下例以 7897 为例。测试前核对连接日志的策略组和节点，避免请求命中直连。用一个你可正常访问的固定 HTTPS URL。每轮保持 URL、超时阈值和采样次数一致。

```bash
PORT=7897
URL=https://example.com/
for run in 1 2 3 4 5 6 7 8 9 10; do
  printf 'sample=%s ' "$run"
  curl -q --noproxy '' --proxy "http://127.0.0.1:${PORT}"     --connect-timeout 5 --max-time 12 --silent --show-error     --output /dev/null     --write-out 'HTTP=%{http_code} ttfb_s=%{time_starttransfer} total_s=%{time_total}
'     "$URL"
  printf 'curl_exit=%s
' "$?"
  sleep 1
done
```

把 curl 退出码为 0 且 HTTP 状态符合预期的样本计为成功。报告成功样本首字节时间中位数和失败次数／总次数，另记超时、证书错误和非预期 HTTP 状态。HTTP 首字节时间包含连接与服务响应阶段，不能直接当作节点往返延迟。

| 日期与时段 | 网络／客户端 | 实际节点 | 目标及预期状态 | 成功／总数 | 成功样本首字节中位数 | 失败类别 |
| --- | --- | --- | --- | --- | --- | --- |
| 待填 | 待填 | 待填 | 待填 | 待填 | 待填 | 待填 |

## 晚高峰与实际业务

白天和晚高峰至少各做一轮。轮换节点顺序，减少某条线路总在同一分钟采样的偏差。视频或下载场景另用同一合法资源观察缓冲和持续吞吐，避免用小页面估计整段播放效果。

[返回故障排查索引](../README.md) · [混合端口说明](https://wiki.metacubex.one/en/config/inbound/port/) · [curl 输出字段](https://curl.se/docs/manpage.html#--write-out)。
