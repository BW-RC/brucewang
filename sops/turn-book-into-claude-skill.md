---
type: sop
tags: [skill, methodology, book, claude-skills, knowledge-extraction]
created: 2026-05-10
updated: 2026-05-10
source: how-to-ai.guide infographic, refined by Rowschild + Claude 2026-05-10
---
# SOP — 把一本方法论书变成 Claude Skill

> 5 步流程，平均 5-15 分钟出一个可调用 skill。**不只是"把书读完"，而是把书的方法封装成可重复调用的工具。** 适用于工具书 / 方法论书；不适用于小说 / 回忆录 / 历史叙事。

## 适用条件 — 工具级 vs 思想级（Rowschild 2026-05-10 补丁）

**不是所有书都该做成 skill**。先做这个分类：

| 类型 | 特征 | 录入方式 |
|------|------|---------|
| **工具级**（skill-able）| 有可重复方法 / 步骤 / 决策框架 / 检查清单 | 走完整 SOP → 出 skill |
| **思想级**（concept-only）| 经验回忆 / 哲学思辨 / 原则启发 / 公式推导 | 只存 `concepts/[book].md`，不做 skill |

**测试题**：能用编号步骤描述这本书的方法吗？
- ✅ 可以 → 工具级，走完整 SOP
- ⚠️ 部分可以（有些原则但很多是 anecdote）→ 思想级，提取**原则清单**入 concepts/，不做 skill
- ❌ 不能（只能讲故事 / 引发感受 / 罗列史实）→ 思想级，提取**核心论点**入 concepts/

**例子**：
- Pragmatic Programmer / DDD / Mom Test / GTD → 工具级 ✅
- Design of Design (Brooks) / 工程控制论 (钱学森) / 红楼梦 → 思想级（前两本提取原则，后者读着玩）
- The Lean Startup → 介于之间（思想多于流程，但 build-measure-learn 可走简化版 SOP）

**为什么这区分重要**：思想级书强行做成 skill 会得到一个"装腔作势的 fortune cookie generator"——总在不该 fire 的时候 fire，输出空话。思想级的价值在**自己读时引发关联**，不在 procedural execution。

## 第 1 步：选书
选**有可重复框架**的书。优先级：
1. 方法论书（如 Getting Things Done、A Philosophy of Software Design）
2. 工具/技能书（如 The Mom Test、Crucial Conversations）
3. 思维模型书（如 Thinking in Bets）

跳过：小说、回忆录、纯思辨哲学、单纯的史料。

## 第 2 步：回答 5 个问题
这是核心提取步骤。每个问题都要写下来，不能跳：

| 问题 | 提取的是 |
|------|---------|
| **1. 这本书解决什么问题？** | skill 的价值定位 |
| **2. 步骤是什么（按顺序）？** | skill 的执行流程 |
| **3. 哪些规则反复出现？** | skill 的硬约束 / red flags |
| **4. 哪些错误要避免？** | skill 的反例 / 触发警告条件 |
| **5. 作者反复问读者什么？** | skill 给用户的诊断问题 |

**没有原文 PDF 时怎么办？**
1. 用 Claude（或 ChatGPT）的训练数据对该书的认知 — 大多数知名工具书在公开摘要 / 书评 / 维基百科里都有完整框架
2. 让 Claude 列出它知道的核心点，然后**人工 review 是否有遗漏**
3. 缺失部分用 web search / 找 chapter summary / 找作者演讲视频补
4. 完全 cold（无任何来源）→ 这本书可能不够主流，先放弃

## 第 3 步：用 skill-creator 生成 skill
打开 Claude.ai Cowork，模型用 **Opus 4.7 + Adaptive Thinking**。

Prompt 模板：

```
Use the skill-creator to build a skill from [BOOK TITLE] by [AUTHOR].

The skill should activate when I ask Claude to [exact task].

Method from the book:
- Steps: [paste]
- Rules the author repeats: [paste]
- Mistakes to avoid: [paste]
- Questions the author asks: [paste]

Do NOT use this skill for: [3-4 adjacent tasks].

Interview me on anything missing before generating the SKILL .md. Then run an evaluation.
```

## 第 4 步：测试（这步常被跳过，但最关键）
**3 个测试集**：

### 4a. Activation tests（5 个）
用 5 种**不同表达**问同一个本质问题。测：skill 是否都能 fire？
- ✅ 5/5 fire — skill 描述精准
- ⚠️ 3-4/5 fire — skill 触发条件需放宽
- ❌ <3/5 fire — skill 描述太窄，重写

### 4b. Silence tests（3 个）
3 个**完全无关**的请求。测：skill 是否安静？
- ✅ 0/3 fire — 安静
- ❌ 任意 fire — skill 描述太宽，加排除项

### 4c. **Edge tests（3 个，原方法论遗漏）** ⭐
3 个**半相关 / 边缘**请求。测：skill 在灰色地带的行为是否符合你的意图？

例：Deep Work skill — "如何提升专注力" 该不该 fire？
- 如果该 → skill 边界含"产能学"，会偷渡很多无关内容
- 如果不该 → 边界写紧

**这一步是真正区分"能用"和"好用"的分水岭**。

## 第 5 步：安装 + 调用
- Settings → Capabilities → Skills → Upload
- 用 `/[skill-name]` 在任意对话调用

## Pro tip — 大书拆 3 层（原方法论拆 2 层）
书厚的话拆多个 skill，调用更精准：

| 层级 | 名字 | 用途 |
|------|------|------|
| **诊断** | `/[book]-diagnose` | 用作者的问题问你的处境 |
| **规划** | `/[book]-plan` ⭐ | 用作者的框架做计划（中间产物） |
| **应用** | `/[book]-apply` | 按作者格式输出最终产出 |

**Why 3 层而非 2 层**：很多书在"诊断 → 行动"之间还有"规划"层（GTD 的 collect/process/organize/review/engage），漏了 plan 层 skill 的实用性会显著下降。

## Pro tip — 元玩法
**把你自己写过的 SOP 文件也变成 skill**。同样回答 5 个问题（你自己写的 SOP 已经隐含答案了）。久而久之你会有一组"私人方法论 skill"，比任何买来的都贴合你的工作。

## 警示 / 易错点
1. **跳过测试** — 80% 的 skill 第一版边界都不对，不测就装等于装了一个会乱叫的狗
2. **5 个问题答得敷衍** — 这是源头质量；源头错则 skill 错
3. **依赖单一来源** — 没原文 PDF 就只信 Claude 训练数据；应该 cross-check 至少 2 个来源（书评 / 摘要 / wiki）
4. **不写"非触发条件"** — 写了什么时候用，没写什么时候不用，skill 会越界
5. **没有给 skill 留 "ask me 5 questions" 的入口** — 好的 skill 应该在不确定时反问用户，而不是闷头输出

## See Also
- [[concepts/philosophy-of-software-design]] — 用本 SOP 实操的第一个示例
- [[reference_gbrain_vault]]

---

## Timeline
- **2026-05-10** | 入 vault — Rowschild 找到原方法论后我们一起 review，加了 3 个补丁（activation 具体化、edge tests、3 层拆分），存为 SOP。
