---
type: project
parent: [[projects/ayatana-pro/_index]]
prd_version: v0.3
tags: [prd, wechat, saas]
created: 2026-04-12
updated: 2026-05-07
---
# Ayatana Pro — Product Requirements (PRD)

> 当前版本 **v0.3**（编译验证通过后）。详细 design doc 在 `/Users/bigmac/Desktop/claude/claude/docs/superpowers/specs/2026-04-12-ayatana-pro-design.md`。本文件是高层 PRD + 版本历史。

## Vision
让中高端餐厅用一张二维码就能给客人提供 AI 配酒服务，同时建立每位客人的酒水 MBTI 画像，提升酒水订单转化 + 复购数据资产。

## Core Use Case
**用户视角：** 微信扫桌牌二维码 → 选今天点的菜 → 选口味偏好 → 看 AI 推荐的 3 款酒 → 选 1 款看详情 → 下单 → 收到 MBTI 卡片
**餐厅视角：** 后台配置酒单 + 菜单 + 文案 → 生成二维码 → 看每桌成交数据 + 服务员佣金
**Ayatana 视角：** 通过 H5 SaaS 接餐厅，按订单或月费抽成；同时积累跨餐厅的用户 MBTI 数据资产

## Stakeholders
- **客人（终端用户）**：吃饭点酒，享受 AI 推荐 + MBTI 玩法
- **餐厅老板**：希望多卖酒，看运营数据
- **服务员**：佣金可见，提升积极性
- **Ayatana（你）**：作为 SaaS 提供方收入

## AI 推荐算法
**三维评分 + MBTI 权重** — 详见 `lib/recommend.ts`
- 维度 1：菜品 ↔ 酒搭配匹配
- 维度 2：用户当下口味偏好
- 维度 3：用户 MBTI 历史画像

## MBTI 引擎
**被动积累 + 衰减机制 + 16 型判定** — 详见 `lib/mbti.ts`
- 每次点单贡献维度信号
- 时间衰减（旧数据降权）
- 用户达到阈值后判定 16 型

## Tech Constraints
- 微信生态（H5 + 公众号 OAuth）
- Next.js 16 + App Router
- Tailwind v4 + Framer Motion 12（暗色主题 + glass + 动画）
- Supabase Postgres（9 张表，schema 已就绪）
- 国内部署（生产时切国内云）

## Monetization
**未确定，待 PRD 明确：**
- 选项 A：每单抽成（GMV %）
- 选项 B：餐厅月费 SaaS
- 选项 C：A + B 混合

## Roadmap Status
| 阶段 | 内容 | 状态 |
|------|------|------|
| 0 | 项目初始化 + 设计文档 | ✅ |
| 1 | 配酒主流程 7 步页面 | ✅ |
| 2 | MBTI 引擎 | ✅ |
| 3 | AI 推荐算法 | ✅ |
| 4 | UI 基础 / 配酒组件 | ✅ |
| 5 | 编译验证 | ✅ |
| 6 | Supabase 真实接入 (P0) | ⏳ |
| 7 | 微信 OAuth (P1) | ⏳ |
| 8 | MBTI 个人页 (P1) | ⏳ |
| 9 | 员工看板 + 管理后台 (P2) | ⏳ |
| 10 | 支付对接 (P3) | ⏳ |
| 11 | 生产部署 (P3) | ⏳ |

## Known Gaps / 漏洞
1. **商业模式未定** — 抽成 vs 月费 vs 混合，目前没拍板
2. **获客策略缺** — 餐厅 BD 流程 / 定价 / 谁去签 / 第一批种子餐厅
3. **酒水 SKU 数据少** — seed 只 5 款，扩盘要补；扩到几百款后推荐算法的性能 / 质量需要重新评估
4. **MBTI 起步数据稀疏** — 新用户没有历史，推荐算法该如何处理冷启动？文档未明确
5. **管理后台完全空** — 餐厅老板自己更新酒单 / 菜单 / 文案的能力还没设计
6. **多餐厅多门店逻辑** — 现在 seed 1 家餐厅，schema 是否支持连锁 / 多门店？需 review
7. **没有客户支持 / 反馈通道** — 客人遇到问题没法说

---

## Version History (PRD 演进)

### v0.3 — 2026-04 中后期
**变化：** 编译验证通过；所有 10 路由生成 0 错误 0 警告；UI + 业务逻辑闭环完成。
**Why：** 进入"等待生产数据库 + 微信 OAuth"的关卡，dev 工作的"前端 + 静态数据"阶段收尾。

### v0.2 — 2026-04 中
**变化：** 配酒 7 步全流程页面 + MBTI 引擎 + 三维推荐算法落地。
**Why：** 设计文档落地为可运行代码，验证整体 UX flow 通畅。

### v0.1 — 2026-04-12
**变化：** 项目启动 + 设计文档（specs/2026-04-12-ayatana-pro-design.md）+ 技术栈选定。
**Why：** Next.js 16（App Router）+ Tailwind v4 + Framer Motion 是当下最适合做"国内可部署 + 移动 H5 + 高级感动效"的组合；Supabase 上手快、postgres 灵活，符合 MVP 节奏。

### v0.0（初始假设）
**核心假设：**
- 中高端餐厅愿意付费提升酒水转化
- 客人愿意花 1 分钟做"选菜 + 口味"换 AI 推荐
- MBTI 画像作为玩法可以提升留存 + 数据资产价值
