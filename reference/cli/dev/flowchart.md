---
description: "Render a WDL workflow as a Mermaid flowchart with the experimental sprocket dev flowchart command."
---

# `sprocket dev flowchart`

::: danger Caution
`sprocket dev flowchart` is experimental and may change in future releases.
:::

`sprocket dev flowchart` renders a WDL workflow as a [Mermaid](https://mermaid.js.org/) flowchart
and writes it to standard output:

```shell
sprocket dev flowchart example.wdl > example.mmd
```

The command takes a single WDL document (a local path or URL) containing at least one workflow.
Sprocket analyzes the document and its imports before generating the diagram, so analysis errors in
either will stop the command.

## Options

| Option | Purpose |
| --- | --- |
| `-t`, `--type <TYPE>` | Output diagram format. Currently only `mermaid` (the default) is supported. |
| `-w`, `--workflow <WORKFLOW>` | Workflow to render. Required when a WDL 1.4 document contains multiple workflows. |
| `--depth <DEPTH>` | Maximum nesting depth for expanding subworkflow calls. Unlimited by default; `0` renders each subworkflow call as a single node, and `1` expands only direct subworkflow calls. |

## Output structure

Nodes represent calls, scatters, and conditionals (inputs, outputs, and declarations are omitted).
Edges point from each statement to the statements that depend on it, with dashed edges indicating
dependencies used only inside a scatter or conditional body. Subworkflow calls expand into
subgraphs up to `--depth`.

Running `sprocket dev flowchart example.wdl` on the
[guided tour workflow](/guided-tour/example.wdl){target="_self" download="example.wdl"} produces:

```mermaid
---
title: main
---
flowchart TD
    n0@{ shape: procs, label: "scatter (greeting)" }
    subgraph n1["scatter (greeting)"]
        n2["say_hello"]
    end
    n0 --> n1
    n3{"is_pirate"}
    n4["hello_pirate<br/><i>say_hello</i>"]
    n3 -->|"yes"| n4
```

Here the `scatter` node connects to a subgraph containing its body, and the `if (is_pirate)`
decision node connects via its `yes` branch to `hello_pirate`. Aliased calls show the underlying
task name below the alias.
