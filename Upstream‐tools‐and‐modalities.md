# Upstream tools and modalities

```mermaid
flowchart TD
    S[Skill: guides tool choice] --> M[Our MCP server]
    A[Agent: coordinates scoped work] --> M
    C[Our CLI and JavaScript SDK] --> T[Shared tool contract]
    M --> T
    T --> G[Official GitHub CLI or direct GitHub API]
    U[GitHub official MCP server] --> D[GitHub data]
    G --> D
    H[Git hook and CI] --> E[Validate links in files]
    V[Vault Brain] --> O[Retrieve Open Knowledge Format documentation]
```

| Operation | Our tool | GitHub command-line equivalent |
|---|---|---|
| List Projects | `gh_project_list` | `gh project list` |
| Read a Project | `gh_project_view` | `gh project view` |
| List project items | `gh_project_item_list` | `gh project item-list` |
| Update a project item field | `gh_project_item_edit` | `gh project item-edit` |

CLI means command-line interface; SDK means software development kit; MCP means Model Context Protocol. The upstream equivalents are not invocation evidence. A skill and an agent do not themselves grant credentials; a Git hook is not a GitHub webhook.

[Our source contract](https://github.com/EMBLEM-NLP/gh-projects-mcp/blob/main/contracts/tools.json) · [GitHub CLI source](https://github.com/cli/cli) · [GitHub official MCP server](https://github.com/github/github-mcp-server) · [Vault Brain](https://github.com/EMBLEM-NLP/vault-brain)
