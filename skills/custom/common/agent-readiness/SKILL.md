---
name: agent-readiness
description: Review how well a repo works as a harness for AI agents — score it out of 10 with evidence, and name the few gaps worth fixing. Use when the user asks to rate, review or audit a repo's agent setup, agentic config or harness, or asks how ready a repo is for agents to work in.
---
# Agent Readiness

Find out how well this repo supports the agents that work in it, and say so with
evidence.

## What to look into

Look at this repo as the harness around an agent.
Give it credit only for what it provides.
What you already know from training doesn’t count, and neither does anything your own
app or the user’s private settings add.

Let these start your thinking, and follow wherever they lead.
They aren’t a checklist.

**1. What it tells an agent**

What does this repo explain that no agent could know from general experience: what the
project is for, where things live, which odd-looking choices were made on purpose?
Does that match the code?
Does it reach each agent the repo is set up for, or only one of them?

**2. How it shows a change is right**

Say something changes here.
What does the repo offer to get the project running and prove the change works?
When I use it, do I get a clear answer, or does the repo leave that to the agent’s
judgement?

**3. What it prevents**

Which mistakes would hurt this project most?
If I trace one through, where does the repo itself stop it, and where does it only ask
an agent not to?

**4. What tools it hands over**

Which commands, scripts and skills does this repo provide, and do they fit the work that
really happens here?
When I try one, does it still do what it says, or has the project moved on without it?

**5. What it loads, and when**

What does this repo put in front of an agent before any work starts, and what does it
hold back until needed?
Does that split suit the work done here?
Can the detail be found from the place it’s needed?

## Gathering evidence

Find out however you think best.
Understand what something does before you run it, leave the project and anything it
connects to as you found them, and ask when you’re unsure.

Agent tooling changes quickly, so check how today’s agents behave in their official docs
instead of relying on memory.

## Scoring

Give each question a score:

- **2:** you tested it, and it holds up.
- **1:** it is partial, or you could not test it.
- **0:** it is missing or misleading.

Judge by the size and risk of this repo.
Leave out a question that doesn’t apply, and score out of what remains.
“This already holds up” is a good answer; don’t look for problems to fill space.

## The report

Keep it short enough to read in a minute:

- **The score,** and one sentence on what it means for someone working here.
- **A table** with one row per question: the score, what you checked, and what happened.
- **Fix first:** the few gaps that would help most, in order.
- **Worth considering:** newer ideas the questions don’t cover, if any.
  Not scored.
- **Already decided:** choices the repo records as deliberate.
  They don’t cost points.

## After the report

Share what you found and talk it through.
Work on what the user agrees with, and leave the rest.

When the user turns something down, offer to note the decision and their reason in the
repo’s own docs, where the next agent will come across it.
Treat those choices as settled unless the reason no longer holds.
