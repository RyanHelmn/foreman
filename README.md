<p align="center">
  <img src="assets/hero.svg" alt="foreman: tiered orchestration for Claude Code, with memory that compounds" width="100%">
</p>

<p align="center">
  <img alt="version" src="https://img.shields.io/badge/version-0.9.0-f59e0b?style=flat-square">
  <img alt="Claude Code plugin" src="https://img.shields.io/badge/Claude%20Code-plugin-d97757?style=flat-square">
  <img alt="any stack" src="https://img.shields.io/badge/stack-any-34d399?style=flat-square">
  <img alt="zero dependencies" src="https://img.shields.io/badge/dependencies-0-38bdf8?style=flat-square">
  <img alt="MIT" src="https://img.shields.io/badge/license-MIT-94a3b8?style=flat-square">
</p>

**Hand Claude Code a feature and get back verified, reviewed, security-checked work, plus a project memory that makes the next run faster.**

foreman runs one lead with cheap scouts, isolated implementers, and three gates that run **once per run**, backed by a zero-dependency SQLite memory so every run starts warmer than the last.

- **Right model for each job.** Haiku researches, Sonnet builds in parallel git worktrees, Opus reviews and runs the security gate.
- **Nothing ships unchecked.** Tests, types and lint, then a fresh-eyes review, then a security pass. Fix loops are capped, so it can't spin forever.
- **It learns your project.** Lessons, decisions and gotchas are stored after every run and handed to the next one.
- **Stack specialists, loaded per unit.** 41 packs of checkable rules (NestJS, Next.js, Prisma, Expo, Rails, Go, Shopify…). `/foreman:map` picks the ones your project uses, and foreman's six agents become specialists for that stack only when a worker is dispatched; no stack rules load at session start, and every worker reads only the packs its files use.
- **Token-frugal.** Workers return summaries, not transcripts. The lead builds what it already has the context for and delegates what runs in parallel.
- **Gets cheaper and calmer with use.** Every run records what each worker cost and whether its work passed first time. foreman shows you the bill, learns which model handles each kind of task in your repo, and asks less on work with a clean track record.

## Quick start

1. Install the plugin. At the prompt of a Claude Code terminal session:

   ```
   /plugin install foreman --marketplace RyanHelmn/foreman
   ```

   Answer `y` to add the marketplace, then pick a scope (user is first). From a shell: `claude plugin install foreman --marketplace RyanHelmn/foreman`. In the desktop app: click + next to the prompt box → Plugins → Add marketplace `RyanHelmn/foreman` → Add plugin.
2. In a project: `/foreman:map`. Commit `.foreman/`; it ships its own `.gitignore` that excludes `memory.db*` and `run.json`, so the map, stack guide, role files, config, skills map, rules and `MEMORY.md` are committed and the live state isn't.
3. Optional `/foreman:config` (e.g. `reviewer=claude-fable-5-2`, `e2e=true`; `--user` for global defaults).

Then hand it work: `/foreman:feature add rate limiting to login`.

## How a feature run works

<p align="center">
  <img src="assets/pipeline.svg" alt="recall, gather, confirm, plan, build in parallel worktrees, verify with a bounded fix loop, review, security, remember" width="100%">
</p>

<p align="center">
  <img src="assets/terminal.svg" alt="Example foreman feature run in the Claude Code terminal" width="85%">
</p>

Design is distilled from Anthropic's published guidance (sources in `skills/orchestration-patterns/references/sources.md`): delegate only for context isolation, parallelism and independent judgement; split by context, not by role; verify with a fresh instance; bound every loop; fold everything else into the main agent.

## Commands

