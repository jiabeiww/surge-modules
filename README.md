# Surge Modules（自维护）

jiabeiww 自维护的 Surge 远程模块，后续更新直接改这里，Surge 里刷新模块即可。

## 淘宝去广告（自维护·低延迟）

远程链接（Surge → 模块 → 安装新模块 → 从 URL 安装）：

```
https://raw.githubusercontent.com/jiabeiww/surge-modules/main/Taobao.sgmodule
```

- 基于原作者杏九 [xingjiu29/Taobao](https://github.com/xingjiu29/Taobao) 2026-12-29 版。
- 改动：删除 acs / guide-acs / trade-acs / waimai-guide / poplayer 的非 HTTPS 与 QUIC `REJECT` 规则，以及阿里 IP 段的 QUIC/非 HTTPS `REJECT` 规则，共 11 条。原规则迫使淘宝回退 HTTPS 以便 MITM 净化，但实测连接挂 20–44 秒重试、页面卡好几秒。
- 保留：全部去广告脚本、Map Local、Header Rewrite、MITM 主机名、广告域名拦截（tanx/adash 等）。
- 代价：淘宝走自有协议/QUIC 时，部分净化脚本可能不触发，广告可能回来一部分。装上后停用旧的「淘宝去广告」模块再测速度和广告，不要两个同时开。
- 参数：重装后模块参数恢复默认（tab_hide_shangou=false 保留闪购，其余隐藏），有自定义的照旧模块改回。
