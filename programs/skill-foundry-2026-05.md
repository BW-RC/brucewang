---
type: program
status: phase-1-complete
tags: [skills, methodology, books, library, milestone]
created: 2026-05-11
updated: 2026-05-11
period: 2026-05-10 to 2026-05-11
---
# Skill Foundry — 2026-05 Phase 1

> 把"书 → 私人方法论 skill"管道从 0 跑到 5 skill 的全过程记录。**核心证明**：无 PDF 也能从训练数据 + 跨源验证提取出可用的工具级知识；思想级知识不强行 skill 化是对的选择。

## 这两天交付了什么

### 工具产物
- 1 个 SOP：`sops/turn-book-into-claude-skill.md`（含 2 个 patch：工具级/思想级分类 + 3 层 vs 并列 layout）
- 5 个 skill：
  - `posd-diagnose` ← Ousterhout *A Philosophy of Software Design*
  - `pragprog-diagnose` ← Hunt & Thomas *The Pragmatic Programmer*
  - `ddd-model` / `ddd-strategic` / `ddd-tactical` ← Eric Evans *Domain-Driven Design*
- 5 份 concept 提取笔记（3 工具级 + 2 思想级）：
  - `concepts/philosophy-of-software-design.md`
  - `concepts/pragmatic-programmer.md`
  - `concepts/domain-driven-design.md`
  - `concepts/design-of-design.md`（思想级 / Brooks）
  - `concepts/engineering-cybernetics.md`（思想级 / 钱学森，置信度 60% 诚实标注）

### 元产物（更重要）
- **验证了 SOP 的"工具级 vs 思想级"分类有效**：Brooks 的回忆录 + 钱学森的数学专著都不该做 skill
- **验证了"无 PDF 提取"流程可行**：训练数据 + 公开摘要 + 跨源验证，工具书可达 90-95% 置信度
- **验证了 5 个 skill 的边界设计**：每个 skill description 显式 defer 别人领域，不抢 fire
- **添加了 curation 原则**：早期严格收录被广泛认可的书，库够大后放宽

## Skill 库布局图

```
posd-diagnose       ← 模块/API 设计层
pragprog-diagnose   ← 项目/实践 健康度
ddd-model           ← 业务建模
ddd-strategic       ← 系统架构边界
ddd-tactical        ← DDD 代码实现
   ↑
   ↓
concepts/  ← 5 份源材料供未来 cross-check + 引用
sops/turn-book-into-claude-skill.md  ← 复用的方法论本身
```

## 串联到 ayatana-pro

5 个 skill 都在 ayatana-pro Phase A 收尾时实战用过：
- `posd-diagnose` 审 `lib/recommend.ts` + `lib/mbti.ts`，识别 4 个 P0 红旗（55/45 跨文件泄漏 / clamp 公式重复 / origin silent special case / 16-letter 未文档化）
- `pragprog-diagnose` 未直接用，但 anti-pattern 概念帮判断了 v0.3 → v0.4 哪些是"为想象未来设计"
- `ddd-*` 三件套指导了 `@ayatana/core` npm package 抽包策略（按 Aggregate 划分而不是按"算法/数据"）

Phase B 启动后，这 5 个 skill 会持续被调用——这就是 ROI。

## 思想级笔记的隐性价值

Brooks 和钱学森看似没 skill 直接 fire，但他们的"思想框架"在 review 报告里被反复引用：
- Brooks 的 **Second-System Effect** → 直接 flag 给 v0.4 PRD（3 层后台 + 积分 + 等级 + 推广位 = 边缘）
- 钱学森的 **开环 vs 闭环** → 提示 ayatana-pro 每个 feature 都要有 success metric

这些不会"自动 fire"，但当我看到对应场景时会**回头去查**。这正是思想级笔记的设计目的。

## 时间投入

| 阶段 | 内容 | 实际用时 |
|------|------|---------|
| SOP 编写 + 第 1 本书 (Ousterhout) | 全套流程验证 | ~60 分钟 |
| 第 2 本（Pragmatic Programmer）| 工具级，1 skill | ~30 分钟 |
| 第 3 本（DDD）| 工具级，3 skill（并列结构）| ~50 分钟 |
| 第 4-5 本（Brooks + 钱学森）| 思想级，concept only | ~40 分钟 |
| 实战验证（posd 审 recommend.ts + mbti.ts）| | ~20 分钟 |
| **总计** | | **~3.5 小时** |

5 个 skill + 5 份笔记 + 1 个 SOP，3.5 小时——可复用且终身可用。

## 下一阶段（Phase 2 想法）

不立即做，但放进 backlog：

1. **完成 Pragmatic 的另外 2 层 skill**：`/pragprog-plan` + `/pragprog-apply`，让所有书工具化完整
2. **完成 Ousterhout 的另外 2 层**：`/posd-plan` + `/posd-apply`
3. **第 6 本书**——用户说"前期严格"，下一本建议候选：
   - **Designing Data-Intensive Applications** by Martin Kleppmann（系统设计圣经，工程界共识）
   - **The Mom Test** by Rob Fitzpatrick（客户访谈工具书，直接喂 ayatana 早期访谈）
   - **Thinking in Bets** by Annie Duke（决策学，泛用）
4. **实战反馈环**：每月看一次 skill 触发记录，调整 description 边界

## 关键学到的几件事

1. **Skill description 是决定一切的字段**——里面的"do NOT use for X → defer to Y"显式排除是不抢 fire 的核心机制
2. **Edge tests 是分水岭**——Activation/Silence 测试 5+3 容易过，Edge 测试（"该不该拆文件" / "性能优化"）才区分好用 vs 能用
3. **3 层结构不普适**——Ousterhout / Pragmatic 适合 diagnose/plan/apply 递进；DDD 适合 model/strategic/tactical 并列。SOP 已经吸收这个区分
4. **思想级书强行 skill 化会出错**——Brooks 散文 + 钱学森数学 强行做成 procedural skill 都会沦为 fortune cookie generator
5. **Curation 严格度随库大小放宽**——早期必须经典；库够大后才允许冷门 / 实验

## See Also
- [[sops/turn-book-into-claude-skill]]
- [[concepts/philosophy-of-software-design]] / [[concepts/pragmatic-programmer]] / [[concepts/domain-driven-design]]
- [[concepts/design-of-design]] / [[concepts/engineering-cybernetics]]
- [[skills/posd-diagnose/SKILL]] / [[skills/pragprog-diagnose/SKILL]]
- [[skills/ddd-model/SKILL]] / [[skills/ddd-strategic/SKILL]] / [[skills/ddd-tactical/SKILL]]
- [[projects/ayatana-pro/_index]] — 5 个 skill 在 Phase A 实战首战

---

## Timeline
- **2026-05-10** | SOP 写 + Ousterhout 提取 + posd-diagnose v0.1（11/11 测试过）+ 实战审 recommend.ts + mbti.ts
- **2026-05-10** | Pragmatic Programmer 入 vault + pragprog-diagnose 装好
- **2026-05-11** | DDD 入 vault + 3 个并列 skill（model / strategic / tactical）装好
- **2026-05-11** | Brooks Design of Design + 钱学森 工程控制论 入 vault（思想级，no skill）
- **2026-05-11** | Phase 1 收官，写本程序文档；下一步进 ayatana-pro Phase B
- **2026-05-11 (晚)** | Vault 配 GitHub 云备份：remote 加 `https://github.com/BW-RC/brucewang.git` (Private)，`gh auth login` HTTPS web browser 流程完成认证，12 commits 全部 push 上去。之后每次 vault 写完只需 `git push`。Memory 存 `reference_vault_github_remote.md`。
