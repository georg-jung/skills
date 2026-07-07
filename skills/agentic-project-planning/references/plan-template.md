# Generalized PLAN.md template

The skeleton to instantiate. Conventions used in this file:

- `<angle brackets>` — placeholders to replace with project specifics.
- `[GUIDANCE: …]` — instructions to you, the plan author. Never leave these
  in the delivered plan.
- `*(module: X)*` — the section belongs to an optional module (see SKILL.md).
  Include it only if the module is triggered; otherwise delete it and any
  references to it. Modules: **verification-loop**, **evidence**,
  **fixtures**, **multi-phase**. Baseline sections carry no marker.
- A baseline-only project (e.g. a CRUD app) keeps §0–§5, §7 and the hygiene
  rules, and may fold §2 down to a page. Don't ship empty module scaffolding.

At the end of this file: the **AGENTS.md seed** that G1 creates.

---

```markdown
# PLAN.md — <ProjectName>

**<Phase 1: <phase title — what this phase is really for>> (<stack / platform>)**
[GUIDANCE: single-phase projects drop the phase prefix everywhere.]

---

## 0. How to read this file

This file is the single planning artifact for the project. It is written to
be self-contained so that:

- **Coding agents** can pick up any goal marked `READY` and implement it
  without further context beyond this file, `AGENTS.md`, and the `plan/`
  directory (knowledge docs, prior reports).
- **A fresh planning session** (human + AI architect) can resume by reading
  *PLAN.md + `plan/`* <and elaborate the Phase 2 draft goals (§8) —
  that is by design; Phase 2 stays drafts until Phase 1 findings are in>
  *(module: multi-phase)*.

Status markers used on goals: `READY` · `IN PROGRESS` · `BLOCKED(<reason>)` ·
`AWAITING HUMAN(<request id>)` · `DONE(<report link>)`. Agents update the
marker of the goal they work on in the same PR that delivers it. When a goal
is DONE, its body is collapsed per the hygiene rules in §2.7.

**Roles:**
- *Owner:* <name> — reviews PRs, performs manual acceptance<, and is the only
  party with access to <production / the device / the paid account / …>>
  *(module: verification-loop)*.
- *Architect:* the planning session (<name> + AI) that produced this file
  and evolves it.
- *Agents:* coding agents, one goal per agent per branch/PR.

---

## 1. Project context (condensed design doc)

### 1.1 End-product vision

[GUIDANCE: Numbered feature list, concrete enough that goals and unknowns can
reference feature numbers. Include explicit exclusions ("explicitly NO
<feature>") — exclusions prevent agent scope creep more effectively than
omission.]

<Product one-liner.> Explicitly **no** <excluded capability>. Features:

1. <feature>
2. <feature>
3. …

### 1.2 Strategy (decided <date>)

[GUIDANCE: State which modules are in play and why, in the project's own
words — e.g. "staging is the only place payments can be tested end-to-end,
so goals carry structured verification requests" or, for a simple project,
"no unknowns; goals are feature increments verified in staging". If
multi-phase: why the phases are cut this way and what gets re-decided at the
checkpoint.]

- **Phase 1 (this plan, fully specified):** <what is built, on what stack>.
  Deliverables: <…>.
- **Phase 2 (drafts in §8, NOT ready):** <target product/stack>. The stack
  decision is *re-confirmed* at the checkpoint, informed by Phase 1 findings
  (<finding> would favor <option A>; <finding> would favor <option B>).
  *(module: multi-phase)*

### 1.3 Unknowns that drive this plan *(module: evidence)*

[GUIDANCE: Every row must be a genuine question whose answer changes the
design, and must map to an owning goal. If you can't fill 3+ rows, the
evidence module is probably not needed.]

| # | Unknown | Feeds goal |
|---|---------|-----------|
| U1 | <question> | G<n> |
| U2 | <question> | G<n> |
| Un | <cross-cutting unknown, e.g. version differences> | all, collected in <KNOWLEDGE-DOC> |

### 1.4 Starting knowledge (seed for plan/<KNOWLEDGE-DOC>.md — evidence class [R], see §2.2) *(module: evidence)*

Agents must not re-derive these from scratch, but must also not treat them
as verified until confirmed against <the real system>:

- <claimed fact> — source: <link>
- **Reference implementations** (read before writing <domain> code):
  - <repo/doc>: <link> (<what to look at in it>)
- <known-good third-party tool usable to generate reference data>

### 1.5 Out of scope

<list; include "document if encountered, don't implement" items — these
capture incidental findings without inviting scope creep.>

---

## 2. Ground rules for coding agents

### 2.1 Human verification

Manual acceptance is declared per goal, **only where a human check adds real
value** (UI walkthrough, staging smoke test, demo script, judgment call) —
goals fully covered by automated acceptance simply omit it. When a goal
declares one, or the implementing agent sees value in one it didn't declare:

- On finishing, the agent provides short, concrete test instructions
  (≤ <15> min of owner time; batch checks) and asks for the outcome — with
  an option-selection tool if available, listing the expected outcomes plus
  **always** a deliberate-skip option ("confident enough — merge without
  it").
- A skip is a valid outcome, decided by the owner, not the agent. The report
  records "manual acceptance: skipped — outcome unverified" and the goal can
  close; skipped checks are NOT carried as open points.

*(module: verification-loop — add the structured cycle:)*
Where verification or evidence requires <production / the device / the paid
account / human testers>, the loop is:

1. Agent implements against spec/fakes/fixtures + writes a **verification
   request** (`plan/requests/G<goal>-req-<n>.md`): exact preconditions,
   exact commands/steps, what output/evidence to collect, expected vs.
   failure outcomes.
2. The owner runs it, commits raw evidence to `plan/evidence/` and results
   to `plan/results/G<goal>-req-<n>-result.md`.
3. Agent analyzes, updates code <+ plan/<KNOWLEDGE-DOC>.md>, iterates or
   closes the goal.

A goal waiting on this is marked `AWAITING HUMAN(...)` — the agent must
leave the branch in a state where the human step is the only missing piece.

### 2.2 Evidence discipline *(module: evidence)*

Every statement about <the unknown system> in code comments, reports and
`plan/<KNOWLEDGE-DOC>.md` carries an evidence class:

- **[V] Verified** — confirmed against <the real system>; must cite the
  evidence (`plan/evidence/<file>`, <locator>) or verification result.
- **[R] Reported** — claimed by an external source; must cite the link.
- **[H] Hypothesis** — our guess; must state how to verify it.

Agents never silently "upgrade" [R]/[H] to [V]. Code may implement [R]/[H]
behavior, but the accompanying report must list it as unverified.

### 2.3 The knowledge base: plan/<KNOWLEDGE-DOC>.md *(module: evidence)*

[GUIDANCE: for baseline projects, replace with a lightweight
plan/DESIGN.md — decisions and their reasons — and drop the tagging.]

Single source of truth for everything learned about <the unknown system>.
Structure: <domain-appropriate outline>. Every fact tagged [V]/[R]/[H] with
its source. **Every goal's definition of done includes updating this file.**

### 2.4 Reports

One report per goal: `plan/reports/G<n>-<slug>.md`, template in §7, sized to
the goal — a few lines for small goals. Reports are written **for the
architect**; two sections are mandatory in every report: **"Decisions
needed"** (an explicit "none" is valid) <and **"Implications for Phase 2"**>
*(module: multi-phase)*. Reports are the primary interface between agents
and the planning loop; treat them as deliverables, not documentation chores.

### 2.5 AGENTS.md — the standing brief

`AGENTS.md` (with `CLAUDE.md` symlinked to it) is the one-page brief every
agent reads first: how work happens here, project invariants, and hard-won
learnings. Rules:

- **Bar for entry:** project-specific, non-obvious (an agent actually lost
  time on it, or would), actionable, still true. Generic advice and things
  discoverable in a minute don't qualify.
- Add entries as part of closing a goal *when something was learned hard* —
  most goals add nothing, and that's the healthy default.
- Any agent finding an entry outdated or useless removes or fixes it in the
  same PR, noting it in the PR description.
- <The showcase/checkpoint goal> audits AGENTS.md: every entry still true,
  still non-obvious, still worth its tokens.

### 2.6 Engineering conventions

[GUIDANCE: Instantiate per stack; each bullet is a rule plus, where
non-obvious, its rationale. Drop what doesn't apply.]

- <toolchain + version pinning, strict warnings, formatting enforcement>.
- *(module: fixtures)* `<PortableCoreModule>` stays **dependency-light**:
  <stdlib + logging abstraction only; no UI, no serializer frameworks>.
  Rationale: it will be *ported to <target stack>*, so keep the surface
  small, explicit, free of framework magic.
- All I/O cancelable; timeouts explicit constants.
- <Trace-level logging of raw interactions> behind a switch — the primary
  debugging tool in verification sessions. *(module: verification-loop)*
- Tests must be hermetic: no network, no <prod/device>, no sleeps > <100 ms>.
  <Real-system behavior is simulated by the in-process `Fake<System>` driven
  by fixtures.> *(module: fixtures)*
- One goal = one branch = one PR. CI must be green. PR description links the
  goal and the report<, and lists evidence-class changes> *(module: evidence)*.
- Conventional commits; keep the history reviewable.
- Secrets/PII: sanitize <credentials/tokens/personal data> out of committed
  <evidence and> docs. <Trim raw evidence to the relevant window; anything
  > <10 MB> goes through <LFS>.> *(module: verification-loop)*

### 2.7 Plan hygiene

PLAN.md tracks *open* work; it is not the archive (git history is).

- When a goal is DONE: collapse its body to one line in the §5 ledger
  (ID · one-line outcome · report link). Durable knowledge moves to
  <plan/<KNOWLEDGE-DOC>.md / plan/DESIGN.md>; operational lessons meeting
  the §2.5 bar move to AGENTS.md.
- At <phase checkpoints / every ~5 goals>: a gardening pass — close or move
  resolved open questions, delete superseded context, migrate still-relevant
  history into the `plan/` docs. Moved content cites its destination.

### 2.8 What agents must NOT do

- Don't fake behavior to make a demo look complete — a failing,
  well-documented attempt is a valid outcome.
- Don't add features beyond the goal (no scope creep<, none into Phase 2>
  *(module: multi-phase)*).
- Don't refactor shared API surface without noting it under "Decisions
  needed".
- Don't mark a goal DONE <while it contains [H] facts on its critical path
  without a verification result or architect sign-off,> or while a declared
  manual acceptance is unanswered — executed and deliberately skipped both
  count as answered.

---

## 3. Repository layout

[GUIDANCE: Instantiate a concrete tree. Invariant regardless of stack: all
artifacts of this methodology live together under `plan/` — knowledge docs,
reports, requests/results, raw evidence — not spread across the repo. Only
PLAN.md and AGENTS.md sit at the root (discoverability, tooling), and only
fixtures consumed by automated tests live with the tests. Module dirs only
when triggered.]

```
<project>/
├── PLAN.md                      # this file (agents update goal statuses)
├── AGENTS.md                    # standing brief (§2.5)
├── CLAUDE.md -> AGENTS.md       # symlink
├── README.md                    # project intro + quickstart
├── CONTRIBUTING.md              # §2 distilled, PR checklist
├── <build configuration>
├── src/
│   ├── <PortableCore>/          # portable core (ported later)  (module: fixtures)
│   └── <App/DemoTool>/
├── tests/
│   ├── <...>.Tests/
│   ├── <Fixtures>/              # fixture loader + evidence converter  (module: fixtures)
│   └── fixtures/                # language-neutral fixture data — part of
│                                # automated testing, so it lives here      (module: fixtures)
└── plan/                        # everything this methodology produces
    ├── <KNOWLEDGE-DOC or DESIGN>.md
    ├── OPEN-QUESTIONS.md        # living register, seeded from §6     (module: evidence)
    ├── RUNBOOK.md               # standing instructions for the owner (module: verification-loop)
    ├── reports/                 # G1-…md, TEMPLATE.md
    ├── requests/                # verification requests               (module: verification-loop)
    ├── results/                 # verification results                (module: verification-loop)
    └── evidence/                # trimmed raw evidence                (module: verification-loop)
