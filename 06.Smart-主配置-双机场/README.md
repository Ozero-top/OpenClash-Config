# profile-gateway-dual-Smart.yaml 配置说明

> OpenClash 双机场 Smart 内核版 · v0.1.2-Smart
> 文件位置：`06.Smart/profile-gateway-dual-Smart.yaml`
> 配套 UCI：`06.Smart/openclash`

本配置与 [04.主配置-双机场](../04.主配置-双机场/README.md) 结构完全一致（双机场、60 组、81 条规则、相同 DNS 防泄露方案），**唯一区别是使用 Smart 内核 + 运行时自动转换 url-test → Smart 策略组**。本文只讲差异，其余部分参见主配置说明。

## 1. Smart 是什么

Smart 是 Mihomo 的智能策略组类型：基于**多维度权重**（延迟、丢包、历史成功率、连接质量）动态选节点，比 url-test 的单一延迟维度更智能，节点切换更平滑。

## 2. 启用 Smart 的三个必要条件（缺一不可）

| 条件 | 位置 | 本配置值 |
|---|---|---|
| ① Smart 内核 | UCI `option core_type 'Smart'` | 已设 |
| ② 启用 Smart | UCI `option smart_enable '1'` | 已设 |
| ③ 自动转换开关 | UCI `option auto_smart_switch '1'` | 已设 |

工作机制：YAML 里仍写标准 `url-test` 组（12 个），OpenClash 启动时由 `auto_smart_switch=1` 在运行时把它们转换为 `smart` 类型。**YAML 不直接写 `type: smart`**，保证文件在普通内核下也能用（向下兼容）。

## 3. UCI 的 Smart 参数（06.Smart/openclash）

| 参数 | 值 | 含义 |
|---|---|---|
| `smart_enable` | 1 | 启用 Smart 功能总开关 |
| `core_type` | Smart | 使用 Smart 版 Mihomo 内核 |
| `auto_smart_switch` | 1 | 启动时自动把 url-test 组转换为 smart 组 |
| `smart_collect` | 0 | 不收集连接统计数据（关闭可省内存；开启可提升选点精度） |
| `smart_enable_lgbm` | 0 | 不启用 LightGBM 机器学习预测（开启需内核支持，选点更准但占资源） |
| `smart_prefer_asn` | 0 | 不按 ASN 优选同运营商节点 |
| `smart_tolerance` | 100 | 切换容忍度 100ms：新节点延迟优于当前 100ms 以上才切换（防抖） |

> 你之前 X86 版 UCI 里 `smart_tolerance` 是 `0`（任何微小改善都切换，易抖动），此版调为 `100` 更稳。

## 4. 会被转换成 Smart 的 12 个组

所有 `type: url-test` 的组（`lazy: true`、interval 300）：

- 所有-下载自动 / 所有-AI自动（tolerance 20 / 30）
- 香港/台湾/日本/新加坡/美国 × 下载/AI × 自动（10 组）

`select` 类型组（手动组、网关组、业务组）不受影响，保持手动选择。

## 5. 与主配置（04）的差异对照

| 项 | 04 主配置 | 06 Smart |
|---|---|---|
| 内核 | 默认 Mihomo | Smart 版 Mihomo |
| 自动组类型 | url-test（按延迟） | 运行时转 smart（多维权重） |
| 订阅名 | 首用订阅 / AI订阅 | Smart首用订阅 / SmartAI订阅 |
| 切换防抖 | tolerance 20/30 | smart_tolerance=100ms |
| YAML 写法 | 相同 | 相同（差异全在 UCI） |

**DNS、规则、业务组、TUN、fake-ip-filter 完全相同**，防泄露设计直接沿用主配置说明第 4 节。

## 6. 使用注意

1. **必须用配套 UCI**：把 `06.Smart/openclash` 部署到 `/etc/config/openclash`，否则 Smart 不生效（YAML 里的 url-test 会按普通延迟测速运行，也能用但无智能选点）
2. 订阅地址仍是占位符 `"机场订阅地址"`，部署前替换
3. 验证 Smart 是否生效：启动后看内核日志有 `url-test 已转换为 Smart` 字样，或面板里自动组类型显示为 Smart
4. 若要更精准的 AI 选点，可在 UCI 把 `smart_collect` 改 `1`（开始收集统计），积累数据后 Smart 权重更准

## 7. 故障排查

| 症状 | 检查点 |
|---|---|
| 组类型还是 url-test | `auto_smart_switch` 是否为 1；内核是否 Smart 版 |
| 节点频繁切换 | 调大 `smart_tolerance`（如 200） |
| 启动报内核错误 | Smart 内核文件是否完整，CPU 架构是否匹配 |
| 其他（DNS/订阅/规则） | 与主配置相同，见其说明第 9 节 |
