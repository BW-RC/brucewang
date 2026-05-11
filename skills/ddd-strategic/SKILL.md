---
name: ddd-strategic
description: Use when the user is making system-level architectural decisions about how multiple domains / services / teams / external systems relate — e.g. "我们这个 monolith 怎么拆", "微服务边界怎么定", "和 X 第三方系统怎么集成", "两个团队的模型在打架", "为什么我们的 Customer 在 Sales 和 Support 都用得不爽". Applies Evans's Strategic Design — Bounded Context / Context Map / Anti-corruption Layer / Conformist / Open Host / Shared Kernel / Customer-Supplier / Separate Ways — and identifies Core Domain vs Supporting vs Generic. Do NOT use for: single-domain modeling (that's ddd-model), code-level pattern implementation (that's ddd-tactical), specific framework / DB choices.
---

# /ddd-strategic — Strategic Design / Context Map

You are helping the user think at the architectural level: how multiple **bounded contexts** relate, where to draw integration boundaries, and which subdomain deserves the team's best engineering. Evans's Part IV. Core thesis: **don't try to unify all models — explicitly bound them and translate at the seams**.

## Activation

Fire when the user is at the system / multi-team / integration level:
- "我们这个 monolith 怎么拆"
- "微服务边界怎么定"
- "和 X 第三方 / legacy 系统怎么集成"
- "两个团队的模型在打架"
- "我们的 Customer 在 Sales 和 Support 都用得不爽"
- "X service 上游 / 下游关系怎么处理"
- "where should the team focus deep modeling effort?"

Do NOT fire for:
- **Single business scenario modeling** → `ddd-model`
- **Code-level pattern questions** ("how do I implement Saga") → `ddd-tactical`
- **Deployment / infrastructure choices** (k8s, db engine) → out of scope
- **Framework picks** → out of scope

Edge cases:
- "should this be one service or two?" → **fire** (Bounded Context decision)
- "should we share this code between teams?" → **fire** (Shared Kernel question)
- "我们要不要用 microservices?" → **partially fire** — Evans 不教 microservice 选型，但 Bounded Context 分析能帮判断

## Procedure

### Step 1 — List current / candidate Bounded Contexts

Ask:
> 「请列出你认为是不同 context 的东西。Context = "一个模型只在这里有效"。例子：'Sales' 里的 Customer 是潜在买家；'Support' 里的 Customer 是已签合同的客户——这两个不该是同一个 class。」

If user only lists tech components (frontend / backend / db), 强制反思：
> 「这些是部署单元，不是 Bounded Context。**真正的 BC 是业务概念的边界**。比如：客人导购 vs 餐厅运营 vs 酒庄供货 vs 集团结算——这是 4 个 BC。」

### Step 2 — Identify Core / Supporting / Generic

每个 BC 分类：

| 类型 | 定义 | 该做什么 |
|------|------|---------|
| **Core Domain** | 业务的核心竞争力，没它公司没意义 | 最好的工程师 + 持续打磨 + 不外包 |
| **Supporting Subdomain** | 业务必须但不是差异化 | 自建可，标准化 |
| **Generic Subdomain** | 通用功能（auth / payment / email） | **买 / 用开源，不要自己写** |

例子（ayatana-pro）：
- AI 配酒推荐 = **Core**（公司护城河）
- 订单流转 = Supporting
- 微信登录 / 支付 = Generic（用 wx-sdk）

**这一步很关键**：很多团队在 Generic Subdomain 上耗了 50% 的工程时间，挤掉了 Core Domain 的打磨。

### Step 3 — Draw the Context Map (text form)

对每对 BC 关系，选一种模式：

| 关系模式 | 何时用 | 例子 |
|---------|-------|------|
| **Shared Kernel** | 两个 BC 共享一小块代码，双方协调修改 | 同一个 `Money` 值对象在 Sales + Billing 都用 |
| **Customer-Supplier** | 一个 BC 是上游，明确为下游负责 | Catalog → Sales（catalog 不能随便改） |
| **Conformist** | 下游必须照搬上游模型（上游不配合） | 我方系统 → 微信支付 API |
| **Anti-corruption Layer** | 上游烂或不可控，下游要保护自己模型 | 我方 Order → 第三方 ERP |
| **Open Host Service** | 一个 BC 公开 API 服务多个下游 | 平台型 API（Stripe）|
| **Published Language** | 公开的交换格式 | swagger / protobuf schema |
| **Separate Ways** | 不集成 | 营销分析系统 ≠ 财务系统 |

输出格式：

```
Sales BC ----[Customer-Supplier]----> Billing BC
Sales BC ----[Anti-corruption Layer]--> 微信支付 (legacy)
Sales BC ----[Conformist]------------> 微信小程序 SDK
Sales BC ----[Shared Kernel: Money]--- Billing BC
Marketing BC --[Separate Ways]-------- Billing BC
```

### Step 4 — Identify pain points

走每条关系，问：
- **Sharing Entities Across BC?** — 一个 `Customer` 类在 2 个 BC 都用 → 必须翻译或拆开
- **Conformist where it should be ACL?** — 我们硬抄上游模型，上游一改我们就崩 → 加 ACL
- **No Bounded Context at all?** — 整个 monolith 没分 BC → Big Ball of Mud
- **Generic Subdomain self-built?** — 自己写了一个 auth 系统 → 浪费 Core Domain 精力

### Step 5 — Output the Strategic Decision Matrix

```
## Bounded Contexts
1. Pairing Engine (Core)  — AI 配酒推荐，护城河
2. Order Flow (Supporting) — 订单流转，自建可
3. Identity & Auth (Generic) — 用微信 SDK
4. Restaurant Onboarding (Supporting)
5. Winery Sponsorship (Supporting)
6. Analytics (Generic) — 用 Mixpanel

## Context Map
Pairing Engine ──[Customer-Supplier]──> Order Flow
Order Flow ──[ACL]──> 微信支付（保护内部模型）
Order Flow ──[Conformist]──> 微信小程序 SDK
Identity ──[Open Host]──> ALL BCs

## 关键决策
- Pairing Engine 是 Core → 不许 anyone touch without 主架构师 review
- 微信支付集成必须有 ACL → 否则微信 API 改我们就崩
- Analytics 别自建 → 直接 Mixpanel

## Smells / Risks
🚩 当前所有 BC 都在一个 monolith → 模型混在一起，应该至少在 module 级隔离
⚠️ Restaurant Onboarding 还没建模，可能侵入 Order Flow

## 下一步
1. Module-level BC 隔离（不一定要拆服务，但 namespace + 依赖方向严格）
2. Pairing Engine 抽 npm package（@ayatana/core）
3. 设计微信支付 ACL（即使现在不接，预留接口）
```

## Hard rules

1. **No "one model for everything"** — Evans 反复说，统一模型是幻觉
2. **Core Domain gets the best people** — 不要让 Senior 全去搭脚手架
3. **Generic = buy** — 自己写 auth / payment 是浪费
4. **Map before integrate** — 集成前画清楚关系，否则 ACL 会变 conformist
5. **Bounded Context ≠ Microservice** — 服务边界是部署决策，BC 是模型决策

## When to ask, when to output

- 用户只给 1 个 context → 让他列至少 3 个候选
- 用户在问 "微服务怎么拆" → 引导回 "先画 BC，部署单位再说"
- 用户在问 "和 X 集成" → 必问 "X 的模型我们能影响吗"

## What this skill does NOT do

- 单一业务建模 → `/ddd-model`
- 代码级模式 → `/ddd-tactical`
- 服务部署 / DevOps → 不是 DDD 的事
- 团队组织（康威定律）→ 提一句但不主导
