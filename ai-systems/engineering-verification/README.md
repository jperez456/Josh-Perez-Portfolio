# AI-assisted software engineering and verification

## Objective and role

I want AI-generated software to be reliable enough to support practical engineering workflows. I direct the coding agent's requirements, implementation, review and testing. The agent writes the application and tests; my role is to establish objectives, evaluate outcomes and oversee corrections.

## Verification workflow

```mermaid
flowchart LR
 A[Define requirement] --> B[AI-assisted implementation]
 B --> C[Review and test]
 C --> D{Evidence sufficient?}
 D -->|No| E[Document issue and revise]
 E --> B
 D -->|Yes| F[Accept within tested scope]
```

## Engineering approach

| Practice | Purpose |
| --- | --- |
| Requirements and acceptance criteria | Define what a successful feature should do |
| Regression tests | Detect recurring failures after changes |
| Mocked testing | Exercise logic without depending on live devices or expensive inference |
| Live subsystem testing | Establish actual behavior beyond simulated inputs |
| Result verification | Avoid reporting actions as successful without supporting outcomes |
| Human approval | Retain control over sensitive or consequential actions |

## Illustrative verification principle

```text
If an action has not been verified:
    report the result as unconfirmed
Otherwise:
    report the observed outcome
```

This is an illustrative abstraction, not application source or a reproducible implementation.

## Evidence and limits

The source archive contains application implementation and automated test code. A current passing regression run has not been independently established. The training system contains feedback and training infrastructure, but the previously reported fine-tune is disputed and no completed new model is confirmed.

A working interface, a passing mocked test and successful physical operation are separate milestones. For example, television control is used daily, printer connectivity is established without live command testing, and assistant-controlled AirSim flight remains untested.

## Future implementation plan

1. Establish a documented baseline of current regression results.
2. Validate individual live integrations and distinguish simulated results from observed operation.
3. Test recovery and failure handling before expanding approved automation.
4. Evaluate any future trained model against independent data before acceptance.

[Return to AI systems](../README.md) · [Portfolio home](../../README.md)
