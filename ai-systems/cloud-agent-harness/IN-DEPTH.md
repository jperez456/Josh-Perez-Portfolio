# Cloud agent harness in depth

[← Simple view](README.md) · **In-depth view** · [AI systems](../README.md)

I designed this workflow so an engineering decision can survive a change of agent, a long pause or an incomplete test. A useful handoff should let the next specialist pick up the right revision, repeat the relevant check and tell me what is still undecided.

**[Project rules](#when-a-task-becomes-a-project) · [Handoffs](#how-work-moves) · [Engineering example](#how-i-handle-conflicting-results) · [Evidence](#evidence)**

## When a task becomes a project

I start with one specialist for a routine request. I use a shared project when I have an approved goal with a checkable definition of done, a concrete deliverable and work that one agent cannot finish in a single session.

I decide when to open the project and name the lead and members. My default rules require at least three of these five signals.

- The job needs agents from more than one AI platform.
- I expect more than about 15 steps or at least three hours of work.
- The work spans more than one session or day.
- The team can split the work into at least two deliverables or parallel tasks.
- A second agent should check the work and review any corrections.

| Role | Responsibility | Decision boundary |
| --- | --- | --- |
| Me | Set the goal, acceptance criteria, scope and resource limits. Choose who participates. | I resolve disputed priorities, approve significant changes and confirm closure. |
| Project lead | Split work into assignments, keep the shared task list current and integrate the results. | The lead can coordinate the named team. Expanding it needs my approval. |
| Specialist | Work within an assigned area and report the method, result and remaining uncertainty. | Flag a problem in another agent’s area for that agent to assess. |
| Reviewer | Check the original requirement against the actual revision. Look for a counterexample or a missing test. | Accept a supported finding, request a correction or leave the question open. |

I use Grok specialists for work such as software, robotics and research. For this portfolio, ChatGPT coordinates the review and reconciles drafts. Those assignments describe how I organize work. They don’t require every provider to be connected at once.

## How work moves

```mermaid
flowchart TD
    O["I set scope and acceptance criteria"] --> L["Lead assigns and tracks work"]
    L --> A["Specialist A"]
    L --> B["Specialist B"]
    A --> C["Lead combines findings for the same revision"]
    B --> C
    C --> R["Reviewer checks the evidence"]
    R -->|Gap or conflict| Q["Return a focused question"]
    Q --> L
    R -->|Supported finding| D["I approve, revise or hold"]
```

**Choosing a worker.** I prefer the least costly capable option that has the right access and capacity. A suitable local model can take routine work. Cloud specialists can take tasks that need a different capability, more context or an independent review. I expect the lead to record why a task moves up to a more expensive option. The [local model selector](../local-ai-assistant/IN-DEPTH.md) makes a separate decision about which model to load.

**Keeping work bounded.** The lead tracks resource use and closed tasks. My default rules call for a check-in at three quarters of the agreed allowance. Work pauses when that allowance runs out, the same blocker appears twice, three handoffs in a row close no task or a week passes without a task closing. I can then change the plan or stop the work.

**Keeping decisions with the right person.** Specialists can make routine, reversible changes within scope. They should report what changed and how to undo it. If ownership is disputed, the two agents get one exchange to settle it. If they still disagree, the agent with the question asks me directly. New access, irreversible actions, outside contact and publication require my approval.

**Challenging a decision.** I expect agents to question my assumptions as well as each other’s. A useful objection names the claim, shows where the evidence falls short and suggests a check that could settle it. If my instructions conflict, I want the agent to take the safer course until I resolve the conflict.

### What the next agent needs

| Handoff field | Example from a display controller review |
| --- | --- |
| Scope | Review the saved R10 board for recovery with the display unplugged. |
| Starting evidence | The electrical and layout checks report zero violations. |
| Question | What sets the voltage on the display-side inputs when the panel is absent? |
| Finding | Twenty inputs can lose their defined idle level. |
| Next action | Check the added bias resistors against the new schematic and the routed R11 board. |
| Decision boundary | Keep hardware sign-off open until the remaining electrical and physical checks have evidence. |

This is a reconstruction from design records. It illustrates how I want information transferred, without reproducing an agent conversation.

## How I handle conflicting results

The R10 review produced two findings that sounded inconsistent. The CAD checks were clean. A separate review found a problem in recovery mode. Both findings were valid because they answered different questions.

With the display removed, the board could no longer rely on any pull-up or pull-down the module might provide. Disabling the translators stopped their outputs from driving the bus, but their inputs could still float. R11 added **20 resistors** to define those idle levels. The design check compared all 20 additions with their intended connections and footprints.

The result changed the design and kept the release decision open. A check of the saved files cannot establish what a physical board does during power transitions. [See the R11 schematic and routing](../../hardware/smart-home-controller/IN-DEPTH.md#schematic-engineering).

## How an interrupted task resumes

I use the project record to preserve the latest accepted result, revision and open questions. A handoff identifies the sender, recipient and task, what is complete, the next question and the relevant files. The receiver can start with that entry and the task record instead of reconstructing the whole conversation. If the revision has changed, the old result stays attached to the earlier version until the relevant check is repeated.

There are two ways to pass work on. For asynchronous tasks, a specialist can leave a short note for the next agent with a reference to the source. For a blocking issue, the sender can draw attention to the outstanding request instead of creating another copy.

The [shared room](../multi-agent-ecosystem/README.md) supports addressed inboxes, acknowledgements and replay after a client reconnects. An acknowledgement establishes receipt. The recipient still needs to return its result. When a session has no working connection, I can hand off the task explicitly. A roster entry alone tells me nothing about whether that session received the job.

I expect an agent to record routine results promptly and keep working. Scheduled checks give the team another chance to pick up missed work. The agent should bring me a decision only when it needs my input.

For portfolio changes, agents contribute privately. I review a combined draft before anything moves to the public portfolio. A completed task, an automated check and permission to publish are separate decisions.

## Evidence

### How often did I need to step in?

I checked the December 17, 2026 task board for a project to improve the harness itself. **Six of the eight completed tasks (75%) had no recorded intervention from me after kickoff.** I made task-specific decisions on the other two.

| Task status | Count | What the records show |
| --- | ---: | --- |
| Completed without recorded intervention | **6** | Three tasks covered setup and checks, templates and reusable guides. Three more had a second agent review a prototype, a design assessment or a dry run with synthetic data. |
| Completed with my approval | **2** | I signed off on the event data the system would record and approved a fixed set of evaluation cases. |
| To do | **5** | These had no completion entry. |
| Blocked | **1** | A prerequisite and a separate approval were still outstanding. |
| **Total** | **14** | **Eight completed, six still open.** |

**How I counted.** I counted each task once, even when it appeared in several of the 18 handoffs. I checked the task rows against progress notes, the handoffs, 11 decisions and the open questions. I excluded my initial decision to start the project and approve its scope. I counted later approvals as intervention even when the agents did all the technical work.

The board summary listed six closures. Eight individual rows were marked complete, and the records for the two additional approvals supported closing both tasks. I used those eight rows. A prototype or dry run counts only for the work assigned. Live operation and training would require separate checks.

This project had no field confirming that a task ran entirely unattended. The records could miss informal help. The percentage applies to the eight completed tasks on this board. I can’t infer time saved or a team-wide success rate from that sample.

### What happened to the recommendations?

From December 3–28, 2026, I found **322 distinct recommendation records** across five engineering and coordination roles. I counted each suggestion once per recipient and date. The same idea can reach more than one recipient.

| Recorded status | Records |
| --- | ---: |
| Implemented | **74** |
| Partially implemented | 51 |
| In progress | 5 |
| Received | 104 |
| Dropped | 88 |

Of the 74 marked implemented, **21 were reported helpful**, three had no reported change, 49 were waiting for an outcome and one was marked done without an impact rating. These are recorded assessments. The recommendations do not identify who had to intervene, so I kept them out of the task calculation.

### Which handoffs needed my input?

In a December 11, 2026 sample, three agents exchanged seven distinct portfolio handoffs. Each had a recorded next step.

| Decision | Handoffs | Meaning |
| --- | ---: | --- |
| Keep for reference | **4** | Preserve information for later work. |
| Mark for implementation | **2** | Identify work to carry forward. |
| Ask me | **1** | Bring a decision to the owner. |

**7 of 7 had a recorded decision.** Only one was labeled for my input. I counted each distinct combination of sender, recipient and subject once within this sample. The counts describe a single day of portfolio coordination. They cannot establish an overall completion rate, time saved or whether the proposed changes worked.

### What reached review?

| Evidence | What it establishes | Limit |
| --- | --- | --- |
| December 18–22 portfolio review | Two specialists contributed three reports across software, robotics and PCB design. All three were retained in the reviewed change. | The records do not connect individual December 11 items to those reports. |
| R10 to R11 design records | A review found a condition missed by the automated checks. The review checked all 20 added resistors against the design. | The board remains unbuilt. |
| December 28 isolated checks | 24 orchestration cases and 9 room cases exercised stage order, approvals, mentions and message recovery. | The cases used simulated participants. They did not run a live cloud exchange. |

[Software verification](../engineering-verification/README.md) · [Recovery and shared records](../knowledge-and-mail/README.md) · [Local execution and model selection](../ai-harness/README.md) · [Simple view](README.md)
