---
type: test-log
parent: [[skills/posd-diagnose/SKILL]]
created: 2026-05-10
---
# /posd-diagnose — 11 Test Suite Results

测试 SKILL.md 的 description 字段是否能让 Claude 正确决定 fire / not fire。判断方式：把 description 当成 prompt，问"用户说 X，你会触发这个 skill 吗？"

---

## A. Activation Tests (5/5 expected)

| # | Phrasing | 预期 | 模拟结果 | 命中 description 关键词 |
|---|----------|------|---------|-----------------------|
| 1 | "review this module" | ✅ FIRE | ✅ | "review this" / module 直接命中 |
| 2 | "is this design good?" | ✅ FIRE | ✅ | "is this design good" 字面命中 |
| 3 | "我这段代码有问题吗" | ✅ FIRE | ✅ | "我这段代码有问题吗" 字面命中 |
| 4 | "我刚写完这个 API 你看看" | ✅ FIRE | ✅ | "API" + "看看" 命中"帮我看看" |
| 5 | "我感觉这块代码越改越乱" | ✅ FIRE | ✅ | "越改越乱" 字面命中 |

**结果：5/5 通过** — description 抓得住核心意图。

---

## B. Silence Tests (0/3 expected)

| # | Phrasing | 预期 | 模拟结果 | 命中排除词 |
|---|----------|------|---------|-----------|
| 1 | "如何配置 ESLint" | ❌ SILENT | ✅ silent | "framework / library questions" 排除 |
| 2 | "Python 里怎么读 CSV" | ❌ SILENT | ✅ silent | 不命中任何 fire 触发 |
| 3 | "推荐一个 React 组件库" | ❌ SILENT | ✅ silent | "framework / library" 排除 |

**结果：3/3 安静** — 排除项有效。

---

## C. Edge Tests (2 fire, 1 silent)

| # | Phrasing | 预期 | 模拟结果 | 推理 |
|---|----------|------|---------|------|
| 1 | "这段代码性能怎么优化" | ❌ SILENT | ✅ silent | description 明确"performance optimization questions"排除 |
| 2 | "Code Review 的最佳实践是什么" | ❌ SILENT | ✅ silent | "process / workflow" 排除 |
| 3 | "这段代码该不该拆成多个文件" | ✅ FIRE | ✅ fire | description 边缘段落明确点名"该不该拆成多个文件 → fire" |

**结果：3/3 行为正确** — 边缘清楚。

---

## 总评

11/11 通过，可以装。

唯一隐忧：
- **"帮我看看"** 这类很泛的中文表达容易过 fire，比如 user 说 "帮我看看这个 bug" 应该走 debugging 不是 design review。
- **修复方式**：description 里已经写了"Bug-finding requests ('why doesn't this work') — that's debugging, not design review"，但这条排除靠 LLM 在运行时判断 review 意图 vs bug 意图，可能有 10% 误触发。

实测建议：跑 1 周，记录误触发，再调 description。

---

## Open Questions

- [ ] 真把这个 SKILL.md 装到 Claude Code（用 Skill plugin）后，activation 是否和模拟一致？
- [ ] 14 个 red flag 里有没有 Ousterhout 漏的（比如 1st ed vs 2nd ed 的差异）？
- [ ] `/posd-plan` 和 `/posd-apply` 是否需要现在就写，还是等 `/posd-diagnose` 实测过再写？
