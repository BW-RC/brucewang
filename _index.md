# Rowschild AI Knowledge Base

由 AI 持续维护的知识库，遵循 gbrain 推荐 schema（MECE 目录 + Compiled Truth/Timeline 两层页面 + Enrichment on Every Signal）。

## 入口文件
- **[[RESOLVER]]** — 归档决策树（创建任何新页面前必读）
- **[[schema]]** — 页面模板和约定

## 标准目录（gbrain 18 + 用户扩展 3）

### 实体（人 / 组织 / 关系）
- **people/** — 人物（一人一页，canonical slug = `first-last.md`）
- **companies/** — 组织（公司、基金、供应商、品牌）
- **deals/** — 财务交易 + 决策
- **meetings/** — 具体会议记录（`YYYY-MM-DD-slug.md`）
- **hiring/** — 招聘流程

### 工作 / 创造
- **projects/** — 正在做的事（有 repo / 团队 / 活跃工作）
- **ideas/** — 还没人在做的可能性
- **programs/** — 涵盖多个项目的长期工作板块

### 知识 / 思考
- **concepts/** — 可教的思维模型 / 框架（≤200 字精炼）
- **writing/** — 长文 / 论述（已发布或在写）
- **research/** — 行业 / 市场 / 竞品研究（合成的分析）⭐ 用户扩展
- **sources/** — 原材料（PDF / 批量导出 / 文章原文）

### 运营 / 治理
- **sops/** — 标准操作程序（可重复执行的 how-to）⭐ 用户扩展
- **org/** — 你的机构的战略 / 结构 / 内部动态
- **civic/** — 政策 / 立法 / 政府监管

### 内容 / 影响力
- **media/** — 内容生产 / 分发 / 社交监控

### 私人
- **personal/** — 私人反思 / 健康 / 内心生活
- **daily/** — 每日日记（`YYYY-MM-DD.md`）⭐ 用户扩展
- **household/** — 家务运营 / 房产 / 物流

### 工具 / 流转
- **prompts/** — 可重用的 LLM 提示模板
- **inbox/** — 暂未归类的快速捕获
- **archive/** — 已归档（不再活跃但保留历史）
- **agent/** — Agent 产出的简报 / 摘要 / 研究

## 工作流

1. **你**：把原材料（文章、链接、PDF、对话记录）放入 `inbox/` 或对应目录
2. **AI Agent**：阅读 → 走 [[RESOLVER]] 决策树 → 整理成结构化笔记 → 双层页面（上层 Compiled Truth，下层 Timeline）
3. **gbrain**：自动索引这些笔记，维护 cross-reference，触发 enrichment
4. **任何 Agent**：通过 gbrain MCP 查询 → 获取一致答案

## 三大核心原则

1. **MECE 目录** — 每条信息有唯一主页（不重复、不遗漏）。RESOLVER.md 是总决策树。
2. **Compiled Truth + Timeline** — 上层永远是当前真相（重写式），下层是时间轴（追加式）
3. **Enrichment on Every Signal** — 每收到一条新信号就更新相关页面，不是被动堆积

## 多 Agent 共享
本 vault 由 gbrain MCP 暴露给多个 AI agent。所有 agent 遵循同一份 RESOLVER.md。

---

**修改记录:**
- 2026-05-07 | 应用 gbrain schema：建立 RESOLVER.md / schema.md / 22 个目录 README.md（每个目录都有本地解析规则）；将原 6 目录改为小写规范（People → people, Projects → projects, etc.）
