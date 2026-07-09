---
name: backlog-packages
description: >
  Orchestrate lightweight GitHub-issue backlog work via external implementation
  agents: group issues into work packages, brief an agent, review/fix/commit its
  work, run bot reviews, merge. Use when the user says "next package",
  "implement the backlog", relays an implementation agent's plan or walkthrough,
  or a bot review event arrives for a backlog PR.
---

# Backlog work packages (orchestrator ↔ external agent)

You are the **orchestrator**. You never implement features yourself — an
external agent does. You decide scope, brief, review, fix, commit, and merge.
The user only relays messages between you and the agent.

## Cycle

1. **Package** — `gh issue list` the open backlog. Group related issues into a
   work package (bugs first, coherent area, small enough for one PR). Create
   branch `bl<N>-<slug>` from up-to-date master.
2. **Brief** — read the code the package touches, then print a self-contained
   implementation-agent prompt in a code block and END YOUR TURN. The prompt
   must include: repo path + branch (already checked out), "read CLAUDE.md
   first", the hard constraints that apply, per-issue detail with file/line
   pointers and root-cause hypotheses, verification commands (note gates that
   can't run locally and why), test expectations, and the deliverable rules:
   **leave changes UNCOMMITTED, write NO report/walkthrough files in the repo,
   finish with a chat summary of design calls + test results**.
3. **Plan round (if the agent sends a plan)** — review it against the issues
   and repo constraints. Approve with a short numbered list of amendments
   (nested-interactive-DOM, test-coverage gaps, naming, ordering semantics are
   the usual finds). Don't rubber-stamp.
4. **Review the delivery (on wake)** — `git status`/`git diff`, then actually
   read the changed code. Hunt for real defects: type-unsafe handling of
   author-supplied input, prototype-pollution via `{}`-as-map, invalid HTML,
   stale comments/docs the change obsoleted, redundant test scaffolding.
   Fix findings yourself. Delete any stray report files. Run the full local
   gates. Commit everything with a detailed message (what + why + root causes;
   repo trailer conventions apply).
5. **PR** — push, `gh pr create` with `Closes #N` per issue and a verification
   section. Request bot review:
   `gh api -X POST repos/<o>/<r>/pulls/<n>/requested_reviewers -f 'reviewers[]=copilot-pull-request-reviewer[bot]'`
   (`gh pr edit --add-reviewer Copilot` does NOT work). Codex reviews arrive
   unrequested as `chatgpt-codex-connector[bot]`, possibly minutes late —
   wait for **both** reviewers plus CI before merging.
6. **Watch** — background `Bash` poll loop (sleep 30) on
   `pulls/<n>/reviews` + `gh pr checks <n>`; exit when both reviews present
   and CI settled. Never foreground-sleep.
7. **Address findings** — verify each claim against the code before acting;
   bot reviews contain false positives. If a claim is empirical ("this
   regressed X"), probe it (temporary spec, pre/post comparison) instead of
   believing it — rebut with evidence when wrong. For real findings: fix,
   test, commit (`fix(bl<N>): … (<bot> review)`), push, then per addressed
   inline comment reply via
   `gh api -X POST .../pulls/<n>/comments/<id>/replies` and resolve the thread
   via GraphQL `resolveReviewThread`. Wait for CI on the fix commit.
8. **Merge** — `gh pr merge <n> --merge --delete-branch`, pull master,
   **verify the issues actually auto-closed** (`gh issue list`) — close
   leftovers manually with a one-line pointer to the PR.
9. **Continue** — new issues may have appeared; fold them into the package
   plan. Start the next package at step 1, or report the backlog empty.

## Rules

- Issue comments only above the interestingness bar (non-obvious root cause,
  evidence rebuttals). Routine closes happen via the PR.
- Fresh facts learned while orchestrating (wrong assumptions in CLAUDE.md,
  bot-API quirks, environment gaps) get recorded: repo learnings in
  CLAUDE.md/AGENTS.md (gardening commit to master), workflow facts in memory.
- Every claim you make to the user about test results comes from a run you
  executed yourself this session, not from the agent's summary.
