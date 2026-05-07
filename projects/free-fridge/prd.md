---
type: project
parent: [[projects/free-fridge/_index]]
prd_version: v0.4
tags: [prd, ios, food]
created: 2026-04
updated: 2026-05-07
---
# Free Fridge — Product Requirements (PRD)

> 当前版本 **v0.4**（2026-04-23 后）。详细 polish plan 在 `/Users/bigmac/Desktop/free-fridge/docs/superpowers/plans/2026-04-20-polish-app.md`，本文件是高层 PRD + 版本历史。

## Vision
帮 iOS 用户管理冰箱：减少食材浪费 + 通过过期提醒 + AI 扫描快速录入 + 菜谱建议。

## Core Use Cases
1. **快速录入**：拍照扫描食材 / 小票 → AI 识别 → 自动入库（含过期日推断）
2. **库存可视化**：当前冰箱里有什么（按区域/类别），每样还有几天
3. **过期提醒**：本地通知（9am，过期前 2 天默认）
4. **菜谱建议**（次要）：基于现有食材推荐做什么

## Target User
- iOS 用户
- 经常做饭、关心食材浪费
- 愿意为提醒 + AI 扫描付月费 / 年费

## Monetization
- Subscription（RevenueCat）
- `$rc_monthly` US$2.99 / `$rc_annual` US$24.99（约月费 7 折）
- Pro 解锁：扫描配额 / 高级提醒 / 菜谱
- Free tier：基础库存录入 + 过期提醒（限量）

## Tech Constraints
- iOS only（短期）
- Expo + RN（不走 native iOS / Swift，开发速度优先）
- Supabase 后端（auth + postgres + edge functions）
- AI 扫描走 edge function（开始用 Claude Vision，后切 OpenAI gpt-4o-mini）
- 离线友好（本地缓存 + 同步）

## Aesthetic Direction
Erewhon（高端有机超市）调性。冷暖中性色，serif italic display 字体，避免 SaaS 通用感。

## Roadmap Status
| Batch | 内容 | 状态 |
|-------|------|------|
| A | 基础库存 + 录入 | ✅ |
| B | 过期提醒 + UX 打磨 | ✅ |
| C | 扫描功能（食材 + 小票） | ✅（但有 bug） |
| D1 | i18n | ✅ |
| D2 | 法律页（隐私 / TOS） | ✅ |
| D3 | RevenueCat IAP | ✅ 代码 / ⏳ Apple bank Active |
| D4 | 真机 QA + sandbox 支付测试 | ⏳ pending |

## Known Gaps / 漏洞
1. **Yearly 按钮没暴露** — paywall 只接月付。年付包已建好但 UI 上看不到。
2. **Entitlement ID 硬编码** — `entl90f4f58ebb` 写死在代码里。RevenueCat 重建实体会破，应从 entitlement.identifier 动态读。
3. **扫描错误** — 切到 OpenAI 后仍 "Couldn't read that photo"。怀疑：(a) edge function 缺 OPENAI_API_KEY secret；(b) function 没部署成功；(c) OpenAI 余额不足。未验证。
4. **没有 Android 路线** — 单平台风险，扩盘看后续。
5. **没有 Web app / share** — 让用户不能从其他设备看冰箱。家庭场景体验差。

---

## Version History (PRD 演进)

### v0.4 — 2026-04-23
**变化：** 接入 RevenueCat IAP 完成（代码 + RC 后台 + App Store Connect 全链路），进入 paid app 阶段。
**Why：** D3 完成 = 商业化闭环代码侧 ready，剩下 D4 真机测试 + Apple bank Active 解锁 sandbox 支付。
**Open issues 引入：** entitlement ID 硬编码 + yearly 按钮未接，留作 v0.5 修。

### v0.3 — 2026-04-23
**变化：** 扫描 backend 从 Claude Vision 切到 OpenAI gpt-4o-mini。
**Why：** 用户没有 ANTHROPIC_API_KEY 配置好；同时希望走更通用的 OpenAI；最初考虑过 MiniMax / DeepSeek，但 DeepSeek 没公开 vision API，OpenAI 是最稳路径。
**Open issues：** 切完仍报错，根因未定位（见上）。

### v0.2 — 2026-04-21
**变化：** 完成 Batches A/B/C + D1/D2 — 基础库存、提醒、扫描、i18n、法律页。
**Why：** Polish plan 推进；D3/D4 是 ship 前最后两块。

### v0.1 — 2026-04-20
**变化：** Polish plan 落地（4 批次 23 任务），前期产品已开发完成，进入打磨期。
**Why：** Erewhon-style aesthetic + iOS-only paid app 路线确立后启动 polish。

### v0.0 — 2026-04（初始）
**核心假设：** iOS 用户愿意为食材管理 + 过期提醒付费；AI vision 录入是关键 UX 卖点；Erewhon 调性能在 App Store 中差异化。
