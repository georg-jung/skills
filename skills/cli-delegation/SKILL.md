---
name: cli-delegation
description: Route hands-on work to external CLI agents — Codex for implementation/refactors/tests, Antigravity (agy) for HTML/UI work and quick lookups. Use whenever a frozen spec is ready for build-out, the user says delegate, "use codex", "use agy/antigravity", or a task reads as a work order rather than a design question.
---

# CLI Delegation

Claude Code sessions only; inside Codex or agy, never self-delegate.

Rationale: Claude tokens are metered; Codex and agy are flat-rate. Codex writes production code well; agy (Gemini) is faster and cheaper for HTML/UI and throwaway output. Claude thinks, specs, and verifies; the CLIs type.

## Route

To **Codex** (default for hands-on work):
- implementation from a frozen spec; refactors; mechanical migrations
- bug fixes with known repro; test writing; coverage fills
- CI fixes, dependency bumps, scripts/tooling
- bulk codebase exploration where raw reading ≫ the answer

To **agy**:
- HTML/CSS/UI work: single-file tools, prototypes, visual polish
- quick research, doc summaries, sample-data generation
- anything disposable where speed beats rigor

Keep in **Claude**:
- design, API/architecture, naming, UX judgment; tasks where writing the spec IS the work
- tiny edits (<20 lines, single obvious change) — delegation overhead loses
- anything needing session tools: MCP, secrets
- destructive/irreversible ops, releases, pushes — Claude-side per git rules
- review of delegated output — never delegated, never skipped

Heuristic: prompt reads as a work order → delegate; writing it forces decisions → Claude designs first, freezes spec, then delegates.

## Prompt contract

The delegate starts with zero session context. Every prompt: goal, exact repo/paths, constraints, non-goals, proof expected (exact test command), output shape. Always end with the return contract:

> Write your full report to docs/reports/<task-id>.md. Final message: STATUS, FILES CHANGED, ≤5-line SUMMARY only — no code, diffs, or logs.

Spec quality decides success.

## Invoke — Codex

Auto mode is the house default and sandboxed: `--sandbox workspace-write` — writes limited to workdir + temp, no approval prompts in exec mode (`--full-auto` is deprecated for this). Restores/installs need network inside the sandbox: add `-c sandbox_workspace_write.network_access=true`. Escalate to `--dangerously-bypass-approvals-and-sandbox` only when the task must write outside the workspace.

```bash
P=$(mktemp); cat >"$P" <<'EOF'
<spec per prompt contract>
EOF
codex exec --sandbox workspace-write \
  -c sandbox_workspace_write.network_access=true \
  -c model_reasoning_effort="high" \
  -C <repo> -o /tmp/codex-last.md - <"$P" 2>/dev/null
```

- read the `-o` file for the result; stderr stays suppressed (thinking noise)
- long runs: Bash run_in_background, read `-o` on exit; don't kill quiet runs <30 min
- parallel independent tasks OK: separate dirs, separate `-o` files
- outside a git repo: add `--skip-git-repo-check`
- follow-ups (cheaper than fresh runs): `(cd <repo> && codex exec resume --last --sandbox workspace-write -o /tmp/codex-last.md - <"$P2" 2>/dev/null)` — resume has no `-C`, hence the `cd`
- optional rigor: `--output-schema <file>` can enforce the return contract (STATUS/FILES/SUMMARY) as JSON

## Invoke — agy

Auto mode: `--dangerously-skip-permissions` (verified on this build; there is no `--output-format`).

**agy drops stdout under non-TTY** (subprocess/pipe/redirect; exit 0, empty output — every delegated run is non-TTY). Therefore stdout is advisory; the report file agy writes itself is the channel:

```bash
agy -p "$(cat "$P") — write the full report to docs/reports/<task-id>.md per the return contract; also create that file if you produced no other output" \
  --dangerously-skip-permissions --add-dir <repo> \
  --print-timeout 15m > /tmp/agy-last.md 2>/dev/null
```

Guard after every run: report file exists and is non-empty — that, not exit code, defines success. Missing report: retry once via pty if available (`which winpty` in Git Bash); otherwise stop and report to the user. Follow-ups: `agy --conversation <id>` (ID is in the report footer if you asked for it; otherwise `-c` continues the most recent).

## Verify (Claude, always)

- `git status -sb` + read the full diff; judge like a contributor PR
- run focused tests yourself or demand proof output; delegate claims are advisory
- iterate via resume (per Invoke sections); after 2 failed rounds, take over and do it directly
- read the report file only if STATUS ≠ done or the diff raises questions (agy: the report is also the transport, so skim its STATUS header always)

## Economics

Win = generation + exploration tokens moved off Claude; Claude spends only on spec + diff review. Don't ping-pong trivia through delegation; don't re-read what the delegate already summarized.
