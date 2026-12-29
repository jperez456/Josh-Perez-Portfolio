# Local AI assistant

**Simple view** · [In-depth model selection →](IN-DEPTH.md) · [AI systems](../README.md)

I started with a practical problem. I wanted one place to ask a question, work through a document or control a device without having to choose a model and a machine every time. I still wanted the option to choose them myself.

## How it makes a choice

Suppose I ask about a connector. If I type the pin numbers, a text model can work with that description. If I attach a photo and ask which way the connector faces, the model needs to see the image. The automatic picker can favor a vision model when one is available. For a visual claim, I also need evidence that the image reached it.

For a longer task, loading a more capable model may be worth the wait. For a quick reply, one already in memory can be a better fit. A separate background job can wait for the DGX Spark while I continue chatting on the workstation.

**[Follow a decision through the scoring rules and memory checks →](IN-DEPTH.md)**

## What works today

| Milestone | Evidence |
| --- | --- |
| TV control | I use the control interface daily. |
| 3D printer | I established the connection. I haven’t issued a live print command through the assistant. |
| AirSim | I launched the simulator. Assistant-controlled flight remains untested. |
| Desk robot and touch controller | I’m developing the hardware separately. I haven’t demonstrated assistant control of either project. |

A device action has three milestones. The assistant chooses a tool, the tool replies and the device reaches the requested state. For example, a volume command can be accepted before a separate reading tells me what volume the TV actually reached.

## Business integration · In progress

I’m working on adapting the assistant to how I organize work and make decisions. I’m selecting examples for training and evaluation so I can check whether it follows my preferences on a new task, explains exceptions and leaves decisions that need my judgment to me. The project has no verified fine-tuning result yet.

I set priorities and evaluate the behavior. AI coding agents implement changes and tests under my direction.

[Harness walkthrough](../ai-harness/README.md) · [Compute](../infrastructure/README.md) · [Verification](../engineering-verification/README.md) · [Portfolio home](../../README.md)
