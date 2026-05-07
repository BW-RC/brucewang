---
type: project
status: prototype-done
program: [[programs/mini-game-factory]]
stack: [phaser-3, vite, vitest, html-prototype]
tags: [game, wechat, douyin, iaa, screw-jam, match-3]
created: 2026-04
updated: 2026-05-07
---
# 拧不开的瓶盖 (Screw Workshop / Unscrew the Cap)

> 第一款 mini-game，玩法 = **Screw Jam + match-3**：点击不同颜色瓶盖到 7 格托盘，3 个同色相邻自动消除。当前：**HTML 原型可玩**，下一步是 Phaser 3 production 化 + 接 WeChat/Douyin 小游戏。

## State
- **Phase:** prototype done, pre-production
- **Program:** [[programs/mini-game-factory]]
- **Prototype:** 单文件 HTML（mobile-first，CSS variables 主题）
- **Production stack:** Phaser 3 + Vite + Vitest（脚手架已搭好在 `mini-game-factory/games/screw-workshop/`）
- **Ad model:** IAA — rewarded video（复活 / 加道具 / 解锁皮肤）

## Open Threads
- [ ] HTML 原型 → Phaser 3 production 实现
- [ ] 30 关关卡数据迁移
- [ ] 道具系统接入（hint / undo / 时间）
- [ ] 难度曲线调参
- [ ] WeChat / Douyin 小游戏 SDK 接入
- [ ] 广告位接入（启动 / 关卡失败复活 / 道具兑换）
- [ ] 美术资源（皮肤 / 主题包）方向

## Key Files
- `游戏1-拧不开的瓶盖-MVP策划书.md` — MVP 策划书（30 关 + 道具 + 广告位）
- `游戏原型-拧不开的瓶盖.html` — HTML 原型
- `mini-game-factory/games/screw-workshop/` — Phaser 3 脚手架

## See Also
- [[screw-workshop/prd]]
- [[programs/mini-game-factory]]

---

## Timeline
- **2026-05-07** | 入 vault — 建立项目页 + PRD。
- **2026-04** | HTML 原型可玩 — mobile-first，screen-based 导航，纯 DOM 操作，无框架。
- **2026-04 早期** | MVP 策划书完成 — 30 关 + 道具系统 + 难度曲线 + 广告位策略。
