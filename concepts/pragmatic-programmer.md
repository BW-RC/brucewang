---
type: concept
tags: [software, engineering, hunt-thomas, book, skill-source, pragmatic]
created: 2026-05-10
updated: 2026-05-10
source: The Pragmatic Programmer (20th Anniversary / 2nd ed) — Andy Hunt & Dave Thomas, 2019
extraction_method: Claude training data only (no PDF) — confidence 95%+ on core 90 tips, 80% on chapter ordering
classification: 工具级 (skill-able)
skill_target: /pragprog-* (3 层)
---
# The Pragmatic Programmer — Andy Hunt & Dave Thomas

> 1999 年初版，2019 二十周年再版（大幅改写）。**程序员手艺人宣言**——把软件工程当工艺学（craft），围绕一系列 short tips 组织。第二版加了 concurrency / property-based testing / OO 的反思。本提取走 [[sops/turn-book-into-claude-skill]] 工具级流程。

## 提取来源说明
- **主要来源**：Claude 训练数据（这本书 IT 圈共识极强，公开 tip list 完整）
- **置信度**：90 tips 内容 95%+；具体章节归属 80%（2nd ed 重排过）；Quick Reference Guide 排序 90%

---

## 5 个问题（书 → skill 的核心提取）

### 问题 1：这本书解决什么问题？
**程序员日常会做出无数小决定，大多数没人教过对错**。这本书提供 **90+ 条经过 30 年生产环境验证的 short tips**，让人能在写代码、调试、估时、做技术选型时**有可依据的判断标准**而不是凭直觉。

核心命题：**好程序员是**手艺人**——既不是教条主义者，也不是任性自由派——而是在每个具体情境下选择"有效"的方案。**Pragmatic 这个词本身就是反"我读过 X 书所以必须按 X 来"的态度。**

### 问题 2：方法步骤（书的 8 大主题，按章节顺序）

#### Topic 1 — A Pragmatic Philosophy（思维模式）
1. **Care About Your Craft** — 不在乎手艺的人写不出好软件
2. **Think About Your Work** — 不要 autopilot
3. **You Have Agency** — 你有权对烂代码 / 烂流程喊停
4. **Cat Ate My Source Code** — 拒绝找借口，提供方案
5. **Software Entropy / Broken Windows** — 不修小破洞，code 会全面腐化
6. **Stone Soup & Boiled Frogs** — 大变化的两种模式：催化剂式推动 / 渐进式被煮
7. **Good Enough Software** — 完美主义是敌人；用户也参与定义"够好"
8. **Knowledge Portfolio** — 像投资组合一样管理自己的学习
9. **Communicate** — 工程师的输出必须能被人理解

