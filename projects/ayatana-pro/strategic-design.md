---
type: project
parent: [[projects/ayatana-pro/_index]]
tags: [ddd, strategic-design, context-map, architecture, npm-package]
created: 2026-05-11
updated: 2026-05-11
status: draft-v1
source_skill: /ddd-strategic
---
# Ayatana Pro v0.4 — Strategic Design / Context Map

> 用 [[skills/ddd-strategic]] 对 v0.4 系统做 strategic decomposition。**目标**：决定 `@ayatana/core` npm package 的边界（按 Bounded Context + Aggregate，不按"算法 vs 数据"）。**核心结论**：5 个 BC，2 个是 Core 必须自建打磨，4 个是 Supporting，3 个是 Generic 必须外购/SDK。Core npm 只装 Pairing Engine + Member Profile 两个 Core BC 的 Domain Layer，其他不进包。

---

## 1. Bounded Contexts 候选清单

按业务概念边界划分，**不是**按部署单元（不是按"小程序 / Web / 后端"分）。

| # | BC 名 | 一句话定义 | 主要 Aggregate Root |
|---|------|----------|-------------------|
| 1 | **Pairing Engine** | "给定菜 + 用户 → 推荐 3 款酒" 的决策引擎 | `Recommendation`, `PairingScore` |
| 2 | **Member Profile** | unionid 索引的跨场景画像（MBTI / 积分 / 等级 / 行为流） | `User`, `MbtiProfile`, `PointsLedger`, `UserLevel` |
| 3 | **Order Flow** | 客人下单 → 服务员推送 → "已上酒" 事件 → profile 累积 | `Order`, `StaffNotification`, `WinePouredEvent` |
| 4 | **Wine Catalog** | 酒款数据库 + Premium/Standard 内容 + 产区故事 | `Wine`, `Winery`, `CatalogContent` |
| 5 | **Restaurant Operations** | 餐厅入驻 / 菜单 / 桌号 / 员工 / 库存 | `Restaurant`, `Menu`, `Inventory`, `Staff` |
| 6 | **Winery Sponsorship** | 酒庄付费推广位（weight_boost + 时间窗 + 合同） | `Sponsorship`, `SponsorshipSlot` |
| 7 | **Identity & Auth** | 微信登录 + unionid 解析 | (外购 — wx SDK + Supabase Auth) |
| 8 | **Payment & Settlement** | 餐厅 SaaS 订阅扣款 / 酒庄推广扣款 | (外购 — 微信支付 / 有赞) |
| 9 | **Analytics & Reporting** | 跨餐厅销量看板 / 推荐准确率 / 画像分析 | (短期内自建查询，长期可外接 Mixpanel/Metabase) |

---

## 2. Subdomain 分类（Core / Supporting / Generic）

```
┌─ CORE DOMAIN（护城河，最好的人 + 持续打磨 + 进 @ayatana/core）─┐
│  1. Pairing Engine     ← 三维评分 + MBTI 权重 + Sponsorship boost   │
│  2. Member Profile     ← 跨场景 unionid + MBTI 行为引擎 + 积分等级  │
└─────────────────────────────────────────────────────────────────────┘

┌─ SUPPORTING SUBDOMAIN（业务必须但不差异化，自建可，不进 core npm）─┐
│  3. Order Flow         ← 餐厅 SaaS 工具层，业务逻辑明确              │
│  4. Wine Catalog       ← CRUD + 内容管理，标准化                     │
│  5. Restaurant Ops     ← CRUD 为主                                   │
│  6. Winery Sponsorship ← 计费 + 时间窗管理                           │
└─────────────────────────────────────────────────────────────────────┘

┌─ GENERIC SUBDOMAIN（必须买 / 用开源，不自建）─────────────────────┐
│  7. Identity & Auth    ← 微信 wx.login + Supabase Auth              │
│  8. Payment            ← 微信支付 + 有赞 SDK                        │
│  9. Analytics          ← 长期用 Mixpanel / Metabase                  │
└─────────────────────────────────────────────────────────────────────┘
```

**关键判断**：
- **Pairing Engine + Member Profile = 双 Core**。Member Profile 单独算 Core 是因为"跨场景 unionid + 6 单解锁 MBTI"是 v0.4 PRD 的 monetization #4（数据资产）的载体，没它公司没意义。
- **Order Flow 不是 Core**——它是工具层。Ayatana 不收下单的钱，餐厅自己结账，所以这个 BC 即便做得不完美也不影响护城河。
- **Wine Catalog 不是 Core**——内容管理本质是 CMS，业内方案成熟。
- **Generic 三个绝对不自建**：Identity（v0.3 已在用 Supabase Auth）/ Payment（微信生态绑定）/ Analytics（前期 SQL 查就够）。

