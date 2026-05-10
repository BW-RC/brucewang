---
type: project
parent: [[projects/ayatana-pro/_index]]
tags: [schema, sql, supabase, migration, v0.4]
created: 2026-05-10
updated: 2026-05-10
status: draft-pending-review
---
# Ayatana Pro v0.4 — Schema Additions

> 在 v0.3 已有 9 张表的基础上，v0.4 微信小程序 + 会员中台 + 酒庄推广 + 连锁汇总需要的增量。**此文档为 draft，等用户 review → 再上 Supabase migration。**

## v0.3 已有的 9 张表（仅作 reference，不动）
restaurants / dishes / wineries / wines / restaurant_wines / users / mbti_profiles / user_behaviors / orders / staff / staff_commissions / qrcodes

## v0.4 增量 — 5 张新表 + 2 处字段增补

---

## 1. `points_ledger` — 积分流水（不可变）

```sql
CREATE TABLE points_ledger (
  id              BIGSERIAL PRIMARY KEY,
  user_id         UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  delta           INTEGER NOT NULL,                    -- 正=获得，负=消耗
  balance_after   INTEGER NOT NULL,                    -- 操作后余额（冗余，防对账漂移）
  reason_code     TEXT NOT NULL,                       -- enum: order_complete / mbti_progress / sign_in / redeem / admin_adjust / promo
  reason_detail   JSONB,                               -- 上下文：{order_id, wine_id, mbti_delta} etc
  source          TEXT NOT NULL DEFAULT 'system',      -- enum: system / merchant / admin / event
  created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  CONSTRAINT delta_nonzero CHECK (delta != 0)
);
CREATE INDEX idx_points_ledger_user ON points_ledger(user_id, created_at DESC);
CREATE INDEX idx_points_ledger_reason ON points_ledger(reason_code);
```

**关键设计决策**：
- 不可变流水（append-only），从不更新已有行
- `balance_after` 冗余但能防分布式对账问题
- `reason_detail` jsonb 灵活记录上下文（避免无穷加列）
- 用户当前余额：`SELECT balance_after FROM points_ledger WHERE user_id=? ORDER BY id DESC LIMIT 1`

**v0.4 PRD 对应**：积分激励替换"客人付服务费"作为下单驱动力。

---

## 2. `user_levels` — 等级体系（配置表 + 用户当前等级）

```sql
-- 等级配置（manual seed，admin 可改）
CREATE TABLE level_definitions (
  level           INTEGER PRIMARY KEY,                 -- 1, 2, 3, ...
  name_zh         TEXT NOT NULL,                       -- "新酒客" / "知味" / "鉴酒师"
  name_en         TEXT,
  threshold_points INTEGER NOT NULL,                   -- 累计积分门槛
  perk_summary    TEXT,                                -- "8% 推荐折扣"
  perk_config     JSONB,                               -- {discount_pct: 8, vip_only_skus: true} etc
  badge_color     TEXT
);

-- 用户当前等级缓存（性能优化，可由 trigger 维护）
CREATE TABLE user_levels (
  user_id         UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
  level           INTEGER NOT NULL REFERENCES level_definitions(level),
  total_points    INTEGER NOT NULL DEFAULT 0,
  level_attained_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_user_levels_level ON user_levels(level);
```

**初始 seed**：
```sql
INSERT INTO level_definitions (level, name_zh, threshold_points, perk_summary) VALUES
  (1, '新酒客',  0,    NULL),
  (2, '知味',    300,  '会员价 5%'),
  (3, '鉴酒师',  1000, '会员价 10% + 限定推荐'),
  (4, '酒侯',    3000, '会员价 15% + 早鸟酒款 + 私房推荐');
```

**关键设计决策**：
- 等级表与配置表分离：管理员调整 perk 不需要触碰 user_levels 全表
- `total_points` 是从 points_ledger 派生的累计值（仅累加，不减），等级只升不降

---

## 3. `winery_sponsorships` — 酒庄推广位计费

```sql
CREATE TABLE winery_sponsorships (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  winery_id       UUID NOT NULL REFERENCES wineries(id) ON DELETE RESTRICT,
  wine_id         UUID REFERENCES wines(id) ON DELETE SET NULL,  -- null = 整个酒庄推广
  slot_type       TEXT NOT NULL,                                  -- enum: featured_carousel / mbti_match_boost / search_top / category_top
  weight_boost    INTEGER NOT NULL DEFAULT 10,                    -- 推荐算法 boost 加分
  start_date      DATE NOT NULL,
  end_date        DATE NOT NULL,
  paid_amount     NUMERIC(10,2) NOT NULL,
  currency        TEXT NOT NULL DEFAULT 'CNY',
  status          TEXT NOT NULL DEFAULT 'active',                 -- enum: active / paused / expired / cancelled
  contract_url    TEXT,                                           -- 合同/订单 PDF 链接
  created_by      UUID REFERENCES staff(id),                      -- admin 操作员
  created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  CONSTRAINT date_order CHECK (start_date <= end_date)
);
CREATE INDEX idx_sponsorship_active ON winery_sponsorships(status, start_date, end_date);
CREATE INDEX idx_sponsorship_winery ON winery_sponsorships(winery_id);
```