```

## 4. CI — <CI platform>

- `ci.yml` (push + PR): <lint/format check>, <build with warnings as
  errors>, <test with results + coverage artifact>. Where feasible, it also
  uploads a runnable build of <app/tool> as an artifact — that is what the
  owner uses for manual checks.
- No test in CI may depend on anything agents can't reach (prod, devices,
  external accounts). <Fixture-replay tests stand in for them.>
  *(module: fixtures)*

---

## 5. Goals

Dependency order: G1 → G2 → G3/G4 (parallel) → … → G<last>.

**Completed** (ledger — bodies collapsed per §2.7):

| Goal | Outcome | Report |
|------|---------|--------|
| —    | —       | —      |

[GUIDANCE: The canonical sequence — adapt, don't cargo-cult:
  G1  bootstrap (always)
  G2… feature increments and/or harness goals (fakes, fixtures, seed data)
  Gx  unknown-resolving goals, each owning U-IDs        (module: evidence)
  Gy  timeboxed spikes, parallel where possible         (module: evidence)
  G(last-1) showcase & docs polish
  G(last)   consolidation checkpoint → STOP             (module: multi-phase)
One fully worked example goal follows the G1 sketch — mirror its density.]

---

### G1 — Repository bootstrap · `READY`

**Objective:** A repo where every later agent finds structure, conventions
and green CI instead of decisions.

**Tasks:** Create the layout of §3; empty modules compiling; the workflow of
§4 running; `CONTRIBUTING.md` distilling §2; **`AGENTS.md` from the seed
below + `CLAUDE.md` symlink**; <seed `plan/<KNOWLEDGE-DOC>.md` from §1.4
(with [R] tags and links); seed `plan/OPEN-QUESTIONS.md` from §6;>
<`plan/RUNBOOK.md`: how to <set up evidence capture / reach staging /
prepare the device>, where
to commit evidence;> report template of §7 as `plan/reports/TEMPLATE.md`.

**Acceptance (automated):** CI green on a trivial test; <runnable artifact
produced>.
**Acceptance (manual, owner):** <Runbook followable;> downloads the artifact
and runs it.
**Report:** brief; note any convention decisions made.

---

### G<n> — <Example: fully specified mid-plan goal> · `READY` (after G<n-1>)

[GUIDANCE: This is the density every substantive goal needs. Objective ties
to features/unknowns; tasks include the verification request if human-side
evidence is needed; automated acceptance is hermetic; manual acceptance only
where it adds value, phrased as owner actions (omit the line otherwise);
report focus tells the agent what the architect needs.]

**Objective:** <capability>: <sub-capabilities> — against <fakes/fixtures>
in tests and <the real system> in a verification session. (Delivers feature
<f>; resolves U<x>.)

**Tasks:**
- Implement <mechanism> per <spec>: <enumerated specifics>.
- <Engine/state machine>: <lifecycle, timeouts, cancellation>.
- <`Fake<System>`: in-process simulator with scriptable responses — the
  test harness for everything later.> *(module: fixtures)*
- <tool/app> commands or endpoints: `<verb> <args>` (<what it shows>).
- <Verification request: <exact first probe in the lowest-friction
  configuration>, collecting <evidence>; document <behavior to observe>.>
  *(module: verification-loop)*

**Acceptance (automated):** <golden-file round-trip tests; session test
incl. timeout/cancel paths; malformed-input test doesn't hang or crash>.
**Acceptance (manual):** <owner action> against <the real system> yields
<expected output>; <behavior documented [V]; evidence committed>.
**Report focus:** <what the architect needs — e.g. claims vs. reality;
discovered capabilities that feed G<later>>.

---

[GUIDANCE: Recurring goal archetypes and the clauses that make them work:

- FIXTURE PIPELINE (module: fixtures): converter tool (raw evidence →
  language-neutral fixtures, e.g. JSONL + hex payloads), replay driver for
  the fake, sanitizer pass, at least one full-session replay test in CI.
  State the rationale: "a later port validates against the SAME fixtures."

- BEHAVIOR MATRIX (module: evidence): when the system has multiple modes,
  demand a filled matrix (mode × {auth, capability scope, timeouts, quirks,
  verdict for product use}) all [V], plus a recommendation with confidence
  level; name the stop-and-consult condition explicitly.

- PERFORMANCE: demand a benchmark table with concrete numbers; the report
  notes which product/UX decisions the numbers drive.

- TIMEBOXED SPIKE (module: evidence): "Timebox: ~3 focused iterations; a
  well-evidenced *no* is a fine outcome." Probe safely (read-only first;
  destructive probes only on a sacrificial <resource> with documented
  rollback). ALWAYS pair with: "**Fallback design (deliver regardless of
  outcome):** …" so the goal ships value on any verdict.

- SHOWCASE: consolidate UX (consistent verbs/routes, `--json` where useful,
  helpful errors), one end-to-end demo of the whole product workflow,
  README with narrated transcript, docs audit (<no untagged facts; [H]
  resolved or moved to OPEN-QUESTIONS;> AGENTS.md audit per §2.5). Manual
  acceptance: owner performs the full demo on a fresh environment without
  agent help.

- CHECKPOINT (module: multi-phase): write `plan/reports/PHASE1-SUMMARY.md`:
  verdict per unknown with confidence + evidence links; key matrices/
  recipes; performance envelope; API surface + porting notes; triaged open
  questions (blocking vs. nice-to-know); explicit list of **decisions the
  architect must make**. Manual acceptance: "the owner reads it in ≤ 20
  minutes and can start the Phase 2 planning conversation." End with:
  "**Phase 1 ends here — STOP. Do not begin Phase 2 goals; they are
  drafts.**"]

---

## 6. Open questions register (seed for plan/OPEN-QUESTIONS.md) *(module: evidence)*

| ID | Question | Owner goal |
|----|----------|-----------|
| Q1 | <question> | G<n> |
| Qn | <cross-cutting, e.g. "note <system> version in every result"> | all |

## 7. Report template (`plan/reports/TEMPLATE.md`)

```markdown
# G<n> — <title>
Agent: <id> · Date: <date> · Status: <DONE|AWAITING HUMAN|...> · PR: <link>
<System: <name>, <version> (from verification results)>  <- if system-facing

