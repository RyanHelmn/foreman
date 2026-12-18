---
name: config
description: >
  This skill should be used when the user runs "/foreman:config", says "change foreman
  models", "set the reviewer to opus", "foreman settings", "turn off e2e in foreman",
  "how many fix iterations", or wants to see or change which model each foreman role uses,
  the test strategy, gate strictness, or worktree isolation.
---

# /foreman:config — per-project settings

**Presentation**: use `${CLAUDE_PLUGIN_ROOT}/skills/feature/references/style.md` — header `**⚒ foreman** · config`, settings as a short fenced two-column block, `(recommended)` tags.

Settings live in `.foreman/config.json` (project, committed). A user-level default file at `~/.claude/foreman.json` is used for any key the project file omits. Project wins over user; user wins over the built-in defaults below. One exception, because the project file is committed and arrives with any clone: it can raise `autonomy.autoAt`, `askBelow` and `minSamples`, but never lower them below what the user file (or the defaults) allow; to loosen those, use `--user`. Its `commands.*` are run only after the user has approved them on this machine (`memory commands check|approve`, kept in `~/.claude/foreman-trust.json`), and any change to them needs a new approval.

**Map first**: if `.foreman/project-map.md` does not exist, say so in one line (`⚒ no project map yet · running /foreman:map first`), run `/foreman:map` to completion, then carry on with this command.

## Defaults (recommended)

```json
{
  "models": {
    "scout": "haiku",
    "implementer": "sonnet",
    "verifier": "sonnet",
    "reviewer": "opus",
    "security": "opus"
  },
  "maxFixIterations": 3,
  "testStrategy": "targeted-then-full",
  "e2e": false,
  "worktrees": true,
  "gates": { "enforce": true, "maxBlocks": 3, "staleHours": 6 },
  "commands": {
    "build": null, "typecheck": null, "lint": null,
    "test": null, "testSubset": null, "testIntegration": null, "e2e": null,
    "audit": null
  },
  "memory": { "briefing": true, "recallLimit": 10, "exportSecurity": true },
  "context": { "compactAt": 60 },
  "prices": {
    "haiku":  { "perMTok": 0.15, "currency": "GBP" },
    "sonnet": { "perMTok": 2.8,  "currency": "GBP" },
    "opus":   { "perMTok": 5.6,  "currency": "GBP" },
    "fable":  { "perMTok": 14,   "currency": "GBP" }
  },
  "routing": { "mode": "static", "threshold": 0.8, "minSamples": 5, "explore": { "every": 4, "types": ["docs", "config", "test", "refactor"] } },
  "autonomy": { "autoAt": 0.85, "askBelow": 0.5, "minSamples": 10 }
}
```

