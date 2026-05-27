---
name: data-hierarchy
description: "This skill should be used when working with Amazon data sources. Enforces the strict data priority chain: Excel > keepa MCP > other MCP > asin_prediction. Trigger with keywords: 数据源优先级、数据铁律、Excel数据、FBA费用实测、数据层级. Also trigger when user provides Excel files with Amazon data or asks about data reliability."
version: 1.0.0
---

# 数据源优先级（强制铁律）

> 此规则凌驾于所有分析流程之上。任何数据来源冲突时，按此优先级裁决。

## 四层数据优先级

| 层级 | 数据源 | 可信度 | 使用规则 |
|------|--------|--------|---------|
| **第1层** | Excel 原始数据 | ★★★★★ | 表内有的数据不调 MCP，直接使用 |
| **第2层** | MCP keepa_info | ★★★★★ | FBA 费用必须实测，禁止估算 |
| **第3层** | MCP 其他工具 | ★★★★ | keyword_research / traffic_keyword / asin_detail / review |
| **第4层** | MCP asin_prediction | ★★★ | ⚠️ 仅作最后备选，必须标注"预估" |

## 三条铁律

1. **Excel 有的数据不调 MCP**：表内有的销量/订单/广告数据，不重复调 MCP 获取
2. **FBA 费用禁止估算**：必须 keepa_info 实测，不用经验公式或类目均值
3. **禁止 asin_prediction 覆盖 Excel 数据**：预估数据不能替代实测数据

## Excel 数据资产（核心层）

### 不可替代价值
表内含 MCP **拿不到**的广告实测字段：
- `sp_impressions` / `sp_clicks` / `sp_revenue`
- `attributed_orders` / `attributed_units` / `attributed_gms`
- CPC / CVR / CPA / ACoS 全靠这些字段计算

### 已知局限
- 只覆盖窗口内每个月 TOP 100 ASIN
- 会遗漏长尾/新品/窗口外 ASIN
- 不含 review / rating / LQS / 价格历史 / 关键词 / 流量来源

## MCP 补充层（必调，不是可选）

**常见误读 → 严禁**：把"核心层优先"理解为"非必要不调 MCP"。
事实是：选品分析有 60%+ 必备数据来自 MCP，表内只占 40%。

### 必调 MCP 清单

| 分析环节 | 必调 MCP | 缺失影响 |
|----------|---------|---------|
| 类目体检 | `market_research_statistics` + `market_product_demand_trend` + `market_seller_country_distribution` | 无体检卡 → 无法判断入场可行性 |
| 新品爬坡 | `asin_prediction`（对新手参照 ASIN） | 无逐月销量序列 → 无法做爬坡分析 |
| 竞品深度 | `review` + `keepa_info` + `asin_detail` + `asin_prediction` | 无 review → 无痛点；无 keepa → FBA/价格历史靠估算 |
| 关键词 | `keyword_research` + `keyword_miner` | 无关键词机会 → SKU 命名/广告投放无依据 |
| 流量验证 | `traffic_keyword` + `traffic_source` | 无法识别自然单 vs 广告单占比 |

### 反面用法（要避免）
重复调 MCP 拿表内已有的销量/订单/广告数据。**但任何"补充层独有维度"必须调 MCP，不省。**

## 兜底层（仅 MCP 失败时启用）

**严格触发条件**（不满足时禁止用兜底层替代 MCP）：
1. MCP 实际调用失败（超时/限流/返回 error）
2. MCP 返回空数据
3. 类目合规法规查询（用 WebSearch）
4. 用户明确说"MCP 配额用完"

**严禁用法**：MCP 可用时用 jina-reader 爬 Amazon 页面替代 MCP——爬取数据结构化程度远低于 MCP，会污染分析质量。

### 兜底工具优先级
1. jina-reader skill（首选）
2. crawl4ai（批量爬取）
3. 浏览器自动化（需登录态）
4. WebSearch/WebFetch（仅查合规法规，不爬 Amazon）

## 数据缺失处理规则

1. 表内有 → 直接用表内（核心层优先）
2. 表内无 + MCP 有 → 调 MCP 补（补充层）
3. 表内无 + MCP 失败 → 按兜底链条切换
4. 三层都失败 → 标注"数据不可得"+ 说明对分析的影响 + 给出降级方案，**不要中断流程**

## sp_revenue 字段防坑

Excel 表中 `sp_revenue` 字段名虽叫 revenue，**实际是广告花费 (spend)，不是销售额**。

必做验算：`sp_revenue / sp_clicks` 应落在 $0.3-2.0（合理 CPC 范围）才是 spend。
真正的广告销售额是 `attributed_gms`。
