---
type: project
parent: [[projects/screw-workshop/_index]]
prd_version: v0.2
tags: [prd, game, screw-workshop]
created: 2026-04
updated: 2026-05-07
---
# 拧不开的瓶盖 — Product Requirements (PRD)

> 当前版本 **v0.2**（HTML 原型完成后）。完整 MVP 策划书在 game/ 目录下 `游戏1-拧不开的瓶盖-MVP策划书.md`。

## Vision
Screw Jam + match-3 的中文化 / 主题化版本。微信 / 抖音小游戏，IAA 变现，目标 D1 留存 ≥ 35%。

## Core Mechanic
- 屏幕底部有 **7 格托盘**
- 上方掉落 / 摆放不同颜色瓶盖
- 玩家点击瓶盖 → 进入托盘下一个空位
- **3 个同色相邻**自动消除（含连锁）
- 托盘满则失败（screw jam = 卡死）

## Level Progression
- **30 关 MVP**
- 难度曲线：颜色种类 + 瓶盖总数 + 干扰元素递增
- 失败可看广告复活 → 高 ARPU 广告位

## Item System
- **Hint** — 提示下一步消除
- **Undo** — 撤销上一步
- **Add slot** — 临时扩展托盘到 8 格
- 获取方式：(a) 关卡奖励；(b) **看广告兑换**（核心广告位）

## Ad Placements
1. **启动广告**（开屏 banner / interstitial）
2. **关卡失败复活**（rewarded video）
3. **道具兑换**（rewarded video）
4. **每 N 关插屏**（interstitial）

## Tech Constraints
- WeChat / Douyin 小游戏运行环境（包大小 ≤ 8MB 主包）
- Phaser 3（小游戏适配）+ Vite 打包
- 不依赖后端（关卡 + 进度本地存储）
- 不需要游戏版号（IAA 模式 + 不收费 + 无社交）

## Monetization Targets（MVP 期）
- D1 留存 ≥ 35%
- D7 留存 ≥ 12%
- 广告填充率 ≥ 90%
- ECPM 中位数（参考类似品类）

## Known Gaps / 漏洞
1. **美术风格未定** — 复古工厂 / 可爱化学实验 / 极简像素？决策影响包大小 + 受众
2. **关卡数据迁移** — HTML 原型用 inline JS，Phaser 3 应用配置文件还没建
3. **音效 / 背景音乐** — MVP 是否要？版权来源？
4. **新手引导** — 原型直接进游戏，production 版需要 onboarding flow
5. **皮肤 / 主题包** — 是否做付费皮肤（即使是看广告解锁）？变现 vs 包大小权衡

---

## Version History

### v0.2 — 2026-04（HTML 原型完成）
**变化：** 单文件 HTML 原型可玩，验证核心循环。
**Why：** 用最低成本验证"3 同色相邻消除 + 7 槽托盘"循环手感，再投入 Phaser 重写。

### v0.1 — 2026-04 早期
**变化：** MVP 策划书 — 30 关 + 道具 + 广告位策略。
**Why：** 把"换皮工厂"框架（命中玩法 → 主题化 → 快速发）落实到第一款，定义可执行的产品边界。

### v0.0（初始假设）
- Screw Jam 类玩法在国内小游戏市场有持续买量数据
- 中文化 + 视觉主题换皮可在不被原作起诉的边界内做出差异化
- IAA 模式 ≥ IAP 的 ARPU 上限低，但量大 + 不需要版号
