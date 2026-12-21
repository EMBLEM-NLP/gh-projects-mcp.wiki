# GitHub Projects Toolkit Wiki

A map of how the toolkit reaches GitHub Projects, which pieces belong to this repository, and how to verify the result of a change.

## Start here

- [[Architecture and surface routes|Architecture-and-surface-routes]] — ChatGPT, Dot, local Codex, and managed Codex Cloud.
- [[Upstream tools and modalities|Upstream-tools-and-modalities]] — the command line, software development kit, Model Context Protocol, skill, agent, and hook.
- [[Evidence and change reconciliation|Evidence-and-change-reconciliation]] — the read-only completion check and the proposed webhook.
- [[Diagram rendering and maintenance|Diagram-rendering-and-maintenance]] — editable Mermaid, rendered SVG, and animation exports.

The [tool contract](https://github.com/EMBLEM-NLP/gh-projects-mcp/blob/main/contracts/tools.json) describes what the source declares. For a specific runtime, check the installed revision, actual route and caller scope, then verify the result on that surface. A tool listing or synthetic run is not proof of production availability.
