---
name: page-layout
description: Use when writing, restructuring or reviewing a vision, requirements, design or decision page.
metadata:
  covers-files: ["designs/**/*.md", "VISION.md"]
  loads-on: {write: designs/export.md}
  not-on: {write: docs/export/README.md}
---

# Page layout

Owns the layout of a vision, requirements, design or decision page, as the [document kinds index](../document-kinds/SKILL.md) names them, so a reader can scan it, stop with the main point, and come back for detail.

- Open with a table of the facts a reader checks first, such as status, owner, scope and date, then an "In 30 seconds" list of three to five bullets that carry the point.
- Give each subject a numbered `##` section, separate sections with a `---` rule, and number subsections `### 2.1`. Link every cross-reference where it appears, with the destination's subject as the link text.
- Lead a requirements or design page with its main diagram where the page has what the [diagram convention](../diagram/SKILL.md) says a diagram tells better. One without a diagram says so in its facts table, naming what shows its parts and flow instead: `| Diagram | None: one program changes, and the steps in section 2 show it |`. `check-docs` fails a Proposed design with neither.
- Write a design as a story, step by step, shallow before deep: the main diagram, then the key code [`design:approach`](https://github.com/tommystandards/design/blob/main/plugins/design/skills/conventions/approach/SKILL.md) names, then a full design's decisions table, then a worked example as numbered steps with nested bullets, then the rest. A brief puts its requirements after the diagram and opens its approach with the key code. A design without key code says why in its facts table: `| Code | None: only the review steps change |`.
- Use a code snippet or a diagram in place of words wherever it tells that part of the story better, and neither for its own sake. Show a file layout as a tree, with each file's job beside it, and give a snippet short comments and bullets for what the code can't say, such as why, with no prose repeating it. Show one example each of what the reader will see: the output, the saved data or the command.
- In a full design, the facts table links the requirements and the "In 30 seconds" list says how it works. With `## 1`, which holds the main diagram, the key code and the table of decisions `design:approach` names, they are the **high-level design**. `## 2` on is the detail, opening with the worked example.
- Name each thing, in the text and diagram labels, in its reader's words rather than a type name or a coined term, and define each term where it first appears. Use a code name in the text only where it means that code, and in a code block the names the code will have.
- Put items of the same shape, such as options, problems, decisions, risks or owners, in a table whose headers name the comparison. Write every other point as a short bullet in plain words, and break any paragraph or bullet longer than three lines. Put option detail and question-and-answer pairs in `<details>` blocks, each summarised by its question or topic. Draw any flow by the [diagram convention](../diagram/SKILL.md).
- Lay out a full design as below. A brief is one page, with numbered sections or a glossary only where it needs them, as [`design:approach`](https://github.com/tommystandards/design/blob/main/plugins/design/skills/conventions/approach/SKILL.md) says.
- Give each requirements, design or decision page in the repository one of the statuses `design:approach` owns, with the date it took it; one in an employer home takes the status its team's lifecycle gives, with Built written as `design:approach` says. The vision carries none: its changes are dated decisions.
- List open questions as a task list with an owner each. Put the glossary last, then the sources and the date they were read.

````markdown
# Order service redesign

| Fact | Value |
| --- | --- |
| Status | Accepted 21 Oct 2026 |
| Owner | Payments team |
| Requirements | [Order service requirements](./requirements.md) |

### In 30 seconds

- The API takes an order and answers at once; a worker stores it.
- One order id keys it in every service, so a retry changes nothing.
- A journal keeps each order event for replay.

---

## 1. How an order moves

```mermaid
---
config:
  markdownAutoWrap: false
  flowchart:
    wrappingWidth: 400
---
flowchart TB
    developer(["Developer"]):::outside
    subgraph boundary["Order service"]
        api["Order API"]:::inside
        queue[["Order queue"]]:::inside
        worker["Order worker"]:::inside
        orders[("Orders database")]:::inside
    end

    developer -->|"1 submits an order"| api
    api -->|"2 queues the order"| queue
    queue -->|"3 hands over<br>the order"| worker
    worker -->|"4 stores the<br>order once"| orders

    classDef inside fill:#1F6FEB,stroke:#0B3D91,color:#FFFFFF
    classDef outside fill:#F2CC60,stroke:#9A6700,color:#1F2328
```

| # | What moves |
| --- | --- |
| 1 | The developer submits an order and gets its id back at once |
| 2 | The API queues the order under that id |
| 3 | The queue hands the order to the worker, again after a failure |
| 4 | The worker stores the order and its journal event together, once for each id |

<details>
<summary>Diagram spec</summary>

(The spec `draw-diagram` drew it from.)

</details>

### 1.1 Key code

```text
src/
├── domain/orders.rs     # new: an order, its id and the store it needs
├── http/orders.rs       # changed: queues the order, then answers with its id
├── postgres/orders.rs   # new: stores an order and its journal event together
└── worker.rs            # new: takes each queued order and stores it
migrations/
└── 0007_orders.sql      # new: the orders and journal tables
```

```rust
/// An order, under the one id every service uses.
pub struct Order {
    id: OrderId,
    lines: Vec<OrderLine>,
}

/// What storing an order did.
pub enum Stored {
    New,
    AlreadyThere,
}

pub trait OrderStore {
    /// Stores the order and its journal event in one transaction.
    fn store(&self, order: &Order) -> Result<Stored, StoreOrderError>;
}
```

- `AlreadyThere` is a success, so a retry ends quietly.

### 1.2 Decisions

| Decision | Status | Why | What it affects |
| --- | --- | --- | --- |
| One order id replaces each service's own | Decided | A retry makes no duplicate | Shared data: stored orders are rewritten |
| Events are kept in a journal | Decided | Missed events can be replayed | Cost: more storage |

---

## 2. Worked example

1. **The developer submits an order.**
   - The API answers `202 Accepted` with `{"order": "ord_81"}`.
2. **The worker stores it once.**
   - A retry with `ord_81` changes nothing.

---

## 3. Storing an order once

```sql
INSERT INTO orders (id, lines) VALUES ($1, $2) ON CONFLICT (id) DO NOTHING;
```

- No row inserted means a retry, so the worker writes no journal event.

---

## 4. Options

<details>
<summary>Why retain an event journal?</summary>

| Option | Recovery | Decision |
| --- | --- | --- |
| Durable journal | Replay missed events | Chosen |
| Direct delivery | Caller retries each failure | Rejected: a caller loses events it doesn't retry |

</details>

---

## 5. Open questions

- [ ] Retention period for the event journal (owner: Ana)

Sources: [Order event contract](./order-event-contract.md), read 23 Oct 2026.
````

## Check

Check that the opening table and "In 30 seconds" list alone carry the point, that a requirements or design page leads with the main diagram, or gives a reason the diagram convention supports, that a design then shows its key code or says why it has none, then a full design's decisions table and a worked example, in the order above, before the rest, that each snippet and diagram tells its part better than words would and no prose repeats it, that a full design's high-level design links the requirements and says how it works, that each thing is named in its reader's words and every term defined where it first appears, that the page shows what the reader will see, that no paragraph or bullet runs past three lines, and that each section link lands on its heading in the rendered page.
