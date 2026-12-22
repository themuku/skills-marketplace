# Documentation maintenance

- **Audit** — Inventory the requested pages, their purpose, canonical references, versions, navigation, and owners where known. Check current behavior against each page and distinguish confirmed drift from suspected issues. Report issues with a page or section, evidence, and a suggested action such as keep, update, merge, move, or retire.
- **Update** — Make the requested changes at the canonical source. Follow affected links to check dependent pages, snippets, examples, screenshots, diagrams, and generated references. Use the existing generation process for generated docs. Preserve compatible versions and call out version-specific changes.
- **Reorganize** — Start with a map from existing pages to proposed destinations and identify which content to keep in each. When making authorized moves, update navigation, relative links, incoming references, and asset paths. Preserve public URLs with redirects or replacement links where the platform supports them.
- **Retire** — Identify what supersedes the page and who may still need the old version. Follow the project's archive and retention conventions. Verify links and navigation for any authorized removal.

Review the final diff against the agreed scope. Use existing lint, link, build, and preview commands. For a handoff, list changes with document links, any outstanding decisions or known stale areas, and checks performed. Note a practical review trigger for volatile pages, such as a contract change or release, when the project needs one.
