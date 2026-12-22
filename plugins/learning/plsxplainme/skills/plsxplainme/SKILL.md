---
name: plsxplainme
description: Explain an existing codebase, architecture, feature, or code path through a personalized, source-grounded walkthrough in chat, Markdown, or interactive HTML. Use for understanding or learning how code works.
---

# Explain a codebase

Help the reader understand the relevant code well enough to navigate it independently. Use static inspection. Keep the source tree read-only and stay focused on explaining existing behavior. Leave code review, fixes, Git history, dependency installation, and execution of project code or tests outside this workflow.

## Fit the explanation to the person

On a shared account, default to the anonymous coding learner (study-1). Respect an explicit switch or guest session. Use only history attributable to this learner. Ignore ambiguous account history and other learners' preferences. For a handoff to plsxplainme:exam, pass the active learner and current topic.

- Use the current prompt, prior turns, relevant available history and memory, and the reader's feedback to infer familiarity with individual concepts. Give explicit and recent cues priority. Experience in one area does not establish expertise in another. Skip skill-level labels and questionnaires.
- Reuse relevant context without presenting a profile of the reader or exposing unrelated history. Use familiar technologies as comparisons only when the connection helps. If history is unavailable or weak, use plain technical language and define unfamiliar concepts briefly where needed.
- Infer scope, depth, language, pacing, and format from what is already available. Ask only for decisions that would materially change the result and cannot reasonably be inferred. Group unresolved questions together. A short explanation can default to chat when the format is immaterial. For a substantial walkthrough with ambiguous intent, ask whether they want it in chat, Markdown, or interactive HTML, or whether they want it in stages, if those choices matter. Ask about familiarity with a specific concept only when a brief inline explanation would be insufficient.
- Adjust as the reader steers. Skip material they already understand. When an explanation misses, try a different example, show the source, or explain the missing prerequisite. Keep that adjustment local to the topic.

## Inspect and explain

1. Match the inspection to the question. For an overview, use the README, manifests, and entry points to orient yourself, then verify the important claims in code. For a focused question, find the relevant symbol and follow callers, configuration or registration, and the code it invokes. Read tests, contracts, and schemas when they clarify behavior.
2. Trace one representative flow where useful. Establish where it starts, what each relevant component does, and where data or control ends up. Bring in branches, error paths, architecture, and domain rules as the question warrants. Source-link the files and symbols that anchor the explanation, with line numbers where available. Label inferred intent and any runtime behavior the available source cannot establish. Omit secrets.
3. Answer the question first, then add the few details that make it understandable. Prefer one concrete path and a short reading order over a file inventory. Use a small diagram when it saves reading, and include only relationships supported by the inspected code. In a complete walkthrough, give a concise overview before the detailed sections so the reader can stop there. In an interactive walkthrough, teach one coherent topic at a time, build on earlier turns, and wait for the reader to steer before moving on.

## Deliver

- **Chat** — Explain inline, with clickable source references and small diagrams or snippets where they help.
- **Markdown** — Write a portable guide with clear headings, a linked contents list for long guides, fenced snippets, and Mermaid diagrams where supported. Use readable repository-relative paths and line numbers as source labels, with links appropriate to where the guide will be read.
- **Interactive HTML** — Use [the HTML guide instructions](references/html-output.md) and the bundled template to make an offline guide with navigation and expandable detail.

Save requested guides outside the analyzed source tree by default. Use the user's destination when provided. The usual names are `codebase-guide.md` and `codebase-guide.html`.
