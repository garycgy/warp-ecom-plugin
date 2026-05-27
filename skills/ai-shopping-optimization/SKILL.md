---
name: ai-shopping-optimization
description: "This skill should be used when optimizing Amazon listings for AI shopping assistants (Rufus, Alexa+, COSMO). Trigger with keywords: AI导购、Rufus、Alexa+、COSMO、对话式搜索、问题答案匹配、Q&A播种. Also trigger when user mentions 'AI shopping', 'conversational search', 'voice search optimization', or 'product knowledge graph'."
version: 1.0.0
---

# AI 导购适配规则（Rufus / Alexa+ / COSMO）

> 在生成/优化 Listing 时，除了传统 SEO 埋词，必须同时从 AI 导购推荐维度优化。

## 三大 AI 导购引擎

### Rufus（对话式购物助手）

买家可以用自然语言问产品问题，Rufus 从 Listing 数据中提取答案做推荐。

**Rufus 数据源权重（从高到低）：**

| 数据源 | 权重 | 优化方式 |
|--------|------|---------|
| Listing 标题 + 五点 | ★★★★★ | 自然语言回答常见问题 |
| 产品属性（Item Form / Material / Special Feature） | ★★★★★ | 填满所有属性字段 |
| A+ 页面（含图片文字叠加） | ★★★★ | 模块化教育内容 + 图片 OCR 可读文字 |
| Q&A 板块 | ★★★★ | 主动播种 10+ 高频问题 |
| Review 内容 | ★★★★ | 负面模式会压制推荐，正面特征词被提取摘要 |
| 行为信号（CTR/加购/转化） | ★★★★★ | 强化学习持续调整推荐权重 |
| Backend Search Terms | ★★ | 补充同义词/拼写变体（仅索引用） |

**关键发现**：
- **FBA/Prime 资格是门槛**：>90% Rufus 推荐的 ASIN 是 Prime，非 Prime 几乎被排除
- **图片 OCR**：Rufus 会读取 A+ 信息图上的文字叠加层，图片上的标签必须清晰可读
- **负面 Review 压制**：差评模式（如反复出现"太薄"）会让 Rufus 在相关问题中不推荐
- **数据冲突惩罚**：标题/BP/Backend 的数量/尺寸信息不一致会压制推荐

**核心转变：从「关键词密度驱动」→「问题-答案匹配驱动」。**

### Alexa+（2025 购物升级）

- **对话式推荐**："Alexa, find me a cotton batting for a queen quilt that won't shrink"
- **上下文记忆**：记住用户之前的购物偏好、浏览历史
- **主动比价**：自动对比同类产品的价格、评分、特性
- **Agentic 购买**："Buy for Me" 自主购买、定时复购

**Alexa+ 优化重点：**
1. 标题前 50 字符必须包含核心属性（品牌 + 品类 + 关键参数）
2. 五点中嵌入自然语言的比较优势
3. 产品属性字段填满（Alexa+ 用属性做结构化筛选）
4. 视觉搜索优化：图片 alt text、干净背景、清晰产品轮廓
5. 兼容性和"works with"声明

### COSMO（常识知识图谱）

COSMO 是一个**产品知识图谱**，编码产品间的关系：
- `use_for`：这个产品用来做什么
- `who_is_it_for`：适合谁用
- `compatible_with`：和什么搭配使用

**优化方式**：
1. 在 Listing 中明确写出 `use_for` 场景（穷举使用场景）
2. 明确写出 `who_is_it_for` 人群
3. 写出 `compatible_with` 搭配
4. 场景覆盖 > 关键词密度：Listing 提到的场景越多且越自然，COSMO 映射越广

## 五大 AI 导购优化原则

| 原则 | 旧做法 | AI适配新做法 |
|------|--------|-------------|
| **自然语言** | 关键词堆砌 | 五点写成回答买家问题的自然句子 |
| **属性完整** | 只填必填项 | 填满 Item Form / Material / Special Feature / Unit Count 等 15+ 属性 |
| **Q&A 播种** | 被动等用户问 | 主动播种 8-10 条高频问题，给 Rufus 现成答案 |
| **场景覆盖** | 只写主要用途 | 穷举所有使用场景 + 适合人群 + 搭配产品（COSMO 三元组） |
| **痛点直击** | 只说自己好 | 五点直接回答竞品差评中的常见问题 |

## 10 条优化战术

1. **标题加入意图短语**："for [use case]" — Rufus/Alexa+ 将查询映射到这些意图模式
2. **五点格式化为问答片段**：以问题-答案对结构 — AI 直接提取做对话式回答
3. **A+ 图片必须有可读文字叠加**：信息图上的标签文字要清晰、含关键词 — Rufus 用 OCR 读取
4. **FBA/Prime 资格是 Rufus 门槛**：>90% 推荐 ASIN 是 Prime
5. **鼓励评论提及具体属性** — AI 在摘要中引用这些特征词
6. **标题/BP/Backend 数据必须一致**：数量/尺寸/材质信息冲突会压制 AI 推荐
7. **加入兼容性和搭配声明** — COSMO 通过 compatible_with 链接产品
8. **视觉搜索优化** — Alexa+ Lens 和 Rufus 视觉搜索用计算机视觉 + OCR
9. **结构化属性是最高权重**：COSMO 知识图谱依赖属性做产品关系映射
10. **行为信号是强化学习核心**：CTR、转化、加购持续调整推荐权重

## Listing 生成时的 AI 适配检查项

### 标题
- [ ] 主标题 ≤50 字符，包含品牌 + 品类 + 核心参数（Alexa+ 语音搜索适配）
- [ ] 副标题包含具体数字而非模糊形容词
- [ ] 副标题包含至少 2 个使用场景词

### 五点
- [ ] 每条 BP 以自然语言写成，读起来像回答一个买家问题
- [ ] 每条 BP 标注它适配的 Rufus 查询问题
- [ ] 5 条 BP 累计覆盖 ≥5 个使用场景
- [ ] 5 条 BP 累计回答 ≥3 个竞品差评痛点
- [ ] 包含具体数字而非 "premium" "high quality" 等空话

### Q&A（必须随 Listing 一起交付）
- [ ] 为每个 SKU 准备 8-10 条 Q&A 种子内容
- [ ] 问题用买家口吻的自然语言问句
- [ ] 回答用完整自然句子，给 Rufus 现成引用文本
- [ ] 覆盖：安全性/使用方法/尺寸对比/洗护/竞品对比

### 产品属性（Backend）
- [ ] 输出 15+ 属性字段的建议填写值
- [ ] Special Feature 填差异化卖点（最多 5 个）
- [ ] Recommended Uses 穷举使用场景（最多 5 个）
- [ ] Item Dimensions 精确到英寸

### A+ Content
- [ ] 每个模块正文自成问答单元——脱离标题也能被 Rufus 提取完整信息
- [ ] 使用具体数字对比，不用 "better than competitors" 等空话
- [ ] 包含教育性内容，给 Rufus 回答教育类查询

### Review 引导
- [ ] 建议 Vine 评论引导方向
- [ ] 引导评论覆盖 Rufus 高频查询话题
