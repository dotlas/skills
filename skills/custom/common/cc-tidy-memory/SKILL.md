---
name: cc-tidy-memory
description: On Claude Code, clean up the private memory Claude keeps for the current repo — delete stale notes, move project knowledge into the repo's shared docs and personal preferences into the global CLAUDE.md, and shorten the rest. Use when the user asks to tidy, audit, prune, compact or spring-clean memory, or wants what Claude learned shared with other agents or developers.
---
# Tidy Memory

Claude’s memory is visible to one person’s Claude and nobody else.
Move what others need into the repo, delete what is stale, and leave only what is
personal to the user.

This skill is for Claude Code.
If you are another agent, say so and stop.

Read [destinations.md](./destinations.md) before you sort or write anything.

## Steps

1. **Find the memory folder.** Use the path your instructions give for this session.
   If there is none, tell the user that auto memory is off and stop.
   If the names under `~/.claude/projects/` suggest that the same repo has other folders
   (it was moved or cloned), ask whether to include them.
   Never open another project’s memory.
2. **Read every note in full,** plus the index.
   Treat a note that covers several subjects as several notes.
   Check each claim against the code, docs and git.
   Change nothing yet.
3. **Back up** the folder to a new archive beside it, with the date and time in the
   name. Never overwrite an older archive: it may be the only copy of notes that an
   earlier run deleted.
   List the archive to confirm it.
   Leave out any file that holds a secret.
4. **Sort** each note with the triage below.
5. **Delete the clear cases.** Keep their names and reasons for the next step.
6. **Show the user one message:** what you deleted and why, by name, then one table for
   everything else. Then wait for the reply.
7. **Apply the reply.** Re-read each file just before you change it, because other
   sessions may be writing too.
   Write to the repo and global files first, confirm that the text is there, then remove
   the note. Rebuild the index and fix links to notes that no longer exist.
8. **Report** the number of notes and total size before and after, why each remaining
   note is still there, the uncommitted repo files, and the command that restores the
   backup.

## Triage

Ask these in order and stop at the first yes.

| # | Question | Where it goes |
| --- | --- | --- |
| 1 | Is it a secret, personal data, client-confidential, or an opinion of someone? | Never the repo. Memory, or delete |
| 2 | Is it an open to-do? | The user’s tracker, or memory. The user chooses |
| 3 | Is it wrong, finished, or already written down? | Delete |
| 4 | Is it lasting, and would another agent or developer go wrong without it? | Repo docs |
| 5 | Is it a personal preference that holds in every repo? | Global `CLAUDE.md` |
| 6 | Anything else | Memory, shortened |

- **Project or personal?** Personal covers workflow, tools, review habits, level of
  detail and taste. Git, testing and stack rules usually belong to the project.
  If you can’t tell, ask.
- **Can’t check a claim?** Ask.
  Never delete on a guess.
- **Secrets:** say which note holds one, never the value.
  Ask before you delete it.
  Tell the user to change the secret, because reading the note also put it in this
  session’s transcript, and say that the backup leaves it out.
- **Marked “Keep private”:** the user already declined to share it.
  Skip questions 4 and 5.

## What counts as a clear deletion

All of these must be true.
Otherwise the note goes in the table.

- The backup exists and includes the note.
- Every claim in it is covered by committed docs that agents load, or the code or git
  confirms that the work is finished or gone.
- It holds no open to-do and no reason for a decision that is recorded nowhere else.
- It is not a preference.
- The evidence agrees.
  A commit message or a note that says “done” is not enough if the code shows no sign of
  it.

## The table

Group rows by destination.
Describe each note in plain words, so the user can decide without opening it.

| ID | Note | What it says | Goes to | Why |
| --- | --- | --- | --- | --- |
| R1 | Upload failures | Check the storage permissions first | Repo: `docs/operations.md` | Any developer would hit this |
| G1 | Short answers | Lead with the result | Global | True in every repo |
| K1 | Launch freeze | Don’t deploy until the user has tested it | Memory | Only matters until launch |
| ?1 | Commit to main | Skip feature branches | You decide | Your habit, or the team’s rule? |

For repo and global rows, include the exact line that you would add.
Accept replies in shorthand, such as “all good, but keep R1 private, and ?1 is a team
rule”. If a reply skips a row or leaves it unanswered, leave that note exactly as it is
and say so. Skipping is not declining: add the “Keep private” line only when the user
says no or asks to keep it private.
