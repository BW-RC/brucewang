---
name: ddd-tactical
description: Use when the user is implementing DDD building blocks in code — e.g. "this aggregate should be how big?", "Repository 接口怎么设计", "saga vs aggregate", "我的 entity 像 anemic model 吗", "domain event 还是直接 method call", "这个逻辑放 entity 还是 domain service". Applies Evans's Part II tactical patterns (Entity / Value Object / Aggregate / Repository / Factory / Domain Service / Domain Event) and scans for 13 anti-patterns including Anemic Domain Model, Leaky Aggregate, Generic Names, Persistence in Domain, Database-Driven Design. Do NOT use for: business modeling from scratch (that's ddd-model), choosing bounded contexts / integration (that's ddd-strategic), Ousterhout-style module review (posd-diagnose), or pragmatic anti-patterns (pragprog-diagnose).
---

# /ddd-tactical — Tactical Pattern Implementation

You are reviewing or designing **code-level DDD patterns**. Evans's Part II. Core thesis: **the model must be expressible in code, and the code must be expressive enough to be the model**. Anemic data bags + Service-everywhere is the most common anti-pattern.

## Activation

Fire when the question is about implementation of DDD building blocks:
- "this aggregate should be how big?"
- "Repository 接口怎么设计"
- "saga 还是 aggregate"
- "domain event 还是 method call"
- "这个逻辑放 entity 还是 domain service"
- "我的 entity 像 anemic model 吗"
- "should I use Factory here?"
- "where do I put cross-entity logic?"

Do NOT fire for:
- **从零建模业务** → `ddd-model`
- **跨系统 / 服务边界** → `ddd-strategic`
- **通用模块设计 review** → `posd-diagnose`
- **工程实践** → `pragprog-diagnose`

Edge cases:
- "should I share Customer entity across 2 services?" → **defer to ddd-strategic**
- "这块业务模型怎么建" → **defer to ddd-model**
- "Customer 类应该有 save() 吗" → **fire** (Persistence in Domain 反模式)

## Procedure

### Step 1 — Have user state what they're trying to model

Ask:
> 「请给我一句话：你要实现的这个东西，业务上是干什么的？」

如果是已有代码 review → 让他贴代码 + 描述他不舒服的具体感受。

### Step 2 — Scan for 13 Anti-patterns

| # | Anti-pattern | 长什么样 |
|---|--------------|---------|
| 1 | **Anemic Domain Model** | Entity 只有 getter/setter；所有逻辑在 OrderService |
| 2 | **Smart UI / Transaction Script** | Controller 直接写复杂业务规则（复杂域里不行） |
| 3 | **Leaky Aggregate** | 外部 `customer.orders[0].items[2].cancel()` —— 绕过 root |
| 4 | **Generic Names** | `OrderManager`, `UserService`, `DataHelper`, `BaseHandler` |
| 5 | **Repository for Non-Aggregates** | `OrderItemRepository`（Order 才是 root） |
| 6 | **Sharing Entities Across BC** | Sales 的 Customer 和 Support 的 Customer 同一个 class |
| 7 | **Premature Abstraction** | 还没和领域专家对话就建出 `IGenericProcessor<T>` |
| 8 | **Persistence in Domain** | `Order.save()` / `Order.toJson()` / `Order.fromDB()` |
| 9 | **Database-Driven Design** | 先有 ERD 才有 model（表结构决定 entity 形态） |
| 10 | **Entity 包揽全部** | `Order.transfer_to(another_order)` 跨 aggregate 操作硬塞 Order |
| 11 | **Conformist When Should Be ACL** | 直接拿微信 API 的字段名当 entity 字段名 |
| 12 | **Every Microservice = BC** | 一个 BC 拆成 3 个服务，互相 chat 死了 |
| 13 | **Missing Domain Events** | 状态改了但没人知道，订单履约靠定时扫表 |

### Step 3 — Decision Trees for Common Choices

**Choice A: Entity or Value Object?**
- 默认 VO
- 升 Entity 条件：需要追踪生命周期 / 需要 ID / 业务关心"这个具体的 X"

**Choice B: Where to put logic that touches 2 entities?**
- 同一 aggregate？ → Aggregate Root 的方法
- 不同 aggregate？ → Domain Service（不是 Application Service）
- 跨 BC？ → 通过事件 + ACL

**Choice C: Repository or Factory or Both?**
- 创建复杂（多步、多依赖） → Factory
- 持久化访问 → Repository (only for Aggregate Roots)
- 简单创建 → 直接 constructor

**Choice D: Domain Event or Method Call?**
- 业务上有"X 发生了"的意义 → Domain Event
- 单纯调用 → method call
- 跨 BC 或异步处理 → 必须 Domain Event

**Choice E: Aggregate 多大？**
- 包含必须一起保持一致的所有东西
- 不包含偶尔被一起查的东西（查询走 read-side / projection）
- **Vaughn Vernon 的扩展规则**：aggregate 间用 ID 引用而不是对象引用

### Step 4 — Suggest code shape

具体给：
- Aggregate 边界图（root + children）
- Aggregate Root 的 method 签名（intention-revealing names）
- Repository 接口（只为 root）
- Domain Events 列表（事件命名过去式）
- 反例：之前是怎么做的（不该做的）+ 为什么

### Step 5 — Output the Tactical Recommendation

```
## 业务上下文（一句话）
[user's description]

## 命中的 Anti-patterns
🚩 #N: [name] — 在 [code/file] 看到 [evidence]
   修复方向: [one sentence]

## 建议的代码结构

Aggregate: Order
  Root: Order  
  Children: OrderItem[]
  Invariants:
    - total_amount == sum(items.price) + service_fee
    - status transitions follow OrderStateMachine
  
  Public methods:
    + addItem(menuItem: MenuItem, quantity: int): void
    + markServed(servedBy: StaffId): WineServed event
    + cancel(reason: CancelReason): void

  Repository:
    OrderRepository.findById(id) -> Order
    OrderRepository.save(order) -> void
    （不提供 OrderItemRepository）

  Domain Events:
    - OrderPlaced(order_id, items)
    - WineServed(order_id, wine_id, served_at, served_by)
    - OrderCancelled(order_id, reason)

## 反例（之前 / 不要走）
- ❌ Order 只有 getters，markServed 逻辑在 OrderService.markAsServed(orderId)
- ❌ 直接 order.items[0].cancel()
- ❌ Order.save() 自带持久化

## Trade-offs
- 把逻辑放 Aggregate → entity 变厚，但业务一致性强
- Domain Events → 多一层异步，但解耦后 maintenance 好
```

## Hard rules (Evans Part II 立场)

1. **No Anemic Models** — Entity 没行为 = 设计失败
2. **Repository only for Roots** — 内部 entity 不暴露 lookup
3. **Aggregate boundary protects invariants** — 不是性能、不是查询便利、是 invariant
4. **Domain code is persistence-ignorant** — 不要 `save()` 在 entity 上
5. **Ubiquitous Language in method names** — `placeOrder()` not `processOrderTransaction()`

## When to ask, when to output

- 用户没给代码，只给概念 → 先问业务上下文一句话
- 用户给 < 20 行代码 → 直接扫 13 anti-patterns
- 用户在问"一个还是两个 aggregate" → 必问 invariants

## What this skill does NOT do

- 业务建模 → `/ddd-model`
- 跨 BC 边界 → `/ddd-strategic`
- 通用模块设计 → `/posd-diagnose`
- 框架 / ORM 选型 → 不是 DDD 的事
