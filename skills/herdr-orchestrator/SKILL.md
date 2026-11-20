---
name: herdr-orchestrator
description: >-
  Inside herdr (HERDR_ENV=1): put several agent harnesses (claude, pi, codex, …) on one
  task as workers in herdr panes the user can watch and type into, and get their results
  back. Use when the user says /herdr-orchestrator, asks for herdr workers, a team of
  agents in herdr, or multiple agents/harnesses on one task where they can see them. Not
  for Orca workers (use `orchestration`), and not for quick invisible lookups (use your
  own subagents).
---

# herdr orchestrator

You coordinate workers that run in herdr panes. The user sees them in the TUI. herdr does
the plumbing (`agent start / prompt / read / get / wait`). This skill adds the protocol:
**every worker is a handoff.** It is a fresh agent process with no access to your
context. It gets one self-contained brief and reports by prompting your pane, which
wakes you. Never fork yourself or pass your conversation along. Whatever the worker
needs goes in the brief or in files the brief names.

If `HERDR_ENV` is not `1`, say you are not inside herdr and stop. Below, **`H`** means
`"$HERDR_BIN_PATH"`, the herdr binary that herdr sets in every pane. `herdr` itself may
not be on PATH. Run `"$HERDR_BIN_PATH" agent` for exact syntax.

## 1. Run folder

Create one per run, before any worker starts. Keep everything absolute:

```bash
RUN="$PWD/.herdr-orch/$(date +%m%d-%H%M)"; mkdir -p "$RUN"; echo '*' > "$PWD/.herdr-orch/.gitignore"
```

The brief goes in `$RUN/<name>.brief.md`, the report in `$RUN/<name>.md`.

## 2. Place

By default, use a sibling pane in your tab, in the project folder. Keep your focus:

```bash
H pane layout --pane "$HERDR_PANE_ID"        # wide: right, tall: down
H pane split --current --direction right --cwd "$PWD" --no-focus     # .result.pane.pane_id
```

From the third worker on, give each its own tab:
`H tab create --workspace "$HERDR_WORKSPACE_ID" --label <name> --cwd <dir> --no-focus`
(`.result.root_pane.pane_id`).

Use a worktree only when two workers must write the same files at once, or when the
user asks: `H worktree create --cwd <repo> --branch <name> --no-focus`. It opens a new
workspace; read its pane ID from the JSON. The first agent start there usually stops
at a trust dialog. Workers browse the whole folder; never lock them to one branch.

## 3. Start

The name matches `[a-z][a-z0-9_-]{0,31}` and says the role (`build-api`, `rev-api`).
Names must be unique among live agents. Never pass one harness's flags to another.

| kind | `H agent start <name> --kind <kind> --pane <pane> -- …` |
|---|---|
| claude | `--model <opus\|sonnet\|haiku> --dangerously-skip-permissions` |
| pi | `--model <id[:thinking]>`, e.g. `glm-5.3:high`. pi asks no tool approvals. |
| codex | `--model <id>`, plus a sandbox mode that lets its shell reach the herdr socket (unverified) |
| other | run `<bin> --help` first |

A read-only worker gets the same flags, plus `May edit: nothing except the report`
in its brief. Do not use plan mode: the worker could not report.
If the start returns `agent_not_ready`, the pane shows a dialog (trust, login, accept).
Ask the user to answer it there and to tell you when it is cleared.

## 4. Brief, then wait

Write the brief with your file-write tool, not a heredoc. Task text with backticks or
`$(…)` would run in your shell. Put your pane ID in as a literal:

```text
[herdr-orchestrator worker <name> · coordinator <your $HERDR_PANE_ID>]
You are a fresh worker. You only know what is in this brief and the files it names.
Task: <target, change, constraints>
May edit: <paths, or nothing except the report>
Done when: <evidence that proves it>
Read first: <earlier workers' report paths, if any>
Protocol (run these in your shell; herdr is "$HERDR_BIN_PATH"):
- A decision you cannot make: "$HERDR_BIN_PATH" agent prompt <coordinator> "[ask <name>] <question>"
  then end your turn. The answer arrives as your next prompt.
- Finished or failed: write the full report to <abs report path>, then run
  "$HERDR_BIN_PATH" agent prompt <coordinator> "[done <name>] ok|failed: <one line> · report: <abs report path>"
  then end your turn.
- If that prints agent_blocked, try again a few times over the next minutes.
- Never push or merge to the default branch, main or master, and never open a PR,
  unless the task says so.
```

Send it in the background. The wait is the safety net for a lost `[done]`, a crash or
a dialog:

```bash
H agent prompt <name> "$(cat "$RUN/<name>.brief.md")" --wait    # run_in_background
```

Start every independent worker this way, then **end your turn**. Do not poll or
sleep. A coordinator without background commands (pi) relies on the prompt-back alone.

## 5. On wake

- `[ask <name>] …`: if the answer follows from the task or the user's instructions,
  run `H agent prompt <name> "<answer>"`. Otherwise ask the user first.
- `[done <name>] …`: read the report and check its evidence. Read
  `H agent read <name> --source recent-unwrapped --lines 120` only when the report is
  missing or contradicts itself.
- A background wait exits with no `[done]` or `[ask]` from that worker: check the report
  file, then `H agent get <name>`.
  - `blocked` is a dialog; tell the user.
  - `idle` with no report: prompt the worker to report.
  - `agent_prompt_stalled`: run `agent read` before you send anything again. The
    brief may have arrived.
- Fixes go to the same worker (`agent prompt`). Do not redo its work.

## 6. Working together on one task

- Give each worker separate `May edit` paths. If two workers need the same files, use
  worktrees or run them one after the other.
- Chain by file: the next worker's brief lists earlier reports under `Read first:`.
  Start it on the wake that delivers its input.
- Builder and reviewer: build on one harness, review on another. The reviewer reads
  the builder's report and `git diff`; its findings go back to the builder.

## 7. Models and fallbacks

| Task shape | First | Fallback |
|---|---|---|
| plan the hardest problems (only if the user asks) | claude fable | claude opus |
| hard, long build or debug, review | claude opus | pi `glm-5.3:high` |
| small edits, quick fixes | claude sonnet | pi `glm-5.3-flash`, then pi `deepseek-flash` |
| read-heavy: search, summarise, triage | claude haiku | pi `glm-5.3-flash` |

Fall back when a worker cannot continue: the start fails, or `agent read` shows a rate
limit, a credit, quota or overload error, or a crash. Start the next entry in a fresh
pane as `<name>-2`, with the same brief file, and note the switch in your report.

## 8. Finish

Before you report, `ls "$RUN"` and run `H agent list`. Never report on a worker whose
report file is missing. Tell the user per worker: outcome, evidence, open blockers.
Close only panes you created, and only once the user is done with them. Leave
worktrees for review.

## Never

- Fork yourself or hand a worker your context. Brief it instead.
- Answer a worker's approval dialog. The user does.
- Type raw keys into a worker's pane. Use `agent prompt`; keys only for `esc`/`ctrl+c` on purpose.
- Move your own pane during a run, because workers address it by ID.
- Close workspaces, tabs or panes you did not create, or run `herdr server stop`.
