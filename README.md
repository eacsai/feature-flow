# feature-flow

> **Claude Code skill**: one-shot bootstrap for a new dev project with remote SSH workflow + 3-claude parallel collaboration (writer / explainer / data).

When you start a new project that involves a remote dev server (lab GPU, cloud VM, etc.) **or** want to run multiple Claude Code tabs in parallel with role boundaries, `/feature-flow` walks you through 9 setup steps in one shot. After that, daily dev (branch / commit / codex review / merge) is handled by your existing memory rules — not by this skill.

## Table of contents

- [What it does](#what-it-does)
- [Use this when…](#use-this-when)
- [Don't use this for…](#dont-use-this-for)
- [Installation](#installation)
  - [Option A — Via Claude Code (natural language)](#option-a--via-claude-code-natural-language-recommended)
  - [Option B — Manual](#option-b--manual)
- [Usage](#usage)
- [The 9 bootstrap steps](#the-9-bootstrap-steps)
- [The 3-Claude collaboration pattern](#the-3-claude-collaboration-pattern)
- [Companion memory file](#companion-memory-file)
- [Already-bootstrapped detection](#already-bootstrapped-detection)
- [Post-bootstrap daily dev](#post-bootstrap-daily-dev)
- [Requirements](#requirements)
- [Customization](#customization)
- [Why this design](#why-this-design)
- [License](#license)

---

## What it does

Running `/feature-flow` in a fresh project does the following (in order):

1. **Detect** whether the project is already bootstrapped — if so, no-op.
2. **Collect** project variables (`DEV_HOST`, `DEV_REPO`, `FORK_REMOTE`, `TARGET_BRANCH`, `PROJECT_NAME` / `REPO_NAME` / `REPO_SLUG`, `GIT_NAME` / `GIT_EMAIL`, …) via `AskUserQuestion`.
3. **SSH setup + reachable check** — if your ssh alias is already configured: just verify it. If not: an interactive walkthrough tells you to run `! ssh-keygen` / `! ssh-copy-id` and writes `~/.ssh/config` for you.
4. **Write helper scripts** (remote projects only): `sync-<repo>-review.sh` and `approve-<repo>-diff.sh`, with race protection (BASE_SHA verify on approve).
5. **Initial sync + `/init` scan** — pulls remote code to a local read-only review snapshot, then invokes Claude Code's built-in `/init` skill to generate a `CLAUDE.md` describing project structure.
6. **Init 3 session snapshots** — `project_writer_handoff.md`, `project_data_handoff.md`, `project_explainer_handoff.md` in your Claude project's memory dir.
7. **Upsert MEMORY.md index** — adds index entries for the 3 snapshots + role-boundary memory; replaces stale text if upgrading.
8. **Dry-run sanity check** — verifies every required artifact (variables non-empty, snapshots present, helper scripts executable, CLAUDE.md generated, remote reachable, fork remote configured, git identity available).
9. **Print 3-tab onboarding** — gives you the exact first-message text to paste into Tab 2 (explainer) and Tab 3 (data) to activate the role boundaries.

Then it exits. **Done.** Daily dev follows your memory rules from here.

## Use this when…

- ✅ **Starting a new project with a remote dev server** (lab GPU, ksyun, etc.) and you want a deterministic setup (no "I forgot to write the sync script" 2 weeks later).
- ✅ **Starting a local-only project** but want the 3-tab role pattern + snapshot memory anyway. (Pass `DEV_HOST=local` — Steps 2–4 degrade cleanly.)
- ✅ **You've been bouncing between projects** and want each one to have the same bootstrap shape (so context-switching doesn't cost you mental overhead).

## Don't use this for…

- ❌ **Every new phase / feature branch.** This skill is **one-shot per project**, not per phase. Daily phase work is governed by your memory rules.
- ❌ **Daily branch / commit / merge automation.** Intentionally NOT in scope. The 13 codex review findings + 11 follow-ups that shaped this skill confirmed: bootstrap and daily workflow want different containers.
- ❌ **Non-Claude-Code environments.** This is specifically for the `claude code` CLI's Skill API (`~/.claude/skills/<name>/SKILL.md`).

## Installation

Prerequisites:

- [Claude Code](https://claude.com/claude-code) CLI (recent version with Skill API)
- `git`, `ssh`, `rsync`

Pick one of the two methods below.

### Option A — Via Claude Code (natural language, recommended)

Already have Claude Code installed? Just open it in any working directory and paste this prompt:

> ```
> Install the feature-flow skill from https://github.com/eacsai/feature-flow.git for me:
>
> 1. git clone the repo into ~/Documents/feature-flow (skip if dir already exists; cd in and git pull instead)
> 2. mkdir -p ~/.claude/skills/feature-flow, then cp ~/Documents/feature-flow/SKILL.md ~/.claude/skills/feature-flow/SKILL.md
> 3. Detect my current Claude project's memory directory (it lives under ~/.claude/projects/<slug>/memory/, where <slug> derives from my current cwd). Then cp ~/Documents/feature-flow/companion/feedback_three_claude_roles.md into that memory dir.
> 4. Append an index entry "- [3-claude roles](feedback_three_claude_roles.md) — writer/explainer/data 权限边界 + 触发词 + role confirm 规则" to that memory dir's MEMORY.md if it isn't already there.
> 5. Print confirmation listing the four files now in place. Tell me to type "/" in Claude Code to refresh the skill list and confirm /feature-flow appears.
>
> Do NOT modify anything outside ~/Documents/feature-flow, ~/.claude/skills/feature-flow/, and the memory dir you detected. Don't run /feature-flow itself — just install it.
```

Claude will execute the install steps using its `Bash` + `Write` tools. You may be prompted to approve a few file operations (`mkdir` / `cp`).

> Why this works: Claude Code has full read/write access to your filesystem (subject to per-tool permission prompts). The skill is just a markdown file, so "install" is literally `git clone` + `cp`. The prompt above explicitly scopes the install to three specific directories — Claude won't roam beyond them.

After install, type `/` in your Claude Code prompt to refresh the skill list — `/feature-flow` should now appear.

### Option B — Manual

```bash
git clone https://github.com/eacsai/feature-flow.git ~/Documents/feature-flow
cd ~/Documents/feature-flow

# (1) Install the skill itself
mkdir -p ~/.claude/skills/feature-flow
cp SKILL.md ~/.claude/skills/feature-flow/SKILL.md

# (2) Optional but recommended — install the companion memory into the
#     Claude project where you'll use the skill. Replace the path with
#     your actual Claude project memory dir (Claude Code creates one per
#     working directory, e.g. ~/.claude/projects/-Users-you-Documents-<proj>/memory/).
cp companion/feedback_three_claude_roles.md \
   ~/.claude/projects/<your-project>/memory/

# (3) Verify install
ls ~/.claude/skills/feature-flow/SKILL.md
```

Then restart Claude Code (or open a new session); `/feature-flow` will appear in the skill list.

> **Note**: the companion memory is also added to MEMORY.md by `/feature-flow` itself in Step 7 — so if you forget step (2), the skill will write the index entry but won't have the actual memory file to point to. Recommended: cp it once.

## Usage

In the new project's directory:

```bash
cd /path/to/your/new-project
claude
```

Then in the Claude Code prompt:

```
/feature-flow
```

The skill takes over from there:

- It asks you for variables (one batched `AskUserQuestion`).
- It walks you through ssh setup if needed (you'll paste `! ssh-keygen` / `! ssh-copy-id` commands; you input the remote password once during `ssh-copy-id`, then it's keyed).
- It writes helper scripts to your project root.
- It runs the codebase scan, sets up snapshots, indexes memory.
- It runs sanity check, prints onboarding text, exits.

Total time: 5–10 min for a fresh remote project, 2–3 min for a local-only project.

## The 9 bootstrap steps

| Step | What | Skip when |
|---|---|---|
| 1 | Collect project variables | — |
| 2 | SSH setup + reachable check | `DEV_HOST=local` |
| 3 | Write `sync-<slug>-review.sh` + `approve-<slug>-diff.sh` | `DEV_HOST=local` |
| 4 | Initial sync + `/init` codebase scan + copy CLAUDE.md to project root | — (sync only when remote) |
| 5 | Init 3 empty session snapshots | — |
| 6 | Upsert MEMORY.md index entries | — |
| 7 | Dry-run sanity check | — |
| 8 | Print 3-tab onboarding | — |
| 9 | Wrap-up + point at daily-dev reference | — |

Each step has explicit failure recovery in `SKILL.md`. The skill never silently swallows an error.

## The 3-Claude collaboration pattern

You open 3 Claude Code tabs in parallel, each with a **strictly enforced role**:

| Role | Tab | Can edit? | Job |
|---|---|---|---|
| **Writer** | Tab 1 | Everything | Main dev, training, remote ssh, codex rescue, merge, commit, push |
| **Explainer** | Tab 2 | `.md` / `.txt` / draw.io only | Explain code & concepts, draw.io diagrams, markdown summaries, read-only bash, web search |
| **Data** | Tab 3 | Data-related code only | Data prep, dataset loader, parquet+mp4+meta integrity, silent-bug catch (polarity / convention / camera mismatch) |

**Communication** happens via 3 snapshot files in your Claude project memory dir:

- `project_writer_handoff.md`
- `project_data_handoff.md`
- `project_explainer_handoff.md`

**Trigger words** (any session recognizes):

- `刷 memory` / `reload context` → re-read MEMORY.md + all 3 snapshots
- `通知 peer` / `notify peer` → write own snapshot + tell user to switch tabs

**Role activation is enforced**: Tab 2/3 must **explicitly confirm** "Active role: Explainer/Data. I will not Edit/Write disallowed files." as the first response. If the role trigger word is mistyped or ambiguous, the session refuses any mutation until the user re-confirms.

The skill prints exact copy-paste first-message templates for Tab 2 and Tab 3 in Step 8.

## Companion memory file

`companion/feedback_three_claude_roles.md` encodes the role boundaries + trigger word semantics. `SKILL.md` links to it via `[[feedback_three_claude_roles]]`. Install it into your Claude project's memory directory.

If you forget to install it, `/feature-flow` will still add an index entry for it in MEMORY.md (Step 7), but the link will dangle until you copy the file.

## Already-bootstrapped detection

If you run `/feature-flow` in a project that's already been bootstrapped, the skill detects this and exits with a one-line no-op. The detection checks:

- All 3 session snapshots exist
- MEMORY.md has all required index entries
- `${PROJECT_ROOT}/CLAUDE.md` exists
- For remote projects: `sync-*-review.sh` + `approve-*-diff.sh` exist and are executable

Local-only projects skip the helper-script check.

## Post-bootstrap daily dev

After bootstrap, `/feature-flow` is done with you. Daily dev is governed by **your existing memory rules**, not by this skill. The skill ends with a reference table mapping each daily action to the memory file that governs it:

| User action | Memory rule |
|---|---|
| Open feature/phase branch, commit, push | `feedback_plan_before_code`, `feedback_parallel_ssh` |
| Change code, decide whether to run codex review | `feedback_auto_codex_after_changes` |
| Run codex review | `feedback_codex_review_with_handoff` + `feedback_codex_review_autosync` + `feedback_codex_review_deep` + `feedback_codex_review_actually_run` |
| Cherry-pick / merge feature branch to integration branch | `feedback_prefer_rebase_over_merge` (squash-rebase + `--ff-only`, banned: `merge --no-ff`) |
| Complete logical unit of work | Refresh own `project_<role>_handoff.md` + use "通知 peer" trigger |
| Long-running task / training / phase milestone | Refresh `project_active_session.md` (`feedback_live_save_memory`) |
| Any session start | Read MEMORY.md + 3 snapshots; role sessions must explicitly confirm role (`feedback_three_claude_roles`) |

If you don't have these memory rules, you'll need to write them yourself (or pull a starter pack — see [Customization](#customization)).

## Requirements

- **Claude Code CLI** (recent version supporting `Skill` tool calls)
- **git** — for project repo + helper scripts
- **ssh** + **rsync** — for remote projects (not needed for `DEV_HOST=local`)
- **A `~/.claude/skills/` directory** — Claude Code creates this on first use

The skill itself is a single markdown file with shell/Python code blocks. There's no install-time binary, no daemon, no background process.

## Customization

The skill is a single file (`SKILL.md`). To customize:

```bash
# Edit your installed copy directly
${EDITOR:-vim} ~/.claude/skills/feature-flow/SKILL.md
```

**Common adjustments**:

- **Different default branch name** — change references to `TARGET_BRANCH` examples (currently `main` / `master` / `dev`).
- **Different git identity source** — currently reads `reference_git_identity*` memory file; change to read from `~/.gitconfig` if you prefer.
- **Different snapshot template** — edit the markdown template in Step 5.
- **Different helper script behavior** — both `sync-*` and `approve-*` are quoted inline in Step 3; modify the templates directly.
- **Different role permissions** — edit `companion/feedback_three_claude_roles.md`.

For per-project overrides, since the skill writes helper scripts with **concrete literal values** (not `${VAR}` references), you can hand-edit those scripts post-bootstrap without affecting the skill itself.

## Why this design

A few decisions worth surfacing:

- **One-shot bootstrap, not per-phase**: Initial drafts of this skill included `Stage 1` (open branch) → `Stage 5` (cleanup) phase workflow. After codex review + user feedback, all phase workflow was extracted out — that's daily dev, not bootstrap. The skill stays narrow and the daily rules stay in memory, where they're more discoverable.
- **Concrete-literal helper scripts**: scripts are written with substituted values (`/path/on/remote/your-repo` instead of `${DEV_REPO}`) so they run standalone — no env-var dependency at execution time. This survives `cd` / `bash` / cron / one-off SSH all the same way.
- **Race-protected approve**: codex review runs in background while peer tabs may keep editing the same remote files. Sync writes `BASE_SHA` to a sentinel; approve verifies remote HEAD is still at `BASE_SHA` and the target files are clean before pushing edits. No silent overwrites.
- **Idempotent**: re-running on a bootstrapped project is a fast no-op (detected at the top of the skill).
- **Variable schema**: `PROJECT_NAME` (workspace, e.g. `MyResearch`), `REPO_NAME` (basename of `DEV_REPO`, e.g. `CoolModel`), and `REPO_SLUG` (lowercase, e.g. `coolmodel`) are **three distinct variables**, not one — because a workspace and the repo inside it often differ.
- **Built-in `/init` integration**: Step 4 invokes Claude Code's `Skill(skill="init")` to scan the codebase and write `CLAUDE.md`. This means even the first session in the new project lands with project structure context auto-loaded.

## License

[MIT](LICENSE) — Copyright (c) 2026 eacsai.

## Source / development context

This skill was iteratively designed across two rounds of OpenAI Codex deep review (covering design / verification / cross-file consistency / redundancy / robustness across 24 total findings — all applied). It came out of a remote-GPU multi-tab research-engineering workflow, but the variable parameterization makes it portable: `DEV_HOST=local` works for purely-local projects, the helper scripts are auto-generated per project, and the role boundaries are project-agnostic.

PRs welcome if you adapt it to a workflow significantly different from the assumed remote-SSH + codex-review-loop shape.
