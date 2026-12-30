---
name: owl-design-doc
description: >-
  Write, outline, review, restructure, or merge software design documents from
  drafts, project evidence, and discussion. Use for architecture decisions,
  workflow explanations, component responsibilities, and technical proposals,
  especially when preserving approved decisions and examples across revisions.
  For a choice of solution alone, use general design analysis.
---

# Technical design documents

A reader outside the conversation should be able to make the intended decision or follow the design correctly. Use the requested language and preserve established project terminology.

## Match the deliverable

- **Review** — report consequential findings, most important first. Give the location, evidence, likely misreading or failure, and smallest correction. Say what remains unverified if no substantive issue is found.
- **Outline** — deliver ordered headings only, adding section purposes if requested. Stop before drafting prose.
- **Draft or edit** — deliver the requested document or section. Preserve the user's chosen outline, voice and unaffected passages. Combine outputs only when requested.

Merging versions is an input to any of these tasks. Respect the requested destination separately. A request for advice, a plan, or a draft in chat leaves files untouched. For file edits, honor the named target and overwrite limits. Documenting a workflow grants no permission to run it.

## Understand the design before moving text

1. Identify who will read this, what they need to decide or do, and what a wrong reading would cost. Infer from supplied material where possible. Scale the work to the change.
2. Read the relevant drafts and settled corrections. Verify current behavior against available implementation, configuration or tests. Distinguish observed behavior, agreed future design, proposals and unresolved choices. If a source is missing, qualify the affected claim. Keep a confirmed outcome at the level agreed. Omit unspecified mechanics such as exact UI copy, status codes or retry limits, or explicitly label them as proposals when useful.
3. Follow a concrete case through the design. Challenge an unnecessary component, missing owner or ambiguous term by showing where it changes the outcome. Recommend the simplest supported alternative. During a structure-only edit, flag a substantive defect separately instead of quietly changing the design.
4. Ask only when the answer changes the deliverable and the sources cannot settle it. Start with the most consequential open decision, offer a recommendation and its cost, then adapt to the reply. If questions are out of scope, state the uncertainty and proceed where possible. Never convert a suggestion into approval.

## Use only the relevant references

- For outlines, new documents and reorganization, use [structure.md](references/structure.md) to derive the order from reader questions. Reuse a sound outline.
- For reviews, competing sources or substantial revisions, use [review.md](references/review.md) to reconcile decisions before editing and check the result afterward.
- For a worked comparison of ambiguous wording, workflow diagrams and retained edge cases, consult [examples.md](references/examples.md) when useful. Its project conventions are local to the example.

## Check the result

Trace each important commitment to the deliverable and each new factual claim back to its source. Reconcile prose, diagrams, examples and artifacts. Check what a reader could answer from the output alone, including a case where the correct next action changes. Fix gaps within scope or report them in review mode. Distinguish self-checks from independent tests.

Keep working notes, version history and review mechanics out of the finished document unless requested. Preserve material uncertainties where the reader needs them. For edits, inspect the final diff and links, then report the result and any relevant limits briefly.
