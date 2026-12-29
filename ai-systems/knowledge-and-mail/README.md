# Messages, job queues and memory

A message can be read before the work starts. A worker can stop halfway through a job. A conversation can run out of room before the project ends. I use different records for these problems because each one needs a different recovery action.

## When a specialist reconnects

The room stores messages and addressed inbox items in SQLite. Clients can ask for events after a sequence number and acknowledge items individually or up to a selected point. This lets a returning client pick up missed messages. The live feed uses server-sent events, so the interface can display changes while the room keeps a persistent record.

## When a worker stops

The standalone job queue supports an inbox for requests and an outbox for replies. A worker claims a job for a limited time, called a lease. If it stops responding, the claim can expire. The queue can make the job available again or move it to a failed-work list after it uses its allowed attempts.

| Failure | Behavior checked in isolation |
| --- | --- |
| A caller submits the same request twice with the same identifier | The queue retains one item. |
| A worker stops before acknowledging the item | The expired claim can be recovered when attempts remain. |
| A successful acknowledgement is repeated | The outbox keeps a single queued reply. |
| A job repeatedly fails | The queue preserves the failure for inspection and allows an explicit retry. |

These checks covered individual claims and duplicate submissions. They did not establish exactly-once execution across competing workers. A worker could still operate a device and stop before recording the result. I would check the device state before repeating an action that might already have happened.

## When a conversation grows

The local assistant can summarize older material and carry decisions, references and unfinished tasks into a new thread. Separate review code organizes short-term working notes, records of individual events and longer-lived reference material. It can hold a suggested lesson until it has been verified or seen repeatedly.

That distinction matters for engineering. A repeated observation is worth investigating, but it can still be wrong. I use these records to guide follow-up checks. Changing a note does not change model weights, and I have no verified model-training improvement to report.

[Agent coordination](../multi-agent-ecosystem/README.md) · [Verification](../engineering-verification/README.md) · [AI systems](../README.md) · [Portfolio home](../../README.md)
