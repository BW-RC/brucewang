---
type: project
tags: [portfolio]
created: 2026-05-07
updated: 2026-05-07
---
# Projects — Portfolio Overview

> Rowschild 当前活跃 / 在做的项目清单。每个 project 子目录包含 `_index.md`（项目状态）+ `prd.md`（带版本历史的产品规划）。

## Active Projects

| Project | Status | Stack | PRD | 备注 |
|---------|--------|-------|-----|------|
| [[yanibest/_index]] | active | sourcing/outreach | [[yanibest/prd]] | 卷发产品 US 分销开发 |
| [[free-fridge/_index]] | beta / D4 pending | Expo + Supabase + RevenueCat | [[free-fridge/prd]] | iOS 食材管理 app |
| [[ayatana-pro/_index]] | dev / P0 blocking | Next.js 16 + Supabase | [[ayatana-pro/prd]] | 微信 H5 智慧配酒 SaaS |
| [[icemonster/_index]] | (Benson 负责) | TBD | [[icemonster/prd]] | IceMonster — 由 Benson 维护 |

## Programs (Multi-Project Umbrellas)

| Program | Sub-Projects | Status |
|---------|-------------|--------|
| [[programs/mini-game-factory]] | [[screw-workshop/_index]], [[block-blast]], [[water-sort]] | pre-dev / planning |

## How to read this portfolio

每个项目页（`_index.md`）：
- **State** = 当前状态（一句话现状）
- **Open Threads** = 当前的疑问 / 漏洞 / 缺信息（你最该看的）
- **Timeline** = 重要节点（why 决策，不是 what 做了）

每个 PRD（`prd.md`）：
- **Compiled Truth**（横线上）= 当前最新版的产品定义
- **Version History**（横线下）= v0.1 → v0.2 → … 每次变化的 **why**
- 让你看得出"这个项目的思路是怎么演进的"

## Open Threads (跨项目)
- [ ] IceMonster 信息缺失 — Benson 接手后填 `projects/icemonster/_index.md`
- [ ] mini-game-factory：3 款游戏的 PRD 只有"拧不开的瓶盖"有原型 + spec，另外两个仍是占位
- [ ] Yanibest：sourcing 流程已记录，但**产品/品牌定位 PRD** 还没写（什么发质？SKU？定价？市场切入论据？）
- [ ] Ayatana Pro：详细设计文档在 `/Users/bigmac/Desktop/claude/claude/docs/superpowers/specs/2026-04-12-ayatana-pro-design.md` — 后续把那份文件提炼成 PRD 入 vault
- [ ] Free Fridge：详细 polish plan 在 `/Users/bigmac/Desktop/free-fridge/docs/superpowers/plans/2026-04-20-polish-app.md` — vault 里的 PRD 是高层概览 + 指针

## See Also
- [[RESOLVER]] — 归档决策树
- [[schema]] — 页面模板
- [[programs/mini-game-factory]]

---

## Timeline
- **2026-05-07** | 创建 portfolio 索引 — 应用 gbrain schema 时把现有 4 个活跃项目 + 1 个 program 入 vault，每个加 PRD 文件骨架，gaps 显式列在 Open Threads。
