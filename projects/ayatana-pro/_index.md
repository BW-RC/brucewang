---
type: project
status: dev
phase: P0-blocking
stack: [nextjs-16, tailwind-v4, framer-motion, supabase, wechat]
location: /Users/bigmac/Desktop/ayatana-pro
tags: [wechat, h5, saas, ai-recommendation, b2b2c]
created: 2026-04-12
updated: 2026-05-07
---
# Ayatana Pro — 智慧配酒 H5 SaaS

> Ayatana 智慧配酒 H5 应用。微信扫码 → 选菜 → AI 推荐配酒 → 下单。同时建立用户酒水 MBTI 画像。当前阶段：**核心配酒流程 7 个页面已开发完成 + 编译验证 0 错误**；**P0 blocking** = Supabase 实际连接（schema/seed 跑起来 + .env.local 接真实 key）。

## State
- **Phase:** dev — 配酒主流程完整，需要接生产数据库
- **Stack:** Next.js 16 (App Router) + Tailwind CSS v4 + Framer Motion 12 + Supabase (PostgreSQL)
- **Design doc:** `/Users/bigmac/Desktop/claude/claude/docs/superpowers/specs/2026-04-12-ayatana-pro-design.md`
- **Routes built:** 10 个（/s/[code], /pairing, /pairing/dishes, /pairing/taste, /pairing/recommend, /pairing/wine/[id], /pairing/checkout, /pairing/success, /, layout）
- **AI 算法:** `lib/recommend.ts` — 三维评分 + MBTI 权重；`lib/mbti.ts` — 被动积累 + 衰减 + 16 型判定

## Open Threads (gaps / blockers)
- [ ] **P0：Supabase 实际连接** — 创建项目、跑 `data/schema.sql` + `data/seed.sql`、更新 `.env.local`
- [ ] **P1：微信 OAuth** — 当前 mock 跳过，需要公众号配置 + `/api/auth/wechat`
- [ ] **P1：MBTI 个人页** — `app/profile/page.tsx` + `history/page.tsx`，完整 MBTI 报告 + 历史
- [ ] **P2：员工看板** — `app/staff/page.tsx`，佣金展示
- [ ] **P2：管理后台** — 餐厅管理 / 酒单 / MBTI 文案 / 二维码生成
- [ ] **P3：支付对接** — 微信支付 / 有赞，MVP 先 alert
- [ ] **P3：生产部署** — Docker + 国内云
- [ ] **没有获客 / 增长机制 PRD** — 餐厅怎么签？怎么扩盘？这块策略缺
- [ ] **酒水 SKU 数据缺** — seed 只有 5 款，正式上线要扩

## Key Files
- `app/pairing/layout.tsx` — ⭐ 核心 layout（PairingProvider + 视图路由 + 页面过渡）
- `lib/recommend.ts` — 配酒推荐算法
- `lib/mbti.ts` — MBTI 引擎
- `lib/types.ts` — 全部 TypeScript interface
- `data/schema.sql` — 9 张表
- `data/seed.sql` — 16 型 MBTI + 1 餐厅 + 5 道菜 + 2 酒庄 + 5 款酒

## See Also
- [[ayatana-pro/prd]] — 产品规划 + 版本历史
- [[projects/_index]]

---

## Timeline
- **2026-05-07** | 入 vault — gbrain schema 应用时建立项目页。状态：dev 完成核心流程，等待 Supabase 接入。
- **2026-04 中后期** | 编译验证通过 — `npm run build` 0 错误 0 警告，所有 10 路由生成。进入 Supabase 接入前的最后状态。
- **2026-04 中** | 配酒 7 步全流程 + MBTI 引擎完成 — landing / dishes / taste / recommend / wine / checkout / success 全部 ship。
- **2026-04-12** | 项目启动 — design doc 完成，技术栈选定 Next.js 16 + Tailwind v4 + Supabase。