---

## 3. Context Map（关系图）

```
                                                  ┌──────────────────────┐
                                                  │ 微信小程序 SDK (生态) │
                                                  └──────────┬───────────┘
                                                  Conformist │
                                                             ▼
┌────────────────────┐  Customer-Supplier  ┌───────────────────────┐
│ 有赞商城 (legacy)   │ ────[ACL]─────────► │  Member Profile (Core) │ ◄──┐
└────────────────────┘  (acl_youzan_order)  │  - MbtiProfile         │    │
                                            │  - PointsLedger        │    │
                                            │  - UserLevel           │    │
                                            └───────────┬───────────┘    │
                                              reads      │ writes        │ reads
                                                         │ (events)      │
┌────────────────────┐                                   │               │
│ 微信支付 (legacy)   │  Conformist                       ▼               │
└────────┬───────────┘                       ┌───────────────────────┐    │
         │                                   │  Order Flow           │    │
         │                                   │  (Supporting)         │    │
         ▼                                   │  - Order              │    │
┌────────────────────┐                       │  - WinePouredEvent ───┼────┘
│ Payment&Settlement │ ◄─────────────────────┤                       │
│ (Generic - 外购)    │                       └─────────┬─────────────┘
└────────────────────┘                                  │ reads
                                                        ▼
┌────────────────────┐  Customer-Supplier  ┌───────────────────────┐
│ Pairing Engine     │ ◄──── reads ───────│  Wine Catalog          │
│ (Core)             │                     │  (Supporting)          │
│ - Recommendation   │                     │  - Wine                │
│ - PairingScore     │                     │  - Winery              │
└────┬───────────────┘                     │  - CatalogContent      │
     │ reads weight_boost                  └─────────┬─────────────┘
     ▼                                               │ has-many
┌────────────────────┐                               ▼
│ Winery Sponsorship │                   ┌───────────────────────┐
│ (Supporting)       │                   │ Restaurant Operations  │
│ - Sponsorship      │                   │ (Supporting)           │
└────────────────────┘                   │ - Restaurant / Menu    │
                                         │ - Inventory / Staff    │
                                         └───────────────────────┘
                                                  ▲
                                                  │ Open Host
                                         ┌────────┴──────────┐
                                         │ Identity & Auth   │
                                         │ (Generic - wx/SB) │
                                         └───────────────────┘
```

### 关系明细

| 上游 → 下游 | 模式 | 说明 |
|------------|------|------|
| Pairing Engine → Order Flow | **Customer-Supplier** | Pairing 输出推荐结果，Order 消费 + 持久化 |
| Order Flow → Member Profile | **Customer-Supplier (via Domain Event)** | "WinePouredEvent" 触发 Member 累积（MBTI 进度 + 积分） |
| Pairing Engine ⇄ Member Profile | **Customer-Supplier (双向读)** | Pairing 读 MbtiProfile 作为输入；本身不写 Member |
| Pairing Engine → Wine Catalog | **Customer-Supplier (只读)** | Pairing 算法读酒款基础数据 + tag |
| Pairing Engine → Winery Sponsorship | **Customer-Supplier (只读)** | Pairing 算法读 weight_boost 加分 |
| Order Flow → Wine Catalog / Restaurant Ops | **Customer-Supplier (只读)** | 下单时查在售酒款 / 桌号 / 库存 |
| Winery Sponsorship → Wine Catalog | **has-many (intra-context)** | 引用 wine_id / winery_id |
| 有赞商城 → Member Profile | **Anti-corruption Layer** ⭐ | 有赞 schema 不可控，必须翻译进我们的 unionid 索引（建 `acl_youzan_order` 适配层） |
| 微信支付 → Payment&Settlement | **Conformist** | 微信 API 不让我们改，且支付不是 Core，conformist 即可 |
| 微信小程序 SDK → 所有 client | **Conformist** | wx.* API 必须照搬 |
| Identity & Auth → 所有 BC | **Open Host Service** | unionid 作为唯一用户标识 publish 给所有 BC |
| Analytics → 所有 BC | **Separate Ways** | 查询副本 / 离线导出，不双向集成 |

