# MatrixBound — Case Study Demos

I’m Stefan Somin. I use MatrixBound to test security rules in APIs and AI-agent tools.

> **Full pipeline walkthrough.** I show the full MatrixBound implementation only in a live interview to protect my original work.

## Start with SafeAgents

Follow two runs of a five-step plan. The first write moves from step 2 to step 4, even though both runs end with the note marked. [Replay the trace](https://github.com/Ste5anSec/safeagents-case-demo) · [Read the ten recorded rows](https://github.com/Ste5anSec/safeagents-case-demo/blob/main/trace.csv) · [See the CI run](https://github.com/Ste5anSec/safeagents-case-demo/actions/runs/51852208324)

## Start with FastMCP

Follow one rule from the matrix to two Python tests and their CI output. [Run the demo](https://github.com/Ste5anSec/fastmcp-case-demo#run-it) · [Read the matrix](https://github.com/Ste5anSec/fastmcp-case-demo/blob/main/MATRIX.md) · [See the CI runs](https://github.com/Ste5anSec/fastmcp-case-demo/actions/workflows/checks.yml)

## Boundary graph

![Boundary graph with normal and negative scenario branches](docs/assets/boundary-matrix-graph.svg)

[Open the graph and scenario notes](GRAPH.md) · [SVG](docs/assets/boundary-matrix-graph.svg) · [Editable Canvas](docs/assets/boundary-matrix-graph.canvas)

Green = normal scenario. Pink = negative scenario. Dashed = planned. Colors indicate scenario type. Outcomes and their source are listed in the graph notes.

## Workflow

Define the expected behavior at a boundary. Check an ordinary action and a boundary case. Read the client's response and the tool's call log. GitHub Actions runs the tests and shows the observed output. [FastMCP workflow](https://github.com/Ste5anSec/fastmcp-case-demo/blob/main/.github/workflows/checks.yml)

## Case studies

- **SafeAgents.** A recorded five-step plan checks when a client can mark a note. Six offline tests compare the recorded calls with a SQLite replay. [SafeAgents case study](https://github.com/Ste5anSec/safeagents-case-demo)
- **FastMCP / MCP Python SDK.** On the original SDK, the client was still waiting at the two-second cutoff. An upstream proposal delivered the expected error within that window. [FastMCP case study](https://github.com/Ste5anSec/fastmcp-case-demo#case-study)
- **Browser Use.** A browser tool reported a navigation block while a controlled receiver logged a request. [Browser Use case study](https://github.com/Ste5anSec/browser-use-case-demo)
- **LangGraph integration.** Checks found three state consistency failures in a synthetic approval service. [LangGraph case study](https://github.com/Ste5anSec/langgraph-integration-demo)
- **Learn with GenAI.** Request failures left SQLite connections and workers open. I evaluated a local cleanup change with nine tests. [Resource lifecycle case study](https://github.com/Ste5anSec/genai-lifecycle-demo)
- **FastAPI.** Ten baseline tests passed. The same suite detected all five faults seeded in the test app. [Mutation benchmark](https://github.com/Ste5anSec/fastapi-mutation-demo)

[GitHub profile](https://github.com/Keedz1Off)

## Credits

The boundary graph and case structure draw on Sera5imSec's EKS project. [EKS Boundary Matrix CI](https://github.com/Sera5imSec/eks-boundary-matrix-ci)