```
/foreman:map                     map the project (any stack), select stack packs, build per-role rules,
                                 ask until confident, seed memory — run first, re-run to rebuild context
/foreman:feature <task>          recall → gather → ask → plan → build (parallel worktrees) → verify → fix loop
                                 → review → security → store lessons
/foreman:review [areas] [paths]  whole-project audit (security, performance, architecture, testing, dx, deps,
                                 observability, accessibility) → ranked backlog with plans
/foreman:suggestions [focus]     review the product vision, research comparable products, suggest what to build
                                 next (or say nothing is worth it) → product backlog items
/foreman:rules [add|remove]      project rules every Claude Code session and foreman worker follows
                                 (e.g. no new databases or containers, clean up worktrees)
/foreman:check [code|security]   diff-level review and/or security audit on demand
/foreman:tidy [paths]            remove dead code, align stragglers to the house patterns in verified batches,
                                 plan bigger refactors into the backlog
/foreman:recall <query>          search memory: features, decisions, lessons, backlog
/foreman:research <question>     parallel Haiku scouts, compact answer
/foreman:config                  models per role, test strategy, gates, worktrees, memory, prices,
                                 routing (static or evidence), autonomy thresholds
```

## Components

| Component | Purpose | Default model |
|---|---|---|
| `scout` | Read-only research, compact brief with `path:line` evidence; also picks which tests a feature run writes and runs | Haiku |
| `implementer` | One bounded unit, in its own git worktree when units run in parallel | Sonnet |
| `verifier` | Black-box tests/typecheck/lint; `full` on a green build, `targeted` on fix iterations; never passes a partial run | Sonnet |
| `reviewer` | Independent diff review: correctness, fit, design, tests | Opus |
| `security-auditor` | Source→sink security gate using the stack's security rules + installed security skills | Opus |
| `auditor` | One-area whole-project audit (performance, architecture, testing, dx, deps, …) with plans | Opus |
| `SessionStart` hook | ~10-line memory briefing in mapped projects (zero tokens: shell + node) | — |
| `Stop` hook | Refuses to end a feature run while gates are pending; bounded; only in the owning session and within `gates.staleHours`; fails open | — |
| `hooks/status.ts` | Live line under the prompt for any foreman command (workers for map/review/research, gate rail during a feature, toasts when a gate passes or fails), and context handling: past `context.compactAt` (default 60%) it compacts between turns during a feature run, or suggests `/clear` once a foreman command has finished; every compaction keeps the run's state. Also records every worker dispatch of a feature run in memory | — |
| `scripts/memory.mjs` | SQLite memory CLI (`node:sqlite`, FTS5 trigram), no npm install, logic in `scripts/lib/`; also the evidence commands (`dispatch`, `gate`, `cost`, `routing`, `confidence`, `feature report`) | — |
| `packs/` + `scripts/packs.mjs` | Stack rules per role (41 packs); `detect`, `build`, `lint`, `list` | — |
| `priors.json` | Placeholder first-pass priors blended into routing and confidence | — |
| `scripts/statusline.sh` | Coloured status line: branch, memory counts, context %, model (the mod shows the run); installed by `/foreman:config statusline` | — |

## Look

Every command speaks one visual language (`skills/feature/references/style.md`) designed for Claude Code's markdown renderer: a bold `⚒ foreman · …` header, bold phase lines (`◇ gather`, `▣ build`, `⚖ verify`…), a one-line inline-code gate rail (`build ● · verify ◐ · review ○ · security ○`), a fenced worker roster with per-role sigils (◇ scout ▣ implementer ⚖ verifier ◎ reviewer ⛨ security ▤ auditor), verdict lines, and a fenced close block. No horizontal rules or box-drawing, which render badly in the terminal. `/foreman:config statusline` installs a coloured Claude Code status line that tracks the live run (feature, gates, iteration, context %, model) and shows branch + memory counts when idle. The memory CLI is coloured on a TTY, plain when piped, JSON with `--json`.

## Memory

`.foreman/memory.db` holds **features** (what was built, outcome, iterations, what flipped, review/security verdicts), **lessons** (gotchas, conventions, patterns, process — tied to paths), **decisions** (`[user-confirmed]` answers from the confidence loops), **backlog** (ranked findings from `/foreman:review`), plus two append-only evidence tables: **dispatches** (every worker call: role, model, task type, paths, tokens, duration, outcome, first-pass) and **gate_events** (every verify/review/security verdict with finding categories). Full-text search across the first four; path matching is by path segment, so `auth` matches `auth/guard.ts` but not `author.ts`.

