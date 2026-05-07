---
type: project
status: beta
phase: D4-pending
stack: [expo, react-native, supabase, revenuecat, openai-vision]
location: /Users/bigmac/Desktop/free-fridge
tags: [ios, mobile, food, ai-vision, subscription]
created: 2026-04
updated: 2026-05-07
---
# Free Fridge — iOS 食材管理 app

> iOS 食材管理 app（Expo + Supabase）。追踪冰箱库存、过期日、菜谱建议、浪费追踪。当前阶段：D3（RevenueCat IAP）代码已上 2026-04-23，**D4（真机 QA）待跑**；扫描 bug（"Couldn't read that photo"）已切到 OpenAI gpt-4o-mini 但仍报错，原因待定位。

## State
- **Phase:** Polish plan Batches A/B/C + D1/D2/D3 done; D4 pending
- **Stack:** Expo SDK 54 + RN 0.81 + Expo Router v6 / Supabase (auth/postgres/edge functions) / RevenueCat IAP / OpenAI gpt-4o-mini for vision
- **Aesthetic:** Erewhon (paper #F7F4EF, ink #1E1C18, olive #8CA048); Fonts: Fraunces italic display, PlusJakartaSans body, DMMono labels
- **Monetization:** Subscription via RevenueCat — `$rc_monthly` $2.99 / `$rc_annual` $24.99
- **App Store status:** Both subs Ready to Submit (2026-04-23)
- **Distribution:** iOS only (currently) — paid subscription model

## Open Threads (gaps / blockers)
- [ ] **D4 真机 QA checklist** — onboarding / banner scroll / ghost chip restock / add verify / scan / paywall sandbox purchase / 通知（9am 过期前 2 天）
- [ ] **Apple bank verification** — 需要 Active 才能 sandbox 购买真正完成（2026-04-23 时还在 processing）
- [ ] **扫描 bug** — 切到 OpenAI gpt-4o-mini 后仍报 "Couldn't read that photo"，可能：edge function 没拿到 OPENAI_API_KEY、function 没真正部署、或 OpenAI 账户余额不足。需查 `npx supabase functions list` + Edge Function logs
- [ ] **Yearly purchase 没接 UI** — `app/paywall.tsx` 只接了 `$rc_monthly`，年付按钮未暴露
- [ ] **D3 entitlement ID 硬编码** — `lib/iap.ts` 用了 RevenueCat 自动生成的 `entl90f4f58ebb` 而非语义 `pro`，未来重建会破

## Key Files
- `lib/iap.ts` — RevenueCat 接口（initPurchases / getOffering / purchase / restore）
- `app/paywall.tsx` — paywall 页 + CTA
- `app/_layout.tsx` — initPurchases 在 session 建立后调用
- `supabase/functions/scan-ingredients/index.ts` — 扫描食材（已切 OpenAI）
- `supabase/functions/scan-receipt/index.ts` — 扫描小票（已切 OpenAI）
- `docs/superpowers/plans/2026-04-20-polish-app.md` — 完整 polish plan，4 批次 23 任务

## See Also
- [[free-fridge/prd]] — 产品规划 + 版本历史
- [[projects/_index]]

---

## Timeline
- **2026-05-07** | 入 vault — 应用 gbrain schema 时建立项目页 + PRD 骨架。当前优先级：定位 scan bug 根因。
- **2026-04-23** | D3 RevenueCat IAP 代码完成上线 —  `react-native-purchases` 安装 + `lib/iap.ts` + paywall 接月付 CTA。还差 D4 真机测试 + Apple bank Active 才能完成支付闭环。
- **2026-04-21** | Batches A/B/C + D1/D2 完成 — 主体 polish 工作收尾，进入支付 + QA 阶段。
- **2026-04-20** | 启动 polish plan — `docs/superpowers/plans/2026-04-20-polish-app.md`，4 批次 23 任务。
- **2026-04** | 项目启动 — Expo + Supabase + Claude Vision 路线选定，目标做 paid iOS app。
