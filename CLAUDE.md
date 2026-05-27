# 跨境电商项目（Amazon）

## 卖家定位
**新手卖家** — 无品牌背书、首批预算有限。所有分析和决策默认使用「新手生存逻辑」。

## 核心数据源
- **SellerSprite MCP**：Amazon 数据（38个工具）
- **用户提供的 Excel 原始数据**：优先级最高（真实订单，非预估）

### 数据源优先级（强制）
1. **Excel 原始数据**（gross_orders/gross_gms/refunded_units 等）— 真实订单
2. **MCP keepa_info 实测**（FBA 费用、价格历史）
3. **MCP 其他工具**（keyword_research / traffic_keyword / asin_detail / competitor_lookup）
4. **MCP asin_prediction** — ⚠️ 仅作最后备选，必须标注"预估"

**铁律**：Excel 有的数据不调 MCP；FBA 费用禁止估算，必须 keepa_info 实测；禁止 asin_prediction 覆盖 Excel 数据。

## Agent 编排工作流（双轨并行）

**核心原则：两条轨道同时 background 启动，独立产出，主 Claude 做证据对抗与结论合并。**

### 轨道 A：业务 Agent（Excel 为主 + MCP 补充）

| 意图 | Agent | 触发词 |
|------|-------|--------|
| 选品/类目/竞品/市场 | `product-selector` | 选品、类目分析、ASIN、竞品、BSR、利润 |
| 广告/PPC/ACoS | `ad-manager` | 广告、PPC、ACoS、竞价、预算、否定词 |
| Listing/文案/A+/BP | `listing-generator` | Listing、文案、标题、五点、A+、搜索词 |

MCP 仅补 Excel 缺失项（评价内容/FBA 实测/非头部 ASIN/时间范围外数据）。

### 轨道 B：nexscope-agent（Skill 分析驱动）
- 每次任务必须调用 2-3 个 amazon-* skill，不纯靠 LLM + MCP
- MCP 只拉取 skill 需要的实测数据；输出标注 skill 质量（✅/⚠️/❌）

### Skill 隔离（强制）
- Nexscope amazon-* skill（49个）**仅由 `nexscope-agent` 调用**
- 主 Claude、product-selector、ad-manager、listing-generator **禁止调用 Nexscope skill**
- 需要 Nexscope → 说"让 nexscope 分析"

### 主 Claude 合并职责
1. 数据交叉验证（冲突时：Excel > keepa > MCP）
2. 矛盾点识别与标注
3. 合并结论
4. 文件输出（Excel/PPT/PDF）

## 竞品分析工作流
选品完成后说"开始竞品分析"触发竞品BP分析：
1. 并行获取竞品 Bullet Points → 2. 8维标注 + 覆盖矩阵 → 3. 识别共缺维度 → 4. 输出 5 条 BP 建议 → 5. PDF 生成前质量验证（≥3 项不通过则阻塞）

## 新手生存逻辑
- 月销参照近 12 个月无名品牌新品实际数据，不定性估算
- FBA 费用必须 MCP 实测；定价参照 keepa 真实成交区间
- 备货按爬坡节奏分阶段；毛利率 ≥ 30%（广告前）
- 宁缺毋滥：推荐 1 个有数据支撑的 SKU；数据不足标注预警

## 生图隔离（强制）
**规则：所有 qwen-image MCP 工具（generate_image / edit_image / remove_background / upscale_image）禁止在主会话直接调用，必须通过 Agent 子 agent 执行。**

- 用户要求生图/编辑图片/去背景/放大时 → spawn 子 agent，prompt 里写清 MCP 工具名和参数
- 子 agent 返回图片路径后，主会话只做文字转述
- 主会话**不要 Read 生成的图片文件**

## 分析报告输出
- 对话内：核心结论摘要（类目判断、风险、SKU 清单）
- 文件输出：Excel（xlsx skill）或 PDF（pdf skill）

## 默认语言
所有生成的文件（Excel/PDF/PPTX）默认使用中文标签、标题和说明文字。