**关键设计决策**：
- 推广作用于推荐排序而非硬塞 — 通过 `weight_boost` 加分，仍要过 4 维评分基础线
- slot_type 划分让前端能差异化展示（首页 carousel vs 推荐结果置顶）
- 时间窗 + status 双重控制，活动结束后自动失效

**v0.4 PRD 对应**：4 层货币化的酒庄推广位计费。

---

## 4. `orders` 字段增补 — 订单来源

```sql
ALTER TABLE orders
  ADD COLUMN source TEXT NOT NULL DEFAULT 'restaurant_qr',     -- enum: restaurant_qr / youzan_link / manual / pos_sync
  ADD COLUMN source_metadata JSONB;                             -- {table_no, qr_id, youzan_order_id} etc

CREATE INDEX idx_orders_source ON orders(source, created_at DESC);
```

**为什么不新建表**：订单来源是订单的内禀属性，不是关联实体，加列即可。

**v0.4 PRD 对应**：客人可走"扫桌码"或"在酒庄/有赞旗舰店"下单，需要源头标识做归因和分账。

---

## 5. `restaurant_groups` — 连锁分组

```sql
CREATE TABLE restaurant_groups (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name            TEXT NOT NULL,                          -- "Stone Sal 集团"
  brand_logo_url  TEXT,
  group_type      TEXT NOT NULL DEFAULT 'chain',          -- chain / franchise / independent
  parent_admin_id UUID REFERENCES users(id),              -- 集团管理员（看汇总数据的人）
  created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

ALTER TABLE restaurants
  ADD COLUMN group_id UUID REFERENCES restaurant_groups(id) ON DELETE SET NULL,
  ADD COLUMN role_in_group TEXT;                          -- flagship / branch / pop_up

CREATE INDEX idx_restaurants_group ON restaurants(group_id);
```

**关键设计决策**：
- 单店仍可独立运营（group_id 为 null 即可）
- 集团管理员通过 parent_admin_id 看跨店汇总（订单 / 库存 / 分账）
- `role_in_group` 让 UI 区分旗舰店和分店（用于品牌一致性策略）

**v0.4 PRD 对应**：未来扩盘到连锁餐厅时无 schema 改动。

---

## 6. （留作待定）`merchant_onboarding_templates` — 商家入驻数据收集

> 用户 2026-05-10 反馈："Stone Sal 是 demo seed，真合作的商家有很多需要一个模板来收集数据"

这是一个**配置表 + 表单实例表**的组合，等用户 review 时再设计。预留位：

```sql
-- TODO: 设计 onboarding 模板（参照 Typeform / Tally 的 schema 模型）
-- 候选字段：餐厅基本信息 / 菜单 PDF 上传 / 现有酒单 / 平均客单价 / 预期上线日期 / 联系人
-- 实现方式：JSON-based form spec + 表单实例 jsonb 提交记录
```

---

## Open Threads / 待用户 review

- [ ] 等级 seed 的 4 级设计是否合理？（300 / 1000 / 3000 是凭直觉，可能要数据驱动调）
- [ ] 推广位 4 种 slot_type 是否够用？（featured_carousel / mbti_match_boost / search_top / category_top）
- [ ] 订单源是否要再加细分？（比如 restaurant_qr 内还分 "table_qr" / "menu_qr" / "bill_qr"）
- [ ] `merchant_onboarding_templates` 表设计待用户给输入字段清单
- [ ] 是否需要 `winery_sponsorships` 的 audit log（谁改的什么时候改的）？

---

## Migration 顺序（待 Phase B 启动时执行）

```bash
# Phase B-Day 1
1. migrations/0010_points_ledger.sql
2. migrations/0011_user_levels.sql + seed level_definitions
3. migrations/0012_winery_sponsorships.sql
4. migrations/0013_orders_add_source.sql
5. migrations/0014_restaurant_groups.sql

# Phase B-Day 7+ (待 onboarding 设计后)
6. migrations/0020_merchant_onboarding_templates.sql
```

---

## See Also
- [[ayatana-pro/_index]]
- [[ayatana-pro/prd]] — v0.4 完整 PRD
- [[ayatana-pro/code-audit]] — 解释为什么这 5 张是缺的

---

## Timeline
- **2026-05-10** | Schema draft 完成 — 5 新表 + 2 字段增补 + 1 待定模板。等用户 review 后转 migration。
