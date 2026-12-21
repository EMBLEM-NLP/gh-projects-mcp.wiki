# Evidence and change reconciliation

```mermaid
sequenceDiagram
    actor U as Person in GitHub
    participant G as GitHub
    participant H as Read-only harness
    participant E as Evidence record
    U->>G: Update Project Status or close an issue
    H->>G: Read complete current snapshot
    H->>E: Compare prior snapshot and match scoped evidence
    alt Evidence verified
        H-->>U: Report result and link to proof
    else Evidence missing or partial
        H-->>U: Flag gap without reopening
    end
```

A Project Status and a repository issue state are different observations. Neither establishes that work was delivered. A merge can prove that code landed without establishing deployment or runtime behavior. Mark superseded work separately and link its replacement; do not invent missing timestamps or actors.

The [read-only evidence pilot](https://github.com/EMBLEM-NLP/gh-projects-mcp/pull/135) compares complete exported snapshots and structured evidence. A verified, deduplicated [GitHub webhook](https://docs.github.com/en/webhooks/webhook-events-and-payloads#projects_v2_item) could trigger a fresh read in a later iteration. It is not part of this pilot. No automatic closure, reopening, or status edit is implied.
