---
name: agentic-project-planning
description: Author a self-contained PLAN.md (plus AGENTS.md) that lets coding agents execute a software project goal-by-goal while a human architect steers via reports and checkpoints. Use this skill whenever the user wants to plan a software project for agent execution, bootstrap a repository plan, structure work into goals for coding agents, write or refine a PLAN.md or AGENTS.md, set up phased or evidence-driven development, or asks to "jumpstart planning" for a project — even if they don't use the word "plan" explicitly.
---

# Agentic Project Planning

This skill captures a planning methodology for software projects that are
**executed by coding agents** and **steered by a human + AI architect loop**.
Its output is a `PLAN.md` that is deliberately self-contained — any agent can
pick up a goal from it without extra context ("implement goal 2" just works),
and any fresh planning session can resume the project from it months later —
plus an `AGENTS.md` that gives every agent the project's standing rules.

The methodology scales from a simple CRUD app to a hardware
reverse-engineering effort. A **baseline** applies to every project; a set of
**modules** is added only when the project actually needs them. Applying heavy
machinery to a simple project is a planning failure, and so is omitting a
module the project needs.

## Baseline (every project)

- One `PLAN.md`: condensed design context, ground rules, repo layout, CI,
  dependency-ordered goals with status markers, embedded report template.
- One `AGENTS.md` (with `CLAUDE.md` as a symlink to it): the standing brief
  every agent reads first. See "AGENTS.md" below.
- **Methodology artifacts stay together.** Everything this way of working
  produces — knowledge/design docs, reports, verification requests/results,
  raw evidence, the runbook — lives under a single `plan/` directory, not
  spread across the repo. Only PLAN.md and AGENTS.md sit at the root, and
  only fixtures consumed by automated tests live with the tests.
- **G1 is always repository bootstrap**: layout, CI green on a trivial test,
  conventions distilled into CONTRIBUTING.md, AGENTS.md created, living docs
  seeded. Rationale: every later agent finds structure instead of decisions.
- Goal anatomy: Objective / Tasks / Acceptance (automated) / Acceptance
  (manual, only where it adds value) / Report focus. One goal = one branch =
  one PR, CI green.
