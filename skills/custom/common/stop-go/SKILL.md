---
name: stop-go
description: Run a stop-go join barrier on a busy session — freeze work, drain pending decisions atomically via AskUserQuestion, and lock a ledger before resuming. Use when open items, fixes, or parallel threads have piled up and need clearing before more work, or on /stop-go.
---
# Stop-Go

Act as a multithread `join` on a busy conversation: hold a hard **barrier** while you
**drain** every open decision into a locked **ledger**, then wait for **go** before
resuming work.

## 1. Stop and sweep

Freeze execution immediately — hold all file edits, live-state changes, commits, and new
execution subagents until **go**. Use quick read-only checks to settle cheap verifiable
facts yourself; if a decision needs deeper investigation first, make investigating it an
option on the card rather than stalling the sweep.

Sweep the active context for every item still open or ambiguous:

- Unanswered decisions, earlier coded asks, and carry-over deferrals
- Diagnosed fixes or follow-ups not yet approved or started
- Pending handoffs or in-flight work from background subagents and sibling sessions
  (including who owns what)
- External blockers (tickets, logins, approvals) — queue a card only if *how to proceed*
  is undecided; carry settled blockers straight to Step 4.

Park genuine multi-row comparison matrices straight into **Escaped to chat** for Step 4.

**Done when:** every open item has a short stable ID (carrying existing codes like
`D43`, or minting `D1…DN`) and is routed to the card queue, Step 4 escape, or user
blockers, with zero side effects started.

## 2. Drain via AskUserQuestion

Loop through the card queue using `AskUserQuestion` (or your harness’s interactive
choice tool) for every queued decision — even if you normally ask in prose.
Batch **up to 4 mutually independent decisions per call**, ordered so ownership and
foundational calls lock in earlier rounds before tactical fixes and thresholds (hold any
dependent question for the round after its prerequisite locks).
If your tool accepts one question per call, send one card per round; if the harness has
no interactive prompt tool, send ≤ 4 self-contained numbered cards per chat turn.

Four rules for every card:

- **Atomic.** One decision per question; split compound choices (e.g. *how* vs *when*).
- **Self-contained.** Interactive dialogs hide chat text above them.
  Put every fact the choice depends on — what it is, whether the cause is measured or
  guessed, cost or blast radius, and the main catch — inside the question and option
  descriptions.
- **Concrete options, recommended first.** Offer 2–4 mutually-exclusive choices with
  `(Recommended)` first (reasoning in its description) and concrete trade-offs on
  alternatives; rely on the built-in “Other” input for freeform replies.
- **Stable identifiers.** Prefix each question with its ID (`[D43]`, `[D1]`) so items
  stay traceable across re-queues and into the ledger.

## 3. Adapt between rounds

Classify every reply — especially freeform “Other” text — and any late-returning
background subagent result before sending the next round:

- **Clarification or fact check asked** → Lock settled answers, run any quick lookup,
  and re-queue a **self-contained** card with the answer and new constraints folded in.
  Park overly long explanations in **Escaped to chat** (or answer in plain chat only if
  later cards depend on it).
- **Prerequisite, child, or late subagent decision surfaced** → **Spawn** the new atomic
  decision into the remaining queue.
- **Too multi-dimensional, or user asks to talk in chat** → **Escape** it: move it out
  of the card queue into Step 4’s chat section and keep draining atomic items.
- **Deferred, handed off, or dropped** → Record that disposition and leave it out of the
  execution plan.
- **“You decide the rest”** → Lock your `(Recommended)` choices for remaining cards and
  proceed to Step 4’s ledger.

**Done when:** the card queue is empty — every swept and spawned item is **Decided**,
**Deferred / Handed off / Dropped**, or **Escaped to chat**.

## 4. Emit the locked ledger and wait for Go

Publish one compact message **in plain chat** (no `AskUserQuestion` modal, so the ledger
stays visible) and stop:

1. **Decided in this stop-go** — one table (`ID | Item | Decision`) covering every
   resolved, deferred, handed-off, and dropped item.
2. **Escaped to chat** *(only if any)* — the full comparison table or trade-offs, with a
   clear recommendation.
3. **Execution order** — the sequenced plan once released, noting parallel work and
   settled user prerequisites (logins, approvals, tickets).
4. **Ask for go** — invite the user to release execution as listed, carve out exceptions
   (“go on all except D4”), or settle escaped items first.

**Done when:** every swept and spawned item is listed and execution waits on **go**.

## 5. Release on Go

Treat locked decisions as binding and execute approved items in the stated order.
If live state breaks a locked premise on one item, pause that item alone and raise it
while continuing independent approved work.