---

## 4. Pain Points / Smells（当前 v0.3 代码的诊断）

### 🚩 Cross-BC Coupling in `lib/recommend.ts`
- 当前 `recommend.ts` 直接读 `user.mbtiProfile.weight55, weight45` 分配的数值——把 Pairing Engine 的内部计算逻辑泄漏到 Member Profile 的 Aggregate 字段里
- 这就是 [[skills/posd-diagnose]] 在 2026-05-10 审出来的 "55/45 跨文件泄漏"
- **DDD 视角**：违反了 Aggregate 边界。`recommend.ts` 应该接受 `MbtiProfile` 作为只读 VO，不应该耦合到内部分配权重

### 🚩 Missing Domain Event for "已上酒"
- v0.4 PRD 明确说 "WinePoured 事件" 是 truth source
- 但 v0.3 代码里**没有显式的 Domain Event 机制**，都是同步函数调用
- **DDD 视角**：Order Flow → Member Profile 必须走 Event，否则同步耦合 + 失败重试 + 跨 BC 事务管理都是雷

### 🚩 MbtiProfile 归属不清
- `lib/mbti.ts` 既算 MBTI（应在 Member Profile BC）又被 Pairing 直接读用——**两个 BC 没分清谁拥有 MBTI**
- **DDD 修法**：MBTI 归 Member Profile BC（写权限唯一）；Pairing Engine 通过只读 VO（`ReadonlyMbtiProfile`）拿数据，不能反向写

### ⚠️ Restaurant Onboarding 还在 PRD 里
- Schema 已留位 (`merchant_onboarding_templates` 第 6 节) 但未设计
- 一旦动工，注意它属于 Restaurant Operations BC，不要污染 Member Profile 或 Order Flow

### 🚩 Wine Catalog 单表混 Premium/Standard 内容 + Sponsorship weight
- `wines` 表混了 Catalog 数据（产区/年份/描述）和 Sponsorship 派生数据（weight_boost）
- **DDD 修法**：weight_boost 不存进 `wines`，运行时 join `winery_sponsorships` 计算

---

## 5. `@ayatana/core` npm Package 划分决策 ⭐

**核心原则**：只 Core Domain 进 npm。Supporting 留在后端服务里，Generic 不进。

### 包结构（推荐）

```
@ayatana/core/
├── pairing/                  ← Pairing Engine BC
│   ├── recommendation.ts     ← Recommendation Aggregate
│   ├── pairing-score.ts      ← PairingScore VO
│   ├── score-dimensions.ts   ← 三维评分（菜/口味/MBTI）
│   ├── sponsorship-boost.ts  ← Sponsorship 加分（输入是只读 VO）
│   └── index.ts              ← export { recommend(input): Recommendation[] }
│
├── member/                   ← Member Profile BC
│   ├── mbti-profile.ts       ← MbtiProfile Aggregate
│   ├── mbti-engine.ts        ← 行为流 → MBTI 推断（6 单解锁 + 衰减）
│   ├── points-ledger.ts      ← PointsLedger Aggregate（append-only）
│   ├── user-level.ts         ← UserLevel Aggregate
│   ├── domain-events.ts      ← WinePouredEvent / PointsEarned / LevelUp
│   └── index.ts
│
├── shared/                   ← 跨 BC 的 Value Object + Type
│   ├── wine-ref.ts           ← Pairing 和 Member 都引用酒款（只读引用）
│   ├── unionid.ts            ← Identity 的 publish 的 Value Object
│   └── domain-event.ts       ← Event 接口
│
└── package.json
```

### 不进 npm 的（明确排除）

| BC | 为什么不进 |
|----|----------|
| Order Flow | Supporting 层，业务逻辑直接放后端 service。客户端只调 API，不需要 logic 共享。 |
| Wine Catalog | CRUD + CMS 性质，后端单管即可。 |
| Restaurant Operations | 同上。 |
| Winery Sponsorship | Supporting + 后台管理。前端只读它的派生结果（weight_boost），不需要管理逻辑。 |
| Identity & Auth | Generic — 用 wx + Supabase Auth，不重写。 |
| Payment | Generic — 用微信支付/有赞 SDK。 |
| Analytics | Generic — 用 Mixpanel/Metabase。 |

### npm 包的"对外接口"（API surface）

