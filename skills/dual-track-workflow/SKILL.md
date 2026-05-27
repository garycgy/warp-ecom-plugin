---
name: dual-track-workflow
description: "This skill should be used when orchestrating Amazon analysis tasks. Defines the dual-track parallel execution model: Track A (business agents with Excel+MCP) and Track B (nexscope-agent with skills). Trigger with keywords: 双轨并行、轨道A、轨道B、证据对抗、Skill隔离、nexscope分析. Also trigger when user asks for comprehensive analysis requiring multiple data sources."
version: 1.0.0
---

# Agent 编排工作流（双轨并行）

> 核心原则：两条轨道同时 background 启动，独立产出，主 Claude 做证据对抗与结论合并。

## 为什么双轨？

根因：V1/V2 选品分析中 product-selector 用 asin_prediction 替代 Excel 真实数据，nexscope 审核时用 MCP 验证 MCP（闭环自洽），4 项重大错误全部漏过。

双轨制通过**独立数据源 + 独立分析路径**实现交叉验证，防止单轨闭环自洽。

## 轨道 A：业务 Agent（Excel 为主 + MCP 补充）

| 意图 | Agent | 触发词 |
|------|-------|--------|
| 选品/类目/竞品/市场 | `product-selector` | 选品、类目分析、ASIN、竞品、BSR、利润 |
| 广告/PPC/ACoS | `ad-manager` | 广告、PPC、ACoS、竞价、预算、否定词 |
| Listing/文案/A+/BP | `listing-generator` | Listing、文案、标题、五点、A+、搜索词 |

MCP 仅补 Excel 缺失项（评价内容/FBA 实测/非头部 ASIN/时间范围外数据）。

## 轨道 B：nexscope-agent（Skill 分析驱动）

- 每次任务必须调用 2-3 个 amazon-* skill，不纯靠 LLM + MCP
- MCP 只拉取 skill 需要的实测数据
- 输出标注 skill 质量（✅/⚠️/❌）

## Skill 隔离（强制）

- Nexscope amazon-* skill（49个）**仅由 `nexscope-agent` 调用**
- 主 Claude、product-selector、ad-manager、listing-generator **禁止调用 Nexscope skill**
- 需要 Nexscope → 说"让 nexscope 分析"

### 为什么隔离？

防止同一 agent 既做分析又做验证（闭环自洽风险）。轨道 A 和轨道 B 必须独立运行，各自得出结论后由主 Claude 做合并。

## 主 Claude 合并职责

1. **数据交叉验证**：冲突时 Excel > keepa > MCP
2. **矛盾点识别与标注**：两轨结论不一致时，明确标注差异和各自依据
3. **合并结论**：综合两轨产出最终建议
4. **文件输出**：Excel/PPT/PDF

## 执行流程

```
用户输入
  ├── 主 Claude 识别意图
  ├── 同时 spawn（background）
  │   ├── 轨道 A：对应业务 Agent
  │   └── 轨道 B：nexscope-agent
  ├── 等待两轨完成
  ├── 主 Claude 做证据对抗
  │   ├── 两轨一致 → 直接合并
  │   ├── 两轨矛盾 → 标注差异，以更可信数据源为准
  │   └── 单轨缺失 → 以有数据的轨道为主，标注另一轨缺失原因
  └── 输出合并结论
```

## 质量保障

- 两轨必须使用**不同的数据路径**到达结论
- 轨道 A 以 Excel 实测数据为主轴
- 轨道 B 以 Nexscope skill 分析框架为主轴
- 任何一轨不能引用另一轨的结论作为自己的依据
