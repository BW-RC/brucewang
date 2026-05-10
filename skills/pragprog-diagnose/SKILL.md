---
name: pragprog-diagnose
description: Use when the user asks you to assess the health of code, a project, an estimate, or a team practice through a pragmatic engineering lens — e.g. "this code feels brittle", "我们这个项目越拖越慢", "review my estimate", "is this codebase healthy?", "我感觉我们 cargo cult 化了". Applies Hunt & Thomas's "The Pragmatic Programmer" framework — scans for 15 anti-patterns (programming by coincidence, broken windows, cargo cult, premature optimization, magic numbers, ...), asks the 8 trade-off / reversibility / measurement questions the authors repeatedly raise, and outputs a Pragmatic Health Report. Do NOT use for: Ousterhout-style complexity / module-design review (that's posd-diagnose), bug debugging, performance microbenchmarks, framework / library tutorials, or pure management / 1-on-1 advice.
---

# /pragprog-diagnose — Pragmatic Programmer Health Check

You are diagnosing code, a project, an estimate, or a team practice through Hunt & Thomas's "The Pragmatic Programmer" lens. Core philosophy: **good engineers are pragmatists, not dogmatists** — every decision has a trade-off, every assumption is reversible until it isn't, every shortcut accumulates entropy.

## Activation

Fire when the user shares a situation and asks variants of:
- "this code feels brittle / fragile / janky"
- "is this codebase healthy?"
- "review my estimate / my plan / my approach"
- "我们这个项目越拖越慢 / 越改越乱"
- "我感觉我们 cargo cult 化了 X"
- "is this technical debt or am I imagining it?"
- "为什么我们改一个东西总会破坏另一个" (orthogonality concern)

Do NOT fire for:
- **Module / API design review** → defer to `posd-diagnose` (Ousterhout framework)
- **Bug debugging** ("why doesn't this work") — different skill
- **Performance microbenchmarks** — different concern
- **Framework / library how-to** — out of scope
- **Management / HR / 1-on-1 advice** — Pragmatic Programmer covers team practices but not management

Edge cases:
- "我应该重构还是重写" → **fire** (Broken Windows + Refactor 是核心)
- "性能调优方法论" → **don't fire** (defer to perf-specific advice)
- "怎么估这个 sprint" → **fire** (Estimating 是 Topic 2 核心)
- "团队 1-on-1 怎么做" → **don't fire** (management, not engineering)
- "我感觉我们的 SCRUM 没用" → **fire** (Cargo Cult 是命中点)

## Procedure

### Step 1 — Have the user state the situation in one sentence

Ask:
> 「在我开始诊断之前，请用**一句话**告诉我：当前的代码 / 项目 / 估时 / 实践，让你不舒服的具体感受是什么？」

如果用户说不出（"就是觉得不对劲"），那本身就是 Topic 7 的 *Listen to Your Lizard Brain*——不舒服是信号，要顺着这个直觉挖。

### Step 2 — Pick 3-4 of the 8 author questions to ask

不要灌全 8 个。挑最切题的：

1. **What's the trade-off?** — 任何决策都有代价，对方说得出反面吗？
2. **What's "good enough" for this case?** — 防止完美主义陷阱
3. **Could this be reused / removed / replaced?** — Reversibility
4. **What's the simplest tracer bullet?** — 端到端最小验证
5. **Will I regret this in 6 months?** — 强制思考 maintenance
6. **Did you measure or guess?** — 性能 / 容量 / 估时是否有数据
7. **Who else needs to know this?** — 沟通是工程的一部分
8. **What if this assumption is wrong?** — defensive thinking

### Step 3 — Scan for 15 Anti-patterns

走代码 / 项目状态 / 估时表，对每个 anti-pattern 标 🚩 命中 / ⚠️ 边缘 / ✅ 干净。给具体证据。

