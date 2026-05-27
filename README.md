# warp-ecom Plugin

跨境电商（Amazon）新手卖家全链路运营插件。

## 安装

```bash
# 从本地安装
/plugin install /path/to/warp-ecom-plugin

# 或从 marketplace 安装（如果已发布）
/plugin install warp-ecom@marketplace-name
```

## 包含什么

### 4 个专业 Agent

| Agent | 职能 | 触发词 |
|-------|------|--------|
| **product-selector** | 选品全链路 10-Stage 流水线 | 选品、类目分析、ASIN、竞品、BSR |
| **ad-manager** | PPC 广告策略 + 关键词分层 + ACoS 控制 | 广告、PPC、ACoS、竞价、预算 |
| **listing-generator** | Listing 文案 + 竞品逆向工程 + 消费者语言 | Listing、文案、标题、五点、A+ |
| **nexscope-agent** | 双数据源分析（49 Skills + 38 MCP 工具） | 让 nexscope 分析 |

### 8 个领域 Skill

| Skill | 核心能力 |
|-------|---------|
| **product-selection-rules** | 一票否决清单、蓝海筛选、竞争指数、HankWen六步法、假爆款识别 |
| **ad-keyword-strategy** | 三层架构、长尾包围核心、CVR保护、间接权重、竞品反查选词 |
| **ad-operations-rules** | 冷启动竞价、预算=CPC×20、优化三步顺序、店铺订单上限、打法矩阵 |
| **listing-ops-rules** | 两段式标题、埋词协同、COSMO适配、产品定位法、断货恢复 |
| **ai-shopping-optimization** | Rufus/Alexa+/COSMO 三大引擎适配、Q&A播种、属性完整 |
| **beginner-survival** | 新手生存逻辑、毛利红线、月销预估铁律、保守备货 |
| **data-hierarchy** | 四层数据优先级铁律、sp_revenue 防坑、必调MCP清单 |
| **dual-track-workflow** | 双轨并行、Skill隔离、证据对抗、结论合并 |

### 2 个 Command

| Command | 功能 |
|---------|------|
| `/warp-ecom:product-analysis` | 启动完整选品分析流水线（10 Stage + 双轨） |
| `/warp-ecom:competitor-bp` | 竞品 Bullet Points 横向对比（8维分析 + 覆盖矩阵） |

### MCP 连接

- **SellerSprite MCP**（38个工具）：ASIN/关键词/流量/市场/ABA 全维度数据

## 核心设计原则

1. **数据铁律**：Excel > keepa > MCP > asin_prediction，FBA 费用必须实测
2. **双轨并行**：轨道A（业务Agent）+ 轨道B（nexscope），独立产出，主Claude合并
3. **新手逻辑**：月销锚定真实先例、毛利≥30%、宁缺毋滥
4. **Skill隔离**：Nexscope skill 仅 nexscope-agent 调用，防闭环自洽

## 文件结构

```
warp-ecom-plugin/
├── .claude-plugin/plugin.json   # 插件清单
├── .mcp.json                    # SellerSprite MCP 配置
├── CLAUDE.md                    # 项目级业务规则
├── agents/                      # 4 个专业 Agent
├── skills/                      # 8 个领域 Skill
├── commands/                    # 2 个斜杠命令
└── README.md
```

## 使用示例

```bash
# 选品分析（Excel入口）
/product-analysis /Users/xxx/Desktop/bunkie board.xlsx

# 竞品BP对比
/competitor-bp B0ABC123 B0DEF456 B0GHI789

# 直接对话触发 Agent
"帮我分析 bluetooth earbuds 这个类目"        → product-selector
"帮我制定这个ASIN的广告计划"                  → ad-manager
"帮我写一个 Listing"                          → listing-generator
"让 nexscope 分析这个竞品"                    → nexscope-agent
```
