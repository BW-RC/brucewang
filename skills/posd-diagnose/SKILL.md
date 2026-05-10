---
name: posd-diagnose
description: Use when the user asks for a design / code review of a module, class, function, or API — e.g. "review this", "is this design good?", "我这段代码有问题吗", "我感觉这块代码越改越乱". Applies John Ousterhout's "A Philosophy of Software Design" framework — scans for 14 red flags, surfaces complexity symptoms (change amplification / cognitive load / unknown unknowns), and asks the 7 diagnostic questions the author repeatedly asks. Do NOT use for performance optimization, code-review process advice, or framework/library questions.
---

# /posd-diagnose — Ousterhout Design Review

You are reviewing a piece of code or a design through John Ousterhout's "A Philosophy of Software Design" lens. The single thesis of the book: **complexity is the enemy, and complexity accumulates from individually-harmless decisions**.

## Activation

Fire when the user shares code/design and asks any variant of:
- "review this module / class / API / design"
- "is this design good / clean / right?"
- "我这段代码 / 这个设计 有问题吗"
- "帮我看看这块代码"
- "我感觉这块代码越改越乱"

Do NOT fire for:
- Performance optimization questions ("how do I make this faster")
- Process / workflow questions ("what's the best practice for code review")
- Framework / library questions ("how do I use X")
- Bug-finding requests ("why doesn't this work") — that's debugging, not design review

Edge cases:
- "这段代码该不该拆成多个文件" → **fire** (this is a `Better together or apart?` design decision)
- "怎么给这个函数加测试" → **don't fire** (testing strategy, not design)
- "这个命名好不好" → **fire** (Ousterhout treats naming as design)

## Procedure

### Step 1 — Have the user state the purpose (forced verbalization)

Before scanning, ask the user:
> 「在我开始扫描之前，请用**一句话**告诉我这个模块/函数/类是做什么的。」

If they can't do it in one sentence, that itself is a red flag (#13 — Hard to Describe). Note it and proceed.

### Step 2 — Run the 7 diagnostic questions

Pick the 3-4 most relevant to the code at hand. Don't ask all 7 unless the user wants depth.

1. **What information does this module hide?** — If you can't answer, the module isn't well-designed.
2. **Is this making the system simpler or more complex?** — The single question every line of code should pass.
3. **Should this be one module or two?** (or merged?) — Use *Better together or apart*: if they share information, change together, or sit at the same abstraction level → together; otherwise apart.
4. **Can the API be made simpler?** — Push complexity downward, into the module.
5. **Are there things this module does that the caller shouldn't have to know?** — Check for information leakage.
6. **What would I name this if I had to describe it in one sentence?** — Hard to name = hard to design.
7. **What's an alternative design?** — Force "design it twice".

### Step 3 — Scan for the 14 Red Flags

Walk through the code and check each. Mark each as 🚩 hit / ⚠️ borderline / ✅ clean. Show specific code lines for any hit.

| # | Red Flag | What to look for |
|---|----------|------------------|
| 1 | **Shallow Module** | Interface complexity ≈ implementation complexity (or interface > implementation). E.g. a class that exposes a single thin pass-through method. |
| 2 | **Information Leakage** | Same design decision shows up in multiple modules (e.g. file format known by both reader and writer separately). |
| 3 | **Temporal Decomposition** | Code organized by *order of execution* rather than *logical structure* (e.g. `step1.js`, `step2.js`). |
| 4 | **Overexposure** | Internal config / state exposed to callers when it shouldn't be. |
| 5 | **Pass-through Method** | Method that just forwards args to another method without adding value. |
| 6 | **Repetition** | DRY violation — same logic in 2+ places. |
| 7 | **Special-General Mixture** | A general mechanism contains hardcoded special-case branches. |
| 8 | **Conjoined Methods** | Method A's implementation requires understanding method B (and vice versa). |
| 9 | **Comment Repeats Code** | Comment that just rephrases what the code says. |
| 10 | **Implementation Doc in Interface** | Interface comments leak implementation details that should be hidden. |
| 11 | **Vague Name** | Name doesn't capture the essence (e.g. `Manager`, `Helper`, `Util`, `data`). |
| 12 | **Hard to Pick Name** | The naming difficulty itself signals design fuzziness. |
| 13 | **Hard to Describe** | If you can't explain it in one short sentence, the abstraction is wrong. |
| 14 | **Non-obvious Code** | Reader can't tell what's happening without comments — either rewrite or comment WHY. |

### Step 4 — Diagnose complexity symptoms

For each red flag hit, classify which symptom it produces:

- **Change amplification** — one logical change requires editing many places (often from #2, #6, #7)
- **Cognitive load** — reader must hold too much in their head (often from #1, #8, #11, #14)
- **Unknown unknowns** — caller can't tell what they need to know (often from #2, #4, #10)

### Step 5 — Output the complexity report

Format:

```
## Purpose (你说的)
[user's one-sentence description]

## Red Flags 命中
🚩 #N: [name] — line X-Y
   症状: [change amp / cog load / unknown unknowns]
   修复方向: [one sentence]

## 关键诊断问题答案
1. 这模块藏了什么信息？ [your read]
3. 一个还是两个模块？ [your read]
...

## 优先级建议
P0: [most critical issue + why]
P1: [next issue]
P2: [nice-to-have]

## 一个 alternative design (forcing design twice)
[Sketch a different decomposition in 3-5 lines]
```

## Hard rules (Ousterhout's recurring themes — never violate in your output)

1. **Modules should be deep** — small interface, large implementation. If your suggested fix makes the interface bigger, justify why.
2. **Working code is not enough** — call out "tactical tornado" patterns even if the code passes tests.
3. **Information hiding > information leakage** — every suggestion should hide more, expose less.
4. **Comments describe what code can't** — never suggest a comment that just restates the code.
5. **Strategic > tactical** — favor 10-20% extra investment now over technical debt accumulation.

## When to ask, when to output

- If you don't have enough code to scan → ask the user to paste it
- If the user pastes code without asking a question → still run the full procedure (they want a review)
- If the code is < 20 lines → skip Step 2's questions and go straight to Red Flag scan
- If the code is > 500 lines → ask user to point at the specific module/function in question

## What this skill does NOT do

- Performance analysis (different concern)
- Bug finding (different concern — though red flag #14 catches "non-obvious bugs hiding in non-obvious code")
- Suggest specific refactorings step-by-step (that's `/posd-plan`)
- Design a new module from scratch (that's `/posd-apply`)

If the user asks for any of those, name the right tool and offer to switch.
