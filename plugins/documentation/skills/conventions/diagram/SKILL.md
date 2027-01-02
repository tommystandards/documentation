---
name: diagram
description: Use when adding, drawing or reviewing a Mermaid diagram, or deciding whether a Markdown page needs one.
metadata:
  covers-text: {"**/*.md": ["```mermaid", "-->", "->>", "subgraph ", "participant ", "classDef "]}
  covers-commands: ["draw-diagram", "uvx draw-diagram"]
  loads-on: {write: docs/export/README.md, text: "```mermaid"}
  not-on: {write: docs/export/README.md, text: One more line}
---

# Diagram

Owns when a page gets a diagram and how it is drawn.

Draw a diagram for what it tells the reader better than prose or a table can: which parts take part, where data lives, what moves between them in order, which answers lead where, and which states follow which. Put a linear sequence of stages or environments in a table, and a worked example in numbered steps, as the [page layout convention](../page-layout/SKILL.md) says. A project's README always gets one, as the [repository README convention](../repository-readme/SKILL.md) says.

Write each diagram in a fenced `mermaid` block and choose its kind by what it shows. A flowchart's source is its spec; any other diagram's is its block.

| Kind | Shows | Drawn by |
| --- | --- | --- |
| Boundary diagram | What is inside a system, what is outside, and what moves between them | `draw-diagram`, kind `boundary` |
| Decision flow | Questions, the answers to each, steps and outcomes | `draw-diagram`, kind `decision-flow` |
| `sequenceDiagram` | Messages between parts over time | Hand, with Mermaid's default layout |
| `stateDiagram-v2` | States and their transitions | Hand, with Mermaid's default layout |

Draw a process whose steps run in parallel as a `sequenceDiagram` with `par` blocks. Draw one idea per diagram: a current and a proposed design, or two alternatives, are separate diagrams.

## Making it clear

Draw for a reader who hasn't seen the page, the code or the conversation.

- Write each arrow of a sequence or boundary diagram so that it and the parts it joins make sense on their own: who does what to which thing, and why where the reader would ask. In any label, name the thing instead of writing "it" or "the answer", and explain a term the reader may not know or use plain words.
- Name each part by what it is, as in `Sam, a customer`.
- In a `sequenceDiagram`, follow one real case, the page's worked example where it has one, with its real names and values, from what started it to what came of it. Show one path, with one alternative at most, and put a choice between several outcomes in a decision flow or a table.
- Keep a `sequenceDiagram` to the parts and steps the reader would miss, about five parts and ten arrows at most. Draw a system as one part unless the diagram is about how its inner parts work together, and leave out inner workings, such as a check that passes, a lock or a reply that says nothing new.

```text
Instead of: charge(order, amount)   Write: Asks for £40 from Sam's card
Instead of: Keep the answer         Write: Saves which card Sam chose, to offer that card next time
Instead of: Asks for the lock       Write: Waits, because only one order can be charged at a time
```

```mermaid
sequenceDiagram
    participant S as Sam, a customer
    participant W as The shop's website
    participant B as Sam's bank
    S->>W: Buys a £40 lamp
    W->>B: Asks for £40 from Sam's card
    Note over W,B: The connection drops, so the shop can't tell whether Sam paid
    W->>B: Asks for the £40 again with the same order number, so Sam can't be charged twice
    B-->>W: Says Sam already paid the first time
    W-->>S: Confirms the lamp is on its way
```

## Drawing a flowchart

Draw both flowchart kinds with `draw-diagram`: write the spec, run it, and paste what it prints. Put the spec under the diagram in a `<details>` block summarised "Diagram spec", and change a diagram by editing its spec and drawing it again. A spec's ids are a letter, then letters, digits or `_`; a question has at least two answers; the start reaches every node, and every node reaches an outcome.

```sh
uvx --from "git+https://github.com/tommystandards/documentation#subdirectory=packages/draw-diagram" draw-diagram spec.toml
```

```toml
kind = "decision-flow"
start = { text = "A pull request is pushed", then = "checks" }
questions.checks = { text = "Do the checks pass?", answers = { yes = "merge", no = "fix" } }
steps.fix = { text = "The author fixes what failed and pushes again", then = "checks" }
outcomes.merge = { text = "Merge the pull request" }
```

```toml
kind = "boundary"
name = "Order service"
inside.api = { name = "HTTP API" }
inside.orders = { name = "Orders database", kind = "store" }
outside.developer = { name = "Developer", kind = "person" }
moves = [
    { source = "developer", target = "api", what = "submits an order", detail = "The developer submits an order over HTTP" },
    { source = "api", target = "orders", what = "stores the order", detail = "The API writes the order once" },
]
```

A part's `kind` is `service` (the default), `person`, `store` or `queue`.

## Check

Name what the diagram shows better than prose or a table, and check that its labels use the reader's words, as the [page layout convention](../page-layout/SKILL.md) says. With the page covered, check that every label is clear, that each arrow of a sequence or boundary diagram says, with the parts it joins, who does what to which thing, and that a `sequenceDiagram` has no arrow the reader wouldn't miss. Draw each flowchart's spec again and compare it with the page. Open the page on GitHub in light and dark themes and check that every label is whole and legible at page width and no line crosses a box it does not touch.
