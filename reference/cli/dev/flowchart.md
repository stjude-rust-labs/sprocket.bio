---
description: "Render a WDL workflow as a Mermaid flowchart with the experimental sprocket dev flowchart command."
---

# `sprocket dev flowchart`

::: danger Caution
`sprocket dev flowchart` is experimental and may change in future releases.
:::

`sprocket dev flowchart` renders a WDL workflow as a diagram and prints it to standard output. The
only diagram type, and the default, is a [Mermaid](https://mermaid.js.org/) flowchart, which you can
paste into any tool that renders Mermaid.

```shell
sprocket dev flowchart example.wdl > example.mmd
```

## Options

| Option | Purpose |
| --- | --- |
| `-t`, `--type <TYPE>` | The diagram type. `mermaid` is the default and only value. |
| `-w`, `--workflow <WORKFLOW>` | The workflow to render. Required when the document defines more than one workflow, which WDL 1.4 allows. |
| `--depth <DEPTH>` | How many levels of called workflows to expand. Expansion is unlimited by default; `0` draws every called workflow as a plain node, and `1` expands only the workflows the rendered workflow calls directly. |

The source is a single WDL document, given as a path or URL, that defines at least one workflow.
Sprocket analyzes the document and its imports first and stops if either has an error, because
called workflows from imported documents are expanded too.

## Reading the diagram

Calls, scatters, and conditionals become nodes; declarations, inputs, and outputs do not. Edges
point from a statement to the statements that depend on it. A dashed edge into a scatter or
conditional means that only its body uses the dependency. A called workflow is drawn as a subgraph
of its own statements, up to the `--depth` limit.

For the [guided tour's workflow](/guided-tour/example.wdl){target="_self" download="example.wdl"},
`sprocket dev flowchart example.wdl` prints:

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

The scatter over `greetings` is drawn as a node that leads into a subgraph of its body, and the
`if (is_pirate)` conditional is a decision node whose `yes` edge leads to the aliased
`hello_pirate` call. An aliased call shows its task name below the alias.
