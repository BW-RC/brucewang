---
type: concept
tags: [software, architecture, ddd, evans, book, skill-source, modeling]
created: 2026-05-11
updated: 2026-05-11
source: Domain-Driven Design — Eric Evans (2003, "the Blue Book")
extraction_method: Claude training data only — confidence 95%+ on core concepts, 85% on Part III/IV ordering
classification: 工具级 (skill-able)
skill_target: /ddd-model, /ddd-strategic, /ddd-tactical (3 层并列，不是 diagnose/plan/apply 关系)
---
# Domain-Driven Design — Eric Evans

> 2003 年的 "Blue Book"，软件架构圣经。**核心论点**：大部分软件项目失败不是因为技术，而是**代码模型和业务模型不匹配**——程序员写的 class 和领域专家说的"订单"不是同一个东西。DDD 给一套**语言 + 战略 + 战术**模式让代码和业务对齐。

## 提取来源说明
- **主要来源**：Claude 训练数据（DDD 在企业架构圈被解构了 20+ 年）
- **置信度**：核心概念 95%+；Part III "Refactoring Toward Deeper Insight" 章节细节 85%；Part IV Strategic Design 模式名 + 关系 90%
- **没读**：原书 PDF / Vaughn Vernon 的"Implementing DDD"配套书

---

## 5 个问题

### 问题 1：这本书解决什么问题？
**软件复杂度不是来自代码，而是来自业务领域的复杂度**。大部分项目失败的真因：
- 程序员写的 `Order` class 是数据库的影子
- 领域专家说的"订单"是包含发货 / 退款 / 分账规则的复杂概念
- 两者**永远在翻译**，每次翻译都失真

DDD 提供一套方法让**代码就是业务模型**——同一种语言（Ubiquitous Language）、明确的边界（Bounded Context）、合适的构件（Aggregate / Entity / Value Object）。

### 问题 2：方法步骤（按 Evans 的 4 部分）

#### Part I — Putting the Domain Model to Work
1. **Crunching Knowledge** — 和领域专家一起反复打磨模型；模型不是 UML 是讨论本身
2. **Ubiquitous Language** — 同一个词在代码、文档、对话里指同一个东西；不允许"业务说订单，代码叫 transaction"
3. **Binding Model and Implementation** — 模型必须可执行（不是 PPT），代码必须能表达模型
4. **Layered Architecture** — UI / Application / Domain / Infrastructure 严格分离，Domain 不依赖框架

#### Part II — The Building Blocks (Tactical Patterns)
5. **Entity** — 有 ID、可变、需要追踪的对象（User、Order、Wine）
6. **Value Object** — 由属性定义、不可变、可替换（Money、Address、Range）— **优先用 Value Object，能用就别用 Entity**
7. **Aggregate** — 一组紧密相关对象的边界 + 一个 root；外部只能引用 root，不能引用内部
8. **Aggregate Root** — 整个 aggregate 的入口，**它保护内部 invariant**
9. **Repository** — 只为 Aggregate Root 提供（不为内部对象）；隐藏持久化细节
10. **Factory** — 复杂创建逻辑抽出去；当 constructor 不够表达
11. **Domain Service** — 操作不属于任何 Entity（如 `TransferMoney(from, to)`）
12. **Domain Event** — 某件业务上重要的事发生了（OrderPlaced / WineServed）
13. **Module** — 高内聚低耦合的 namespace 划分，反映领域结构而不是技术结构

#### Part III — Refactoring Toward Deeper Insight
14. **Continuous Refactoring** — 模型不是一次写完，是不断挖深的
15. **Make Implicit Concepts Explicit** — 当你发现总在解释一个东西，把它做成对象（如发现"折扣规则"散在多处 → 抽 `DiscountPolicy`）
16. **Supple Design** — 模型代码读起来像领域语言；intention-revealing interfaces / side-effect-free functions / assertions / conceptual contours / standalone classes / closure of operations
17. **Distillation** — 区分 Core Domain（最有价值）/ Supporting Subdomain / Generic Subdomain（CRUD），把最聪明的脑力放在 Core Domain

