---
name: look-into-it
description: >
  Investigate any issue brought to you — a bug report, a "why is X happening", a fix
  request — trace it through the codebase (or whatever materials hold the answer), resolve
  open questions with the operator, then either lay out the root cause and 2–3 solution
  options (default: advise) or implement the fix (--fix). If the issue arrived over a chat
  channel (Slack, or another IM exposed through an MCP), stay silent and report inline by
  default (silent) or post throttled milestone updates back to the thread (--post), and
  mark progress with status reactions. Reporting (silent/post) and resolution (advise/fix)
  are independent modes chosen at launch. Use when a thread or the operator hands you an
  issue to look into.
---
# I’ll Look Into It

Take an issue, investigate it end to end, and — depending on mode — fix it or lay out
the options, while keeping whoever reported it as informed as you choose.
This is an **attended** skill: the operator is at the terminal to answer questions as
you go.

The investigation is the same in every mode.
Two independent choices sit on top of it: **how it reports** (the channel layer) and
**how it resolves** (fix vs advise).
Both are settled at the start.

## Modes

Two orthogonal axes — pick one from each.
Both default to the read-only, non-posting option so nothing goes to a channel or edits
code without explicit opt-in.

**Reporting — how the thread hears from you:**
- `silent` *(default)* — investigate with the thread as context but **post nothing** to
  it (no messages; status reactions are still added unless you also pass `--no-react`,
  which `--no-ack` still means).
  Surface every milestone inline to the operator instead.
- `post` *(opt-in via `--post`)* — post throttled milestones back to the thread, per
  Updates.
- With no channel at all, reporting is inherently inline — see investigation-only below.

**Resolution — what you do once the root cause is settled:**
- `advise` *(default)* — stop after the investigation: **do not implement.** Present the
  problem/root cause and propose **2–3 distinct solutions** with tradeoffs and a
  recommendation, then hand back to the operator.
  See Advise below.
- `fix` *(opt-in via `--fix`)* — write the fix plan, implement it, verify, report
  resolution.

## Start

Launch (append mode flags in any combination; `--silent` and `--advise` are accepted as
explicit aliases for the defaults):
- **With a channel** — the issue is in a Slack (or other IM) thread:
  `/look-into-it <thread permalink> [--post] [--fix]` (in `--post` mode, wrap with
  `/loop 5m /look-into-it <thread permalink> --post [--fix]` for throttled milestone
  ticks).
- **Without** — the issue is handed to you directly:
  `/look-into-it <what to look into> [--fix]`.

If no mode flags are given, ask the operator which reporting and resolution modes they
want (`AskUserQuestion`) when the launch context is ambiguous; default to
`silent`/`advise` whenever flags are omitted or they decline to choose.

At the start, detect the channel and bind reporting to it:
- A thread permalink names the channel explicitly — read that thread first.
- With no permalink, check whether a communication MCP (Slack, Teams, or similar) is
  connected and a relevant thread is identifiable.
- If no channel is available, run **investigation-only**: do the full investigation,
  surface milestones inline to the operator, and skip the update loop.
  (`silent` is the same shape with a channel present but muted.)

Slack is the reference channel — use the `slack` skill if installed, or follow the
inline digest, compose, and reaction rules below; another IM routes the same milestones
through whatever MCP is available.

Anti-spam (in `post` mode) comes from the milestone whitelist, not the interval — most
ticks send nothing.

## The investigation

Flow: **Digest → Understand → Grill → Plan → Implement.** Understand and Grill cycle
back as needed; the fix plan is written only once the investigation is settled.

### 1. Digest

If there’s a thread, read it once (`slack_read_thread`, or the channel’s equivalent) and
digest it (using the `slack` skill if installed) — what is asked, where it stands, and
the identifiers (file/table names, error strings, source, country, ids).
Then **ack** with the 🕵️ status reaction (see Reactions) — a silent “being looked into”
signal, no posted message.
In investigation-only mode, digest the issue as the operator stated it.

### 2. Understand — establish scope, then trace

**Establish the context scope first.** The answer usually lives in what’s already in
front of you — the codebase, docs, or files in the current working scope.
Start there; a monorepo you’re already inside likely holds both the issue and its fix.

Find the material that grounds the investigation — where things live, the local
conventions, and anything you can reuse rather than reinvent.
Note the conventional plans location within it for step 4. *In a codebase:*
agent-context and conventions (`.agents/` / `.agent/` / `.cursor/` dirs, instruction or
manifest files, `docs/`, `CONTRIBUTING`, the nearest READMEs), plus any skills, standing
instructions, or memory (`CLAUDE.md`, a `memory/` dir) you can lean on.
*In other work:* the equivalent source material — prior filings and precedent, existing
designs and assets, records and ledgers, whatever the domain keeps.
Don’t assume a layout — discover what’s actually here.

If the relevant context isn’t in the current scope and you can’t locate it, ask the
operator (`AskUserQuestion`) to point you to it — the directory, the files, where the
material lives — rather than guessing.

**Then trace the origin.** Locate where the issue comes from: which files, directories,
and scopes are in play, and what the fix would touch.
Read and search freely.
But **do not be eager with experiments** — any trial-and-error that runs code,
reproduces the issue, or has side effects must be proposed to the operator and vetted
(Grill) before you run it; favor static reading and reasoning first.
**No plan yet** — this step only builds understanding.

- If the candidate material is too large, the source doesn’t localize the issue, or you
  need business context to judge correct behavior → **Grill** (step 3), then return
  here. Understand ↔ Grill cycle until the origin and intended behavior are clear.

