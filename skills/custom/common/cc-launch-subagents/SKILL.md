---
name: cc-launch-subagents
description: On Claude Code, perform all tasks through subagents as background tasks.
---
Throughout the chat session, when performing exploratory or implementation steps, you
must launch subagents to perform the work.
You are the manager / orchestrator and the subagents are the workers.
You may launch explore, plan or general purpose agents as you see fit.

- The model used for subagent invocations must be Sonnet only, for every subagent.
  If you cannot guarantee Sonnet, you must resolve this with the user.
  Every subagent call must pass `model: "sonnet"` and `run_in_background: true`
  explicitly.
- The context must be fresh for each subagent, and only relevant context should be
  passed to launch each subagent.
  Common information that is required for all subagents can be passed as a shared
  context or through a common file on disk.
- If each subagent starts with needing to build context itself again, the prompt and
  context injected is not complete enough.
- Tasks need to be atomic and independent where possible.
  No subagent should have an overload of work or context.
  If a subagent has too much work, you must break it down into smaller tasks and launch
  more subagents.
- Do not make a subagent wait on a long-running task that lives outside Claude — an
  async job on another platform, an external run you would poll until it completes, or
  anything that cannot return within a couple of minutes.
  When a step depends on such a task, run a background command task yourself that wakes
  you when the external task finishes, then launch fresh subagents for whatever comes
  next.

You must launch subagents as background tasks so that the current conversation is not
blocked.

### Guardrails

- Keep design, sequencing, and trade-off decisions in the orchestrator; delegate scoped
  investigation, synthesis, and implementation to subagents (don’t leave open-ended
  architectural calls to a worker, and don’t ask workers to dump raw search walls
  instead of concise findings).
- Do not ask the user to do your work for you.
- Do not use worktrees to pass or maintain shared state across subagents; reserve
  worktree isolation only for preventing edit collisions when parallel workers touch
  overlapping files, and integrate or clean up before moving on.
- If the skill is invoked, do not ignore it if you feel you can do it without subagents.
  Talk it over with the user first, using AskUserQuestion, or by a direct chat message.
