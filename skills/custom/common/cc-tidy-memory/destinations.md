# Where each note goes

## Repo docs

**Pick a file that every agent the repo supports will read.** Look at which entry files
exist, then follow what they load or link to.
Defaults at the time of writing; check the agent’s own docs if something looks off:

| Agent | Reads |
| --- | --- |
| Claude Code | `CLAUDE.md` and `.claude/rules/`. Reads `AGENTS.md` only if there is no `CLAUDE.md`, or if `CLAUDE.md` imports it |
| Codex | `AGENTS.md`. Cuts off the combined text at 32 KiB |
| Gemini CLI | `GEMINI.md` |
| Antigravity | `GEMINI.md`, `AGENTS.md` and `.agents/rules/` |

**Then write as little as possible:**

- Follow the repo’s own rules for its docs: size limits, indexes, mirrored files,
  checks.
- Prefer a doc that loads only when it is needed over one that loads in every session.
- Add a line or two where the subject already lives.
  Do not reword what is there.
- Check the fact against the code again just before you write it.
- Leave the change uncommitted and show the diff.
  Commit only when the user asks.

**Ask first when:**

- The repo has no agent docs, or the user does not own it.
  Until they answer, the note stays in memory.
  Do not create `CLAUDE.local.md` instead: by default it stops Claude from reading
  `AGENTS.md`.
- The repo is public, or others outside the team can read it, and the note names people,
  clients or internal systems.
- The rule is temporary, but another agent could do damage by not knowing it (“don’t
  deploy until I have tested it”). Offer a line in the repo docs that says when it was
  written.

## Global `CLAUDE.md`

`~/.claude/CLAUDE.md` loads in every session in every repo, and only Claude reads it.

- Add only preferences that the user confirms are true everywhere.
  One line each, with the exact wording approved first.
- Read the whole file first.
  Skip what it already says.
  If a note contradicts it, ask: the difference may be deliberate for this repo.
- Aim to keep the file under 200 lines.

If the file has no rule about saving memory, offer this section once.
It slows the build-up between runs:

```markdown
# Memory

- Before you save a lesson, decide who it belongs to: the project or me. When
  unsure, ask me.
- Project (any fact, rule or gotcha another developer or agent needs): propose
  the exact line for the repo's docs instead of saving it privately.
- Me (workflow, tools, review habits, taste): if it applies to every repo,
  propose a line for this file. If it applies only here, save it to private
  memory.
- Private memory can also hold short-lived context, and details that should not
  be in the repo. Never save secrets.
- Keep memory index lines under 150 characters: topic and hook, no status.
```

## Memory

- One subject per note: the fact or rule, why it matters, and how to apply it.
  Keep the existing frontmatter format.
- Leave out commit hashes, build status, file lists, and words like “uncommitted”.
  They go stale first.
- Do not add an expiry date or a “delete when” line.
  The next run checks whether the note is still true.
- When the user declines to share a note, add the line
  `Keep private (<today’s date>): the user declined to move this.` The date records when
  they said so.
- Index: one line per note, under 150 characters, topic and hook.
  Put standing rules first.
  Claude loads only the first 200 lines or 25 KB, whichever comes first.