- **Manual verification is offered, not imposed.** Many goals are fully
  covered by automated acceptance. Where a human check adds real value
  (visual results, prod/staging smoke tests, third-party sandboxes, real
  devices, judgment calls), the agent finishing the goal provides short,
  concrete test instructions and asks for the outcome — via an
  option-selection tool if available, listing the expected outcomes plus
  always a deliberate-skip option ("confident enough it works — merge now,
  I'd notice in testing before prod"). A skip is a valid answer decided by
  the human: the report records "manual acceptance: skipped — outcome
  unverified" and the check is NOT carried along as an open point.
- Reports per goal, written for the architect, with mandatory "Decisions
  needed" and (in multi-phase projects) "Implications for the next phase"
  sections. For small goals a report may be a few lines — but the two
  mandatory sections always appear.
- **Plan hygiene**: PLAN.md stays focused on open work; completed goals
  collapse into a one-line ledger. See "Plan hygiene" below.

## Modules (add only when triggered)

| Module | Add when | What it adds |
|--------|----------|--------------|
| **Structured verification loop** | Meaningful verification requires something agents can't reach *and* this happens often enough to need process: production systems, physical devices, paid/licensed accounts, human testers, privileged credentials, real-world measurements | Formal request/result cycle: agent writes a verification request (exact steps, exact commands, expected vs. failure outcomes, ≤ budget); human executes and commits evidence + results; agent analyzes and iterates. Status marker `AWAITING HUMAN(<request-id>)`; branch left so the human step is the *only* missing piece. Call them "lab sessions" if there's physical gear — the mechanics are identical. |
| **Evidence discipline + knowledge base** | The project contains genuine unknowns to be resolved by evidence, not assumption: undocumented APIs, reverse engineering, performance questions, feasibility spikes | Unknowns table (U1…Un, each owned by a goal); every claim about the unknown system tagged **[V] Verified** (cites evidence) / **[R] Reported** (cites source) / **[H] Hypothesis** (states how to verify); a knowledge-base doc as single source of truth, updated as part of every goal's definition of done; timeboxed spike goals where "a well-evidenced *no* is a fine outcome", always paired with a fallback deliverable. |
| **Fixture corpus + portable core** | A later phase ports the code to another stack, or real-system behavior is expensive to reach and worth freezing into replayable form | Convert real evidence (traces, API responses, measurements) into language-neutral fixtures (e.g. JSONL + hex) replayed by an in-process fake; keep the core module dependency-light with an explicit rationale, so the port is mechanical and validates against the *same* fixtures. |
| **Multi-phase structure** | There is a real checkpoint decision (stack choice, go/no-go, product pivot) that current-phase findings must inform | Current phase fully specified; future phases as draft goals (D0…Dn) marked **NOT READY**, each naming the current-phase inputs it consumes; D0 is always a stack/architecture re-confirmation; the phase ends in a consolidation goal producing a summary the architect reads in ≤ 20 minutes — then an explicit **STOP**. Plus resume instructions listing exactly which files a fresh planning session needs. |

A BookStore CRUD app typically gets the baseline plus maybe a thin
verification loop (staging smoke tests). A device-protocol project gets all
four. State briefly in the plan's strategy section which modules are in play —
that framing survives into future planning sessions.

## The planning workflow

### Step 1 — Elicit before you draft

Extract from the conversation first; ask only for what's missing:

- **End-product vision**: numbered feature list plus explicit exclusions
  (exclusions prevent agent scope creep better than omission).
- **Module triggers**: what can agents not reach, and how central is it?
  Are there genuine unknowns ("what could make this design wrong?")? Any
  later-phase port? A real checkpoint decision?
- **Human budget**: how much manual-verification time per session is
  acceptable (default ≤ 30 min, batched), and how the user wants to review
  (reports, PRs, demos).
- **Stack and conventions**: language/runtime, test framework, CI platform,
  packaging, formatting/lint stance.
- **Starting knowledge** (if the unknowns module is on): links, prior art,
  reference implementations — all entering the plan as [R], never as fact.
- Secrets/PII rules for anything committed (evidence, configs, captures).

Prefer one focused round of questions. If a tappable-options tool is
available, use it for the closed questions; prose for the open ones.

### Step 2 — Design the goal graph

- Order goals by hard dependency; make the order explicit
  (`G1 → G2 → G3/G4 (parallel) → G5`).
- G1: bootstrap (always). Early goals build whatever harness later goals
  need to develop hermetically (fakes, fixtures, seed data).
- Middle goals deliver features or resolve unknowns; each goal traces to a
  feature number or a U-ID.
- Mark **stop-and-consult** conditions where an agent must halt and ask the
  architect ("if X turns out impossible, stop and consult").
- End with a **showcase/polish goal** (coherent demo of the whole workflow,
  docs audit) and — in multi-phase projects — a **consolidation checkpoint
  goal** that packages findings and STOPs.

### Step 3 — Write each goal so an agent can execute it blind

Objective states *why* (referencing features/unknowns). Tasks describe
outcomes, not code — and include the verification request the agent must
write if human-side evidence is needed. Automated acceptance is hermetic
(no network, no prod, no devices, no long sleeps). Manual acceptance — only
where declared — is concrete owner actions; goals without human-verifiable
behavior simply omit it. Report focus encodes what the architect actually
needs from this goal.

Status markers: `READY` · `IN PROGRESS` · `BLOCKED(<reason>)` ·
`AWAITING HUMAN(<request-id>)` · `DONE(<report link>)`. Agents update the
marker in the same PR that delivers the goal.

### Step 4 — Encode ground rules and guardrails

Engineering conventions per stack (pin versions; strict warnings; explicit
timeouts; switchable trace-level logging where debugging depends on it;
hermetic tests; conventional commits). Always include a "what agents must NOT
do" list — defaults: don't fake behavior to make a demo look complete (a
failing, well-documented attempt is a valid outcome); no scope creep beyond
the goal; don't refactor shared API surface without flagging it under
"Decisions needed"; don't mark DONE past unverified critical-path facts.

### Step 5 — Review before delivering

- [ ] Could an agent execute G1 with *only* PLAN.md? Each later goal with
      only PLAN.md + AGENTS.md + docs + prior reports?
