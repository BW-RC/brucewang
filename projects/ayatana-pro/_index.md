---
type: project
status: pivot
phase: B-taro-scaffold-and-migration
stack: [taro-4, nextjs-16, tailwind-v4, supabase, wechat-miniprogram]
location: /Users/bigmac/Desktop/ayatana-pro
tags: [wechat, miniprogram, b2b2c, saas, ai-recommendation, taro]
created: 2026-04-12
updated: 2026-05-07
---
# Ayatana Pro — 智慧配酒 B2B2C 餐厅导购 SaaS

> **2026-05-07 重大方向校准（PRD v0.3 → v0.4）**：从 C 端 H5 配酒电商 → B2B2C 餐厅导购微信小程序。客人不向 Ayatana 付款，餐厅自己结账。MBTI 从测试型 → 行为驱动。加入 3 层后台 + 会员中台跨场景 profile。当前阶段：**Phase A — Pivot Foundation**，需要 Taro 4 选型拍板 + v0.3 代码资产清点。

## State
- **Phase:** B — Taro Scaffold & Migration（A 已收官 2026-05-10，进入脚手架 + 抽包 + Supabase migration）
- **Stack 旧 (v0.3)**：Next.js 16 + Tailwind v4 + Framer Motion 12 + Supabase
- **Stack 新 (v0.4)**：Taro 4（小程序）+ Next.js 16（Web 后台）+ Supabase + Node 后端
- **Existing assets to preserve**：`lib/recommend.ts`（三维评分算法）+ `lib/mbti.ts`（行为引擎，换输入源即可）
- **配套小程序（v0.4 新增）**：客人 / 员工 / 商家三个小程序 + Web 总后台
- **Design doc**：`/Users/bigmac/Desktop/claude/claude/docs/superpowers/specs/2026-04-12-ayatana-pro-design.md`（v0.3 时代，部分需更新）

## Open Threads (gaps / blockers)

### P0（开工前必须解）
- [x] **Taro 4 选型** — ✅ 用户拍板 2026-05-08（Taro 4，看中未来多端）
- [x] **v0.3 Next.js 代码资产清点** — ✅ 见 [[ayatana-pro/code-audit]]，70% 可复用
- [x] **种子餐厅** — ✅ 2026-05-10 用户确认 Stone Sal 言盐是 demo seed（无真合作）；真合作商家需要**入驻数据收集模板**（待设计 → 见 [[ayatana-pro/schema-additions]] 第 6 节）
- [x] **会员中台 schema 增补** — ✅ 2026-05-10 draft 完成 → [[ayatana-pro/schema-additions]]，5 表 + 2 字段，等用户 review 后上 Supabase
- [x] **UI/UX 方向定调** — ✅ 2026-05-10 用户选 Modern Editorial（详 [[ayatana-pro/ui-ux-spec]]）

### P1（MVP 期）
- [ ] **餐厅库存数据来源** — 餐厅自己更新 / 供应单同步 / 实时 API？
- [ ] **客人下单激励数值** — 积分汇率 + MBTI 进度加成具体值
- [ ] **登录引导节奏** — 价值兑现节点逼登录的策略
- [ ] **有赞 API 集成评估** — fork 还是 wait
- [ ] **服务员"已上酒"事件 truth source** — 漏录率风险，UX 兜底设计

### P2（扩盘期）
- [ ] **多门店连锁逻辑** — 一个品牌 N 个店的数据隔离 / 汇总
- [ ] **CS / 反馈通道**
- [ ] **数据隐私 / 合规说明**（跨场景 profile）
- [ ] **OCR 扫小票** research backlog
- [ ] **抖音小程序适配** 长期

## v0.3 已完成 (sunk asset, 部分迁移)
- ✅ 配酒 7 步全流程 H5 页面
- ✅ AI 推荐三维算法 (`lib/recommend.ts`)
- ✅ MBTI 16 型引擎 + 衰减机制 (`lib/mbti.ts`)
- ✅ 编译验证通过 (Next.js 16 build 0 错误)
- ✅ Supabase 9 张表 schema + 5 款酒 seed
- ⚠️ **未接生产数据库** — Supabase 真连接当时是 P0，**v0.4 仍需要**

## Key Files (v0.3 留存)
- `app/pairing/layout.tsx` — 核心 layout（PairingProvider + 视图路由 + 页面过渡）
- `lib/recommend.ts` — 配酒推荐算法（保留，迁后端服务）
- `lib/mbti.ts` — MBTI 引擎（保留，输入源换为行为信号）
- `lib/types.ts` — 全部 TypeScript interface
- `data/schema.sql` — 9 张表（v0.4 需扩餐厅库存 / 订单流转 / 跨场景 profile / 积分等级）
- `data/seed.sql` — 16 型 MBTI + 1 餐厅 + 5 道菜 + 2 酒庄 + 5 款酒

## See Also
- [[ayatana-pro/prd]] — v0.4 完整 PRD + 决策对照表 + 版本历史
- [[ayatana-pro/code-audit]] — v0.3 代码资产审计 + Taro 4 迁移工作量
- [[projects/_index]]
- [[reference_gbrain_vault]]

---

## Timeline
- **2026-05-10** | **Phase A 收尾** — 种子餐厅确认 demo / schema 增补 draft 完成 / Modern Editorial UI/UX 锁定 / posd-diagnose 出 P0 重构清单。Phase A 全部 P0 已 ✅，进入 Phase B（Taro 4 脚手架 + npm package 抽包 + Supabase migration 上线）。
- **2026-05-10** | **UI/UX 方向定调 + posd-diagnose 实战** — 选 Modern Editorial（详 [[ayatana-pro/ui-ux-spec]]）；用 [[skills/posd-diagnose]] 审 lib/recommend.ts + lib/mbti.ts，识别 P0 重构项（55/45 阈值跨文件泄漏 / clamp 公式重复 10+ 次 / origin silent special case）。
- **2026-05-08** | **Taro 4 选型拍板** + 代码审计完成 — v0.3 代码 70% 可复用，详见 [[ayatana-pro/code-audit]]。算法 + 类型 + schema 直接搬，UI 重写。预估 Phase A+B = 5-8 周。
- **2026-05-07** | **PRD v0.3 → v0.4 重大方向校准** — 与用户对齐：迁微信小程序、MBTI 行为驱动、客人不付款、3 层后台、会员中台、双保险下单流程、积分激励替换。详见 prd.md v0.4 决策对照表。
- **2026-05-07** | 入 vault — gbrain schema 应用时建立项目页。
- **2026-04 中后期** | v0.3 编译验证通过 — `npm run build` 0 错误 0 警告，所有 10 路由生成。
- **2026-04 中** | v0.2 配酒 7 步全流程 + MBTI 引擎 + 三维推荐算法落地。
- **2026-04-12** | v0.1 项目启动 — design doc 完成，技术栈选定 Next.js 16 + Tailwind v4 + Supabase。
