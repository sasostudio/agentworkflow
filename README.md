<div align="center">

# AgentWorkflow

### Leave Claude Code working for hours.<br>The builder never grades its own work.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Release](https://img.shields.io/github/v/release/sasostudio/agentworkflow)](https://github.com/sasostudio/agentworkflow/releases)
![Platform: Windows](https://img.shields.io/badge/platform-Windows-0078D6)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776AB)
![Tests: 258 run, OK](https://img.shields.io/badge/tests-258%20run%20%C2%B7%20OK-2f7d4f)
![Claude Code](https://img.shields.io/badge/Claude%20Code-CLI-D97757)

A code-driven engine for long, unattended Claude Code runs: a **builder** makes the change, a separate read-only **evaluator** judges it,<br>a fresh session tries to refute the pass, and **you** give the final approval. It stops cleanly whenever a human decision is needed.

[Install](#install) · [Real runs](#real-runs) · [Is it for you?](#is-it-for-you) · [vs `/goal`](#how-it-differs-from-goal) · [한국어](README.ko.md)

<img src="docs/hero.svg" alt="You approve the TODO, the builder makes the change, a read-only evaluator judges it and may send it back, a fresh-session rebuttal review tries to refute the pass, and you give the final approval. The engine fences the files, watches usage and survives crashes." width="880">

</div>

> **Unofficial.** Not affiliated with or endorsed by Anthropic. It runs the official, unmodified `claude` CLI on your own machine with **your own** Claude login or API key.
> **Windows only** (tested on Windows 11 · PowerShell). **Prompts and rule files are in Korean** — the models handle it fine; English rule files may come later.

```
PLANNING (code) ─ checks the Master's TODO (`## 항목`) → TODO file
BUILD     ─ builder (Sonnet) in ONE session: first call → "continue"… → end checks (out-of-scope · self-check · machine check, no AI)
            → wiki update (same session)
EVALUATE  ─ main evaluator (Opus) in ONE session decides each next step:
            RUN (scenarios → runner → results back to the same session) · REJECT (its text goes to the builder as is)
            · READY → (second view if high-risk / contract files changed) → (fresh-session rebuttal review) → final approval
            · UNSURE → final approval
Final approval (Master) → COMPLETE
```

**Agents do the work and the judging; the engine only runs things unattended**: ordering, passing text through verbatim, running scenarios, counting and capping, fences, and stopping with `HELP` when stuck. It never re-interprets an evaluator's findings.

## Why

Long agent runs fail in boring ways: an agent claims "done" without checking, edits files it was not asked to touch, loops on the same fix, burns the usage limit mid-call, or a crash loses the session. AgentWorkflow puts those failure points in code:

| Failure | What the engine does |
|---|---|
| "Done" without proof | A separate evaluator (fresh context, read-only) must judge; final approval by Master; a fresh-session rebuttal review tries to refute READY |
| Editing outside the task | Every changed file must be a `대상` (target) of some TODO item — otherwise auto-reject |
| Builder rewriting its own TODO | The engine owns the TODO (its copy in the run folder is canonical); the builder only reads it |
| Spinning in place | Two BUILD calls with no new check and no file change = auto-reject; caps on rejects, questions, retries, calls, cost |
| Usage limit hit mid-call | Reads the account's usage windows while a call runs and cuts it at 95 % (5 h) / 97 % (7 d); `resume` continues the same session |
| Crash / PC restart | Write-ahead state, session ids recorded at call start, a supervisor that restarts a dead engine, `resume` after anything |
| Workarounds (`any`, empty `catch`, `@ts-ignore` …) | Diff is scanned and new workaround traces are handed to the evaluator |

## Real runs

Author-measured, on the author's own projects — treat these as one person's numbers, not a benchmark.

| | |
|---|---|
| **A Godot 4 game, Oct 6–10, 2026** | 15 runs, all COMPLETE (combat core, balance simulator, battle screen, pixel-art pass, …) · 188 AI calls · recorded cost ≈ $407 (the CLI's reported cost; calls whose cost was unknown are excluded) |
| **Why two agents, not four** | Same task, three setups: the earlier 4-role pipeline took 11 calls ($1.55), a simplified variant of it 14 calls ($1.91) before stalling on hand-off misunderstandings; builder + evaluator took 3 calls ($0.40) and passed |
| **Defects the runs exposed, now fixed** | A long call crossed the 97 % weekly limit because the engine only stopped "before the next call" → it now cuts mid-call. An 1800 s machine check returned after 9,886 s because a grandchild process held the pipes → time limits now end the whole process tree |

## Is it for you?

| Good fit | Use something else |
|---|---|
| Windows + Claude Code, and you want a job to run for hours without you | macOS / Linux — not supported |
| You want "done" judged by a separate, read-only agent, plus a human final say | A quick in-session "keep going until X" — the built-in [`/goal`](https://code.claude.com/docs/en/goal) is simpler |
| You want edits fenced to the approved files, enforced in code | Many agents in parallel on a Kanban board — this runs one builder at a time |
| Web, Godot or Roblox projects (bundled QA runners) | You need English rule files to edit — the bundled rules are in Korean (the models handle them fine) |

## How it differs from `/goal`

Claude Code's built-in [`/goal`](https://code.claude.com/docs/en/goal) sets a completion condition inside your session; after each turn a small fast model checks it. It is built in and needs no setup — start there. AgentWorkflow runs **outside** your session as a supervised process, for when you want more than a condition check:

| | `/goal` (per its docs) | AgentWorkflow |
|---|---|---|
| Who judges "done" | a small fast model that calls no tools and judges only what the conversation shows | a read-only evaluator (Opus) that reads the files and writes QA scenarios the engine runs, then a fresh-session rebuttal review, then you |
| Files it may touch | constraints can go into the condition, judged from the conversation | anything outside the approved TODO's `대상` (target) files is auto-rejected in code |
| Usage limits | the goal pauses and can resume when the limit resets | the call is cut *before* the limit, at 95 % (5 h) / 97 % (7 d), then resumes the same session |
| Crash / restart | `--resume` restores the goal (turn count resets) | write-ahead state, a supervisor that restarts a dead engine, `resume` |
| Setup | none | clone + Python + a config file |

## Quality rules (bundled)

Every AI call carries the same rule set that the author uses for their own work — the engine does not rely on your project's `CLAUDE.md`:

| File | Who | What |
|---|---|---|
| `rules/WORKING_RULES.md` | all (system prompt) | work scope · no destructive ops/commits/deploys · **verify before asserting (R1–R12)** · fixed checklist A–H · root-cause-only fixes · side-effect check |
| `rules/roles/builder.md` | builder | role · honest reporting · read-first · stop and ask after 2–3 failed tries |
| `rules/roles/evaluator.md` | evaluator | read-only · self-verification · no rubber-stamping, no nitpicking |
| `rules/skills/developer-mode.md` | builder | assertion gate · runtime-data gate · **write gate W1–W4** (search before writing · no old/new path coexistence · single source · "where do I look if this breaks?") |
| `rules/skills/audit-inspector.md` | evaluator | 8-point code review · checklist A–H · audit the audit tool · no early "0 issues" |

The rules came from real incidents (23 in one day, all from "asserting without opening the file") and were tuned on real projects (Godot and Roblox games).

## Requirements

- Windows 10/11, PowerShell
- Python 3.10+ (no pip packages needed; **Pillow** optional — multi-frame capture sheets)
- [Claude Code](https://code.claude.com/docs) CLI on `PATH`, logged in (`claude`), recent version — tested with 2.1.284 (the engine uses `--json-schema`, `stream-json`, `--include-partial-messages`)
- Clone into a path **without spaces** (e.g. `C:\tools\agentworkflow`) — the builder's self-check command is refused when the engine path has a space
- git (targets must be git repos on a feature branch with a clean tree)
- QA runners (optional): `web` = Node.js + `npm install` in `runners/` + system Chrome · `godot` = Godot 4 · `roblox` = Roblox Studio + Studio MCP + Rojo on `PATH`

## Install

```powershell
# where: any folder you like
git clone https://github.com/sasostudio/agentworkflow.git
cd agentworkflow
[Environment]::SetEnvironmentVariable("AW_HOME", (Get-Location).Path, "User")   # used by the Master command
# optional: only allow targets under one folder
[Environment]::SetEnvironmentVariable("AW_WORK_ROOT", "C:\work", "User")
# optional, web QA runner only
cd runners; npm install; cd ..
```

**Master command for Claude Code** (recommended): copy `claude/commands/agentworkflow.md` to your project's `.claude/commands/` (or `~/.claude/commands/`). Then in a Claude Code session: `/agentworkflow <what to build>`. That session becomes Master: it reads your code, writes `request.md` with the TODO, asks you to approve, runs the engine in the background, and handles approvals, questions and `HELP`.

## Quick start (manual)

1. In your target repo: `git switch -c feature/my-task` and commit or stash everything.
2. Copy an example config: `examples/engine.web.example.json` (or `godot` / `roblox`) → set `target`, `check_commands`, `qa`.
3. Write a request from `examples/request.example.md` and save it under the engine's `requests/` folder (create it; it is git-ignored). The `## 항목` section is the TODO (`대상` = files to change, `완료 조건` = done criteria, `기능 위치` = where the feature lives). Without the Master command, **you** are the Master: you write this TODO by reading your code, and you approve or reject at the end.
4. Run:

```powershell
# where: the engine folder
cd $env:AW_HOME
mkdir requests -Force | Out-Null
python -m agentworkflow supervise run --config "C:\work\my-app\engine.json" --request "requests\my-task.md"
```

**The engine parses these Korean headings and field names — keep them as they are** (the text under them can be in any language):

| Heading / field | Meaning |
|---|---|
| `## 목표` · `## 구현 범위` · `## 범위 외` · `## 주의` | goal · in scope · out of scope · cautions |
| `## QA 시나리오 힌트` · `## 난이도` (L1–L3) | QA scenario hints · difficulty |
| `## 항목` (required) | the TODO: `- [ ] DEV-001 [L1] task` with `대상:` (files to change) · `완료 조건:` (done criteria) · `기능 위치:` (where the feature lives) · `선행:` (depends on, or `없음` = none) |
| `## 흐름` (optional) | `- QA: 있음/없음` · `- Wiki: 있음/없음` (on/off, both on by default) |
| `## 유형` · `## 원작 근거` (optional) | `시각` (visual) / `원작 재현` (recreate an original) · reference image paths |

Exit codes: `0` complete · `3` stopped (HELP · AWAITING_APPROVAL · AWAITING_ANSWER · PAUSED_USAGE) · `2` refused to start.

## Commands

```powershell
# where: the engine folder ($env:AW_HOME)
python -m agentworkflow supervise run     --config "engine.json" --request "request.md"
python -m agentworkflow status            --run "ai-log\DATE\runNNN_slug"
python -m agentworkflow supervise resume  --run "…"            # after a crash, HELP, or usage pause
python -m agentworkflow supervise approve --run "…" --note "why" [--follow-up FILE --follow-up-text "task" [--after DEV-001]]
python -m agentworkflow supervise reject  --run "…" --reason "what to change"
python -m agentworkflow supervise answer  --run "…" --text "answer" [--follow-up FILE --follow-up-text "task"]
python -m agentworkflow wait-reset        --run "…"            # PAUSED_USAGE: returns at reset + 60 s
python -m agentworkflow report            --run "…"
python -m agentworkflow unlock            --config "engine.json"  # only when no process owns the lock
python -m agentworkflow dashboard         [--port 8799]        # local read-only dashboard, 0 tokens
python -m agentworkflow campaign …                            # continuous mode (see the Master command)
```

## QA runners

| runner | how |
|---|---|
| `web` | `runners/web_runner.mjs` (playwright-core + system Chrome) · `managed` = the engine starts your dev server and stops only that process tree |
| `godot` | `godot --path TARGET -s scenario.gd` per scenario |
| `command` | your command writes `results.json` |
| `roblox` | the engine drives Studio via MCP: `reset_code` → scenario → capture → `reset_code` → stop |
| `none` | no scenarios |

The evaluator writes the scenarios; the engine only checks syntax, wait totals and caps, then runs them and hands results back.

## Configuration notes

- `models`: `builder` (default `claude-sonnet-5-5`) and `evaluator` (default `claude-opus-5-5`). Use exact model IDs, not aliases.
- `capabilities` (per run, all off by default): `web_roles`, `mcp_servers`, `mcp_tools`, `plugins`. Submit/send/execute-type MCP tools are refused.
- Sub-agents never load your user settings (`--setting-sources project,local`, hooks off, `--strict-mcp-config`): global allow rules were measured to leak MCP tools past `--allowedTools`.
- `rules_root` (default `rules/`): point it at your own copy if you want to change the rules.
- `AW_WORK_ROOT` (env, optional): refuse targets outside this folder.

## Dashboard

`python -m agentworkflow dashboard` → `http://127.0.0.1:8799` (this PC only, read-only, no AI calls). Shows status, progress, the current call, a flow graph, the call timeline (click = raw output), verdicts and scenario captures.

Optional cloud copy (Supabase + Vercel): `supabase/dashboard_schema.sql` + `.env.dashboard` (git-ignored) + `python -m agentworkflow dashboard-deploy`. Without `.env.dashboard` the uploader stays off. Before running the SQL: create your own user (Authentication → Users → Add user), put its **User UID** into `aw_is_admin()`, then turn off **Authentication → Sign In / Providers → Allow new users to sign up** — the dashboard only signs in, it never signs up.

## Usage limits & terms

- Runs consume **your** Claude plan usage (or API credits). Anthropic's Pro/Max limits assume ordinary, individual use — see [Claude Code legal and compliance](https://code.claude.com/docs/en/legal-and-compliance).
- The engine reads usage windows from the CLI stream and stops at 95 % (5 h) / 97 % (7 d). It never touches your credentials.
- Do not use this to offer Claude access to other people through your account.

## Tests

```powershell
# where: the engine folder
python -m unittest discover -s tests
```

258 tests (1 skipped), no AI calls (fake adapter, fake Studio). Only `test_web_runner` launches headless Chrome. Temp repos go to `.testtmp/` and each test process removes only its own folder.

## Known limitations

- **Do not let the PC sleep while a run is going** — nothing (engine, fallback resume, Master) runs during sleep. Screen lock is fine.
- The second view and the rebuttal review run one after another, not in parallel.
- Roblox QA captures: Studio MCP resets the camera after `execute_luau`, so camera-dependent views do not show in captures.
- External commands (machine check · self-check · QA runners) run through `procutil.run`: at the time limit the whole process tree is ended (Windows `subprocess.run` ends only the direct child and then waits on pipes a grandchild still holds). A process started fully detached from the tree is not caught — its output is then given up after 10 s.
- The builder's write rules name the target by its absolute path (`./**` would follow the session's cwd after a `cd`). A target path with a comma is refused at config time.
- Rules make good behaviour much more likely, not certain — only countable things are enforced in code.
- Code comments refer to internal design notes (`design §N`, `v6 §N`) that are not part of this repo.

## License

MIT — see [LICENSE](LICENSE).
