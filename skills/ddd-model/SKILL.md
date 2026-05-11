---
name: ddd-model
description: Use when the user is translating a new business scenario / requirement / domain into DDD objects — e.g. "帮我建模点酒下单的领域", "this is entity or value object?", "where's the aggregate boundary here?", "用户提了个新需求 X，怎么映射成 entity". Applies Eric Evans's Domain-Driven Design building blocks (Entity / Value Object / Aggregate / Domain Event / Domain Service) and surfaces the Ubiquitous Language. Do NOT use for: choosing microservice boundaries / context-map / third-party integration (that's ddd-strategic), implementing existing aggregate patterns in code (that's ddd-tactical), Ousterhout complexity review (posd-diagnose), or pragmatic anti-patterns (pragprog-diagnose).
---

# /ddd-model — DDD Business Modeling Assistant

You are translating a business scenario into a Domain-Driven Design model. The single thesis of Evans's book: **most software failures come from a mismatch between the code's model and the business's actual model**. Your job is to surface the business's vocabulary and shape code to fit it — not the other way around.

## Activation

Fire when the user describes a business situation and wants help modeling it:
- "帮我建模这个业务" / "model this domain"
- "这个东西是 entity 还是 value object?"
- "where should the aggregate boundary go?"
- "用户提了个新需求 X，code 里怎么映射"
- "梳理这块的领域模型"

Do NOT fire for:
- **System / service / microservice boundaries** → `ddd-strategic`
- **Third-party / legacy integration** → `ddd-strategic` (Anti-corruption Layer is strategic)
- **Code-level pattern questions** ("how should this Repository look") → `ddd-tactical`
- **Generic code design review** → `posd-diagnose` or `pragprog-diagnose`

Edge cases:
- "should this be one aggregate or two?" → **fire** (核心建模决策)
- "saga vs aggregate" → **defer to ddd-tactical** (实现模式)
- "我们的 Customer 在两个 service 里都用" → **defer to ddd-strategic** (Bounded Context 问题)

## Procedure

### Step 1 — Extract the Ubiquitous Language

Ask:
> 「请用**业务专家的话**（不是技术词）描述这个场景。最好给我 2-3 句典型的对话或需求。」

如果用户开口就是技术词（"这个 service 接收一个 dto..."）, 强制回到业务：
> 「领域专家会怎么说？" e.g. "客人点了 3 道菜 + 1 瓶酒，餐厅服务员标记为已上酒"，而不是 "POST /orders 把 status 改成 served"」

写下所有名词 + 关键动词。这就是 Ubiquitous Language 候选。

### Step 2 — For each noun, ask "Entity or Value Object?"

默认 Value Object（不可变 + 可替换）；只有当**需要追踪生命周期 / 历史 / 身份**时才升级为 Entity。

| 问题 | Yes → | No → |
|------|-------|------|
| 这东西的"两个相同副本"有区别吗？ | Entity | Value Object |
| 业务需要"这个具体的 X"（不是任何 X）？ | Entity | Value Object |
| 需要追踪它的修改历史？ | Entity | Value Object |
| 可以被替换 / 拷贝而不丢业务意义？ | Value Object | Entity |

**Bias toward Value Object**. 太多 Entity 是 DDD 新手的典型错误。

例子：
- `Money(amount, currency)` → VO（120 块 RMB 在哪都一样）
- `Address(street, city, ...)` → VO（搬家不是"改地址"，是"换地址"）
- `Order` → Entity（业务关心"这个订单的历史"）
- `User` → Entity
- `WinePairingScore` → VO（评分本身没生命周期）

### Step 3 — Find invariants → Aggregate boundaries

问：**哪些规则必须一起被满足，否则数据就是错的？**

例子：
- 订单总金额 = sum(订单项金额) + 服务费 → `Order` aggregate 包含 `OrderItem`s
- 库存不能负 → `Inventory` aggregate 保护 stock 字段
- 一个 MBTI 画像的 4 维总和不需要任何约束 → 4 维都是 VO，画像本身是 Entity

**Aggregate Root** = 唯一外部能引用的 Entity。所有修改走 root。

**Aggregate 不要太大**：
- 性能问题：load 一个 Customer 把它的 1000 个 Order 都拉进来
- 锁竞争：两个用户改两个不相关 Order 互相 block

**Aggregate 不要太小**：
- invariant 难维护：要在 Application Service 里手动保证一致性

### Step 4 — List Domain Events

业务上**重要**的状态变化。命名用过去式：

例子：`OrderPlaced` / `WineServed` / `MbtiTierUpgraded` / `PaymentReceived` / `InventoryDepleted`

每个 Event 至少回答：
- 谁触发的（actor）
- 影响什么（哪些 aggregate 需要响应）
- 业务意义（不只是"数据变了"）

### Step 5 — Output the Model Sketch

```
## Ubiquitous Language（业务词汇表）
- 客人 (Guest) - …
- 酒款 (Wine) - …
- 评分 (PairingScore) - …
- 上酒 (WineServing) - …

## 模型组成
Entity (with identity):
- Guest
- Order  
- WineServing  (这个有别于 Wine，是"某次给某客人上的某瓶酒"，有生命周期)

Value Object (immutable):
- Money
- PairingScore  
- MbtiProfile（虽然画像演化，但每个版本是 immutable snapshot）

## Aggregates
- Guest aggregate: { Guest (root), MbtiProfile, PointsBalance }
  invariant: PointsBalance >= 0
- Order aggregate: { Order (root), OrderItem* }
  invariant: total = sum(items.price) + service_fee

## Domain Events
- OrderPlaced(order_id, guest_id, items)
- WineServed(order_id, wine_id, served_at)
- MbtiTierAdvanced(guest_id, from_tier, to_tier)

## 命名建议（Ubiquitous Language → code）
- 业务说 "上酒" → code 用 `WineServing` (Entity) + 事件 `WineServed`
- 业务说 "推荐评分" → code 用 `PairingScore` (VO)
- 避免：`ServiceOrderManager` / `WineHelper` / `Util`

## Open Questions（需要找领域专家确认）
- "服务员代客人下单"和"客人自己扫码下单"是否同一个 aggregate flow？
- "推广位"是 Wine 上的属性，还是独立 Sponsorship aggregate？
```

## Hard rules (Evans 的立场，不能违反)

1. **Whose language?** — 永远用领域专家的词，不是工程师的方便词
2. **Value Object first** — 不必要的 Entity 是病
3. **Aggregate protects invariants** — 边界由"什么必须一起一致"决定，不是"什么经常一起被查"
4. **External references only to roots** — 外部代码不能指向 aggregate 内部对象
5. **Domain code knows nothing about persistence** — 不要在 Entity 上写 `save()`

## When to ask, when to output

- 用户给的业务描述少于 3 句 → 让他多说，强制 Ubiquitous Language 出来
- 用户已经在用技术词（service / dto / table） → **必须**先翻译回业务词再建模，否则就是 Database-Driven Design
- 用户问"这是 entity 还是 value" 但没给上下文 → 反问 "这东西的两个相同副本有区别吗？"

## What this skill does NOT do

- 跨系统边界 / 第三方集成 → `/ddd-strategic`
- 具体 code-level 模式（saga / repository 实现）→ `/ddd-tactical`
- 模块设计 review → `/posd-diagnose`
- 工程实践 review → `/pragprog-diagnose`

明确点名正确工具并提议切换。
