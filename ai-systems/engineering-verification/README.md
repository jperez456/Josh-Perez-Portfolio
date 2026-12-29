# How I check AI-assisted work

I want to know whether the system can recognize incomplete work. A convincing answer can hide a failed subtask, a missing review or a device that never acted. I ask coding agents to test those failure paths as well as successful ones.

## One failure, two different outcomes

In a controlled example, two workers received parts of the same request. One returned a result. The other raised an error. The runner retained the useful output and gave the job a **partial** status.

A second check looked at how the software interprets a tool response. A simulated tool returned a simple acknowledgement. The generic text handler labeled it **done** and recorded that there had been no readback. With a dedicated verifier that timed out, the same response was marked **unconfirmed**. For a physical device, I would need to observe its actual state before claiming the action succeeded.

## How I check collaboration

For the [cloud agent harness](../cloud-agent-harness/IN-DEPTH.md#evidence), I compared the status of 14 tasks with the project’s handoffs and decisions. Eight closed. Six of those had no recorded intervention from me after kickoff. The other two needed my approval. I counted recommendations, handoffs and simulated checks separately because each measures a different part of the workflow.

## What the isolated checks covered

**56 selected cases ran as expected** in a focused software review on December 28, 2026. Some checks deliberately reproduced limitations. The review used temporary databases, simulated inputs and worker substitutes. It covered 48 cases from the project and eight additional scenarios. It did not run the entire application suite.

| Area | Cases | Examples |
| --- | ---: | --- |
| Job queue | 10 | Duplicate requests, expiring claims, retry limits and replies |
| Orchestration, routing and transport | 24 | Stage dependencies, review decisions, approval pauses, compute selection and event delivery |
| Agent room | 9 | Mentions, channel history, reconnects and conditions for a local reply |
| Background workers | 5 | Parallel work, cancellation, deferred jobs and restart |
| Additional scenarios | 8 | Message replay, partial work, unknown compute state, tool evidence, model capabilities and missing review |

The checks used isolated functions and test fixtures. They did not send messages to real agents, run a production model, train weights or operate hardware.

## How to interpret the results

The broader December 26 regression report from a coding agent recorded **3,631 passing, 22 failing and 21 skipped** cases. Most used simulated dependencies. The December 28 review focused on a smaller selection and did not rerun that full suite. Its results do not close those earlier failures.

A separate [model selection exercise](../local-ai-assistant/IN-DEPTH.md) changed the ratings, memory pressure and availability of three simulated candidates. That exercise tested decision rules. It did not measure answer quality or live inference speed.

I set the acceptance criteria and review the evidence. AI agents wrote the software and tests and ran the isolated checks under my direction.

[Harness walkthrough](../ai-harness/README.md) · [Local assistant](../local-ai-assistant/README.md) · [AI systems](../README.md) · [Portfolio home](../../README.md)
