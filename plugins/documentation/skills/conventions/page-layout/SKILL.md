---
name: page-layout
description: Use when writing, restructuring or reviewing a vision, requirements, design or decision page.
---

# Page layout

Owns the layout of a vision, requirements, design or decision page, as the [document kinds index](../document-kinds/SKILL.md) names them, so a reader can scan it, stop with the main point, and come back for detail.

- Open with a table of the facts a reader checks first, such as status, owner, scope and date, then an "In 30 seconds" list of three to five bullets that carry the point.
- Give each subject a numbered `##` section, separate sections with a `---` rule, and number subsections `### 2.1`. Link every cross-reference where it appears, with the destination's subject as the link text.
- Write a design, a brief included, step by step, shallow before deep: the main diagram first where the design has what the [diagram convention](../diagram/SKILL.md) says only a diagram shows, then a full design's decisions table, then a worked example as numbered steps with nested bullets, then the rest. A design without a diagram says so in its facts table, naming what shows its parts and flow instead: `| Diagram | None: one program changes, and the steps in section 2 show it |`. `check-docs` fails a Proposed design with neither.
- In a full design, the facts table links the requirements and the "In 30 seconds" list says how it works. With `## 1`, which holds the main diagram and the table of decisions [`design:approach`](https://github.com/tommystandards/design/blob/main/plugins/design/skills/conventions/approach/SKILL.md) names, they are the **high-level design**. `## 2` on is the detail, opening with the worked example.
- Name each thing, in the text and diagram labels, in its reader's words rather than a type name or a coined term, and define each term where it first appears. Use a code name only where the text means that code, and in a design only after the worked example.
- Show one example each of what the reader will see: the output, the saved data or the command.
- Put items of the same shape, such as options, problems, decisions, risks or owners, in a table whose headers name the comparison. Use bullets for short independent points, and break any paragraph or bullet longer than three lines. Put option detail and question-and-answer pairs in `<details>` blocks, each summarised by its question or topic. Draw any flow by the [diagram convention](../diagram/SKILL.md).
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

(Where the diagram convention calls for one, the boundary diagram, drawn by `draw-diagram`.)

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

## 3. Options

<details>
<summary>Why retain an event journal?</summary>

| Option | Recovery | Decision |
| --- | --- | --- |
| Durable journal | Replay missed events | Chosen |
| Direct delivery | Caller retries each failure | Rejected: a caller loses events it doesn't retry |

</details>

---

## 4. Open questions

- [ ] Retention period for the event journal (owner: Ana)

Sources: [Order event contract](./order-event-contract.md), read 23 Oct 2026.
````

## Check

Check that the opening table and "In 30 seconds" list alone carry the point, that a design leads with the main diagram where it has what the diagram convention says only a diagram shows, then with a full design's decisions table, then with a worked example, before the rest, that a design without a diagram gives a reason the diagram convention supports, that a full design's high-level design links the requirements and says how it works, that each thing is named in its reader's words and every term defined where it first appears, that the page shows what the reader will see, that no paragraph or bullet runs past three lines, and that each section link lands on its heading in the rendered page.