### 3. Grill

Resolve what the code can’t tell you: business context and scope (during Understand),
**and how the operator wants to approach the problem and shape the fix** (going into
Plan). Ask with `AskUserQuestion` — one question at a time, each with a recommended
answer; explore the code instead of asking when the code can answer it.
Questions go to the operator at the terminal — **never to the channel**. Fold answers
back into Understand or carry the chosen approach into Plan, and continue.

Exception: post a **blocked-needs-thread** update to the channel only when a participant
alone can unblock you (e.g. a product decision from whoever raised it).

### 4. Plan

> **`advise` mode stops the investigation here** — jump to Advise below instead of
> writing a fix plan.

Only after the investigation is settled and the operator’s chosen approach is grilled
out: write the **fix-implementation plan** to the conventional plans location within the
current scope (the one noted while establishing scope; if the scope has no such
convention, a sensible location within it), named `diagnostic-<slug>.md` (slug from the
issue topic). Follow the approach agreed in Grill.
The plan covers the fix — the files to change, the exact changes, and how to verify.

### 5. Implement

React 🏗️, then execute the plan: make the fix.
Verify it against the problem as reported.
Once the fix is in and verified complete, delete the plan file written in step 4 — it
has served its purpose and should not linger.
Then react ✅ and post the **resolution** milestone.

## Advise (resolution mode `advise`)

When resolution is `advise`, you investigate exactly as above but **never modify code**.
After Understand concludes (Grill only for business/scope context — do *not* grill out a
single chosen approach; the point is to surface options), present to the operator:

1. **The problem** — the root cause in plain terms, grounded in the specific
   files/lines, and why it produces the reported symptom.
2. **2–3 distinct solutions** — genuinely different approaches, not variations.
   For each: what it changes, the tradeoffs (effort, risk, blast radius), and what it
   leaves unaddressed.
3. **A recommendation** — which you’d pick and why, stated plainly.

Present this inline to the operator.
Write no plan file and touch no code.
If the operator then picks an approach and asks you to proceed, continue into Plan →
Implement for that approach (effectively switching to `fix`).

The channel milestone for `advise` is **root cause settled** carrying the recommended
direction (one line, `post` mode only) — never post the full options dump or any code to
the thread. There is no `resolution` milestone unless the operator later has you
implement.

## Reactions

Status reactions mark where the issue stands, on the thread itself.
Pass the `Name` column value to `slack_add_reaction` (skip skin-tone variants).
Set each stage the moment its point is reached — not on a loop tick:

| When | Stage | Name |
| --- | --- | --- |
| Digest done (ack) | 🕵️ | `sleuth_or_spy` |
| Root cause settled (Understand concludes) | 💡 | `bulb` |
| Implementation starts (`fix`) | 🏗️ | `building_construction` |
| A verification run is underway after the fix (`fix`) | ♻️ | `recycle` |
| Fix implemented and verified (`fix`) | ✅ | `white_check_mark` |
| The operator decides not to fix now, or the issue clears on its own | ⏩ | `fast_forward` |
| The issue turns out to share its cause with another thread | 👬 beside that thread’s stage | `two_men_holding_hands` |

- **Where:** only on the message that raised the issue.
  If you were given several permalinks, that is the one reporting the issue — usually
  the first; ask the operator if it isn’t clear.
- **Swap, don’t stack:** the message shows one stage — remove the previous one as you
  add the next (or ask the operator to, when you can only add).
  In `advise` mode it stays at 💡 unless the operator later has you implement.
  ⏩ replaces whatever stage the issue is shelved at.
- **Modes:** reactions apply in `post` and `silent` alike — in `silent` they are the
  thread’s only signal.
  `--no-react` (or `--no-ack`) skips them all.
  Investigation-only has no thread, so no reactions.
- Re-adding a reaction is harmless, so reactions need no dedupe tracking.

## Updates

**`post` mode.** Run under a 5-minute loop whose only job is to decide, each tick,
whether a whitelisted milestone needs to go to the thread — and send it if so.
The work happens regardless of the loop; the loop is just the recurring “does the thread
need to know anything yet?”
check.

- **Default per tick is silence.** Most ticks send nothing.
  Never post progress filler ("still investigating").
- **Whitelist only:** (1) **blocked-needs-thread**, (2) **root cause settled** (one
  line, after Understand concludes), (3) **resolution** (fix implemented and verified —
  `fix` mode only). Status reactions (see Reactions) are not posts and are never
  throttled by the loop.
- **Compose** concisely (using the `slack` skill if installed): lead with the takeaway,
  facts only, short, no jargon, no filler emojis.
- **Dedupe:** track what you have already posted (a small note keyed by thread ts under
  `${TMPDIR:-/tmp}`) and never repeat a milestone.
  End the loop once the resolution is posted (or, in `advise` mode, once **root cause
  settled** is posted).

**`silent` mode.** The loop, if launched, posts nothing — no messages of any milestone
(status reactions are still added, per Reactions).
Surface every milestone inline to the operator instead, exactly as investigation-only
does. Prefer launching without the loop.

**Investigation-only mode** (no channel).
No loop.
Surface the same substance inline to the operator as it occurs — root cause when
Understand concludes, resolution when the fix is verified (or the options when
`advise`). Reactions and `blocked-needs-thread` are channel concepts and don’t apply:
the operator is already present and answering, so there’s nothing to throttle.