#### Part IV — Strategic Design (大规模模式)
18. **Bounded Context** — 一个模型只在它的"上下文"里有效；超出边界要翻译
19. **Context Map** — 画图：所有 bounded context + 它们之间的关系
20. **Shared Kernel** — 两个 context 显式共享一小块代码（双方协调修改）
21. **Customer-Supplier** — 一个 context 是另一个的上游/下游，上游对下游负责
22. **Conformist** — 下游不能影响上游，只能照搬上游模型
23. **Anti-corruption Layer (ACL)** — 关键模式：和遗留系统 / 第三方 API 集成时，在中间做一层翻译，保护自己的模型纯洁
24. **Open Host Service** — 一个 context 公开稳定 API 服务多个下游
25. **Published Language** — 公开发布的数据格式（如 swagger / protobuf schema）
26. **Separate Ways** — 没必要集成的两个 context，就别集成
27. **Big Ball of Mud** — 反模式：没 bounded context，所有东西混在一起
28. **Core Domain Vision** — 文档化 Core 的关键 distinction，所有人对齐
29. **Large-Scale Structure** — System Metaphor / Responsibility Layers / Knowledge Level / Pluggable Component Framework
30. **Evolving Order** — Large-scale structure 不是一次定终身，要随业务演化

### 问题 3：作者反复出现的规则

| 规则 | 出现频率 | 关键句 |
|------|---------|--------|
| **Ubiquitous Language** | 全书 | "If sophisticated domain experts don't understand the model, there is something wrong with the model" |
| **Aggregate boundary protects invariants** | Part II + III | "An aggregate is a cluster of associated objects that we treat as a unit for the purpose of data changes" |
| **Value Object > Entity 优先** | 反复 | "Many objects do not have conceptual identity. ... Treat the Value Object as immutable." |
| **Domain code 不依赖 infrastructure** | Part I + III | "Layered architecture" / "Persistence-ignorant domain" |
| **Bounded Context > Big Ball of Mud** | Part IV | "Explicitly define the context within which a model applies" |
| **Distill Core Domain** | Part III | "When you must put excellent design talent on something, it should be the Core Domain" |
| **Refactoring Toward Deeper Insight** | Part III 整章 | "Sometimes you have to discard the old model and find a deeper one" |

### 问题 4：要避免的错误（Red Flags 13 个）

1. **Anemic Domain Model** — Entity 只有 getter/setter，所有逻辑在 Service 里（"Java Bean trap"）
2. **Smart UI / Transaction Script** — 用 stored procedure 或 controller 直接写复杂业务逻辑（适合简单 CRUD，不适合复杂域）
3. **Leaky Aggregate** — 外部代码绕过 Aggregate Root 直接修改内部子对象
4. **Generic Names** — `OrderManager`, `UserService`, `DataHelper`（业务专家不会这么说话）
5. **Repository for Non-Aggregates** — 只有 Aggregate Root 配 Repository；Value Object / 内部 Entity 都没有
6. **Sharing Entities Across Bounded Contexts** — 同一个 `Customer` 类被 Sales 和 Support 两个 context 用，结果两边都不爽
7. **Big Ball of Mud** — 没画 context map，所有模块混在一个 namespace
8. **Premature Abstraction** — 在还没和领域专家深入对话前就建模
9. **Persistence in Domain** — `Order` 里有 `save()` 方法（应该走 Repository）
10. **Database-Driven Design** — 先设计表再设计模型（应该反过来）
11. **Entity 包揽全部** — 任何业务逻辑都塞 Entity，包括跨 Entity 的（应该用 Domain Service）
12. **Conformist 当主动选择** — 不该 Conformist 的时候用 Conformist（上游模型烂还硬抄），应该 ACL
13. **每个微服务都是 Bounded Context** — Bounded Context 是模型概念，不是部署单位；可以多个 BC 在一个进程里，也可以一个 BC 跨多服务

### 问题 5：作者反复问读者什么

1. **Whose language is this — yours or the domain expert's?** — 命名 / 命名 / 命名
2. **Is this an Entity or a Value Object?** — 默认问，能 VO 就 VO
3. **What invariants must hold together?** — 决定 Aggregate 边界
4. **Where's the Aggregate boundary?** — Aggregate 太大 → 性能问题 / 锁竞争；太小 → invariant 难维护
5. **Is this domain logic or infrastructure?** — 决定放 Domain layer 还是 Application/Infrastructure
6. **Which Bounded Context owns this concept?** — 同一个词在不同 BC 里可以是不同东西（Sales 的 Customer ≠ Support 的 Customer）
7. **Is this Core Domain or Supporting?** — 决定要不要花最聪明的人去做
8. **What does the business call this?** — 重要到 Evans 反复说

