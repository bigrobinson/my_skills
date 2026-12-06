---
name: operability-review
description: "Audit a spec, ticket set, git diff since a fixed point, or existing subsystem for runtime operability: liveness and restart-safety, essential vs. accidental complexity across trust perimeters, single source of truth, operator affordances and observability, and dirty-state contract test reality. Use before slicing a spec into tickets, alongside code-review before shipping, or when software passes tests yet trips in live use."
---

Two-axis operability audit of a **spec/ticket set**, a **git diff since a fixed point**, or an **existing subsystem**:

- **Architecture & Liveness**: does the design preserve **liveness** and **restart-safety** under timeouts, disconnects, and stale persisted state—without multiplying **accidental complexity** inside a single trust perimeter?
- **Operator Surface & Test Reality**: can a human operator diagnose what happened, reach the **affordance** that recovers it, and trust tests that verify **state-transition closure** and **contract parity**?

Both axes run as **parallel sub-agents** so backend justifications cannot mask operator-facing deadlocks, then this skill aggregates their reports side by side. Coding standards and Fowler code smells belong to `code-review`; static module depth belongs to `improve-codebase-architecture`.

## Process

### 1. Pin the audit target

Determine the mode from what the user supplied (ask if unclear):

- **Spec / Plan mode**: path(s) or tracker references to a spec, plan, or ticket set. Read them in full and locate the existing seams and contracts they touch.
- **Diff mode**: a git fixed point (commit SHA, branch, tag, `main`, `HEAD~5`). Confirm `git rev-parse <fixed-point>` resolves and `git diff <fixed-point>...HEAD` is non-empty before spawning sub-agents. Record commits via `git log <fixed-point>..HEAD --oneline`.
- **Subsystem mode**: one or more directories, modules, or cross-repo seams named by the user.

### 2. Gather cross-seam context

Identify the **coupled sides** of every affected seam so split-brain defects do not hide inside a single-repo diff:

- Locate `GLOSSARY.md` and any ADRs in the affected area so findings use project vocabulary and respect intentional decisions.
- List the paired surfaces touched or affected: UI/client state and views, wire schemas/interfaces, backend handlers and state machines, persisted tables/files, and tests. Include sibling-repo contract files as read-only reference when a seam spans repositories.

### 3. Rubric for the two axes

Paste each axis's full rubric verbatim into its sub-agent prompt (sub-agents have no other access to it).

Two rules govern every finding:

- **Respect ADRs.** Where an ADR deliberately mandates friction or a safety gate, never blindly advise removing it. Either focus on preserving **liveness** and clear **affordances** around the gate, or flag an explicit ADR conflict (*"contradicts ADR-X, worth reopening because…"*).
- **Classify severity.** Mark each finding **Blocker** (deadlock or absorbing state, unreachable recovery affordance, split-brain contract mismatch, wedged persisted state, or blinded crash diagnostics) or **Friction** (judgement call: unclear error copy, accidental internal complexity, compensating workaround, or greenfield-only test gap).

#### Axis 1 — Architecture & Liveness

Account for **every** new or modified error path, timeout, lock, state transition, persisted record, and internal hop:

- **Safety vs. liveness & restart-safety** _(Lamport; Candea & Fox)_: every error, timeout, lock, quarantine (`unknown`, `stale`, `uncertain`), or terminal state must have an explicit, reachable **escape hatch** back to normal progress. Flag **deadlocks**, **absorbing states**, and **wedged / stale persisted state** (prior `ended`, `failed`, or `withdrawn` rows or cached flags that keep blocking fresh operations across retries or restarts).
- **Essential vs. accidental complexity across trust perimeters** _(Brooks; Saltzer et al.)_: enforce strict authentication, replay protection, and confirmation at real external or physical-safety **trust perimeters** (untrusted input, secret storage, irreversible external or physical side effects). Inside a single trust perimeter, apply the `codebase-design` **deletion test**: flag **misplaced trust perimeters** (redundant signing, replay ledgers, repeated identity round-trips between co-owned internal modules), **competing state machines** for one user concept, **tight hot-path timeouts or write locks** that manufacture false `unknown` states under load, and **stacked compensating workarounds** that patch symptoms of an earlier layer instead of fixing the root cause.
- **Single source of truth** _(SSOT; distributed systems)_: keep one authoritative owner for every gating invariant, wire field, and entity lifecycle. Flag **split-brain** guards (client re-implementing a server rule with different conditions), **contract drift** (consumer filtering or branching on a field the producer omits or leaves `null`), and **uncoordinated stores** tracking the same lifecycle across separate databases or in-memory maps.