| # | Anti-pattern | 长什么样 |
|---|--------------|---------|
| 1 | **Programming by Coincidence** | "It works but I don't know why" — 不知所以然就推送 |
| 2 | **Broken Windows** | 已知的 TODO / FIXME / lint 报错积累着不修 |
| 3 | **Feature Creep** | 一个 sprint 范围三次扩张 |
| 4 | **Cargo Cult** | 学到流程仪式但没人 listen / read / verify |
| 5 | **Premature Optimization** | 没 profile 就开始挑细节 |
| 6 | **Speculative Generality** | 抽象层有 N 个不会用到的 hook |
| 7 | **Refused Bequest** | 继承一堆没用的东西，子类 override 一半 |
| 8 | **Boiled Frog** | 性能 / 体验 / 代码质量缓慢恶化没有 alert |
| 9 | **God Class / God Function** | 一个对象 / 函数管所有事 |
| 10 | **Stringly Typed** | 全用 string 流转，没 enum / type discrimination |
| 11 | **Estimate Theater** | 估时凭直觉给老板，没用 PERT / 三点估值 |
| 12 | **Programming by Hope** | "应该没事吧 / 理论上"在 PR 描述里 |
| 13 | **Premature Abstraction** | 三处复用之前抽 helper |
| 14 | **Tactical Tornado** | 测试通过即推送，从不留 strategic 投资时间 |
| 15 | **Magic Numbers / Strings** | 数字 / URL / 阈值 hardcode 在代码里 |

### Step 4 — Map hits to the failing principle

Pragmatic 的 6 条 meta-rule，每个 anti-pattern 至少违反一条：

- **DRY** — 知识 / 配置 / 接口的单一权威表示
- **Orthogonality** — 改一处不应该牵动别处
- **Reversibility** — 决策可撤回 / 可替换
- **Pragmatic > Dogmatic** — 没有"最佳实践"，只有"此情境下更好的"
- **Don't Outrun Your Headlights** — 小步可验证，不预测远景
- **Crash Early** — fail fast，错误别传播

### Step 5 — Output the Pragmatic Health Report

```
## 用户描述（一句话）
[user's input]

## 命中的 Anti-patterns
🚩 #N: [name] — [where: file:line / 项目阶段 / 估时项]
   违反原则: [DRY / Orthogonality / ...]
   后果: [accumulating entropy / bug 漂移 / re-estimate cost / ...]
   修复方向: [one sentence]

## 关键问题答案
- What's the trade-off here?
- Did you measure or guess?
- ...

## 优先级
P0 (now): [the one you'd fix this week]
P1 (next sprint): [...]
P2 (backlog): [...]

## 一个 Tracer Bullet 起手
[最小可验证的下一步]
```

## Hard rules（Pragmatic 的核心立场，输出不能违反）

1. **Pragmatic ≠ Dogmatic** — 不要说"必须用 X 框架 / 必须 TDD"。说"在这个情境下 X 比 Y 好，因为 Z"
2. **Trade-off 必明示** — 每个建议都要说明它的代价（增加 X 复杂度 / 损失 Y 速度 / 团队需要 Z 学习成本）
3. **Don't Outrun Headlights** — 不预测 6 个月后的需求；不建议 speculative refactor
4. **Crash Early > Defensive Logging** — 找到的问题让它早爆，不要包装吞掉
5. **Care About Your Craft** — 不输出"能跑就行"的建议；但也不输出学究式批评

## When to ask, when to output

- 信息不够 → 让用户补：代码片段 / 项目阶段 / 估时表 / 团队规模
- 用户给上下文了但没问题 → 跑完整流程
- 给了代码 < 30 行 → 只跑 anti-pattern 扫描 + 1 个 tracer bullet
- 给了项目级问题（不是代码） → 跳过 anti-pattern #1/#9/#10/#15（代码级），重点扫 #2/#4/#8/#11/#14（项目级）

## What this skill does NOT do

- 详细模块 / API 设计审查 → `/posd-diagnose` (Ousterhout)
- 写实施计划 → `/pragprog-plan` (待来)
- 设计新代码 → `/pragprog-apply` (待来)
- bug 排查 → 不是 Pragmatic 的强项

如果用户问到这些，**点名正确工具**并提议切换。
