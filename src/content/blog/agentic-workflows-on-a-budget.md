---
title: "Agentic Workflows on a Budget: What I’m Trying to Optimize"
description: "Notes on planning, context, delegation, and verification under usage limits—and a few questions I’m still working through."
publishedAt: 2026-12-07
lang: en
tags: [AI Agents, Workflow Optimization]
category: Architecture
---

![Cover: Agentic workflows on a budget, from task brief to verified delivery.](./agentic-workflows-images/cover.png)

I’ve been experimenting with ways to use agents for end-to-end work without relying on a virtually unlimited usage allowance. That changes what I pay attention to. Beyond whether the system can do the task, I want to know what it took to get a usable result: how much context it loaded, how many calls it made, what coordination it needed, and when I had to step in.

By **entry-level plans**, I mean subscriptions with smaller usage allowances. That’s distinct from the execution plan for a task, although planning the work is an important part of the story.

I’m not writing as an expert on harnesses. This is a practitioner’s perspective: what I’m trying to optimize, which choices seem worth testing, and what I still don’t know. I’d like others to challenge these ideas and compare them with their own experience.

## Optimize the workflow, not the call

I use *harness* to mean the structure around the model that manages execution: context, tools, state, procedures, permissions, and verification.

A cheap call can be part of an expensive workflow. An agent might look up information it already has, pursue the wrong hypothesis, repeat an action, or produce work that someone has to correct. Spending more on one step might make later work cheaper, but that’s a hypothesis, not a rule.

I try to keep four measures separate: **quality**, **time to a usable result**, **observable usage**, and **human intervention**. On entry-level plans, tokens and calls don’t necessarily map cleanly to the allowance. Limits may apply over different time windows, and the rules are not always visible. When the measurement is partial, the conclusion should be too.

## The task brief is already a cost decision

A short prompt isn’t necessarily cheap. If the goal, scope, or acceptance criteria are ambiguous, the agent may spend part of the run figuring out what it was supposed to do.

I think of the task brief as a **minimal execution contract**. Here’s an illustrative example:

    Goal: Investigate likely causes of an integration failure.
    Scope: Investigate only; do not modify any systems.
    Sources: The report, available logs, and relevant code.
    Deliverable: Prioritized hypotheses, evidence, and gaps.
    Acceptance: Link each hypothesis to evidence; state uncertainty.
    Stop: An essential source is inaccessible or action is out of scope.

![The task brief defines the goal, scope, sources, acceptance criteria, and when to stop. The output includes evidence and uncertainty.](./agentic-workflows-images/task-brief.png)

The brief doesn’t need to anticipate every action. For larger tasks, an initial plan can capture dependencies and checkpoints, then change as evidence comes in. Planning itself consumes capacity; a small task doesn’t need a planning phase more expensive than the work it is meant to guide.

## Select context before compressing it

I separate stable instructions, reusable procedures, and the current task state. Combining all three in an ever-growing conversation makes it harder to see what matters and to resume the work later.

I prefer keeping sources available and retrieving details as needed. A checkpoint can record the current objective, what was tried, what was observed, and the next step. It should also preserve references to the underlying evidence. A summary can omit the condition that explains a failure or make a hypothesis sound like a finding. When a decision depends on the detail, the summary should help me get back to the source, not replace it.

The question isn’t just how to send less context. It’s **what can I leave out without creating more work later?**

## Delegation has to earn its coordination cost

Subagents make it possible to split work, but that adds briefing and integration on top of execution. Delegation looks most promising when the pieces are independent, have clear boundaries, and return results that can be checked. If each worker needs almost the entire context or has to wait for another, the case is weaker.

Parallelism can reduce elapsed time while increasing total usage. On a limited plan, it can also concentrate consumption in a short window. I want to compare a workflow with and without a particular split against the same acceptance criteria, rather than treat the number of available roles as evidence of value.

Routing is another choice: a mechanical step, an ambiguous investigation, and a review don’t necessarily need the same capacity. And if two agents agree, that agreement isn’t proof. The deliverable still needs evidence outside their conversation.

## What actually needs to go through the model?

I use *skill* to mean a way of making reusable instructions and resources available to an agent. A **playbook** describes how to approach a class of situations, including decisions and alternatives. A **runbook** describes a known procedure with prerequisites, checks, and failure handling. A skill can expose either, but it doesn’t have to load every procedure into every task.

The optimization is in separating **instruction, judgment, and operation**. A stable mechanical sequence can often live in code. The procedure can explain when to use it, how to verify it, and when to stop. A command-line interface that prepares an environment and reports its status is one example: making it discoverable may be enough without writing another skill. Connectors deserve the same scrutiny: a well-defined capability with appropriate permissions is more useful than a larger catalog for its own sake.

## Compare against a baseline

One fast run isn’t enough to tell whether a change helped. I’d start with comparable tasks and decide what counts as acceptable before running them. Then I’d change one part of the workflow when practical, and record failures as well as successful deliveries.

![Establish a baseline, change one variable, observe the workflow, and decide what to keep. Measure quality, time, usage, and intervention.](./agentic-workflows-images/evaluation.png)

I’d look for repeated searches, retries that made no progress, dependencies that delayed the work, and human corrections that never appeared in the usage count. Task difficulty, source availability, and environment state can also explain a difference. Maintenance matters too: a configuration that takes constant supervision or is hard to update may not be worth keeping even if one run went well.

I don’t have a controlled productivity or ROI estimate to report. These are criteria I want to use to evaluate experiments, not results I can generalize.

## What I wouldn’t cut to look more efficient

Verification costs something. Doing less of it can make a run finish sooner without improving the deliverable. Keep the acceptance criteria fixed: “looks done” is not the same as “was verified.”

Permissions are another boundary. Reading doesn’t authorize publishing; preparing a change doesn’t authorize deploying it. Instructions found in documents or tool outputs are data, not permission to act. A natural-language rule is not a substitute for an execution control.

## Where I’d start

I’d pick one recurring, bounded task with accessible sources and a clear way to accept or reject the result. Then I’d look for friction: where the agent guessed at scope, which information was missing, what it had to read again, and when I stepped in. The next experiment might be a clearer brief, a better source, a discoverable procedure, or a deterministic operation. It doesn’t need to be all of them.

I’d like to hear from others who are experimenting: **What tells you a workflow actually got better?** When has more planning prevented rework, and when has it just added cost? How do you decide whether to delegate? What did you only realize you’d lost after compressing the context?

### A note on where to spend more capacity

For ambiguous tasks, it’s worth testing whether concentrating more capacity in planning or orchestration decisions avoids downstream rework. That doesn’t mean using a frontier model for every run or handing it operations that could be deterministic. It’s a configuration hypothesis: the extra investment has to pay off in delivery quality, total usage, or the amount of intervention required.

### Further reading

- [The distinction between workflows and agents](https://www.anthropic.com/research/building-effective-agents)
- [One approach to continuity across sessions](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
