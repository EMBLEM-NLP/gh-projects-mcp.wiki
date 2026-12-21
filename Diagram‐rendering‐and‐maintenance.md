# Diagram rendering and maintenance

This wiki uses three views: a left-to-right flowchart for surface routes, a top-down flowchart for tooling ownership, and a sequence diagram for evidence handoffs. A rendered cross-functional swimlane can show the same handoffs with fixed horizontal lanes.

Keep Mermaid source editable in Markdown. To export a source file to vector graphics with [Mermaid CLI](https://github.com/mermaid-js/mermaid-cli#usage):

```sh
mmdc -i architecture.mmd -o architecture.svg
```

Use a pinned renderer for a repeatable build. Use only permitted brand assets; neutral role icons are a portable fallback. Check the rendered output for spacing, accessibility, and legibility. For motion, reveal one handoff at a time, label proposed behavior, and export a GIF or MP4.

[GitHub diagram support](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams) · [Mermaid flowchart syntax](https://mermaid.js.org/syntax/flowchart.html)
