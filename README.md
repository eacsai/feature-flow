# feature-flow

> **Claude Code skill**：一次性 bootstrap 一个新开发项目 — 远程 SSH workflow + 3-claude 并行协作（writer / explainer / data）。

当你开始一个涉及远程开发机（实验室 GPU、云 VM）的新项目，或者想在多个 Claude Code tab 里并行工作且每个 tab 有明确角色边界时，在 Claude Code 里调用 `/feature-flow` 会一次性帮你跑完 9 个 bootstrap 步骤。跑完之后，日常开发（开 branch / commit / codex review / merge）是由你的 memory 规则负责，**不**在本 skill 里。

## 目录

- [它做什么](#它做什么)
- [适用场景](#适用场景)
- [不适用](#不适用)
- [安装](#安装)
  - [选项 A — 用 Claude Code 自然语言安装（推荐）](#选项-a--用-claude-code-自然语言安装推荐)
  - [选项 B — 手动安装](#选项-b--手动安装)
- [用法](#用法)
- [9 个 bootstrap 步骤](#9-个-bootstrap-步骤)
- [3-Claude 协作模式](#3-claude-协作模式)
- [Companion memory 文件](#companion-memory-文件)
- [已 bootstrap 检测](#已-bootstrap-检测)
- [Bootstrap 之后的日常开发](#bootstrap-之后的日常开发)
- [依赖](#依赖)
- [定制](#定制)
- [设计思路](#设计思路)
- [许可证](#许可证)

---

## 它做什么

在一个新项目里跑 `/feature-flow`，会按顺序做下面这些事：

1. **检测**项目是否已经 bootstrap 过 — 如果是，直接 no-op 退出。
2. **收集**项目变量（`DEV_HOST`、`DEV_REPO`、`FORK_REMOTE`、`TARGET_BRANCH`、`PROJECT_NAME` / `REPO_NAME` / `REPO_SLUG`、`GIT_NAME` / `GIT_EMAIL`、……）通过 `AskUserQuestion` 一次问完。
3. **SSH setup + 可达性检查** — 如果你的 ssh alias 已经配好：直接 verify；如果没有：交互式 walkthrough 让你跑 `! ssh-keygen` / `! ssh-copy-id` 并替你写 `~/.ssh/config`。
4. **写 helper 脚本**（仅远程项目）：`sync-<repo>-review.sh` 和 `approve-<repo>-diff.sh`，带 race protection（approve 时校验 BASE_SHA）。
5. **初次 sync + `/init` 扫描** — 把远程代码 pull 到本地只读 review 快照，然后调 Claude Code 内置的 `/init` skill 生成描述项目结构的 `CLAUDE.md`。
6. **Init 3 份 session snapshot** — `project_writer_handoff.md` / `project_data_handoff.md` / `project_explainer_handoff.md`，写到你 Claude project 的 memory 目录。
7. **Upsert MEMORY.md 索引** — 加 3 份 snapshot + 角色边界 memory 的索引行；如果原文案过时也替换。
8. **Dry-run sanity check** — 验证每个必需 artifact（变量都非空、snapshot 都在、helper script 可执行、CLAUDE.md 已生成、远程可达、fork remote 配好、git identity 在）。
9. **打印 3-tab onboarding** — 给你 Tab 2 (explainer) 和 Tab 3 (data) 的 first-message 模板，让你粘进新 tab 激活角色边界。

然后退出。**完事。** 日常开发从此走你的 memory 规则。

## 适用场景

- ✅ **新项目要用远程开发机**（实验室 GPU、ksyun 之类），想要 deterministic setup（不要两周后还在补"忘了写 sync 脚本"）。
- ✅ **纯本地项目**但想要 3-tab 角色模式 + snapshot memory。传 `DEV_HOST=local`，Step 2–4 会优雅退化。
- ✅ **你在多个项目间切换**，想让每个项目都有一致的 bootstrap 形状（这样切换上下文不会损耗心力）。

## 不适用

- ❌ **每开一个 feature/phase branch 都跑一次。** 本 skill 是**每个项目跑一次**，不是每个 phase。日常 phase 工作由 memory 规则负责。
- ❌ **日常的 branch / commit / merge 自动化。** 这是**有意**不在 scope 里。bootstrap 和日常 workflow 生命周期不同，分开放各自的容器。
- ❌ **非 Claude Code 环境。** 本 skill 专门为 `claude code` CLI 的 Skill API 设计（`~/.claude/skills/<name>/SKILL.md`）。

## 安装

依赖：

- [Claude Code](https://claude.com/claude-code) CLI（支持 Skill API 的近期版本）
- `git`、`ssh`、`rsync`

下面两种安装方式选其一。

> **注意**：下面例子用 `~/Documents/feature-flow` 作为本地 checkout 路径；如果你习惯把本地 clone 放别处，替换即可。

### 选项 A — 用 Claude Code 自然语言安装（推荐）

⚠️ **重要**：先 `cd` 到你**打算用 `/feature-flow` 的目标项目目录**再开 Claude Code（不要在随便地方开）。原因是 prompt 会把 companion memory 装到当前 Claude project 的 memory 目录，而 Claude project 是按 cwd 决定的。

```bash
cd /path/to/your/target-project    # ← 必须先到目标项目目录
claude
```

然后把下面这段 prompt 粘进 Claude Code：

> ```
> 帮我安装 feature-flow skill (来源 https://github.com/eacsai/feature-flow.git)：
>
> 1. 如果 ~/Documents/feature-flow 不存在 → git clone https://github.com/eacsai/feature-flow.git 到那里。
>    如果存在 → 先 verify 它是 git 仓库 + origin URL 是 https://github.com/eacsai/feature-flow.git。
>    如果工作树有未提交修改 → 停下问我怎么办，不要继续。
>    否则跑 git pull --ff-only。
>
> 2. mkdir -p ~/.claude/skills/feature-flow，然后 cp ~/Documents/feature-flow/SKILL.md ~/.claude/skills/feature-flow/SKILL.md
>
> 3. 检测当前 cwd 对应的 Claude project memory 目录：~/.claude/projects/$(pwd -P | sed 's|/|-|g')/memory/。
>    如果该目录不存在 → 停下提醒我从目标项目目录打开 Claude Code，不要继续。
>    如果存在 → cp ~/Documents/feature-flow/companion/feedback_three_claude_roles.md 到那个 memory 目录。
>
> 4. 在那个 memory 目录的 MEMORY.md 末尾追加这一行（如果还不存在）：
>    "- [3-claude roles](feedback_three_claude_roles.md) — writer/explainer/data 权限边界 + 触发词 + role confirm 规则"
>
> 5. 打印 confirmation，列出 4 个文件现在的实际位置。告诉我在 Claude Code 输入 "/" 刷新 skill 列表，看 /feature-flow 是不是出现。
>
> 严格 scope：只允许操作 ~/Documents/feature-flow、~/.claude/skills/feature-flow/、上面检测到的 memory 目录。
> 不要跑 /feature-flow 本身 — 只装它。
> ```

Claude 会通过 `Bash` + `Write` 工具执行。你可能会被询问批准几次文件操作（`mkdir` / `cp`）。

> 为啥这能 work：Claude Code 对你的文件系统有读写权限（每次具体操作由 tool approval prompt 控制）。skill 本身就是一份 markdown 文件，"安装" 就是 `git clone` + `cp`。上面的 prompt 把意图操作 scope 到三个具体目录；**实际批准每个 tool 调用之前请 review 那个 approval prompt**（natural-language 只是声明意图，不能保证 100% sandbox）。

装完后在 Claude Code prompt 里输入 `/` 刷新 skill 列表 — 应该看到 `/feature-flow`。

### 选项 B — 手动安装

```bash
git clone https://github.com/eacsai/feature-flow.git ~/Documents/feature-flow
cd ~/Documents/feature-flow

# (1) 装 skill 本身
mkdir -p ~/.claude/skills/feature-flow
cp SKILL.md ~/.claude/skills/feature-flow/SKILL.md

# (2) 可选但推荐 — 把 companion memory 装到你打算用 skill 的那个 Claude project
#     的 memory 目录。把下面的路径替换成你实际的 Claude project memory dir
#     （Claude Code 按 cwd 创建，例如 ~/.claude/projects/-Users-you-Documents-<proj>/memory/）。
cp companion/feedback_three_claude_roles.md \
   ~/.claude/projects/<your-project>/memory/

# (3) Verify
ls ~/.claude/skills/feature-flow/SKILL.md
```

然后重启 Claude Code（或开个新 session），`/feature-flow` 会出现在 skill 列表里。

## 用法

在目标项目目录里：

```bash
cd /path/to/your/new-project
claude
```

然后在 Claude Code prompt 里：

```
/feature-flow
```

skill 会接管：

- 用一次 `AskUserQuestion` 批量问你变量。
- 如果需要，走 ssh setup walkthrough（你会粘 `! ssh-keygen` / `! ssh-copy-id` 命令；ssh-copy-id 时输一次远程账户密码就免密了）。
- 写 helper script 到项目根目录。
- 跑 codebase 扫描，init snapshot，索引 memory。
- 跑 sanity check，打印 onboarding 文本，退出。

时间：远程新项目 5–10 分钟，纯本地项目 2–3 分钟。

## 9 个 bootstrap 步骤

| Step | 做啥 | 何时 skip |
|---|---|---|
| 1 | 收集项目变量 | — |
| 2 | SSH setup + 可达性检查 | `DEV_HOST=local` |
| 3 | 写 `sync-<slug>-review.sh` + `approve-<slug>-diff.sh` | `DEV_HOST=local` |
| 4 | 初次 sync + `/init` codebase 扫描 + 拷 CLAUDE.md 到项目根 | — (sync 仅远程项目) |
| 5 | Init 3 份空 session snapshot | — |
| 6 | Upsert MEMORY.md 索引 | — |
| 7 | Dry-run sanity check | — |
| 8 | 打印 3-tab onboarding | — |
| 9 | 收尾 + 指向日常开发 reference | — |

每个 step 在 `SKILL.md` 里都有明确的失败恢复路径。skill 不会默默吞掉错误。

## 3-Claude 协作模式

你开 3 个 Claude Code tab 并行，每个有**严格的角色边界**：

| 角色 | Tab | 能改代码？ | 职责 |
|---|---|---|---|
| **Writer** | Tab 1 | 全部 | 主开发、训练、远程 ssh、跑 codex rescue、merge、commit、push |
| **Explainer** | Tab 2 | 仅 `.md` / `.txt` / draw.io | 解释代码 / 概念、draw.io 画流程图、markdown 总结、read-only bash、web search |
| **Data** | Tab 3 | 仅数据相关代码 | 数据 prep、dataset loader、parquet+mp4+meta 完整性、silent bug catch（polarity / convention / camera mismatch） |

**通信**通过 Claude project memory 目录里的 3 份 snapshot 文件：

- `project_writer_handoff.md`
- `project_data_handoff.md`
- `project_explainer_handoff.md`

**触发词**（任何 session 都认）：

- `刷 memory` / `reload context` → re-read MEMORY.md + 3 份 snapshot
- `通知 peer` / `notify peer` → 写 own snapshot + 提示用户切 tab

**角色 activation 强制 confirm**：Tab 2/3 收到 first message 后**第一句**必须显式说 "Active role: Explainer/Data. I will not Edit/Write disallowed files."。如果角色触发词敲错或模糊，该 session 在重新确认角色前**不可**做任何 mutation。

skill 在 Step 8 会给你 Tab 2/3 的精确 first-message 模板复制粘贴。

## Companion memory 文件

`companion/feedback_three_claude_roles.md` 是把角色边界 + 触发词语义 codify 成 Claude memory 的文件。`SKILL.md` 通过 `[[feedback_three_claude_roles]]` wikilink 引用它。

把它装到你 Claude project 的 memory 目录（选项 A 自动做；选项 B 手动）。

如果你忘了装，`/feature-flow` 仍然会在 upsert MEMORY.md 那步加索引行，但链接会指向不存在的文件。建议**装一次**。

## 已 bootstrap 检测

如果在已经 bootstrap 过的项目里调 `/feature-flow`，skill 会检测并以一句 no-op 退出。检测项：

- 3 份 session snapshot 都在
- MEMORY.md 索引齐
- `${PROJECT_ROOT}/CLAUDE.md` 存在
- 远程项目额外要求：`sync-*-review.sh` + `approve-*-diff.sh` 存在且 +x

纯本地项目跳过 helper script 检查。

## Bootstrap 之后的日常开发

Bootstrap 跑完，`/feature-flow` 跟你的关系就结束了。日常开发**不**由本 skill 负责，由**你已有的 memory 规则**负责。SKILL.md 结尾列了一张参考表，把每个日常动作映射到管它的 memory 文件：

| 用户做什么 | 该按哪条 memory |
|---|---|
| 开 feature/phase branch、commit、push | `feedback_plan_before_code`、`feedback_parallel_ssh` |
| 改完代码、判断要不要 codex review | `feedback_auto_codex_after_changes` |
| 跑 codex review | `feedback_codex_review_with_handoff` + `feedback_codex_review_autosync` + `feedback_codex_review_deep` + `feedback_codex_review_actually_run` |
| Cherry-pick / merge feature branch 到主集成 branch | `feedback_prefer_rebase_over_merge`（squash-rebase + `--ff-only`，禁 `merge --no-ff`） |
| 完成一块 logical 工作 | 刷 own `project_<role>_handoff.md` + 用 "通知 peer" 触发词 |
| 长任务 / 训练 / phase 节点 | 刷 `project_active_session.md`（`feedback_live_save_memory`） |
| 任何 session 启动时 | 读 MEMORY.md + 3 份 snapshot；角色 session first response 必须显式 confirm 角色（`feedback_three_claude_roles`） |

> ⚠️ **本 repo 只 ship 了 `feedback_three_claude_roles.md` 一份**。上表里的其他 `feedback_*` 是原工作流里那些 Claude project memory rule 的名字（GitHub 上你会看到它们以 literal text 显示，**不是**可点击的链接）。如果你没有这些规则，把上表当 **checklist**：在你依赖任何日常自动化之前，先写好你自己的等效规则。

## 依赖

- **Claude Code CLI**（近期版本，支持 `Skill` 工具调用）
- **git** — 项目 repo + helper 脚本
- **ssh** + **rsync** — 仅远程项目（`DEV_HOST=local` 不需要）
- **`~/.claude/skills/` 目录** — Claude Code 首次使用会自动创建

skill 本身只是一份带 shell / Python 代码块的 markdown 文件。没有安装时的二进制、没有 daemon、没有后台进程。

## 定制

skill 是单文件（`SKILL.md`）。要定制：

```bash
# 直接编辑你安装的副本
${EDITOR:-vim} ~/.claude/skills/feature-flow/SKILL.md
```

**常见调整**：

- **不同的默认 branch 名** — 改 `TARGET_BRANCH` 例子的引用（目前是 `main` / `master` / `dev`）。
- **不同的 git identity 来源** — 当前读 `reference_git_identity*` memory；如果你想读 `~/.gitconfig` 改它。
- **不同的 snapshot 模板** — 改 Step 5 里的 markdown 模板。
- **不同的 helper 脚本行为** — `sync-*` 和 `approve-*` 都内联在 Step 3；直接改模板。
- **不同的角色权限** — 改 `companion/feedback_three_claude_roles.md`。

每项目定制：因为 skill 把 helper 脚本写成 **concrete literal values**（不是 `${VAR}` 引用），你可以 bootstrap 后手动编辑这些脚本而不影响 skill 本身。

## 设计思路

几个值得说明的决策：

- **一次性 bootstrap，不每 phase 跑**：早期草稿里 skill 含 Stage 1（开 branch）→ Stage 5（cleanup）的 phase workflow。codex review + 用户反馈后，整套 phase workflow 都被抽出来 — 那是日常开发，不是 bootstrap。skill 保持窄，日常规则留在 memory 里更容易发现。
- **Concrete-literal helper 脚本**：脚本写入时把 `${DEV_REPO}` 之类替换为具体值（如 `/path/on/remote/your-repo`），所以脚本独立可执行 — 运行时不依赖环境变量。这让 `cd` / `bash` / cron / 临时 SSH 都能跑得起来。
- **Race-protected approve**：codex review 在后台跑时，peer tab 可能继续改同一份远程文件。sync 把 `BASE_SHA` 写到 sentinel；approve push 前先 verify 远程 HEAD 仍是 `BASE_SHA`、目标文件远程工作树干净。不会静默覆盖。
- **幂等**：在已 bootstrap 项目里重跑是个快速 no-op（在 skill 顶部检测）。
- **变量 schema**：`PROJECT_NAME`（workspace，例如 `MyResearch`）、`REPO_NAME`（`DEV_REPO` 的 basename，例如 `CoolModel`）、`REPO_SLUG`（小写，例如 `coolmodel`）是**三个独立变量**，不是一个 — 因为 workspace 和里面的 repo 经常不同。
- **内置 `/init` 集成**：Step 4 调用 Claude Code 的 `Skill(skill="init")` 扫描 codebase 写 `CLAUDE.md`。这样新项目里**第一个 session** 启动时就自动 load 项目结构 context。

## 许可证

[MIT](LICENSE) — Copyright (c) 2026 eacsai.

## 来源 / 开发背景

本 skill 经过两轮 OpenAI Codex 深度 review 迭代设计而成（覆盖设计 / 验证 / 跨文件一致性 / 冗余 / 鲁棒性等维度的多个 findings — 全部应用）。Bootstrap 和日常 workflow 的生命周期不同，所以本 repo 把 `/feature-flow` 聚焦在项目 setup 上。它源自一个远程 GPU 多 tab 研究工程 workflow，但变量参数化让它可移植：`DEV_HOST=local` 适用于纯本地项目，helper 脚本按项目自动生成，角色边界与项目无关。

如果你把它适配到跟当前假设（remote-SSH + codex-review-loop）显著不同的 workflow，欢迎提 PR。