`context.compactAt`: the context % at which foreman acts: during an active feature run it compacts between turns (keeping the run's state); after a foreman command has finished it suggests `/clear` in the status line instead. Other sessions are left to Claude Code. `false` turns it off.

`prices`: placeholder blended rates in GBP; edit to match your plan — estimates only. A blended price per million tokens for each model, used only for the estimates in `memory cost`, `feature list`, `feature report` and `MEMORY.md`. Keys are model aliases or full ids; a dispatch whose model is a full id (`claude-sonnet-5-5`) falls back to the alias it contains. The defaults are list prices (Nov 2026) blended at about 80% input / 20% output and converted to GBP. **Edit them** for your currency, plan, or cache-heavy usage; foreman doesn't split input from output.

`routing`: how `/foreman:feature` picks each implementer's model. `static` (recommended until you have evidence) always uses `models.implementer`. `evidence` asks `memory routing suggest` per unit: the cheapest model (by `prices`) whose first-pass rate for that task type in this repo is at least `threshold`, with at least `minSamples` judged dispatches here; otherwise `models.implementer`, labelled "insufficient evidence (n=N)". Local rates are blended with the plugin's `priors.json` as if each prior row were `n` extra samples, but only local samples count toward `minSamples`. The SessionStart briefing suggests switching once 10 finished features have dispatch records. `routing=evidence` / `routing=static` set the mode directly.

`routing.explore`: evidence mode can only confirm the configured model unless a cheaper one gets tried. For units whose type is in `explore.types` (never `auth`, `migration`, `data-model` or `infra`, never a unit touching a Risk area, never in the `ask` band), when the next-cheaper model has fewer than `minSamples` judged dispatches for that type, every `every`-th such unit is dispatched on it instead, shown as `exploring · n/minSamples samples`. A miss costs one fix iteration on a low-risk unit. `every: 0` turns it off.

`autonomy`: how much `/foreman:feature` does without asking, set by the run's confidence score (`memory confidence`, computed after Phase 1 and shown on the gate rail). At or above `autoAt` it skips plan approval for non-destructive work and applies reviewer should-fixes tagged `convention`/`lint` on files it already changed, checked once with `commands.testSubset` + `commands.typecheck` (not without a `testSubset`). Below `askBelow` it always stops after the plan and shows what lowered the score. In between it behaves as it always has. The `auto` band also needs `minSamples` judged implementer dispatches for the task types involved, so one clean run can't switch approval off.
The score is `1 − 0.45·(1 − first-pass rate) − 0.25·(share of reviews on these paths that needed changes) − min(0.2, 0.1·open critical/high backlog items on these paths) − min(0.1, 0.05·gotcha lessons on these paths)`. A rate with no data counts as 0.5, so **a fresh repo scores 0.65**: in the middle band, with current behaviour, until evidence moves it. Evidence can raise it toward 1; risks only lower it.

`memory.exportSecurity`: `true` keeps open security backlog items and security-gate notes in the committed `MEMORY.md`, so a lost db or a teammate's clone still has them. Set `false` for a public repo: they then live only in the local `memory.db` and are gone if it is deleted. Either way, anything that looks like a key, token or connection-string password is redacted in `MEMORY.md`.

`worktrees`: `true` isolates implementers in git worktrees only when two or more run at once, and removes each one as soon as it is merged; `false` never uses worktrees.

Model values are the aliases the Agent tool accepts (`haiku`, `sonnet`, `opus`, `fable`, `inherit`) or a full model id such as `claude-fable-5-2`. `inherit` means "whatever the main session runs on".

Why these defaults: scouts only read, summarise and propose which tests a change needs (Haiku is plenty and cheap, and the lead has the last word); implementers and verifiers need solid code ability at volume (Sonnet); review and security are judgement calls where a stronger model catches what tests can't (Opus). Users who want the top tier for judgement can set `reviewer`/`security` to `claude-fable-5-2`; users optimising cost can set both to `sonnet`.

## Behaviour

1. **No arguments**: read the effective config (merge defaults ← user ← project), show it as a short table with a `(recommended)` tag on values that match defaults, and ask with AskUserQuestion which group to change: models, test strategy & e2e, gates, worktrees, commands, prices, routing, autonomy. Offer the recommended value as the first option in every question.
2. **With arguments** like `reviewer=opus e2e=true maxFixIterations=2`: apply them directly.
3. Validate: model names must be aliases or `claude-` ids; `maxFixIterations` 1–5; `testStrategy` one of `targeted-then-full`, `full-only`, `targeted-only`; `gates.maxBlocks` 1–10; `prices.*.perMTok` a number ≥ 0 and `currency` a 3-letter code; `routing.mode` `static` or `evidence`, `routing.threshold` 0–1, `routing.minSamples` ≥ 1, `routing.explore.every` ≥ 0 and `routing.explore.types` from the task types; `autonomy.askBelow` < `autonomy.autoAt`, both 0–1.
4. If `commands.*` are null and a project map exists, fill them from `.foreman/project-map.md` `## Commands` and confirm. Whenever `commands.*` change and the user has confirmed the new values, run `memory commands approve`.
5. Write the file (create `.foreman/` if missing), then show the final effective config and one line on what changed.
6. `--user` flag (or "make this my default for all projects"): write to `~/.claude/foreman.json` instead.
7. **`statusline`** argument (or "set up the foreman status line"): install the live status line.
   - Copy `${CLAUDE_PLUGIN_ROOT}/scripts/statusline.sh` and `${CLAUDE_PLUGIN_ROOT}/scripts/memory.mjs` plus the `${CLAUDE_PLUGIN_ROOT}/scripts/lib/` folder to `~/.claude/foreman/` (so the path survives plugin updates), `chmod +x` the script.
   - Read `~/.claude/settings.json` (create `{}` if missing). If a `statusLine` already exists, show it and ask before replacing. Set:
     `"statusLine": { "type": "command", "command": "bash ~/.claude/foreman/statusline.sh" }`
   - Tell the user it shows `⚒ foreman │ branch │ N open · M lessons │ ctx % │ model` (plus the feature id during a run); the live gate rail and workers are shown by foreman's mod under the prompt, so the two don't repeat each other, and that it appears on the next session (or after `/statusline` reload if available). `statusline off` removes the entry.

## Notes for the lead

- `/foreman:feature` passes `models.<role>` as the `model` argument on every Agent call; the agent files carry the recommended defaults so the plugin works with no config at all.
- `testStrategy`:
  - `targeted-then-full` (recommended): full straight away when every unit's own tests came back green, targeted on fix iterations, full once more after any fix.
  - `targeted-only`: never run the full suite (fast feedback projects with slow suites; CI covers full).
  - `full-only`: full suite each iteration (small suites only).
- `gates.enforce=false` turns the Stop hook into a reminder instead of a block. `gates.staleHours` (default 6): a run older than this, or owned by another session, is reported but not enforced, so a crashed session can't block later ones.
- `memory.briefing=false` silences the SessionStart briefing; `memory.recallLimit` (default 10) caps recalled items injected into briefs.
