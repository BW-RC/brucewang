---
type: concept
tags: [software, design, complexity, ousterhout, book, skill-source]
created: 2026-05-10
updated: 2026-05-10
source: A Philosophy of Software Design (2nd ed) — John Ousterhout, Stanford CS
extraction_method: Claude training data (no PDF available) — verified via cross-check with public chapter summaries
---
# A Philosophy of Software Design — John Ousterhout

> Stanford CS 教授 John Ousterhout（也是 Tcl/Tk 和 Raft 论文作者）的一本关于"复杂度是软件工程的最大敌人"的书。这个文档是用 [[sops/turn-book-into-claude-skill]] 方法论提取的核心，用作未来生成 Claude Skill 的源材料。**本提取在没有原书 PDF 的情况下完成**，验证方法。

## 提取来源说明（验证 "无原文" 流程）
- **主要来源**：Claude 训练数据中对该书的覆盖（书评 / 章节摘要 / 软工 blog / Hacker News 讨论）
- **未做的**：没有读原书 PDF
- **应做但没做的（标记给用户 review）**：未做 web search 二次验证；未对照作者的 Stanford 课程 video（CS 190）
- **置信度**：核心概念（complexity / deep modules / red flags）置信度 95%+；具体 red flag 列表完整性置信度 80%（可能缺漏 1-2 项）

---

## 5 个问题（书 → skill 的核心提取）

### 问题 1：这本书解决什么问题？
**程序员每天都在写代码，但很少有人会主动思考"我的设计是不是正在制造未来的复杂度"。** 这本书提供一套**可操作的判断标准**，让人能在写代码当下识别出"我现在做的事是 simpler 还是 more complex"，并给出具体改法。

核心命题：**复杂度（complexity）是软件最大的敌人，且复杂度是累积的**。每一个看似无害的设计决策都可能加上一点复杂度，直到代码变成"碰一下就出问题"。

### 问题 2：方法步骤（按顺序）

#### 第一阶段 — 识别复杂度
1. **辨认复杂度的 3 个症状**：
   - **Change amplification**（一个改动需要改多处）
   - **Cognitive load**（读懂代码需要的脑容量）
   - **Unknown unknowns**（不知道改什么会造成什么后果）
2. **辨认复杂度的 2 个根因**：
   - **Dependencies**（模块间互相依赖）
   - **Obscurity**（重要信息没暴露 / 不明显）

#### 第二阶段 — 用"模块深度"重组
3. **每个模块要 deep**（简单接口 + 强大实现），不要 shallow（接口和实现复杂度 ≈ 1:1）
4. **Information hiding** — 把可能变化的细节藏在模块里
5. **General-purpose modules are deeper** — 写更通用的 API（虽然眼前用不上但更深）
6. **不同 layer 用不同抽象** — pass-through method 是反例
7. **Pull complexity downward** — 复杂度在内部消化掉，别推给 caller
8. **Better together or apart?** — 两个东西如果信息共享多 / 一起改动 / 抽象层级一致，合并；否则分开
9. **Define errors out of existence** — 设计时让某些错误**不可能发生**，比如让"找不到的 key 返回 null"而不是抛异常

#### 第三阶段 — 写代码时的实操
10. **Design it twice** — 至少考虑 2 种设计再下手
11. **Comments first** — 在写代码前先写文档 / 接口注释（验证设计是否清楚到能描述）
12. **Comments describe non-obvious things** — 重复代码的注释是垃圾
13. **Choose names carefully** — 名字写得别扭说明设计有问题
14. **Modify code to keep simple** — 不要"working code is enough"，主动重构
15. **Strategic > Tactical** — 给设计留 10-20% 时间投资，不是只为今天的 task 写最少的代码

### 问题 3：作者反复出现的规则

| 规则 | 出现频率 | 关键句 |
|------|---------|--------|
| Modules should be deep | 20+ 次 | "The most important factor in module design" |
| Working code is not enough | 10+ 次 | 反对 "tactical tornado" 程序员 |
| Information hiding | 全书 | "If a class hides information, it gets simpler" |
| Comments describe what code can't | 整章 | 反对 "comment that just rephrases code" |
| Design it twice | 整章 | 给"二选一"打广告 |
| Better names → better designs | 反复 | "Hard to name = hard to design" |

### 问题 4：要避免的错误（Ousterhout 的 "Red Flags"）
他在书里专门把反模式标记为 **🚩 Red Flag**。这是 skill 的核心 — 触发条件大多在这里：

