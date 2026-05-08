---
type: project
parent: [[projects/ayatana-pro/_index]]
tags: [audit, code, taro, migration]
created: 2026-05-08
updated: 2026-05-08
---
# Ayatana Pro — v0.3 Codebase Audit (for Taro 4 Migration)

> 2026-05-08 审计 `/Users/bigmac/Desktop/ayatana-pro` 的 v0.3 Next.js 代码资产，判断哪些可移植到 v0.4 Taro 4 + 后端服务。**整体结论：算法层 + 数据层质量很高，可直接复用。UI 层需重写但设计 token 可继承。**

## Verdict 一句话
**保留 70% 资产**，重写 UI 层（小程序 ≠ React DOM），算法 + 类型 + 数据库 schema 可直接搬。

## 资产分级

### ✅ 100% 可复用（直接搬）

| 文件 | 行数 | 说明 |
|------|------|------|
| `lib/recommend.ts` | 194 | 4 维评分算法（flavor / taste / mbti / terroir）+ 加权动态化（有 MBTI 用 35/30/20/15，无 MBTI 切到 40/35/25），纯函数 |
| `lib/mbti.ts` | 207 | 4 维（sweetness/body/flavor/origin）+ 衰减系数 0.85 + 16 型映射 + 3 级 confidence 文案，纯函数 |
| `lib/types.ts` | 187 | 全部 interface（Restaurant / Dish / Winery / Wine / MBTI / Order / User / Staff / QrCode / PairingState） |

**移植方式**：抽成独立 npm package（如 `@ayatana/core`），客人 / 员工 / 商家小程序 + 后端服务 都 import 同一份。

### ✅ 80% 可复用（少量增补）

| 文件 | 现状 | v0.4 需补 |
|------|------|----------|
| `data/schema.sql` | 9 张表（restaurants, dishes, wineries, wines, restaurant_wines, users, mbti_*, user_behaviors, orders, staff, staff_commissions, qrcodes） | + points_ledger（积分流水）<br>+ user_levels（等级体系）<br>+ winery_sponsorships（酒庄推广位计费）<br>+ order_source 字段（餐厅扫码 vs 有赞）<br>+ restaurant_groups（连锁汇总） |
| `data/seed.sql` | 1 餐厅 + 5 道菜 + 2 酒庄 + 5 款酒 + 16 MBTI 文案 | 量不够，扩到 SKU 100+ |

**Schema 已经有的好东西（不需要重做）：**
- `restaurant_wines.stock` — 餐厅库存字段，**v0.4 餐厅库存接入直接用这个**
- `users.wx_unionid` + `wx_openid` — 跨场景 profile 的索引基础
- `orders.status` 含 `'served'` — **"已上酒"事件 truth source 已设计好**
- `user_behaviors.payload` jsonb + `mbti_impact` jsonb — 行为驱动 MBTI 的存储基础
- `staff_commissions` 独立表 — 员工佣金体系已就位

### ⚠️ 50% 可复用（设计 token 继承，代码重写）

| 文件 | 复用方式 |
|------|---------|
| `app/pairing/*` (7 routes) | 业务逻辑 + 状态流转参考；JSX 重写为 Taro |
| `components/ui/*` (5 个) | 设计意图参考；重写为 Taro 组件 |
| `components/pairing/*` (4 个) | 同上 |

**继承的设计 token：**
- 配色：暗色系 + glass + 金色 CTA + 紫色 AI + 绿色成功
- 圆角：rounded-3xl 大卡片 / 2xl 中等 / xl 小元素
- 字体：Barlow Condensed 标题 + Inter 正文（**v0.4 我建议换更有特色的，见下文 UI/UX 方向**）
- 动画：页面级淡入右滑、卡片级联延迟、悬停 scale 1.02、点击 scale 0.98

### ❌ 重写

| 资产 | 原因 |
|------|------|
| `lib/supabase.ts` | 客户端直连 Supabase 在小程序里要走云函数 / 后端代理，不能直接迁 |
| `next.config.ts`, `app/layout.tsx` | Next.js 框架配置，Taro 4 用自己的配置文件 |
| Framer Motion 调用 | 小程序不支持 Framer Motion，要用 Taro 内置 animation API |
| Tailwind v4 | 小程序原生不支持 Tailwind；需要 NutUI / Taro UI 或者写 sass，或者用 windicss/unocss 适配 |

## 迁移工作量估算

| 工作 | 估时 |
|------|------|
| 抽算法层为 npm package | 1 天 |
| Schema 增补 + Supabase 迁移脚本 | 2 天 |
| Taro 4 脚手架 + 客人小程序基础页面 | 3-5 天 |
| 设计 token 系统（颜色 / 字体 / 间距 / 动效） | 2 天 |
| 客人小程序 P0 页面（扫码 → 选菜 → 推荐 → 看酒 → 通知） | 1-2 周 |
| 员工小程序 MVP（接单 + 已上酒 + 佣金） | 1 周 |
| 后端服务（订单流转 / MBTI 累积 / 库存 API） | 1-2 周 |
| **Phase A + B 总和** | **5-8 周** |

## 关键发现 / Architectural Wins

1. **`recommend.ts` 已经是 cold start aware** — 当 `mbti_profile.sample_count < 2` 时切换权重模型（不依赖 MBTI），完美匹配 v0.4 的 1/3/6 单分级解锁需求，**0 改动**。

2. **`mbti.ts` 行为驱动天然支持** — 函数 `updateMbtiFromWine(profile, wine)` 接收一笔酒品订单，输出新画像。把它接到 order.status === 'served' 的回调上就是 v0.4 行为驱动 MBTI 的全部实现。

3. **Schema 的 `orders.status` enum 已包含 `served`** — "客人下单 → 商家确认 → 已上酒" 链路只需要在员工端小程序加一个 PATCH /orders/:id { status: 'served' } 调用，schema 不动。

4. **`user_behaviors` 表设计很灵活** — `payload jsonb` + `mbti_impact jsonb` 可以记录任意类型的事件（点酒 / 浏览酒品页 / 看 MBTI 报告），方便日后做 funnel 分析和 A/B 测试。

## Risks / 不确定点

1. **Supabase 在国内网络的稳定性** — 国内访问 Supabase 偶有不稳定，生产部署可能要切到自建 PostgreSQL 或国内云（阿里云 RDS / 腾讯云 PostgreSQL）。
2. **Taro 4 → 微信小程序的 Tailwind 兼容性** — 主流方案是放弃 Tailwind 改用 NutUI 或者 native CSS module，可能要重写设计 token 落地方式。
3. **客户端 Supabase 直连 vs 云函数代理** — 小程序内不建议直连数据库（API key 暴露），需要中间一层后端代理。**这增加了一项后端服务工作量**。
4. **微信支付 / 服务费 / 客人不付款** — 旧 schema 里 `orders.total_amount` / `service_fee_waived` 等字段是给"客人在 Ayatana 内付款"设计的；v0.4 客人不在 Ayatana 内付款，这些字段语义需要重新定义（或者保留但不用，作为 future option）。

## See Also
- [[ayatana-pro/_index]]
- [[ayatana-pro/prd]]

---

## Timeline
- **2026-05-08** | 审计完成 — 70% 资产可复用，5-8 周可完成 Phase A + B 迁移。
