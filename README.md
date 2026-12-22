# Skills Marketplace

A Codex plugin marketplace for reusable skills. Plugins are grouped by subject under `plugins/`.

## Install

```bash
codex plugin marketplace add themuku/skills-marketplace
codex plugin add plsxplainme@skills-marketplace
```

## Plugins

### Learning

- [Plsxplainme](plugins/learning/plsxplainme/) — code walkthroughs, medical lessons and exam practice.

### Documentation

- [Plsdocsme](plugins/documentation/plsdocsme/skills/plsdocsme/SKILL.md) helps you plan, write, and maintain project docs with optional diagrams, use cases, and examples.

```bash
codex plugin add plsdocsme@skills-marketplace
```

Try “Use `$plsdocsme:plsdocsme` to plan docs for engineers integrating this service. Give me a short outline and let me choose which flows and diagrams to include before drafting.”

## Add a plugin

1. Create `plugins/<category>/<plugin>/.codex-plugin/plugin.json`.
2. Put each skill in `plugins/<category>/<plugin>/skills/<skill>/SKILL.md`.
3. Add the plugin's path to `.agents/plugins/marketplace.json` and list it above.
4. Test locally with `codex plugin marketplace add /absolute/path/to/skills-marketplace`.
