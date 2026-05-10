---
type: project
parent: [[projects/ayatana-pro/_index]]
tags: [design, ui, ux, tokens, taro]
created: 2026-05-10
updated: 2026-05-10
direction: modern-editorial
---
# Ayatana Pro — UI/UX Spec (Modern Editorial)

> 2026-05-10 用户在 3 个候选中选定 **Option 1 — Modern Editorial**（理由："最大众简洁"）。本文档锁定设计 token，作为 Taro 4 脚手架 + Web 后台 Tailwind v4 的源头。

## Direction：Modern Editorial

杂志级排版，黑金主调，大留白。气质参考：The New York Times Style / Kinfolk / 高端酒店餐单。**核心反击对象**：避免典型 SaaS 的 "purple gradient on white" 通用感。

---

## 字体 Token

| 角色 | 字体 | Fallback |
|------|------|----------|
| 大标题（Display） | **PP Editorial New** (or Tiempos Headline) | `Times New Roman, serif` |
| 中文显示 | **思源宋体 Source Han Serif SC** | `serif` |
| 正文（Body） | **Inter** (already in v0.3) | `system-ui, sans-serif` |
| 中文正文 | **思源黑体 Source Han Sans SC** | `sans-serif` |
| 数字 / 数据 | **Söhne Mono** or fallback `JetBrains Mono` | `monospace` |

字号比例：`64 / 48 / 32 / 24 / 18 / 16 / 14 / 12`（modular scale 1.5 → 黄金分割接近）

---

## 颜色 Token (CSS variables)

```css
:root {
  /* Foundation */
  --bg-paper:        #FBF9F4;   /* 米白主背景，纸感 */
  --bg-ink:          #161513;   /* 深墨黑次要背景 */
  --bg-elevated:     #FFFFFF;   /* 卡片底色 */

  /* Text */
  --ink-primary:     #1A1815;   /* 主文字，纯黑略偏暖 */
  --ink-secondary:   #5C544B;   /* 次要文字 */
  --ink-tertiary:    #9B8E7E;   /* 辅助文字 */

  /* Accent — 黑金 */
  --gold:            #B89968;   /* 主金，偏沉稳 */
  --gold-deep:       #8B6F3F;   /* 深金，按下/激活态 */
  --gold-soft:       #E8DCC4;   /* 浅金，背景点缀 */

  /* Wine palette (语义色) */
  --wine-red:        #6B2436;   /* 红酒 */
  --wine-white:      #D4B97D;   /* 白酒 */
  --wine-rose:       #C97B7E;   /* 桃红 */

  /* States */
  --success:         #4A6B47;   /* 暗绿 */
  --warning:         #B8762F;   /* 暗橙 */
  --danger:          #8B2C2C;   /* 暗红 */
  --info:            #3A5673;   /* 暗蓝 */

  /* Lines & dividers */
  --line-hairline:   #E5DED2;
  --line-strong:     #1A1815;
}
```

**对比度核查**：
- `--ink-primary` on `--bg-paper` = ~14:1 ✅ AAA
- `--gold` on `--bg-paper` = ~3.5:1 ⚠️ 仅大字 OK，小字别用

---

## 间距 Token

8 倍数系统：`4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128`

页面边距：移动端 16px，平板 32px，桌面 64-96px（大留白是 editorial 灵魂）

---

## 圆角 Token

Editorial 风格倾向**直角 + 极小圆角**，不要 v0.3 的 `rounded-3xl`：

| 用途 | 值 |
|------|---|
| 卡片 / 容器 | `2px` (近似直角，仅消锯齿) |
| 按钮 | `0` (直角) |
| 输入框 | `2px` |
| 头像 / 标签 | `9999px` (圆) — 仅这一个例外 |

---

## 阴影 / 高度 Token

Editorial 不用大阴影。`hairline` 描边比阴影更高级：

```css
--shadow-paper: 0 1px 0 0 var(--line-hairline);  /* 纸边 */
--shadow-card:  0 4px 24px -8px rgba(26, 24, 21, 0.08);  /* 极淡 */
--shadow-modal: 0 20px 60px -20px rgba(26, 24, 21, 0.25);
```

---

## 动效 Token

| 名字 | 时长 | 缓动 | 用途 |
|------|------|------|------|
| `--motion-quick` | 150ms | `cubic-bezier(0.4, 0, 0.2, 1)` | 按钮 hover / active |
| `--motion-base` | 250ms | 同上 | 卡片入场 / 切换 |
| `--motion-slow` | 400ms | `cubic-bezier(0.16, 1, 0.3, 1)` (ease-out-expo) | 页面级转场 |
| `--motion-display` | 600ms | 同 slow | 大标题揭幕 / hero 区 |

**editorial 标志性效果**：
- 大标题用 **mask reveal** 或 **letter stagger**（每个字符 30ms 错位入场）
- 卡片用 **slide-up + fade**（10px translateY，不要超过 20px）
- 不用任何 spring / bounce / 过度弹跳

---

## 关键页面骨架（Phase A 第一轮要落的）

### 客人小程序
1. **扫桌码后首页** — 全屏纸感背景，居中大字 "今晚搭配" + 餐厅 logo + "开始" 按钮（直角金边）
2. **选菜界面** — 每道菜一行，左图右文，hairline 分隔。无卡片阴影。
3. **推荐结果页** — 顶部大字 "为你呈" + 3 款酒纵向排列；每款酒 = 大图 + serif 标题 + 一段 editorial 文案 + 推荐分数（小字小字号在右上）

### 商家小程序
4. **接单页** — 黑墨色背景反差，金色主按钮"已上酒"，强烈聚焦
5. **库存页** — 表格风格，pure data，灰白对比

### Web 后台
6. **登录** — 极简，只有一个 logo + 一个输入框 + 一个直角按钮
7. **餐厅 dashboard** — 仪表盘风格，serif 标题 + sans-serif 数据表

---

## 反例（Modern Editorial 绝对不做）

| 反例 | 原因 |
|------|------|
| 紫色 / 渐变背景 | 是典型 AI slop |
| `rounded-3xl` 大圆角卡片 | v0.3 风格，editorial 是直角 |
| Glass / 模糊背景 | iOS 风，editorial 是纸感 |
| Emoji icon | editorial 用线性图标 |
| 多色 CTA（蓝按钮、绿按钮、红按钮混用） | editorial 只用金色一个 accent |
| 渐变文字 | 不要 |
| 大量动画 | editorial 克制，关键时刻才动 |

---

## 实施顺序（影响 Phase A 工作量）

1. **Web 后台先做** — Next.js 16 + Tailwind v4，token 直接落 CSS variables（1 天）
2. **小程序设计 token 系统** — Taro 4 不支持 Tailwind，用 SCSS variables + 全局 mixin（2 天）
3. **共享组件库** — Button / Card / TextField / Heading 在 Web + 小程序两端实现（3-5 天）

---

## See Also
- [[ayatana-pro/_index]]
- [[ayatana-pro/prd]]
- [[ayatana-pro/code-audit]] — v0.3 设计 token 继承说明
- [[concepts/philosophy-of-software-design]] — 设计 token 文件本身也要 deep module，不要 leak 到组件里

---

## Timeline
- **2026-05-10** | UI/UX 方向定调 — 用户在 3 候选中选 Option 1 Modern Editorial（理由："最大众简洁"）。锁定字体 / 配色 / 间距 / 圆角 / 动效全套 token，作为 Taro 4 脚手架源头。