---

## 三层 Skill 规格（DDD 特别：3 层不是 diagnose/plan/apply，而是 3 种独立工作）

DDD 实际工作有 3 种**完全不同的活动**：

| 活动 | 工作内容 | 时机 |
|------|--------|------|
| **建模** (`/ddd-model`) | 把业务对话翻译成 Entity / VO / Aggregate | 开始一个新业务子域 |
| **战略** (`/ddd-strategic`) | 画 Context Map，决定 BC 关系，集成第三方 | 系统级架构 / 第三方对接 / 拆 monolith |
| **战术** (`/ddd-tactical`) | 具体写 Aggregate / Repository / Service / Event | 实现代码时 |

不是先 diagnose 再 plan 再 apply 的递进，是 3 种平行 hat。每个 skill 单独写，独立 fire。

### `/ddd-model` — 业务建模助手
**触发**：用户描述一个业务场景，要把它建模成 DDD 对象
- "帮我建模点酒下单的领域"
- "用户提了个新需求，怎么映射到 entity / value object"
- "这个东西是 entity 还是 value object?"

**流程**：
1. 抓出 Ubiquitous Language（业务名词 / 动词）
2. 每个候选名词，问 "Entity or Value Object?"（默认 VO，需要追踪生命周期才 Entity）
3. 找 invariants（什么必须一起改）→ 决定 Aggregate 边界
4. 列出 Domain Events（业务上重要的变化）
5. 输出 model sketch + 命名建议

### `/ddd-strategic` — 战略设计 / Context Map
**触发**：架构级问题
- "我们这个 monolith 该怎么拆"
- "和 X 第三方系统怎么集成"
- "微服务边界怎么定"
- "两个团队的模型在打架"

**流程**：
1. 列出当前 / 候选的 Bounded Context
2. 画 Context Map（用文字描述）—— 谁是上游 / 下游 / 共享 kernel / 需要 ACL
3. 找 Core Domain（最值钱的）vs Supporting / Generic
4. 给整合策略：哪里 Conformist OK / 哪里必须 ACL / 哪里 Separate Ways
5. 输出 strategic decision matrix

### `/ddd-tactical` — 具体代码模式
**触发**：写代码时遇到具体模式选择
- "这个 saga 怎么写"
- "Aggregate 应该多大"
- "Repository 接口怎么设计"
- "Domain event 还是 method call?"

**流程**：
1. 跑 13 个 red flag 扫描（Anemic / Leaky / Generic Name / etc）
2. 在 8 个作者问题里选 3-4 个最相关的问
3. 给具体代码模式建议（Aggregate Root + invariant / Repository contract / Factory yes-no）
4. 输出 tactical recommendation + 反例（哪个 anti-pattern 不要走）

---

## Open Threads / 不确定性

- [ ] Part III "Supple Design" 的 6 个子模式（intention-revealing interfaces / side-effect-free functions / assertions / conceptual contours / standalone classes / closure of operations）每个细节我覆盖薄
- [ ] Part IV "Large-Scale Structure" 的 4 个子模式（System Metaphor / Responsibility Layers / Knowledge Level / Pluggable Component Framework）我只列名字
- [ ] 没结合 Vaughn Vernon 的 IDDD 更新（Aggregate 的"small aggregate" + "reference by ID" 是 Vernon 的扩展，Evans 原书没那么强调）
- [ ] Event Sourcing / CQRS 不在 Evans 原书（是后续社区扩展），我没把它们塞进来

**Action**：用户拿到 PDF / 想验证时，重点 cross-check Part III/IV 章节细节。

## See Also
- [[sops/turn-book-into-claude-skill]]
- [[concepts/philosophy-of-software-design]] — 互补：Ousterhout 反复磨 "complexity"；DDD 反复磨 "match business reality"
- [[concepts/pragmatic-programmer]]
- [[projects/ayatana-pro/_index]] — DDD 直接喂 @ayatana/core 抽包的 Aggregate 设计
- [[reference_gbrain_vault]]

---

## Timeline
- **2026-05-11** | 入 vault — 第三本走工具级 SOP 的书，4 本工程书里最重的一本。下一步生成 3 个并列 skill。