- [ ] Every goal traces to a feature or an unknown; every unknown (if any)
      has an owning goal.
- [ ] Every goal has automated acceptance and a report focus; manual
      acceptance only where it adds value, with the ask + deliberate-skip
      flow stated in the ground rules.
- [ ] No CI test depends on anything agents can't reach.
- [ ] Methodology artifacts are consolidated under `plan/`; CI is just
      `ci.yml` (which may upload a runnable build if feasible) — no separate
      release pipeline unless the project genuinely calls for one.
- [ ] Only the triggered modules are present — no lab machinery in a CRUD
      plan, no missing evidence discipline in an exploration plan.
- [ ] Spikes (if any) are timeboxed with a fallback deliverable.
- [ ] AGENTS.md creation and maintenance are wired into G1 and the goal
      workflow.
- [ ] Plan-hygiene rules are stated; report template embedded verbatim.
- [ ] The plan speaks the user's domain language, not this skill's
      meta-vocabulary.

## AGENTS.md — the standing brief

`AGENTS.md` at the repo root, with `CLAUDE.md` a relative symlink to it
(`ln -s AGENTS.md CLAUDE.md`), so any agent tooling finds it. It is the
*short* document every agent effectively has in context — treat its token
budget as precious.

**Contents (keep to roughly one page):**

1. Two or three sentences on how work happens here: "Work is organized as
   goals in PLAN.md. To 'implement goal N': read PLAN.md §goals, take the
   goal's branch, follow CONTRIBUTING.md, deliver PR + report." This is what
   makes "implement goal 2" work with zero exploration.
2. Project invariants that are cheap to state and expensive to rediscover:
   build/test entry points, non-obvious flags ("run tests in Release — the
   code is math-heavy and Debug is 20× slower"), environment quirks, where
   evidence/fixtures live, what must never be committed.
3. **Hard-won learnings**: things an agent actually lost time on. The bar
   for entry: project-specific, non-obvious (not discoverable in a minute of
   looking), actionable, still true. Generic advice, restated documentation,
   and things any agent would find immediately are no-ops — keep them out.

**Maintenance (wire this into the plan's ground rules):**

- Adding to AGENTS.md is part of closing a goal *when something was learned
  hard*. Most goals add nothing — that's the healthy default.
- Every agent that finds an AGENTS.md entry outdated or useless removes or
  fixes it in the same PR, noting it in the PR description. No dedicated
  cleanup goals; pruning piggybacks on regular work.
- The showcase/checkpoint goal includes an explicit AGENTS.md audit: every
  entry still true, still non-obvious, still worth its tokens.

## Plan hygiene

PLAN.md is a working document for *open* work, not an archive. Encode these
rules in the plan itself:

- When a goal is DONE, its full body collapses into one ledger line in a
  "Completed" table (goal ID, one-line outcome, report link). The report
  keeps the detail; durable knowledge moves to the knowledge base or design
  doc; operational lessons move to AGENTS.md if they meet its bar.
- At natural checkpoints (phase end, or every handful of goals), a light
  gardening pass: resolved unknowns and stale open questions are moved out or
  closed, superseded context is deleted, and anything still-relevant but
  historical migrates into the `plan/` docs — PLAN.md keeps only what a new
  agent needs
  to act on open goals.
- Gardening never rewrites history silently: moved content cites where it
  went; the git history is the archive.

## Output conventions

- Deliver `PLAN.md` as a file (it is a standalone artifact), written in the
  project's domain vocabulary.
- Length follows complexity: a full multi-module plan runs 400–700 lines; a
  baseline-only plan can be well under 200. Don't pad a small project to
  look thorough.
- Prose is written for two readers at once — agents (precise, imperative)
  and the future architect (rationale preserved). When a rule has a reason,
  state the reason; reasons survive porting and gardening, bare rules don't.
- Offer to also generate the companion seeds (AGENTS.md, CONTRIBUTING.md,
  runbook) — but only if the user wants them now; G1 normally creates them.

## References

- `references/plan-template.md` — the full generalized PLAN.md skeleton with
  placeholders, module markers, guidance comments, a filled example goal,
  and an AGENTS.md seed. Read it before drafting; copy its structure, keep
  only the sections whose modules are triggered, replace its placeholders.
