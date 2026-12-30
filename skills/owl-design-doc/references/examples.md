# Worked examples

These are illustrative designs. The names, owners, timeouts and permissions below belong to the cases.

## Merge workflow drafts without losing decisions

**Request.** Keep the earlier draft's device example and readable flow. Adopt the later draft's proposed file layout. Deliver the final design without revision history.

**Evidence.** The earlier draft contains separate planning and execution permissions. A later diagram says “delegate splits work.” The owner has confirmed that the primary agent splits tasks and that delegation only executes approved cards. An exploration step was explicitly retired.

**Editing decisions.** Keep the example and both permissions. Use the proposed paths, mark them as planned, remove the retired step, and reconcile the conflicting diagram. Do not discard an exception just because the newer diagram omits it.

**Possible excerpt**

> The primary agent asks what the operator saw, drafts a plan and tests it against a counterexample. Once the expected behavior is clear, it splits the work into cards and checks dependencies. The user reviews the plan and test cases together. A user who only needs the proposal can stop here.
>
> In the proposed layout, `skills/plan/SKILL.md` guides planning. It uses `references/qa.md` for test design and `references/card-template.md` for cards. The execution skill may delegate an approved card after handoff.

```mermaid
flowchart TD
    A["Primary agent drafts plan and cases"] --> B{"Are the expected results clear?"}
    B -->|No| C["Clarify the disputed case with the user"]
    C --> A
    B -->|Yes| D["Primary agent splits tasks and checks dependencies"]
    D --> E{"Does the user confirm the plan and test cases?"}
    E -->|Revise| A
    E -->|Proposal only| F["Deliver in chat and stop"]
    E -->|Confirmed and saving authorized| G["Wait for host write access"]
    G --> H["Save and verify PLAN.md, TEST.md and BOARD.md"]
    H -.->|Handoff complete and development authorized| I["Execution may begin"]
```

The first decision tests clarity. The second belongs to the user. While awaiting a reply, the draft stays in review. A save approval alone cannot start execution.

## Keep the counterexample that changed the rule

An operator reports “the device never started.” The team confirms that this change only addresses misleading screen feedback. A receipt proves acceptance. It does not establish physical operation.

**Tentative rule.** Report failure after five seconds.

**Question.** If the matching running signal arrives at six seconds, what should the operator see at five seconds and then at six?

**Confirmed result.** Show “Timed out” at five seconds. Keep listening and show “Running” at six. Ignore feedback for earlier commands.

| Input after receipt of command B | Expected display | Wrong behavior caught |
| --- | --- | --- |
| No signal yet at 4 s | Starting | Treating receipt as success |
| Signal for A at 1 s, B at 2 s | Starting at 1 s, Running at 2 s | Using a stale signal |
| Signal for B at 6 s | Timed out at 5 s, Running at 6 s | Reporting failure too early or ignoring a late signal |

A final screenshot at six seconds misses an incorrect failure message at five. Check both transitions. These simulated cases verify screen behavior only. Keep a separate boundary case if the sources also define simultaneous events.

## A useful review finding

**Weak.** “The diagram needs more detail.”

**Actionable.** “In the approval branch, ‘cases clear’ leads directly to saving. A developer could write files before the user has accepted the proposal. Separate the agent's clarity check from user confirmation and make the save permission visible.”

## A different reader needs a different order

For an integration team deciding whether to retry a timed-out order, start with the duplicate-order risk. State whether the service guarantees deduplication, show how to reuse the request key if supported, then give an example of a lost response. If the guarantee is unknown, keep retry safety open. A catalog of service directories cannot settle it.