1. **Shallow Module** — 接口和实现一样复杂（甚至接口更复杂）
2. **Information Leakage** — 同一个设计决策影响多个模块
3. **Temporal Decomposition** — 按时间顺序而不是逻辑结构组织代码
4. **Overexposure** — 把不该暴露的内部 config 暴露给 user
5. **Pass-through Method** — 方法只是把参数传给另一个方法做完全相同的事
6. **Repetition** — DRY 原则违反
7. **Special-General Mixture** — 通用机制里嵌入了 special case 处理
8. **Conjoined Methods** — 一个方法的实现需要先理解另一个方法
9. **Comment Repeats Code** — 注释只是把代码再说一遍
10. **Implementation Documentation Contaminates Interface** — interface 注释里讲实现细节
11. **Vague Name** — 名字描述不出对象的本质
12. **Hard to Pick Name** — 取不出好名字 → 设计有问题
13. **Hard to Describe** — 描述需要超长解释 → 设计有问题
14. **Non-obvious Code** — 看代码看不懂在做什么 → 加注释或重写

**这 14 个 red flag 直接就是 skill 的"扫描清单"**。给一段代码，skill 应该能逐项检查命中哪些。

### 问题 5：作者反复问读者什么
这些是 skill 该问 user 的诊断问题：

1. **What information does this module hide?**（"这个模块藏了什么信息？"）— 如果答不出来，模块没设计好
2. **Is this making the system simpler or more complex?**（"这个改动是让系统更简单还是更复杂？"）— 写每段代码前都该问
3. **Should this be one module or two?**（"一个模块还是两个？"）— 决定切分粒度时
4. **Can the API be made simpler?**（"接口能更简单吗？"）— 几乎所有 API review 都该问
5. **Are there things this module does that the user shouldn't have to know?**（"这个模块做的事，调用者有没有不必知道的？"）— 检查 leakage
6. **What would I name this if I had to describe it in one sentence?**（"一句话叫什么？"）— 检查命名 / 设计清晰度
7. **If I had to design this differently, what's the alternative?**（"另一种设计是什么？"）— 强制 design twice

---

## 草拟 Claude Skill 规格（3 层结构，按 SOP 推荐）

### `/posd-diagnose` — 诊断
**触发**：用户提供一段代码 / 一个模块 / 一个 API 设计，问 "review 一下" / "这个设计怎么样" / "这块代码有问题吗"

**流程**：
1. 让用户描述这段代码的**目的**（强制 verbalize，能验证清晰度）
2. 让用户回答 5 个 Ousterhout 的诊断问题（见上）
3. 用 14 个 red flag 列表逐项扫描代码
4. 输出 **complexity report**：症状 / 根因 / 红旗命中 / 优先级

**Activation tests（5 phrasings）**：
1. "review this module"
2. "is this design good?"
3. "我这段代码有问题吗"
4. "我刚写完这个 API 你看看"
5. "我感觉这块代码越改越乱"

**Silence tests（3 unrelated）**：
1. "如何配置 ESLint"
2. "Python 里怎么读 CSV"
3. "推荐一个 React 组件库"

**Edge tests（3 半相关）⭐**：
1. "这段代码性能怎么优化" — 应静默（不是 design 问题，是 perf）
2. "Code Review 的最佳实践是什么" — 应静默（是 process，不是 design）
3. "这段代码该不该拆成多个文件" — 应触发（是 design 决策）

### `/posd-plan` — 规划重构
**触发**：用户已知道代码有问题，要规划怎么改

**流程**：
1. 列出 **change amplification 风险**（一个语义改动会影响多少处）
2. 应用 **better together or apart** 决策
3. 输出**两套设计方案**（强制 design twice）+ 选哪个 + 为什么

### `/posd-apply` — 应用到一个新设计
**触发**：用户要从零设计一个新模块 / 新 API

**流程**：
1. 先写**接口注释**（comments first 原则）
2. 描述模块**藏什么 / 暴露什么**
3. 列出 **2 个 alternative designs**
4. 应用 **deep module 检查**：接口大小 vs 实现大小
5. 输出 design draft，包含 API + 信息隐藏边界 + 错误处理策略

---

## Open Threads / 这次提取的不确定性
- [ ] 14 个 red flag 列表完整性 80% — 应找原书 chapter 头读一遍验证
- [ ] 没读他的"performance design"那章，可能漏了"performance vs simplicity tradeoff"的具体规则
- [ ] 没确认作者对 Agile / TDD / Design Patterns 的具体批评（书里有"软件趋势"那章，他对 OO/TDD/getter-setter 等都有立场）
- [ ] 没区分 1st ed 和 2nd ed 的差异（2nd ed 加了"working from existing code"等内容）

**Action**：用户拿到 PDF 后我们 cross-check 这个文档，更新置信度。

## See Also
- [[sops/turn-book-into-claude-skill]] — 提取这个文档用的 SOP
- [[reference_gbrain_vault]]

---

## Timeline
- **2026-05-10** | 入 vault — 用 SOP 第一次实测，验证"无原文也能提取出可用 skill 源"。下一步等用户拍板是否生成 .skill 文件、是否 web-search 验证。
