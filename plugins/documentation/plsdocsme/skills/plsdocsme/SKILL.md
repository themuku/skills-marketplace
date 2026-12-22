---
name: plsdocsme
description: Plan, write, review, or maintain technical and product documentation. Use for READMEs, integration and API guides, architecture docs, use cases, process flows, diagrams, runbooks, or reorganizing a documentation set.
---

# Plsdocsme

## Agree on what the reader needs

Read the request, supplied examples, and the closest existing docs, templates, and publishing conventions. Identify who will read the document, what they should be able to do or decide, and what is already settled. Match the requested language. When a user offers an example, identify features worth borrowing, such as a plain layout, request tables, or sequence diagrams. Use the project's own structure and wording. Reuse accurate existing diagrams or screenshots when they fit.

For a substantial or ambiguous request, recommend a shape and show a short outline. Ask in one compact round for the choices that would materially change the result. Offer concrete options in the user's language and let them mix choices or say “use your recommendation.” Keep the questions in the conversation. Cover only unresolved choices from this list:

- **Reader and goal** — integrators completing a setup, engineers understanding the design, operators restoring service, or stakeholders evaluating the product.
- **Deliverable** — quickstart, integration guide, API/SDK reference, architecture overview, product spec, runbook, or a combination with a clear entry point.
- **Depth and presentation** — plain brief or detailed guide, one page or a small doc set, Markdown or the requested export such as HTML or PDF. Ask about destination or naming and redaction only when the choice matters.
- **Illustrations** — overview flowchart for decisions, sequence diagram for request order, user flows or use cases for scenarios, architecture diagram for boundaries, or text and tables. Offer screenshots only when the actual interface helps.

If the reader is unsure how to describe the result, show a small sample section, table, or diagram to react to before drafting the full document. For example: “For engineers integrating the service, I’d start with a plain guide covering prerequisites, setup, one end-to-end example, and failure handling. Would you like an overview flowchart, a request sequence, or both?” When the brief is clear or the edit is small, proceed directly. If a material decision is pending, continue source inspection and wait on the affected draft. Honor explicit requests to start drafting or use judgment.

## Gather evidence

Trace claims to the best available project sources for the stated version. Use contracts for interface definitions, implementation and tests for observed behavior, and approved requirements or decisions for intended behavior. Follow a representative path end to end. Call out conflicts, assumptions, proposed behavior, and unknowns where they matter. For uploaded PDFs, use the MarkItDown skill when available. Otherwise tell the user and use the best available PDF reader. Inspect original pages for diagrams or tables that extraction may miss.

For substantial new docs, retrieve a relevant professional guide or example for the chosen format when web access is available and the request permits it. Retrieve official sources for external facts, standards, and version-sensitive claims. Follow the source selection, privacy, and citation steps in [Research and sources](references/research.md).

## Write and verify

- Choose sections and visuals using [Document patterns](references/patterns.md). Start with the reader's outcome and the information they need first. Put prerequisites before steps, use descriptive headings, and keep a consistent vocabulary. Explain what the system does and why when the audience needs both.
- Use examples the reader can adapt. Match real names, requests, responses, settings, and supported versions. Mark fictional data and illustrative mocks. Include meaningful alternatives, errors, expected results, and recovery steps when the source supports them. Link to the canonical detail when a second copy would drift.
- Check the result against the agreed outline and project evidence. Check links, anchors, navigation, code samples, and diagram labels. Run existing docs checks and safe examples when evidence and access permit. Preview the target format when possible and check legibility, accessibility, and that diagrams fit. Report material gaps and checks you could not run.
- Save to the requested destination or the existing docs location where clear. In the handoff, link the deliverables and summarize changes, open questions, and verification.

## Manage a doc set on request

For auditing, updating, reorganizing, or retiring docs, use [Documentation maintenance](references/maintenance.md). Work within the requested scope and use the project's existing publishing and review process. Treat public publishing and destructive changes as separate actions that need authorization.