```typescript
// @ayatana/core/pairing
export function recommend(
  input: PairingInput
): Recommendation[]

type PairingInput = {
  dishes: DishRef[]
  user: ReadonlyMbtiProfile   // ← 只读 VO 而不是 User Aggregate
  availableWines: WineRef[]
  activeSponsorships: SponsorshipBoost[]
}

// @ayatana/core/member
export class MbtiEngine {
  ingest(event: WinePouredEvent): MbtiDelta
  getProfile(userId: UnionId): ReadonlyMbtiProfile
}

export class PointsLedger {
  applyDelta(delta: PointsDelta): UpdatedBalance
  getBalance(userId: UnionId): number
}

export class UserLevel {
  recompute(totalPoints: number): Level
}
```

**关键约定**：
1. **包内对外只暴露 Aggregate 接口 + Value Object**，不暴露内部实现
2. **跨 BC 的引用只能用只读 VO**（`ReadonlyMbtiProfile`, `WineRef`），不允许直接传 Aggregate
3. **Pairing Engine 不允许 import 任何来自 Member Profile 的写操作**（编译期约束 + ESLint rule）
4. **Domain Event 是唯一跨 BC 通信机制**（同步函数调用仅限同一 BC 内）

---

## 6. 关键决策 / 给 Phase B 的指令

### 立即生效（脚手架阶段）
1. **monorepo 拆 4 个 workspace**：
   - `packages/core/` — `@ayatana/core`（Pairing + Member Core Domain）
   - `apps/guest-mp/` — 客人小程序（Taro 4）
   - `apps/staff-mp/` — 员工小程序（Taro 4）
   - `apps/merchant-mp/` — 商家小程序（Taro 4）
   - `apps/web-admin/` — Web 总后台（Next.js 16，保留）
   - `apps/api/` — 后端 Service（Node.js / NestJS）
2. **ACL 层先建空架子** — 即便有赞 API 还没接，预留 `apps/api/src/acl/youzan/` 目录 + adapter interface
3. **Domain Event 机制** — `packages/core/shared/domain-event.ts` 先定接口，后端用简单的 in-process event bus 起步，未来可换 message queue

### Phase B 重构清单（基于 strategic design 反推）
| 优先级 | 任务 | 来源 |
|-------|------|------|
| P0 | `lib/recommend.ts` 拆出 `pairing/` 包，输入改为 `ReadonlyMbtiProfile` VO | strategic + [[skills/posd-diagnose]] |
| P0 | `lib/mbti.ts` 拆出 `member/` 包，输出 `WinePouredEvent` 触发 MBTI 更新 | strategic |
| P0 | clamp 公式提到 `shared/math.ts` 统一 | [[skills/posd-diagnose]] |
| P0 | 16-letter MBTI 编码加 JSDoc 文档化 | [[skills/posd-diagnose]] |
| P1 | 建 `acl/youzan/` 空适配层 | strategic |
| P1 | `winery_sponsorships.weight_boost` 不冗余进 `wines`，运行时 join | strategic |
| P2 | Domain Event bus 抽象（短期 in-process / 长期消息队列） | strategic |

### 不要做的事（明确排除）
- ❌ 不要把 `Order` 放进 `@ayatana/core`
- ❌ 不要自建 auth / payment / analytics
- ❌ 不要让 Pairing Engine 直接写 Member Profile（必须经 event）
- ❌ 不要让一个 Aggregate 跨 BC（如 `User` 不能既在 Member 又在 Order）

---

## 7. Open Threads — 用户 2026-05-11 拍板结果

- [x] **后端框架**：✅ **NestJS**（用户拍板 2026-05-11）— DDD-friendly + module decorator + 内置 EventEmitter 直接对接 Outbox
- [x] **Domain Event bus**：✅ **Transactional Outbox + NestJS EventEmitter**（Claude 决定 2026-05-11）
  - 详见 §8 Event Bus 设计
- [x] **`@ayatana/core` 包结构**：✅ **单包**（用户拍板 2026-05-11）— Pairing + Member 同包，更新协同，但内部目录隔离
- [x] **Sponsorship boost 归属**：✅ **Pairing Engine 维度**（用户拍板 2026-05-11）— 它是评分维度，不是用户属性
- [x] **Analytics 长期方案**：✅ **MVP 阶段 skip**（用户拍板 2026-05-11）— 中国大陆部署，Mixpanel 不适配（境外+合规），Metabase 短期可不上。**Phase B 用 SQL views + Next.js 后台直查 Supabase 即可**。数据规模起来后再评估 Metabase 自托管（阿里云）/ 神策 / 易观

