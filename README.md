# OpenClash-Config

自用的 OpenClash（Mihomo / Meta 内核）配置与插件参数合集。分流规则由
[Ozero-top/rulehub](https://github.com/Ozero-top/rulehub) 每 24 小时自动构建，
配置直接引用其 raw 地址，无需手动维护规则文件。

> 想快速生成属于自己的 YAML？→ [Clash(yaml) 规则文件一键生成器](https://github.com/Ozero-top/OpenClash-Online-YAML-Generator)

## 目录结构

| 目录 | 文件 | 说明 |
|---|---|---|
| `01.插件参数-UCI/` | `X86架构/openclash`、`ARM64架构/openclash`、`使用说明.md` | OpenClash 插件 UCI 参数，对应路由器 `/etc/config/openclash`，决定插件**怎么启动、加载哪份 YAML** |
| `02.备选-单订阅/` | `profile-single-sub.yaml`、`profile-single-sub-lite.yaml` | 单机场订阅版。完整版含区域/自动分组；lite 版无中间代理组，业务组直接平铺订阅节点 + 直连/拒绝，适合节点少的机场 |
| `03.备选-双订阅合并/` | `profile-dual-merged.yaml` | 两个机场的节点合并进同一策略组 |
| `04.主配置-双机场/` | `profile-gateway-dual.yaml`、`README.md` | 主用配置，下载与 AI 各走一个机场；UCI 中 `config_path` 默认指向它 |
| `05.zashboard界面美化/` | `zashboard.json`、`zashboard-fluent.json`、`README.md` | Zashboard 面板设置快照，导入即用 |
| `06.Smart/` | `profile-gateway-dual-Smart.yaml`、`openclash`、`README.md` | Smart 内核版：结构与主配置相同，配套 UCI 启用 Smart 内核并把 url-test 组运行时转换为 Smart 智能选点 |

两份 `openclash` 除了默认 `config_path` 指向的配置文件名外，参数完全一致。
`06.Smart/openclash` 为 Smart 内核专用（`core_type=Smart`、`smart_enable=1`、`auto_smart_switch=1`），与其余 UCI 不通用。
各 YAML 可互换使用，切换时改 `config_path` 或替换同名文件即可。

## 配置特性

- **内核**：Mihomo（Meta），运行模式 `fake-ip-tun`，TUN 栈 `mixed`，DNS 端口 `7874`，Fake-IP 段 `198.18.0.1/16`
- **规则集**：49 / 52 个 `rule-providers`，全部指向 rulehub，统一 `format: text`，不依赖 `.mrs` 内核能力
- **AI 工具链**：ChatGPT、Claude、Gemini、Copilot、Perplexity、Grok、Groq、Meta AI
- **日常与社群**：GitHub、Telegram（域名 + IP）、X/Twitter、Reddit、WhatsApp、Facebook、Amazon
- **影音流媒体**：YouTube（域名 + IP）、Netflix（域名 + IP）、Disney、HBO、Spotify、TikTok、BiliBili、Crunchyroll、Popcorn
- **游戏平台**：Steam、Epic、EA、Blizzard、UBI、PlayStation、Nintendo、Nvidia
- **币圈**：OKX、Bybit、Binance
- **国内直连**：银行 / 支付 / 政务域名强制直连，`China`、`China-IP` 兜底，避免 App 风控误连海外
- **非 CN 兜底**：`Globe` 规则集承接其余海外域名
- **广告拦截**：`Block` 规则集统一处理广告与追踪域名
- **DNS**：自定义 DNS 的上游为境外 DoH（`8.8.8.8` / `1.1.1.1`），国内域名由 YAML 内 `nameserver-policy` 的 `geosite:cn` 走国内 DoH；不追加 WAN DNS；Fake-IP 过滤配合直连规则降低误判
- **规则自动更新**：rulehub 每日 03:00 UTC 构建，上游无变化时不产生空提交

## 快速部署

### 1. 替换插件参数（可选）

先把现有配置备份为 `/etc/config/openclash.bak`，再按设备架构覆盖：

```bash
# X86 软路由
curl -fL -o /etc/config/openclash \
  "https://raw.githubusercontent.com/Ozero-top/OpenClash-Config/main/01.%E6%8F%92%E4%BB%B6%E5%8F%82%E6%95%B0-UCI/X86%E6%9E%B6%E6%9E%84/openclash" && reload_config

# ARM64（MTK / 高通 IPQ / N1 盒子 / 树莓派 / 香橙派等）
curl -fL -o /etc/config/openclash \
  "https://raw.githubusercontent.com/Ozero-top/OpenClash-Config/main/01.%E6%8F%92%E4%BB%B6%E5%8F%82%E6%95%B0-UCI/ARM64%E6%9E%B6%E6%9E%84/openclash" && reload_config
```

国内网络可在 raw 地址前加 `https://gh.llkk.cc/`，需要同时重启服务时在末尾追加：

```bash
&& /etc/init.d/openclash restart
```

也可直接通过文件管理器或 SSH 上传，详见
[01.插件参数-UCI/使用说明.md](01.插件参数-UCI/使用说明.md)。

### 2. 放入 YAML 配置

把 `04.主配置-双机场/profile-gateway-dual.yaml` 上传到路由器：

```
/etc/openclash/config/profile-gateway-dual.yaml
```

UCI 中对应：

```
option config_path '/etc/openclash/config/profile-gateway-dual.yaml'
```

若改用 `02` / `03` 的配置，修改 `config_path` 或替换同名文件即可。
三份 YAML 都放在 `/etc/openclash/config/` 平铺目录下，OpenClash 界面的「配置文件」列表即可看到。

### 3. 重启并验证

```bash
/etc/init.d/openclash restart
logread -e openclash | tail -n 50
```

- 控制面板打开 Zashboard，策略组建议选择「所有-自动」
- 访问 rulehub 任意 raw 地址，确认返回 200
- 用 browserleaks 检查 DNS / WebRTC 是否泄露

## 规则集来源（rulehub）

上游：

| 代号 | 仓库 | 使用内容 |
|---|---|---|
| `meta` | MetaCubeX/meta-rules-dat | `geo/geosite/*.yaml`、`geo/geoip/*.yaml` |
| `os` | 666OS/rules | `mihomo/*.txt` |
| `ld` | liandu2024/clash | `list/*.list` |

构建流程：并集 → 归一化 → 去重（DOMAIN-SUFFIX 父后缀剪枝、DOMAIN 被后缀覆盖剔除、
CIDR 汇总合并）→ 输出 `dist/<slug>.list`。

规则集加速基址（jsDelivr，三份配置均已使用）：
`https://cdn.jsdelivr.net/gh/Ozero-top/rulehub@main/dist`

备用镜像：`fastly.jsdelivr.net`、`gcore.jsdelivr.net`；原始地址为
`https://raw.githubusercontent.com/Ozero-top/rulehub/main/dist`（国内可能无法直连）。

## 注意事项

- 必须启用 **Mihomo(Meta)** 内核，否则部分规则语法无法解析
- 默认外部控制端口 `9090`、密钥 `123456`，请按自身环境修改
- TUN 模式有性能开销，建议 X86 双核 J1900 + 2GB 内存，或 ARM 四核 + 1GB 内存（最低 512MB）
- 配置按个人使用习惯优化，请结合自身网络环境按需使用

## 致谢

- [liandu2024/clash](https://github.com/liandu2024/clash)
- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)
- [666OS/rules](https://github.com/666OS/rules)
- [Zashboard](https://github.com/Zephyruso/zashboard)
