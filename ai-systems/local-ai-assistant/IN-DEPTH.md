# How the assistant chooses a model

[← Simple view](README.md) · **In-depth view** · [Harness architecture](../ai-harness/README.md)

A model can be excellent at code and still be the wrong choice for a short reply. It can also be the best fit on paper and take more memory than the machine has available. I separate three questions when I review a routing decision. **Can it take this input? Can it run here now? Is switching worth the delay?**

## Different entry points use different rules

| Entry point | What the software considers |
| --- | --- |
| Automatic chat on a chosen machine | It starts with the model inventory for that machine, filters unsuitable entries, prefers vision candidates for an image when available and ranks the pool for the task. |
| Task profiles | A separate selector compares configured ratings for jobs such as coding, summarization and short replies. It estimates memory use and weighs the usual and already loaded models. |
| Specialist assignment | A role can have its own candidate list. A separate ranking path gives a loaded model a one-point bonus and can restrict selection to local candidates. |
| Compute policy | Another policy considers complexity, response time, privacy and machine availability. In that policy, marking work private excludes cloud candidates. |
| Direct choice | I can explicitly select a machine and model for a conversation. That path does not establish what automatic selection would have done. |

These are separate decisions in the code. An individual request may use only some of them. A simulated policy result alone cannot establish where a live request ran.

## A worked example with three candidates

I exercised the task-profile selector with synthetic models and a coding request. The example uses a 12 GB budget with 1.5 GB reserved. That leaves 10.5 GB before competing work. These estimates are inputs to a software test. The test did not measure GPU memory use.

| Candidate | Task rating out of 10 | Estimated memory | Starting state |
| --- | ---: | ---: | --- |
| A | 7 | 5 GB | Usual choice |
| B | 8 | 4 GB | Already loaded |
| C | 9 | 8 GB | Would need loading |

The selector filters unavailable, blocked, manual-only and incompatible entries. It normally nominates profiles scoring at least 5. An eligible default that fits can also be retained. It compares each estimate with the available budget. If the leader beats the usual choice by less than two points, the usual choice can stay. A loaded candidate within one point of the leader can then take precedence.

| What changes | Observed choice | Why |
| --- | --- | --- |
| Starting conditions | **B** | C beats A by two, but B is only one point behind C and already loaded. |
| B drops from 8 to 7 | **C** | C now leads both alternatives by two points. |
| B stays at 7 and other work uses 4 GB | **B** | The 6.5 GB allowance excludes C. B matches A and is already loaded. |
| Full budget returns, B stays at 7 and C is blocked | **B** | C is excluded before scores decide the result. |

The scores encode preferences. They are not measured percentages. A returned model name also needs to be interpreted with its status and the available resources. These checks exercised selection without loading a model.

## Why I also compare real outputs

A small, agent-reported workstation comparison on December 18 used three sizes from the same model family. Four prompts covered structured output, a tool call, code and reasoning. Six checks graded the responses. The timing columns describe a warm request.

| Configuration | Time to first token | Generation rate | Checks met |
| --- | ---: | ---: | ---: |
| 1.7 billion parameters | 37 ms | 315 tokens/s | 4 of 6 |
| 8 billion parameters | 23 ms | 109 tokens/s | 6 of 6 |
| 14 billion parameters | 50 ms | 64 tokens/s | 6 of 6 |

The smallest model produced tokens fastest, yet it missed two checks. The middle option started responding first and matched the largest on this small exercise. That makes it worth considering for interactive work. Four prompts are too few to establish an overall winner. I have not independently repeated those measurements or established an application-wide speedup.

## When a job needs more than one model

The planner can assign different responsibilities to a conversational model, a reasoning or coding worker and a reviewer. An embedding model represents text for retrieval. It has a different job from the model writing the answer. Selecting a team also means considering which models are resident, the memory required for new loads and whether the second machine is busy. Some background work can wait while the interactive path stays available.

I specify the trade-offs and review the results. Coding agents implement and test the routing behavior under my direction.

[Compute and scheduling](../infrastructure/README.md) · [Verification](../engineering-verification/README.md) · [AI systems](../README.md) · [Portfolio](../../README.md)