## Summary (≤ 10 lines)
## What was built / changed
## Findings                                    <- (module: evidence)
| Fact | Evidence | Source |
|------|----------|--------|
| ...  | [V]/[R]/[H] | evidence file+locator / link / reasoning |
## Manual acceptance                           <- executed (+result) / skipped by owner — outcome unverified / none declared
## Deviations from plan & surprises
## Open questions — resolved / newly raised    <- sync OPEN-QUESTIONS.md
## Decisions needed from the architect         <- "none" is valid, say it
## Implications for Phase 2                    <- (module: multi-phase), mandatory
## AGENTS.md changes                           <- added/removed entries, or "none"
## Test evidence (CI run, result links)
## Follow-ups (small items punted, with justification)
```

---

## 8. Phase 2 — DRAFT goals (NOT READY — do not implement) *(module: multi-phase)*

Placeholders so a fresh planning session can elaborate them with Phase 1
results. Each lists the Phase 1 inputs it consumes.

- **D0 — Stack confirmation & architecture ADR.** Re-decide <option A> vs.
  <option B> using PHASE1-SUMMARY (<deciding factors>). Define architecture,
  module split, persistence schema. *Inputs: G<last> everything.*
- **D1 — <Core port>.** Port <PortableCore> to the chosen stack; validate
  against the *same* fixture corpus; parity test list. *Inputs: G<showcase>
  API surface, G<fixtures> fixtures.*
- **D2 — <product feature>.** … *Inputs: G<n> <deliverable>.*

[GUIDANCE: One draft per §1.1 feature plus release engineering. Each: one
or two sentences + its Phase 1 inputs. Half-known design details are parked
inline as "(draft: <sketch> — to be finalized in planning)".]

**Resume instructions for the next planning session:** provide this
PLAN.md, `plan/<KNOWLEDGE-DOC>.md`, <`plan/OPEN-QUESTIONS.md`,> and
`plan/reports/PHASE1-SUMMARY.md` (plus individual G-reports on demand). The
session's job: resolve "decisions needed", confirm D0, then rewrite §8 into
fully specified goals in the G-format of §5.

---

## 9. Owner runbook pointers *(module: verification-loop)*

Full version lives in `plan/RUNBOOK.md` (written in G1). Standing items:

- Always note <system version / configuration> in verification results.
- <Evidence capture instructions: tool, filter, trimming, naming scheme
  `YYYYMMDD-G<goal>-<config>-<short-desc>.<ext>` into `plan/evidence/`>.
- <Keep a **sacrificial <resource unit>** for destructive experiments.>
- Budget: verification sessions are designed to be ≤ <30> min; push back in
  the PR if an agent requests more.
```

