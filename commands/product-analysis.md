---
description: 启动完整的Amazon选品分析流水线 — 支持Excel数据/类目关键词/ASIN三种入口，自动走完10个Stage
argument-hint: "<Excel路径 / 类目关键词 / ASIN>"
allowed-tools: [Read, Bash, Write, Edit, Agent]
---

# /product-analysis

启动跨境电商选品全链路分析。

## Usage

```
/product-analysis /Users/xxx/Desktop/bunkie board.xlsx
/product-analysis bluetooth earbuds
/product-analysis B0DKQR32T6
```

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                  PRODUCT ANALYSIS                                │
├─────────────────────────────────────────────────────────────────┤
│  输入入口（三选一）                                               │
│  ① Excel 数据文件路径 — 最优，含广告实测字段                       │
│  ② 类目关键词 — 无 Excel 时全程靠 MCP 拉数                        │
│  ③ 具体 ASIN — 从单品出发反查类目                                 │
├─────────────────────────────────────────────────────────────────┤
│  10 个 Stage 自动执行                                             │
│  Pre → 0(体检) → 1(筛选) → 2(锁定) → 3(竞品) → 4(预警)          │
│  → 5(SKU草案) → 5B(广告测算) → 6(决策) → 7(报告)                 │
├─────────────────────────────────────────────────────────────────┤
│  双轨并行                                                        │
│  轨道A: product-selector (Excel+MCP)                             │
│  轨道B: nexscope-agent (Skills+MCP)                              │
│  主Claude: 证据对抗 + 结论合并                                     │
└─────────────────────────────────────────────────────────────────┘
```

## Workflow

1. **Stage Pre**: 识别输入类型，加载数据资产
2. **Stage 0**: 类目快速体检（市场规模/新品存活/退货率/品牌集中度）
3. **Stage 1**: 商品筛选与关键词挖掘（并行）
4. **Stage 2**: 锁定 8-10 个研究对象（市场认知类 + 新手参照类）
5. **Stage 3**: 竞品深度研究（review/keepa/asin_detail/prediction 并行轰炸）
6. **Stage 4**: 可行性预警 + 合规检查
7. **Stage 5**: 候选 SKU 草案设计 + 毛利测算
8. **Stage 5B**: 广告效率测算（CVR/CPC/CPA/ACoS + 4阶段竞价策略）
9. **Stage 6**: SKU 推荐决策（三维评估：毛利+广告+新手可行性）
10. **Stage 7**: 最终报告输出

## Output

- **对话内**: 核心结论摘要（类目判断、风险、SKU 清单）
- **文件**: 完整分析报告（Excel/PDF）
