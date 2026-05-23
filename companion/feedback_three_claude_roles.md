---
name: three-claude-roles
description: "feature-flow 流程下用户偏好开 3 个 claude 并行 — writer (主开发) / explainer (只读+画图+总结) / data (改数据相关代码+检查数据完整性)，每角色权限边界 + 互相通信通过 3 份 handoff snapshot + 触发词 \"刷 memory\""
metadata:
  node_type: memory
  type: feedback
---

# 3-claude 并行角色 + 通知机制

**规则**：用户做一个完整 phase / feature 时偏好开 3 个 claude tab，**角色 + 权限边界严格区分**，**互相通知通过 3 份 handoff snapshot + 触发词刷 memory**。

## 角色矩阵

| 角色 | 改代码？ | 主要职责 | 触发词 |
|---|---|---|---|
| **Writer** | ✅ 全部 | 主开发、训练、ssh 改远程、跑 codex rescue、merge | 默认（不需触发） |
| **Explainer** | ❌ 仅 `.md`/`.txt`/draw.io | 解释代码 / 概念；draw.io 画流程图；markdown / txt 总结；read-only bash；web search | 第一句话："explainer mode — ..." |
| **Data** | ✅ 仅限数据代码 | data prep / dataset loader / parquet+mp4+meta 完整性检查 / polarity 等 silent bug catch | 第一句话："data mode — ..." |

⚠️ **角色 activation 必须显式 confirm**（防止用户敲错触发词时 session 默默以 writer 行为运行）：
- Tab 2 / Tab 3 收到 first message 后，**first response 必须**说："Active role: **Explainer** (or **Data**). I will not Edit/Write disallowed files. If asked to modify out-of-scope files, I will refuse and re-ask."
- first message 没明确角色触发词 / 拼写错 → 该 session 在 confirm 角色前**不可** Edit / Write / ssh / git push 任何东西，先反问一句确认

**Explainer 权限边界**：
- 可以 Write/Edit: `.md`、`.txt`、draw.io 文件（图片/文档类）
- **不能** Edit/Write: `.py`、`.yaml`、`.json`、`.sh`、`.ts`、`.js`、`.cpp`、`.h` 等代码文件
- **不能** ssh 改远程代码、git push、跑训练/eval

**Data 权限边界**：
- 可以改：data 相关 prep script、dataset loader、validator、完整性检查工具
- **不能改**：训练 loop (e.g. `training/train.py`)、model 定义、loss、config schema、训练 launcher 参数
- 可以 ssh 改远程，但 scope 同上

## 通信机制 — 3 份 handoff snapshot + "刷 memory" 触发词

每个 session 写**自己**的 snapshot 文件，peer 通过触发词 reload。

| Snapshot | 写者 | 路径 |
|---|---|---|
| writer handoff | Writer | `<project_memory>/project_writer_handoff.md` |
| data handoff | Data | `<project_memory>/project_data_handoff.md` |
| explainer handoff | Explainer | `<project_memory>/project_explainer_handoff.md` |

**触发词约定**（任何 session 都认）：
| 用户输入 | 该 session 应做 |
|---|---|
| `刷 memory` / `更新 memory` / `reload context` | re-read `MEMORY.md` + 3 份 `project_*_handoff.md`，纳入 working context |
| `通知 peer` / `notify peer` | 立刻写 / 更新 own snapshot + 打印 "切去 X tab 说 '刷 memory'" |

**Writer 和 Data 的强约束**：每完成一块 logical 工作（一次 commit + push、一份 data fix、一轮 integrity check）后**必须**：
1. 刷 own handoff snapshot
2. 打印一句话给用户："已更新 X handoff。切去 Tab Y 说 '刷 memory'"

不要默默改完不通知 peer — 否则 peer 看着 stale snapshot 给错答案。

**Why**:
- 让 explainer 独立 session 是因为它可以专注解释 + 画图，不被主开发上下文塞满
- 让 data 独立 session 是因为数据问题（如 dataset polarity / convention mismatch）需要专注查上下游 silent bug，不被训练 debug 打断
- writer 不被另两个 tab 的 read/data 任务分心
- 3 份 snapshot 而非 1 份是因为 writer 改代码 / data 改数据 / explainer 写笔记是**并行独立流**，三向通信比单向 fan-out 更准确

**How to apply**:
- 用户调 `Skill(skill="feature-flow")` 时 Bootstrap Step 8 必提醒开齐 3 tab + 给 first-message 模板（含触发词）；3 份 snapshot 在 Bootstrap Step 5 init
- 用户直说 "开个 tab 帮我解释" → 给 explainer 模板
- 用户直说 "开个 tab 帮我查数据" → 给 data 模板
- 每个 session 改完事情主动写 own snapshot + 提示用户去通知 peer

**关联**:
- [[project_writer_handoff]] — writer snapshot 实例
- `~/.claude/skills/feature-flow/SKILL.md` Bootstrap Step 5 + Step 8 — snapshot init + first-message 模板 + 触发词约定
