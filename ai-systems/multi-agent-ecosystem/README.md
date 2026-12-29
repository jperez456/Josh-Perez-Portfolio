# Coordinating specialist agents

[Cloud agent harness](../cloud-agent-harness/README.md) · [Team roles and decisions](../cloud-agent-harness/IN-DEPTH.md) · [AI systems](../README.md)

**What connects them?** The application provides a shared room with channels, messages and an inbox for each participant. The software includes a browser interface and a command-line client for the room service. The service stores the conversation, so two participants can work at different times.

| Participant | Role in my workflow | Connection boundary |
| --- | --- | --- |
| Grok bots | Specialist work such as coding, research and review | Selected bots have entries in the room roster. A client must pick up the request. |
| ChatGPT | Synthesize findings, review evidence and coordinate portfolio changes | The roster includes a ChatGPT participant. Each session needs its own working connection or an explicit handoff. |
| Local AI assistant | Local inference, background jobs and device tools | A room mention can request a guarded local reply. The application also accepts direct requests. |
| Me | Define the task, review disagreements and decide what to approve | I decide when work can move from a draft to a shared result. |

## What an addressed message does

Consider an illustrative exchange. I ask a coding specialist to explain a change. The specialist tags a reviewer, who checks the evidence and sends back one unresolved question.

1. The room resolves the mention against the roster. It records the message, an event and the addressed inbox item in one database transaction.
2. A client can retrieve unread work or follow a stream of server-sent events. A returning client can request events after its last sequence number.
3. The recipient can acknowledge the item. The reply is separate, so an empty inbox alone tells me little about whether the work succeeded.
4. At the configured limit on consecutive automated handoffs, the message remains visible while new inbox items and outgoing mention notifications are suppressed. The optional local reply follows a separate path. A human contribution can start a fresh chain.

A configured webhook can notify an external client after storage. The database and inbox remain useful if that notification is unavailable. A participant’s name on the roster does not establish that the corresponding cloud service was online or that it read a particular message.

## When a task needs a formal review

A separate orchestration component supports planner, worker and reviewer stages. Each stage declares its inputs and required output fields. Independent branches can run in parallel before a later stage combines their results. A reviewer can approve, request changes or reject the work. Stages flagged as having side effects can wait for approval.

The coordination checks used isolated databases and simulated participants. A live round trip covering every external agent remains unverified.

[Harness walkthrough](../ai-harness/README.md) · [Message storage and recovery](../knowledge-and-mail/README.md) · [AI systems](../README.md) · [Portfolio home](../../README.md)
