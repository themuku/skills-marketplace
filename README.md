# Skills Marketplace

A Codex plugin marketplace for reusable skills.

## Install

```bash
codex plugin marketplace add themuku/skills-marketplace
codex plugin add plsxplainme@skills-marketplace
```

## Plugins

| Plugin | Skills |
| --- | --- |
| [Plsxplainme](plugins/plsxplainme/) | Code walkthroughs, medical lessons and exam practice |

## Add a plugin

1. Put the plugin in `plugins/<name>/` with a `.codex-plugin/plugin.json` and its `skills/` directory.
2. Add an entry to `.agents/plugins/marketplace.json` pointing to `./plugins/<name>`.
3. Test locally with `codex plugin marketplace add /absolute/path/to/skills-marketplace`.
