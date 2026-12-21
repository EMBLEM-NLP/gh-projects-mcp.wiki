# Architecture and surface routes

```mermaid
flowchart LR
    H["💬 ChatGPT<br/>● Dot"] --> A[Configured app or connector]
    A --> T[Secure tunnel when using a Mac-hosted app]
    T --> M[Our Projects service]
    H -. Separate connector option .-> X[Hosted GitHub connector]
    X --> G
    G@{ img: "https://raw.githubusercontent.com/primer/octicons/main/icons/mark-github-24.svg", label: "GitHub Projects and repository data", pos: "b", h: 28, constraint: "on" }
    L[Local Codex] --> C[Configured local CLI or MCP]
    C --> M
    M --> G
    K[Managed Codex Cloud] --> W[Separate workspace and configured tools]
    W -. Verify independently .-> G
    A -. Isolated experiment .-> F[Code Mode synthetic pilot]
```

- **Direct connector:** The project server uses the GitHub command-line interface or direct GitHub application programming interfaces, according to its backend configuration.
- **Separate hosted connector:** It has a different tool surface; do not assume its backend is the public GitHub Model Context Protocol server.
- **Local Codex:** Command execution and local Model Context Protocol calls are different paths. Check the invocation log to know which was used.
- **Managed Codex Cloud:** A separate environment does not inherit Mac permissions or tool registration. Verify the actual run, not just repository visibility.
- **Code Mode:** The isolated synthetic pilot does not establish production access or authorize writes. One tunnel can transport both reads and writes; access is enforced by the server.

[Deployment guide](https://github.com/EMBLEM-NLP/gh-projects-mcp/blob/main/docs/DEPLOYMENT.md) · [Runtime capabilities](https://github.com/EMBLEM-NLP/gh-projects-mcp/blob/main/docs/CAPABILITIES.md) · [Issue #81: Cloudflare Code Mode: verify one-tunnel Projects parity](https://github.com/EMBLEM-NLP/gh-projects-mcp/issues/81)