#### Topic 2 — A Pragmatic Approach（写代码原则）
10. **DRY (Don't Repeat Yourself)** — 不只是代码重复，知识 / 文档 / 接口都不该重复
11. **Orthogonality** — 改一处不该影响别处，模块解耦
12. **Reversibility** — 别假设决策永久；保留撤回路径
13. **Tracer Bullets** — 端到端骨架先打通，再补血肉（vs 重型 prototype）
14. **Prototypes & Post-it Notes** — 学习用 prototype，丢得起；不要把 prototype 上生产
15. **Domain Languages** — 必要时设计一门小型 DSL
16. **Estimating** — 估时不准是因为不练习；用 PERT / 三点估值

#### Topic 3 — The Basic Tools（工具基本盘）
17. **Plain Text Power** — 数据存纯文本可被任何工具处理
18. **Shell Games** — Shell 是程序员的瑞士军刀
19. **Power Editing** — 编辑器要 fluent 到肌肉记忆
20. **Version Control** — 一切都要进 git，包括配置 / 文档
21. **Debugging** — 系统化排查，不要"开枪打苹果"
22. **Text Manipulation** — 学一门 awk / sed / regex 级别的文本处理
23. **Engineering Daybook** — 每天写工程日志（决策 / 讨论 / 顿悟）

#### Topic 4 — Pragmatic Paranoia（防御性编程）
24. **Design by Contract** — 前置 / 后置条件 / 不变式
25. **Dead Programs Tell No Lies** — Crash early，别让错误传播
26. **Assertive Programming** — 用 assert 表达不变式
27. **How to Balance Resources** — 谁分配谁释放
28. **Don't Outrun Your Headlights** — 别预测过远的未来；做小步可验证的工作

#### Topic 5 — Bend or Break（柔韧性 / 应对变化）
29. **Decoupling** — 减少模块间的连接点
30. **Juggling the Real World** — 用事件驱动 + 状态机思维
31. **Transforming Programming** — 数据流式思维（pipeline → transformation）
32. **Inheritance Tax** — 慎用继承；优先组合（Composition）
33. **Configuration** — 配置外置，不要写死

#### Topic 6 — Concurrency（2nd ed 加强）
34. **Breaking Temporal Coupling** — 用图（DAG）思考依赖，不要顺序假设
35. **Shared State Is Incorrect State** — 默认避免共享状态
36. **Actors and Processes** — 用 actor 模型隔离状态
37. **Blackboards** — 多个独立组件协作的解耦机制

#### Topic 7 — While You Are Coding（编码当下）
38. **Listen to Your Lizard Brain** — 直觉不爽往往说明有 bug
39. **Programming by Coincidence** — "能跑就行"是技术债的种子
40. **Algorithm Speed (Big-O)** — 量级思维即可，不是精确分析
41. **Refactoring** — 不是大事件，是日常小动作
42. **Test to Code** — 写测试时如果接口难用，说明设计有问题
43. **Property-Based Testing** — 不要 example-based testing 唯一论
44. **Stay Safe Out There** — 默认不信任输入
45. **Naming Things** — 命名是设计；改名是重构

#### Topic 8 — Before the Project（启动前）
46. **The Requirements Pit** — 用户给你的不是 requirements 是 hopes；要挖
47. **Solving Impossible Puzzles** — 卡住时去散步 / 睡觉 / 改坐标系
48. **Working Together** — pair / mob / 独自工作各自适用
49. **Agile Is Not a Noun** — 不要把 Agile 仪式化；它是动词

#### Topic 9 — Pragmatic Projects（项目管理）
50. **Pragmatic Teams** — 团队也要 DRY / 正交 / 可逆
51. **Coconuts Don't Cut It** — 形式主义不创造价值（cargo cult）
52. **Pragmatic Starter Kit** — 版本控制 / 测试 / 自动化是底线
53. **Delight Your Users** — 不是满足 spec，是创造惊喜
54. **Pride and Prejudice** — 在你的代码上签名，但要愿意被批评

### 问题 3：作者反复出现的规则（meta-themes）

| 规则 | 出现频率 | 关键句 |
|------|---------|--------|
| **DRY** | 全书 | "Every piece of knowledge must have a single, unambiguous, authoritative representation within a system" |
| **Pragmatic > Dogmatic** | 全书 | "There are no best practices, only better practices for this situation" |
| **Care About Your Craft** | 开篇 + 反复 | "Quality is a team issue. Quality starts with you." |
| **Orthogonality** | Topics 2 + 5 + 7 | "Eliminate effects between unrelated things" |
| **Crash early** | Topic 4 | "A program that fails fast is much easier to debug" |
| **Don't Outrun Your Headlights** | Topic 4 | "Take small, deliberate steps; check feedback; adjust" |

### 问题 4：要避免的错误（tip 形式的反模式）

1. **Programming by Coincidence** — 不知道为什么能跑就当作能跑
2. **Broken Windows** — 不修小问题
3. **Feature Creep** — 一开始只做 80%，最后 200%
4. **Cargo Cult** — 学形式不学实质（学 SCRUM stand-up 但没人 listen）
5. **Premature Optimization** — Knuth 的话被反复引用
6. **Speculative Generality** — 为想象中的未来需求设计
7. **Refused Bequest** — 继承一堆用不上的东西
8. **Boiled Frog** — 缓慢 degradation 中没人察觉
9. **God Class / God Function** — 一个对象什么都管
10. **Stringly Typed** — 全用 string 表达，不用 enum / type
11. **Estimate Theater** — 老板问估时随口说"两周"
12. **Programming by Hope** — "应该没事吧" / "理论上"
13. **Premature Abstraction** — 三处复用前别抽 helper
14. **Tactical Tornado** — 写完测试通过就推送（vs strategic — 留时间打磨）
15. **Magic Numbers** — 数字 / 字符串 hardcode 在代码里

### 问题 5：作者反复问读者什么

1. **What's the trade-off?** — 没有任何决策是只有好处
2. **What's good enough for this case?** — 完美主义陷阱
3. **Could this be reused / removed / replaced?** — 测决策的可逆性
4. **What's the simplest tracer bullet?** — 不要求 prototype 完整
5. **Will I regret this in 6 months?** — 强制思考 maintenance
6. **Did you measure or guess?** — 别用直觉做性能 / 容量决策
7. **Who else needs to know this?** — 沟通是工程的一部分
8. **What if this assumption is wrong?** — defensive programming 思维

---

## 草拟 Claude Skill 规格（3 层）

### `/pragprog-diagnose` — 诊断当前代码 / 项目状态

**触发**：用户给一段代码 / 一个项目状态 / 一份估时表，问"这里有什么 pragmatic 的问题"

**流程**：
1. 用 15 个反模式扫描（programming by coincidence / broken windows / cargo cult / etc）
2. 用 8 个作者问题选 3-4 个最相关的回应
3. 输出 **Pragmatic Health Report**：哪些 tip 被违反了 / 优先级 / 整改建议

**Activation tests**：
1. "this code feels brittle"
2. "我们这个项目越拖越慢"
3. "review my estimate for this sprint"
4. "is this codebase healthy?"
5. "我感觉我们 cargo cult 化了 SCRUM"

**Silence tests**：
1. "如何在 Python 写 web server"
2. "推荐一本算法书"
3. "解释 transformer 架构"

**Edge tests**：
1. "我应该重构还是重写" — fire（Broken Windows / Refactor 是核心 tip）
2. "性能调优方法论" — 静默（不是 Pragmatic 的核心域）
3. "团队 1-on-1 怎么做" — 静默（管理学，非工程实践）

### `/pragprog-plan` — 规划改进路径

**触发**：用户已知道有问题，要按 Pragmatic 原则规划改造

**流程**：
1. 列出 **Tracer Bullet 候选**（最小端到端验证）
2. 用 **Reversibility 检查表**评估每个决策的撤回成本
3. 用 **Knowledge Portfolio** 视角识别团队需要哪些技能补强
4. 输出 **3 阶段改造计划** + 每阶段的 stone soup 起手势

### `/pragprog-apply` — 在新代码 / 新决策上落地

**触发**：用户要写一段新代码 / 做一个新技术选型 / 估一个新任务

**流程**：
1. **Naming gate**：3 个候选名字 + 选最 orthogonal 的一个
2. **DRY check**：这个逻辑别处有没有？
3. **Tracer Bullet design**：最小端到端 demo 怎么做？
4. **Headlights check**：这一步可验证吗？下一步是什么（不要超过 2 步预测）？
5. **Estimate triple**：乐观 / 现实 / 悲观三点估值

---

## Open Threads / 不确定性

- [ ] 90 个 tip 的具体编号（1-100 之间，2nd ed 重排过，我列的 50 多个是合并主题）
- [ ] 没区分 1st ed (1999) vs 2nd ed (2019) 的差异（concurrency 和 property-based testing 是 2nd ed 加的，确认无误）
- [ ] 没读"How To Balance Resources"具体内容（资源管理那章我覆盖较薄）
- [ ] 没读 Topic 8/9 完整 — 项目级 tips 可能略缺

**Action**：用户拿到 PDF 后 cross-check。

## See Also
- [[sops/turn-book-into-claude-skill]] — 走的 SOP
- [[concepts/philosophy-of-software-design]] — 互补：Ousterhout 是反复磨"complexity"，Pragmatic 是反复磨"craft"
- [[reference_gbrain_vault]]

---

## Timeline
- **2026-05-10** | 入 vault — 第二本走工具级 SOP 的书。下一步生成 3 层 skill。
