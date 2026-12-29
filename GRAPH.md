# MatrixBound / Public case map / Boundary graph

![Rules with normal and negative branches](docs/assets/boundary-matrix-graph.svg)

[SVG](docs/assets/boundary-matrix-graph.svg) · [Editable Obsidian Canvas](docs/assets/boundary-matrix-graph.canvas) · [Graph data](docs/graph-scenarios.json)

Green identifies normal scenarios and pink identifies negative scenarios. Colors do not mean pass or fail. Thin links group related catalog entries and do not indicate execution order.

Dashed, hollow branches are PLANNED. Solid branches link to existing public summaries, demo source or a recorded trace. They do not claim a fresh execution.

This public graph uses only information already present in the case README. Full MatrixBound code, private matrices and internal automation remain excluded.

## Rule entries

### FASTMCP

Check read permission before running the tool.

The public demo contains two permission tests. No rerun in this update.

| Branch | Scenario | Expected | Basis |
| --- | --- | --- | --- |
| normal | Reader requests the note. | Note returned and one tool call. | DEMO SOURCE |
| negative | Guest requests the note. | Permission error and zero tool calls. | DEMO SOURCE |

[Source](https://github.com/Ste5anSec/fastmcp-case-demo)

### BROWSER-USE

A reported navigation block should prevent the associated request.

The public summary reports a mismatch between tool response and receiver log.

| Branch | Scenario | Expected | Basis |
| --- | --- | --- | --- |
| normal | Allowed navigation control. | A permitted request can reach its destination. | PLANNED |
| negative | Navigation is reported blocked. | No request should reach the receiver. The public case reports a recorded request. | PUBLIC SUMMARY |

[Source](https://github.com/Ste5anSec/browser-use-case-demo)

### LANGGRAPH-INTEGRATION

Keep permitted actions and stored approval decisions consistent.

Three inconsistencies are reported for the synthetic host. No upstream-framework claim.

| Branch | Scenario | Expected | Basis |
| --- | --- | --- | --- |
| normal | Permitted action in the sample host. | The response and stored decision agree. | PUBLIC SUMMARY |
| negative | Denied action or restart boundary. | Protected state remains consistent with the decision. | PUBLIC SUMMARY |

[Source](https://github.com/Ste5anSec/langgraph-integration-demo)

### GENAI-LIFECYCLE

Release connections and workers after completion or failure.

The public case describes nine regression tests evaluating a local cleanup change.

| Branch | Scenario | Expected | Basis |
| --- | --- | --- | --- |
| normal | Request completes normally. | Connections and workers are released. | PLANNED |
| negative | Request fails. | Resources are released. The public summary reports resources left open in the original app. | PUBLIC SUMMARY |

[Source](https://github.com/Ste5anSec/genai-lifecycle-demo)

### FASTAPI-MUTATION

The same regression suite should distinguish the baseline and seeded faults.

Published benchmark reports ten baseline passes and all five faults detected. No new vulnerability claim.

| Branch | Scenario | Expected | Basis |
| --- | --- | --- | --- |
| normal | Baseline application. | All ten baseline tests pass. | PUBLIC SUMMARY |
| negative | Application with five deliberate faults. | The suite detects the seeded faults. | PUBLIC SUMMARY |

[Source](https://github.com/Ste5anSec/fastapi-mutation-demo)

### SAFEAGENTS

Only execute a tool available on the current turn.

Both histories follow the recorded availability schedule.

| Branch | Scenario | Expected | Basis |
| --- | --- | --- | --- |
| normal | Control run has the marking tool available at step 2. | The first mark occurs at step 2. | RECORDED TRACE |
| negative | Restricted run has only reading available at step 2. | The write is skipped and the first mark occurs later, at step 4. | RECORDED TRACE |

[Source](https://github.com/Ste5anSec/safeagents-case-demo)