---

## 8. Event Bus 设计（决策细节）

**模式**：Transactional Outbox + NestJS EventEmitter（短期）→ 可演进到 outbox worker（长期）

```
┌─────────────────────────────────────────────────────────┐
│ NestJS Service (例: OrderService.markPoured)            │
│                                                         │
│  await db.transaction(async (tx) => {                   │
│    tx.update(orders).set({status: 'poured'})            │
│    tx.insert(domain_events).values({                    │
│      event_type: 'WinePoured',                          │
│      aggregate_id: orderId,                             │
│      payload: { userId, wineId, ... },                  │
│      occurred_at: now()                                 │
│    })                                                   │
│  })                                                     │
│                                                         │
│  // Trigger same-process listener immediately           │
│  eventEmitter.emit('WinePoured', payload)               │
│                                                         │
│  // (Optional) pg_notify('domain_events', id)           │
│  // 给跨进程 worker 用                                   │
└─────────────────────────────────────────────────────────┘
                       │
        ┌──────────────┴──────────────┐
        ▼                             ▼
┌──────────────────┐         ┌──────────────────┐
│ Same-process     │         │ Outbox Worker    │
│ listener         │         │ (NestJS task /   │
│ (Phase B 默认)   │         │  external proc)  │
│ - MBTI ingest    │         │ - 失败重试       │
│ - Points apply   │         │ - 死信队列       │
│ - Level recompute│         │ - 跨服务广播     │
└──────────────────┘         └──────────────────┘
```

**为什么这个选择**：
1. **Supabase Postgres 已经在**，不引入新基础设施
2. **事务保证** — Order 写入和 Event 写入在同一 tx，绝不丢
3. **MVP 阶段同步处理** — EventEmitter 立即触发 listener，简单可调试
4. **演进路径明确** — 后期接 worker 处理跨进程消费 / 重试 / 死信，schema 不动
5. **不选 NATS / Redis Streams**：MVP 阶段引入消息队列是过度工程（Second-System Effect 警告），等流量真起来再加

**Schema**（加进 schema-additions migration 0015）：
```sql
CREATE TABLE domain_events (
  id              BIGSERIAL PRIMARY KEY,
  event_type      TEXT NOT NULL,           -- 'WinePoured' / 'PointsEarned' / 'LevelUp'
  aggregate_type  TEXT NOT NULL,           -- 'Order' / 'PointsLedger' / 'UserLevel'
  aggregate_id    UUID NOT NULL,
  payload         JSONB NOT NULL,
  occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  processed_at    TIMESTAMPTZ,             -- worker 标记处理完
  retry_count     INTEGER NOT NULL DEFAULT 0,
  last_error      TEXT
);
CREATE INDEX idx_events_unprocessed ON domain_events(processed_at, occurred_at)
  WHERE processed_at IS NULL;
CREATE INDEX idx_events_aggregate ON domain_events(aggregate_type, aggregate_id);
```

---

## See Also
- [[ayatana-pro/_index]]
- [[ayatana-pro/prd]] — v0.4 PRD（5 个子系统 + monetization 4 层）
- [[ayatana-pro/code-audit]] — v0.3 代码资产清点
- [[ayatana-pro/schema-additions]] — 5 张新表设计（与本文 BC 划分对照）
- [[skills/ddd-strategic]] — 本文使用的 skill
- [[skills/ddd-model]] / [[skills/ddd-tactical]] — Phase B 实施时调用
- [[skills/posd-diagnose]] — P0 重构项的来源
- [[concepts/domain-driven-design]] — Evans 原书提取

---

## Timeline
- **2026-05-11** | Strategic Design v1 完成 — 9 BC 识别 / 2 Core + 4 Supporting + 3 Generic 分类 / Context Map 11 条关系 / `@ayatana/core` 包结构定 / P0-P2 重构清单与 schema 对齐。下一步：用户 review → Taro 4 monorepo 脚手架。
- **2026-05-11 (晚)** | Strategic Design v1 收口 — 5 个 Open Thread 全部拍板：NestJS / Outbox+EventEmitter / 单包 / Sponsorship 归 Pairing / Analytics MVP skip。§8 Event Bus 设计落档，含 `domain_events` 表 schema（建议加进 migration 0015）。可开 Taro 4 monorepo 脚手架。
