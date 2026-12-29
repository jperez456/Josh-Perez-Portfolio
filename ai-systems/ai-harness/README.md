# How the local AI harness works

[← AI systems](../README.md) · [Cloud agent harness](../cloud-agent-harness/README.md) · **Local harness** · [Model selection](../local-ai-assistant/IN-DEPTH.md) · [Verification results](../engineering-verification/README.md)

A language model can suggest a course of action in one reply. An engineering task can outlast that reply, move between machines and require a second opinion. I designed the workflow around three questions. **Who owns the next step? What happens if it stops? What evidence comes back?**

## From request to result

The diagram separates conversation, shared messages and background work. It shows which paths can run in software. The review step depends on the job type.

```mermaid
flowchart TD
  U["User request"] --> J["Local assistant chat"]
  C["Room client"] --> R["Shared agent room"]
  R --> I["Addressed inboxes"]
  R -->|Optional local reply| G["Check Spark readiness"]
  J -->|Conversation| M["Choose a model"]
  J -->|Longer task| W["Plan and run work"]
  W -->|Spark worker| G
  G -->|Busy or unknown| D["Defer work"]
  G -->|Eligible| S["Spark inference"]
  S -->|Room reply| A["Report outcome"]
  S -->|Worker result| V["Collect results and check gaps"]
  M --> P["Workstation or Spark"]
  W -->|Other worker results| V
  P --> A
  V --> A
```

## 1. Choose a path

The local assistant accepts text and voice requests. The normal chat path considers explicit instructions, the kind of work and confidence in that classification. It can ask a clarifying question, handle a short request directly or send a longer task for planning. Direct chat is a separate option for choosing a specific model and device.

The agent room handles coordination. Its roster includes Grok specialists, ChatGPT and the local assistant. A room client can address a participant and read back messages. A recipient can acknowledge the handoff before doing any work. This distinction matters when one agent is available hours after another finishes.

## 2. Choose the machine and model

For automatic selection on a device, the application looks at its model inventory and ranks eligible models for the task. Image requests give preference to a vision model when one is available. The software also has a separate routing policy that considers task complexity, latency, privacy and compute availability.

A quick local reply, a Spark inference job and a room reply have different fallback rules. For example, a room reply from the local assistant requires the Spark service, an idle training check and a suitable model already in memory. If one of those conditions is missing, the room can report why it deferred the reply.

For example, the task-profile selector can keep an already loaded model rated 8 when the strongest eligible alternative scores 9. If the loaded model falls to 7 and the alternative fits the memory budget, the choice changes. A separate policy decides what to do when compute is busy.

[See the selection rules and comparison results](../local-ai-assistant/IN-DEPTH.md) · [How the two machines share work](../infrastructure/README.md)

## 3. Run work without blocking chat

For a reviewed job, a planner divides the goal into parts. Workers return their contributions, and a review step checks the combined answer against the requested outcome. A reviewer can send work back for a limited number of corrections. If the reviewer is unavailable, the result can be marked unreviewed.

An explicit **swarm** request uses a different path. The local assistant returns a run identifier, then schedules smaller tasks with a limit on concurrent workers. Each task has its own state. The runner collects successes and failures, supports cancellation and can persist a deferred run for later. A partial result retains the completed work and identifies the gap.

## 4. Decide what counts as finished

For a more structured review, the stage runner checks which inputs each step needs and which fields it must return. Independent checks can run together. A later stage can wait for both. A step with side effects can pause for human approval.

| Event | What I can conclude |
| --- | --- |
| An inbox item is acknowledged | The recipient marked it received. The task may still be open. |
| One worker returns and another fails | The result is partial. I can inspect the completed portion. |
| A reviewer returns no usable verdict | The work remains unreviewed. |
| I approve a proposed action | The system has permission for that step. I still need the result. |

In the board-review example, a connector check could finish while a supply check remains open. I would keep the first finding available and withhold a conclusion about the design.

## 5. Connect tools and check the outcome

The local assistant ranks available tool descriptions to fit the model’s context window. The application can call built-in tools and approved external tools through the Model Context Protocol (MCP). The MCP client checks the configured server and tool permissions. After a tool definition has been recorded, a change to its description or input schema can trigger review. A read-only request cannot use that route to invoke a tool marked for approval.

A tool can supply a structured result or use a dedicated verifier. If neither is available, the application can interpret the returned text. In a test with a simulated tool, the text handler could label an accepted request done without a separate state check. For physical equipment I look for an independent observation, such as a device reporting its new state.

[Tool and device examples](../local-ai-assistant/README.md)

## 6. Preserve context and accountability

Long conversations can carry a summary of decisions, files and open work into another thread. The shared room keeps addressed messages in SQLite. A separate queue supports time-limited claims and retries for background jobs. Each addresses a different failure mode, from losing a decision in a long chat to losing a task when a worker exits.

My role is to set acceptance criteria, decide what needs an independent check and resolve disagreements. I use coding agents to implement changes and tests. I keep publication and hardware decisions under human review.

[How handoffs survive interruptions](../knowledge-and-mail/README.md) · [How specialists coordinate](../multi-agent-ecosystem/README.md) · [What passed in isolation](../engineering-verification/README.md)

[AI systems](../README.md) · [Portfolio home](../../README.md)
