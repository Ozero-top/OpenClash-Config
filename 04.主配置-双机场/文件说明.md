# profile-gateway-dual.yaml 配置说明

> OpenClash 双机场网关版 · v0.1.2
> 文件位置：`04.主配置-双机场/profile-gateway-dual.yaml`

## 1. 架构总览

双机场分层架构：**下载机场**承载大流量业务（视频/下载/社交），**AI 机场**承载 AI 服务（ChatGPT/Claude 等），通过两个网关组（下载节点 / AI节点）统一出口，业务组只需选网关、不直接面对节点。

```
订阅节点 → 区域节点组(手动/自动) → 所有-*手动/自动 → 网关组(下载节点/AI节点) → 34个业务组 → 81条分流规则
```

| 层 | 组名 | 类型 | 作用 |
|---|---|---|---|
| 网关 | 下载节点 / AI节点 | select | 业务统一出口，切换机场只动这里 |
| 全量 | 所有-下载手动/自动、所有-AI手动/自动 | select / url-test | 对应机场全部节点 |
| 区域 | 香港/台湾/日本/新加坡/美国 × 下载/AI × 手动/自动（20 组） | select / url-test | 按地区筛选，自动组按延迟选最低 |

## 2. 订阅配置

两个 proxy-provider，均 `interval: 86400`（每日更新）、健康检查 300s、`proxy: 直连`（冷启动不依赖代理）：

| 订阅 | 用途 | 默认承载业务 |
|---|---|---|
| 首用订阅 | 下载机场 | 流媒体、社交、开发、Google、兜底 |
| AI订阅 | AI 机场 | ChatGPT/Claude/Gemini/Copilot 等 8 个 AI 组 |

`exclude-filter` 过滤节点名中的广告/说明性文字（流量、到期、官网等），防止污染节点列表。

## 3. 业务组默认出口（34 组）

| 默认出口 | 业务组 |
|---|---|
| AI节点 | ChatGPT、Gemini、Copilot、Perplexity、Claude、Meta AI、Grok、Groq |
| 下载节点 | GitHub、Reddit、Telegram、WhatsApp、Facebook、YouTube、TikTok、Netflix、HBO、Disney、Amazon、Popcorn、Spotify、Crypto、Google、Test、国外、其他 |
| 直连（首位） | BiliBili、Nvidia、Steam、Games、Apple、Microsoft、国内 |
| 拒绝优先 | Block（首位直连，规则集决定拒绝） |

每组候选固定为 `[主网关, 副网关, 直连, 拒绝]`，切换灵活。

## 4. DNS 防泄露设计（核心）

### 4.1 四层 DNS 分工

| 层 | 配置 | 用途 |
|---|---|---|
| default-nameserver | `223.5.5.5` / `119.29.29.29`（明文 UDP） | 仅用于解析 DoH 服务器自身域名，必须纯 IP 可直连 |
| proxy-server-nameserver | 阿里 DoH ×2 | 解析代理节点域名，走国内直连避免死锁 |
| nameserver（兜底） | `https://1.1.1.1/dns-query` / `https://1.0.0.1/dns-query` | 未收录域名的最终解析，**必须境外**，否则暴露境内位置 |
| nameserver-policy | 按域名归属分流（见下） | 防泄露核心 |

### 4.2 nameserver-policy 匹配顺序（首次命中生效）

1. `geosite:geolocation-!cn` → 境外 DoH（1.1.1.1/1.0.0.1）
2. `geosite:cn,private` → 阿里 DoH（223.5.5.5/223.6.6.6）
3. `+.cn` → 阿里 DoH（geosite 未收录的 .cn 兜底）

> **顺序不可调换**：若 `geosite:cn` 在前，未命中它的境外域名会提前落进国内 DoH。

### 4.3 为什么 nameserver 不能用国内 DoH

browserleaks 等测试站用**随机未收录子域**探测。这些域名不命中任何 nameserver-policy 条目 → 落到 nameserver 兜底。若兜底是国内 DoH，递归出口在境内，测试方据此判定 DNS 泄露。境外 DoH（DoH 加密）下 ISP 只能看到到 1.1.1.1:443 的 TLS 流量，看不到查询内容。

> 注意：1.1.1.1:443 在部分网络被阻断时，需改为通过代理解析（fake-ip 模式下境外域名由代理节点远端解析，不依赖本地境外 DoH 直连）——参见备选配置的国内 DoH 方案。

### 4.4 fake-ip-filter（blacklist 模式）

列出的域名返回真实 IP 而非 fake-ip：局域网（.lan/.local）、`geosite:cn`（国内站点直连需要真实 IP 供绕过）、苹果/微信/支付宝/银行/12306 等国内关键服务。

## 5. TUN 与端口

- TUN 启用，`stack: gvisor`，`auto-route + auto-redirect + strict-route`，`dns-hijack` 劫持 TCP/UDP 53
- 端口：7890(HTTP) / 7891(SOCKS) / 7892(redir) / 7893(mixed) / 7895(tproxy)
- `external-controller: 0.0.0.0:9090`，secret `123456`（**部署后应修改**）

## 6. 分流规则（81 条）执行顺序

1. **Test / Block** 规则集（自定义测试/屏蔽）
2. **代理优先**：browserleaks、WebRTC/STUN（stun.l.google.com 等被 Private 集误判为直连，必须前置代理）、Proxy 规则集 → 国外
3. **国内直连优先**：5 个银行域名 + Bank-CN + Private(no-resolve) + Direct + China 域名/IP → 国内
4. **业务规则集**：AI → 开发/社交 → Apple（含 apple-relay 等 11 条补充域名）→ Microsoft → 加密货币 → 流媒体 → 游戏 → Google → Nvidia → Globe → 国外
5. **MATCH → 其他**

> 代理优先段必须在国内直连段之前：否则 CN 集可能把代理域名误判为直连，暴露真实 IP。

## 7. 测速与流量控制

- 组级 `url` 测速已全部移除；仅由 proxy-provider 的 `health-check`（300s）统一测速，避免组级 + provider 级重复测速浪费流量
- 下载机场 url-test：`tolerance: 20`；AI 机场：`tolerance: 30`（AI 对延迟容忍更高，减少节点抖动切换）

## 8. 使用前必改

| 项 | 位置 | 说明 |
|---|---|---|
| 订阅地址 | `proxy-providers` 两个 `url` | 替换 `"机场订阅地址"` 占位符 |
| 面板密钥 | `secret` | 默认 `123456`，暴露 9090 端口前必改 |
| 区域 filter | 8.10–8.14 各组 `filter` | 按你的机场节点命名习惯调整正则关键词 |
| OpenClash 覆写设置 | LuCI → 覆写设置 → DNS 设置 | 确认未填国内明文 DNS，否则启动时会覆盖本文件的 nameserver，造成泄露 |

## 9. 故障排查

| 症状 | 检查点 |
|---|---|
| 订阅拉不到 | 看内核日志 proxy-provider 报错；确认订阅域名未被 DNS 污染 |
| browserleaks 显示国内 DNS | LuCI 覆写设置里是否填了国内 DNS 覆盖了本配置 |
| 某地区组为空 | 该机场节点命名不含 filter 关键词，调整正则 |
| 国内网站慢 | 确认 fake-ip-filter 的 `geosite:cn` 生效、China 规则集已下载 |
