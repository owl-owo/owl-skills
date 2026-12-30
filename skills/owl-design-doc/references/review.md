# Review and reconcile a design

## Before editing multiple sources

Use the user's chosen baseline for wording and structure, and any named source for its assigned topic. A newer date alone gives a draft no priority. Resolve each disagreement according to the question being answered.

- **What happens today?** Check the relevant entry point, caller, implementation or observed result. A target tree or a test expectation alone cannot prove deployment.
- **What should happen?** Use explicit decisions and corrections for the issue they settle. Record a discrepancy with the implementation as a gap if relevant.
- **What is still undecided?** If equally authoritative sources disagree, show the competing readings and the concrete outcome that differs. Ask for the decision or mark it open. Keep working on independent parts.

For substantial merges, keep a small private inventory. Record the source, meaning, disposition and destination of each important rule, exception, example or decision. Group equivalent items. No inventory file is needed.

| Disposition | Check |
| --- | --- |
| Keep or move | Can a reader still find the original constraint, rationale and useful example? |
| Combine | Do both statements have the same actor, condition, scope and result? Preserve unique exceptions. |
| Replace | Which confirmed decision supersedes it? Update every affected path, diagram and example. |
| Remove | Is it a duplicate, expressly retired or outside the requested scope? A shorter draft alone is insufficient evidence. |
| Leave open | What missing answer would change the design? Can the rest stand alone? |

Preserve the distinction between an initial hypothesis in a teaching example and the final rule. If the evolution explains the decision, label the turning point. Otherwise show only the settled outcome.

## Inspect the design

Follow an ordinary case from entry to observable result. Repeat with one changed condition that stresses the design. Look for the following only where relevant.

- A responsibility with no owner, two owners, or an optional dependency described as required.
- A step that adds no decision, information or safeguard. Try removing it and name any capability lost.
- A handoff with a missing input, an implied permission, a dead end or a partial failure that appears successful.
- A scope, term, ID or threshold that changes between prose, code, diagrams, tasks and tests.
- An acceptance claim without an observable check, or an example that passes even when the user's problem persists.

Verify a suspected defect against the whole document before reporting it. Distinguish a factual error from a proposed improvement. Prioritize consequences for the reader. Omit personal preferences that make no practical difference.

## Verify in both directions

1. **Sources to result.** Find a destination or justified removal for each important item. Check rare branches, explicit exclusions and rejected alternatives. For an outline, check that the headings provide a home for each topic.
2. **Result to sources.** Trace claims that affect behavior or authority to evidence or a decision. Verify paths relative to the correct project. Check that examples do not accidentally create requirements. Match diagram branches to the corresponding text, including stops and returns.
3. **Reader to action.** Pick questions a newcomer would ask. Derive the expected answers from the sources privately. Using only the deliverable, find the passage that supports each answer. Include a counterexample where the next action changes. If two reasonable answers remain, revise the smallest relevant passage and recheck linked material.

For complex work, if independent review is permitted and available, give a fresh reader only the deliverable, intended audience and neutral questions. Request answers with supporting passages and ambiguities. Withhold earlier discussions, expected answers and suspected errors. Compare the responses with the sources yourself. Keep private material within the authorized environment. Otherwise perform the same check yourself and describe it accurately if reporting verification.

A reviewer may propose a change. Only apply it within the requested editing scope. An unresolved business decision belongs with its owner.
