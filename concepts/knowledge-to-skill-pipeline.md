# 🏗️ Knowledge → Skill Pipeline

> Transform passive knowledge into executable agent capabilities.

## 核心理念

**知识 ≠ 技能。** Obsidian里的笔记是静态的，只有被读取才有价值。而技能是动态的——agent 能在合适的时机自动激活并执行。

这个管道把两者连接起来。

---

## 方法（来自 Claude Skills 教程，适配 OpenClaw）

### 判断：哪些知识可以变成 skill？

```
测试问题：这个知识是否可以描述为"重复的步骤/规则"？
如果答案是可以 → 可以 skillify
如果答案是否 → 它可能是一篇参考笔记，不是 skill
```

适合 skillify 的笔记类型：
- ✅ SOP（标准操作流程）
- ✅ 框架/方法论（有步骤顺序）
- ✅ 检查清单（可执行）
- ✅ 项目流程（有重复性）
- ❌ 会议记录
- ❌ 个人日记
- ❌ 原始研究资料

### Skillify 五步流程

**Step 1:** 回答 5 个问题
1. 这个知识解决什么问题？
2. 步骤是什么？
3. 重复出现的规则？
4. 常见的错误？
5. 作者向读者提问的问题？

**Step 2:** 确定触发词
- 用户会用什么自然语言问类似的事情？
- 不要用术语，用真实对话场景

**Step 3:** 生成 SKILL.md
- frontmatter（name, triggers, description）
- Contract（3-5个保证）
- Phases（步骤化流程）
- Output Format（产出标准）
- Anti-Patterns（不该做什么）

**Step 4:** MECE 检查
- 和已有 skills 比较，不重复
- 如有冲突 → 扩展已有 skill，不新建

**Step 5:** 映射记录
- 源笔记 → skill 路径
- 笔记更新时，skill 同步更新

---

## 已完成的应用

| 来源 | Skill | 类型 |
|---|---|---|
| The 1-Page Marketing Plan — Allan Dib | `one-page-marketing-plan` | 框架 → Apply |
| The 1-Page Marketing Plan — Allan Dib | `one-page-marketing-plan-diagnose` | 框架 → Diagnose |
| Obsidian 笔记（任意） | `note-to-skill` | 元技能 |

---

## 架构图

```
Obsidian Vault                OpenClaw Skills
┌─────────────┐              ┌──────────────────┐
│ SOPs/        │ ──Read──▶   │ sop-name/SKILL.md │
│ concepts/    │              │ framework/SKILL.md│
│ programs/    │              │ book-plan/SKILL.md│
│ meetings/    │              └──────────────────┘
│ books/       │                      │
└─────────────┘                      ▼
                            Agent 自动激活执行
```

## 下一步

- [ ] 营销管理 第16版 → 拆成多个 skill（STP, 4P, CBBE）
- [ ] 扫描 Obsidian vault 中现有的 SOP/framework → 批量转换
- [ ] 建立笔记 ↔ skill 同步机制
