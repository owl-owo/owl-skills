# Derive the outline from the reader's task

## Find the shortest useful reading order

Complete this sentence privately. “After reading, a ___ can ___ without guessing ___.” If two audiences need different depth, put their shared decision first and give specialists a clear route to details.

List the questions readers will actually ask. Put prerequisites before the decisions that depend on them. Group questions answered by the same example or rule. Give each heading a distinct job. Remove a heading if merging it into its neighbor leaves every answer easy to find.

| Reader's task | Possible order of questions |
| --- | --- |
| Decide whether to adopt a change | What breaks today? What is proposed? Why this option? What costs or risks would we accept? What evidence would reverse the choice? |
| Understand a workflow | What starts it? What happens in an ordinary case? Where can the outcome change? What is handed over, and where is it implemented? |
| Integrate a component | What contract can I rely on? What must I supply? What happens on retry or failure? How can I verify the result? |

Use these as alternatives. A short decision may fit in one paragraph. Keep a requested template and improve the order within it.

## Make the design concrete

Start with a recognizable event or decision. Carry one example through the reasoning and the final artifact. Change one condition to reveal a boundary. State what the reader should observe and what would count as a failure.

For a workflow, walk from the trigger to a usable result. Identify the actor, input, action, output and next owner at handoffs. Distinguish planning, authorization and execution when they differ. Show what happens if an input is missing, a decision is declined or an operation stops halfway when that changes what the reader does.

| Information | Useful form |
| --- | --- |
| Purpose, trade-off, or why a step exists | Short prose with the consequence of another choice |
| Branches, returns, or stops | Flowchart with a decision maker and labeled exits |
| Calls crossing component boundaries | Sequence diagram or compact caller → action → result table |
| Ownership, interfaces, or similar terms | Side-by-side comparison using the same questions |
| Locations | Small directory tree grouped by project, marking proposed files |
| Expected result | A complete, internally consistent specimen the reader can inspect |

Select only forms that help. For prose plus a diagram, let prose explain the experience and the diagram expose decisions and paths. Link file names to the step that uses them. A directory tree alone cannot establish a call.

## Edit for retrieval

- Keep a rule in one authoritative place. At another point of use, link back or restate just the consequence needed to avoid a wrong action.
- Keep conditions beside their effects. Name the actor for “confirm”, “save”, “dispatch” and other verbs with different consequences by role.
- Preserve meaningful IDs, paths, units, timing boundaries and negative guarantees. Label simulated inputs and hypothetical outputs.
- Read the headings alone. Then enter through a likely deep link. If a reader needs an earlier assumption, add a short pointer. Check moved anchors and links.