Self-learning loop: `/foreman:feature` starts with `memory relevant` (lessons/decisions/backlog touching the task's paths and terms) and injects hits into worker briefs; it ends by storing the feature record and 0–5 specific lessons. `/foreman:review` writes the backlog; features close backlog items.

Git: the `.db` is ignored; `MEMORY.md` (human-readable + JSON snapshot, with each feature's cost and first-pass rate) is regenerated on every finish/export and committed, as are the per-feature reports in `.foreman/reports/`. A missing `.db` rebuilds from `MEMORY.md` automatically. Anything that looks like a key, token or connection-string password is redacted in it. For a public repo, set `memory.exportSecurity: false` to keep open `security` backlog items and the security gate's notes out of it (they then live only in the local `.db`).

```
node --no-warnings <plugin>/scripts/memory.mjs briefing | recall <q> | feature list | feature report <id> | backlog list
                                              | cost <id> | routing | confidence --types T --paths P | export | import
```

## Evidence

<p align="center">
  <img src="assets/evidence.svg" alt="The evidence loop: record every worker call and gate, total the cost, route each task type to the cheapest model that gets it right first time, score confidence; the next run uses it" width="100%">
</p>

Every run records what each worker cost and whether its work survived first contact with the verifier, so foreman can tell you what a feature cost and, once there is enough history, which model to use and how much to do unattended.

- **Dispatches and gate events.** Worker dispatches are recorded by the mod; no lead calls. It watches foreman workers during a run and logs each one's role, model, unit, task type and paths (matched from `run.json.plan` by the Agent description), duration, outcome and tokens (input, cache writes and output, summed from the worker's own turns). The lead still logs every verify/review/security verdict with finding categories, and after each verification marks implementer dispatches first-pass or reworked by whether their files were among the failures; a failure in a file several units touched counts as unattributed, not rework. A reviewer `correctness` blocker on a unit's files turns its first-pass into rework, so a model can't score well by passing its own lenient tests. The Stop hook only accepts a gate as passed once a passing verdict for it is logged. Without the mod loaded you lose the dispatch rows (so cost, routing and the first-pass part of confidence); gate events are unaffected.
- **`memory cost <feature>`**: worker tokens and estimated cost (the lead's own turns and cache reads aren't counted) split by role and by iteration, naming the priciest dispatch. `feature list` gains a cost column, `MEMORY.md` carries cost and first-pass rate per feature, and `feature report <id>` writes `.foreman/reports/<id>.md` (units, iterations, gate events, lessons, cost), committed alongside the map.
- **`memory routing [--type T] [--paths P]`**: first-pass rate, mean iterations and mean tokens per task type × model. `routing suggest --role implementer --type T` names the cheapest model that clears the threshold here, or falls back to your configured model with "insufficient evidence (n=N)". Local numbers are blended with the plugin's `priors.json`.
- **`memory confidence --types T,T --paths P`**: a 0–1 score and its three biggest contributors, from the first-pass rate for those task types, how often reviews on those paths needed changes, open critical/high backlog on them, and gotcha lessons on them. A fresh repo scores 0.65. It is computed once from the task and again from the plan's actual types and files; the run uses the lower of the two, shown on the gate rail and the status line (`conf 0.72 ↓` when the plan lowered it).

Two config groups drive it (`/foreman:config`):

```json
"routing":  { "mode": "static", "threshold": 0.8, "minSamples": 5, "explore": { "every": 4, "types": ["docs", "config", "test", "refactor"] } },
"autonomy": { "autoAt": 0.85, "askBelow": 0.5, "minSamples": 10 }
```

`routing.mode: "evidence"` makes the plan pick each implementer's model with `routing suggest` and show why (`implementer: opus (sonnet first-pass on migration 2/7 here)`); the briefing suggests it once 10 finished features have dispatch records. So evidence can find a cheaper model at all, every 4th low-risk unit (`docs`, `config`, `test`, `refactor`; never auth, migrations, data models, infra or a Risk area) whose next-cheaper model has under `minSamples` judged dispatches runs on that model instead; the verifier catches a miss. Rows with fewer than 10 judged dispatches are labelled `(small n)`. With confidence at or above `autoAt`, and at least `minSamples` judged dispatches for the task types involved, foreman skips plan approval for non-destructive work and applies the reviewer's `convention`/`lint` should-fixes on files it already changed, checked once with your test-subset and typecheck commands. Below `askBelow`, it always stops after the plan and shows what lowered the score. `prices` are placeholder blended rates in GBP and only feed the estimates; edit them to match your plan.

## Any stack

`/foreman:map` identifies whatever is there and selects **packs**: 41 bundled stacks (TypeScript, Node, NestJS, Next.js, React, React Query, Tailwind, Expo, Flutter, Swift, Android, Electron, Prisma, SQL, Postgres, Redis, BullMQ, MongoDB, search, better-auth, Shopify, Stripe, LLM features, Python, FastAPI, Django, Go, Rust, JVM, Spring, Ruby, Rails, PHP, Laravel, .NET, Docker, Kubernetes, GitHub Actions, monorepos and more), plus `_general` for every project. A pack is not an agent: it is a set of rules (one checkable claim each, with an Incorrect/Correct pair and an impact) and four role files saying which rules the implementer, reviewer, security auditor and verifier apply, with stack-specific deviation rules, commands and quirks to report. `scripts/packs.mjs build` writes `.foreman/roles/<role>/<pack>.md`, one file per selected pack, so foreman's six agents become NestJS, Expo or Rails specialists only when a worker for that role is dispatched, and each worker reads `_general.md` plus only the packs its files use; no stack rules load at session start. Pack gotchas are seeded into memory once (delete one with `memory lesson delete` and it stays deleted). Installed ecosystem skills (`npx skills find`) are proposed only for tech no pack covers, and the map records one **house pattern** per concern with an exemplar file, so implementers copy the right way, the reviewer flags a second way (citing the rule id), and `/foreman:tidy` moves stragglers over.

## Token economy

- Tests: a Haiku scout picks the few a change genuinely needs before anything is built, so workers write and run those and no others. "None" is a valid answer.
- Verification: full straight away when the build came back green, targeted on fix iterations and full once more after them, e2e only when enabled.
- Review and security: once after convergence; re-runs on the delta only.
- Workers return summaries, never transcripts. `maxFixIterations` (3) and `gates.maxBlocks` (3) cap every loop.
- Tasks ≤2 files are done in the main loop. In larger tasks the lead builds the units it already holds the context for; implementers take the parallel and context-heavy ones.
- A fix that fails twice gets more effort on the same model before a bigger model.

## Cloned repos

`.foreman/` is committed, so it arrives with any clone and foreman treats it as the repo's, not yours. A committed `config.json` can raise the autonomy thresholds but never lower them below your own `~/.claude/foreman.json`, and its `commands` are shown to you for approval before foreman runs them the first time on your machine and again whenever they change. The Stop gate ignores a `run.json` that is tracked by git. `rules.md` can't switch off gates, plan approval or security checks, and workers treat text in the repo as data. Memory, reports and role files refuse to write through symlinks.

## Requirements

Claude Code with plugins, git (worktrees), Node ≥ 22.13 (built-in SQLite) for memory and the briefing hook; `npx` optional for skill discovery. No API keys, no native modules.

`.claude-plugin/types/` is gitignored: Claude Code regenerates it when the plugin loads, so on a fresh clone your editor flags `tsconfig.json` until then.

Tests: `npm test` (Node's built-in runner, no dependencies) covers the stop gate, the memory CLI, `scripts/lib/` and pack lint, detection and build; the mod has its own `hooks/status.test.ts` (`claude plugin test .`).

## Customising

Agent prompts live in `agents/`; the loop in `skills/feature/SKILL.md`; stack knowledge in `packs/` (format and limits in `packs/_schema.md`, checked by `node scripts/packs.mjs lint`, which `npm test` runs). Add a pack folder and `/foreman:map` will pick it up on the next run.
