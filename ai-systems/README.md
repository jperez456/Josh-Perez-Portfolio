# How I use a local AI assistant and specialist agents

**Simple view** · [Cloud agents](cloud-agent-harness/README.md) · [Local harness in depth →](ai-harness/README.md) · [Portfolio](../README.md)

I wanted to ask a quick question while a longer design review was still running. I also wanted to know which parts of the review were finished, which still needed attention and who had checked the answer.

The **local AI assistant** is the interface I use on my own hardware. A **model** generates a response. The **harness** is the software that chooses a model, assigns work, connects tools and keeps track of what happens. I also work with specialist Grok agents and ChatGPT. A shared room lets participating clients leave work for each other.

## Who makes the next decision?

The **[cloud agent harness](cloud-agent-harness/README.md)** defines how I assign ownership, handle disagreements and evaluate work from separate AI sessions. The **[local harness](ai-harness/README.md)** chooses models, runs jobs and collects results on my equipment.

[Cloud workflow in depth](cloud-agent-harness/IN-DEPTH.md) · [What the handoff records show](cloud-agent-harness/IN-DEPTH.md#evidence)

## What happens when a check fails?

Imagine I ask for a review of a circuit board. One specialist checks the connector pin order. A second checks the power budget. If the second worker stops, I still want the pin review, with the power question clearly left open.

I tested that failure pattern with simulated workers. The runner saved the first result and marked the job **partial**. That distinction tells me exactly where to pick up the review. The circuit board example illustrates the workflow. The test used stand-in answers.

## How does it pick a model?

A short written question, a photo of a board and a long coding task call for different capabilities. The software can compare models by task, check which machine has room to run them and favor one already loaded when the choices are close. In one controlled example, a model rated 8 stayed in use even though a 9 was available. The cost of switching mattered.

**[See the model selection example →](local-ai-assistant/IN-DEPTH.md)**

## What I built and what comes next

I choose the hardware, define how the system should respond, report failures and decide what evidence to accept. AI coding agents write application code and tests under my direction. I use the TV controls daily. The robot and touch controller remain separate projects with planned connections.

**Business integration is in progress.** I’m working on training and evaluating the assistant with examples I select so it can follow my preferred workflows and recognize when to ask for a decision. I haven’t verified a completed fine-tune or a performance gain.

| Explore | What the page shows |
| --- | --- |
| [Local AI assistant](local-ai-assistant/README.md) | Everyday use, devices and milestones |
| [Cloud agent harness](cloud-agent-harness/README.md) | How specialists divide work, challenge findings and involve me |
| [Agent communication](multi-agent-ecosystem/README.md) | How a specialist picks up and acknowledges a request |
| [Workstation and DGX Spark](infrastructure/README.md) | How chat and background work share compute |
| [Messages and recovery](knowledge-and-mail/README.md) | How interrupted work can resume |
| [Verification](engineering-verification/README.md) | Which checks used simulated inputs and where evidence ends |

[Technical walkthrough](ai-harness/README.md) · [Portfolio home](../README.md)
