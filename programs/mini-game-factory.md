---
type: program
status: pre-dev
tags: [games, wechat, douyin, iaa, casual]
created: 2026-04
updated: 2026-05-07
---
# Mini Game Factory — 小游戏换皮工厂

> 中文休闲小游戏项目，目标平台 **微信小游戏 + 抖音小游戏**，**IAA（广告变现）** 模式 — 不做 IAP，不需要游戏版号。当前阶段：**pre-development / 规划期**，3 款游戏已设计，1 款（拧不开的瓶盖）有可玩 HTML 原型。

## State
- **Phase:** pre-development（规划完成 + 第一款有原型）
- **Monetization model:** IAA（in-app advertising）— rewarded ads 为主
- **Platforms:** 微信小游戏 + 抖音小游戏
- **Repo:** `/Users/bigmac/Desktop/claude/game/mini-game-factory/` + `/Users/bigmac/Desktop/claude/game/`（设计文档）
- **Production stack（计划）:** Phaser 3 + Vite + Vitest（已搭建脚手架）

## Active Projects (Sub-projects)
| Game | 中文名 | 玩法核心 | 原型 | PRD |
|------|--------|---------|------|-----|
| screw-workshop | 拧不开的瓶盖 | Screw Jam + match-3，7 槽托盘 3 同色相邻消除 | ✅ HTML | [[projects/screw-workshop/prd]] |
| block-blast | 方块大爆炸 | 8×8 方块放置，整行/列消除 | ❌ 未做 | [[projects/block-blast]] |
| water-sort | 彩虹倒水 | Water Sort puzzle | ❌ 未做 | [[projects/water-sort]] |

## Key Design Documents（在 game/ 目录下，未入 vault）
- `游戏1-拧不开的瓶盖-MVP策划书.md` — 完整 MVP spec（30 关 + 道具 + 难度曲线 + 广告位）
- `小游戏换皮工厂-策划文档.md` — 复刻"换皮工厂"SOP：拿验证过的 hit 玩法 + 换主题 + 快速发
- `小游戏三款产品-完整计划书.md` — 三款产品路线 + 市场数据 + per-game spec
- `小游戏套路手册-上瘾与变现设计.md` — 上瘾机制 + 留存设计 + 广告变现公式（从命中作品提炼）
- `游戏原型-拧不开的瓶盖.html` — 单文件可玩 HTML 原型（mobile-first）

## Strategy: 换皮工厂
核心思路：拿**已验证的 hit 玩法**（Screw Jam, Block Blast, Water Sort 等买量 / 留存数据好的品类），换主题 / 美术 / 难度曲线，**用 IAA 快速变现**，每款上线时间 ≤ 4 周。第一款 ship 后用数据指导第二三款。

## Open Threads (gaps / 跨项目)
- [ ] **第一款 production 化** — 拧不开的瓶盖 HTML 原型 → Phaser 3 上线版
- [ ] **WeChat / Douyin 小游戏接入** — 注册主体 + 提交资质 + SDK 接入流程没启动
- [ ] **广告 SDK** — WeChat Ad / Douyin Ad 接入文档 + 测试链路未走通
- [ ] **美术资源** — 3 款游戏的视觉方向 / 素材包是否外包 / 自做？决策未定
- [ ] **数据中台** — 留存 / 广告 ECPM / DAU 监控用什么？没规划
- [ ] **第二三款的优先级** — 第一款 ship 后是先做 block-blast 还是 water-sort？没决策

## See Also
- [[projects/screw-workshop/_index]]
- [[projects/block-blast]]
- [[projects/water-sort]]
- [[projects/_index]]

---

## Timeline
- **2026-05-07** | 入 vault — 应用 gbrain schema 时建立 program 页 + 3 个子项目 PRD（拧不开的瓶盖完整，另两款占位）。
- **2026-04** | 设计文档 + 第一款 HTML 原型完成 — 进入 pre-development 状态。
- **2026-04 早期** | 项目立项 — 选定 IAA 模式 + 中文小游戏平台 + 换皮工厂战略。