---

## AGENTS.md seed (created in G1)

[GUIDANCE: Instantiate and trim; target well under a page. This is the whole
point of AGENTS.md — an agent prompted only with "implement goal 2" gets
everything it needs to orient in one short read.]

```markdown
# <ProjectName> — agent brief

Work is organized as **goals in `PLAN.md`** (§5). To "implement goal N":
read that goal + §2 ground rules, work on branch `g<N>-<slug>`, deliver a
PR with green CI + a report per `plan/reports/TEMPLATE.md`, and update the
goal's status marker in the same PR. Where a manual check adds value, hand
<owner> short test instructions and ask for the outcome — always offering a
deliberate-skip option (PLAN.md §2.1)<; evidence beyond your reach goes
through verification requests>.

## Invariants

- Build: `<command>` · Test: `<command>` <(<non-obvious flag + why, e.g.
  "always Release — math-heavy code, Debug is 20× slower">)>
- <environment quirk worth stating>
- Never commit: <secrets, raw unsanitized evidence, …>

## Hard-won learnings

<!-- Bar for entry: project-specific, non-obvious, actionable, still true.
     Add when a goal taught you something the hard way; remove entries you
     find outdated — in the same PR. Most goals add nothing. -->
- <entry — one or two lines, with the "why"> (learned in G<n>)
```