#### Axis 2 — Operator Surface & Test Reality

Account for **every** user-visible string, status/error notice, control visibility condition, diagnostic sink, and negative test:

- **Recognize, diagnose, and recover & observability** _(Nielsen #9; Norman; Leveson)_: every user-facing status, mode indicator, or failure must state what happened and the concrete next step in plain operator language, preventing **mode confusion**. Flag **dev-speak** (`snake_case` tokens, internal enum names, raw UUIDs or hashes, implementation jargon), **erased errors** (generic "Request rejected" with no actionable cause), and **blinded observability** (sending child-process `stderr` to `/dev/null` or discarding root-cause detail before server logging).
- **User control and freedom & real affordances** _(Nielsen #3; Norman)_: every recovery action stated in copy or implied by a blocked state must have a clear **signifier** and a visible, enabled **affordance** in that exact UI/CLI state. Flag **missing signifiers / unreachable affordances** (copy naming controls that do not exist), **buried controls** (required confirmation, cancel, or recovery controls hidden inside closed dialogs or collapsed sections), and **vanishing surfaces** (failed prompts or errors yanked out of the active view or silently stripped of controls without explanation).
- **Contract parity & state-transition closure** _(Fowler ContractTest; Meszaros)_: tests must verify real-world survivability, not only greenfield happy paths and isolated locks. Flag **unclosed state-transition tests** (negative, block, or timeout tests without a paired recovery test proving the operator can clear the state and finish), **greenfield-only fixtures** (stateful flows never exercised against **dirty-state fixtures** such as stale persisted rows, prior failures, or reconnects), **mock drift** (hand-authored test doubles supplying fields or shapes the real producer does not emit), and **visibility-blind UI tests** (asserting DOM text presence without verifying visible, clickable affordances across layout changes).

### 4. Spawn both sub-agents in parallel

Launch both sub-agents together in the foreground with the pinned target, the cross-seam context from step 2, and that axis's full rubric from step 3.

- **Architecture & Liveness brief**: "Audit the target against every rule in the Architecture & Liveness rubric. Account for every error/timeout/lock transition, persisted record, trust perimeter, and cross-seam contract. Label each finding **Blocker** or **Friction**, cite exact `file:line` or spec section, state how a live user hits it, and give the concrete simplification or recovery fix. Under 450 words."
- **Operator Surface & Test Reality brief**: "Audit the target against every rule in the Operator Surface & Test Reality rubric. Account for every user-facing string, control visibility condition, diagnostic sink, and negative test. In Spec mode, verify whether recovery stories, explicit affordances, plain error semantics, and dirty-state/recovery test criteria are specified. Label each finding **Blocker** or **Friction**, cite exact `file:line` or spec section, and give the concrete fix. Under 450 words."

### 5. Aggregate

Present both reports verbatim or lightly cleaned under `## Architecture & Liveness` and `## Operator Surface & Test Reality`. Do **not** merge or rerank findings across axes.

End with a two-line summary:

- Counts of **Blockers** and **Friction** items per axis.
- The single worst **Blocker** within each axis (if any), and the verdict: `Pass`, `Pass with friction`, or `Hold — fix blockers first`.
