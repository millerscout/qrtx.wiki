<!-- qrtx:begin bdd-docs-qrtx-process-flow -->
### S1 (Q1)

| Node | Role | Source |
|---|---|---|
| the workflow page is generated | user |  |
| src/core | compute | `src/core` |
| the propose, apply and archive nodes each carry `opens` of … | seed |  |

**S1 (Q1)**

1. the workflow page is generated → src/core: WHEN the workflow page is generated
2. src/core → the propose, apply and archive nodes each carry `opens` of …: THEN the propose, apply and archive nodes each carry `opens` of …

![S1 (Q1)](assets/generated/bdd_docs_qrtx_process_flow_s1__s1.svg)

```mermaid
flowchart LR
  when["the workflow page is generated"]
  src_core["src/core"]
  then["the propose, apply and archive nodes each carry `opens` of …"]
  when -->|1 WHEN the workflow page is generated| src_core
  src_core -->|2 THEN the propose, apply and archive nodes each carry `opens` of …| then
```

[Edit in draw.io](assets/generated/bdd_docs_qrtx_process_flow_s1.drawio)

### S2 (Q2)

| Node | Role | Source |
|---|---|---|
| the local page of the workflow is open and the `/sdd-propos… | user |  |
| src/core | compute | `src/core` |
| the propose diagram is shown, and Back returns to the workf… | seed |  |

**S2 (Q2)**

1. the local page of the workflow is open and the `/sdd-propos… → src/core: WHEN the local page of the workflow is open and the `/sdd-propos…
2. src/core → the propose diagram is shown, and Back returns to the workf…: THEN the propose diagram is shown, and Back returns to the workf…

![S2 (Q2)](assets/generated/bdd_docs_qrtx_process_flow_s2__s2.svg)

```mermaid
flowchart LR
  when["the local page of the workflow is open and the `/sdd-propos…"]
  src_core["src/core"]
  then["the propose diagram is shown, and Back returns to the workf…"]
  when -->|1 WHEN the local page of the workflow is open and the `/sdd-propos…| src_core
  src_core -->|2 THEN the propose diagram is shown, and Back returns to the workf…| then
```

[Edit in draw.io](assets/generated/bdd_docs_qrtx_process_flow_s2.drawio)

### S3 (Q2)

| Node | Role | Source |
|---|---|---|
| the wiki page is written | user |  |
| src/core | compute | `src/core` |
| under the workflow diagram there is one line per opening bo… | seed |  |

**S3 (Q2)**

1. the wiki page is written → src/core: WHEN the wiki page is written
2. src/core → under the workflow diagram there is one line per opening bo…: THEN under the workflow diagram there is one line per opening bo…

![S3 (Q2)](assets/generated/bdd_docs_qrtx_process_flow_s3__s3.svg)

```mermaid
flowchart LR
  when["the wiki page is written"]
  src_core["src/core"]
  then["under the workflow diagram there is one line per opening bo…"]
  when -->|1 WHEN the wiki page is written| src_core
  src_core -->|2 THEN under the workflow diagram there is one line per opening bo…| then
```

[Edit in draw.io](assets/generated/bdd_docs_qrtx_process_flow_s3.drawio)

### S4 (Q3)

| Node | Role | Source |
|---|---|---|
| `LintSpec` runs on each inner diagram | user |  |
| src/core | compute | `src/core` |
| it passes under 12 nodes and 6 flows. | seed |  |

**S4 (Q3)**

1. `LintSpec` runs on each inner diagram → src/core: WHEN `LintSpec` runs on each inner diagram
2. src/core → it passes under 12 nodes and 6 flows.: THEN it passes under 12 nodes and 6 flows.

![S4 (Q3)](assets/generated/bdd_docs_qrtx_process_flow_s4__s4.svg)

```mermaid
flowchart LR
  when["`LintSpec` runs on each inner diagram"]
  src_core["src/core"]
  then["it passes under 12 nodes and 6 flows."]
  when -->|1 WHEN `LintSpec` runs on each inner diagram| src_core
  src_core -->|2 THEN it passes under 12 nodes and 6 flows.| then
```

[Edit in draw.io](assets/generated/bdd_docs_qrtx_process_flow_s4.drawio)

### S5 (Q4)

| Node | Role | Source |
|---|---|---|
| the test reads the commands of the inner diagrams | user |  |
| src/core/cli | compute | `src/core/cli` |
| each `qrtx change` and `qrtx sync` command is in the usage … | seed |  |

**S5 (Q4)**

1. the test reads the commands of the inner diagrams → src/core/cli: WHEN the test reads the commands of the inner diagrams
2. src/core/cli → each `qrtx change` and `qrtx sync` command is in the usage …: THEN each `qrtx change` and `qrtx sync` command is in the usage …

![S5 (Q4)](assets/generated/bdd_docs_qrtx_process_flow_s5__s5.svg)

```mermaid
flowchart LR
  when["the test reads the commands of the inner diagrams"]
  src_core_cli["src/core/cli"]
  then["each `qrtx change` and `qrtx sync` command is in the usage …"]
  when -->|1 WHEN the test reads the commands of the inner diagrams| src_core_cli
  src_core_cli -->|2 THEN each `qrtx change` and `qrtx sync` command is in the usage …| then
```

[Edit in draw.io](assets/generated/bdd_docs_qrtx_process_flow_s5.drawio)

### S6 (Q5)

| Node | Role | Source |
|---|---|---|
| a reader follows the "Drawing a process" section with a two… | user |  |
| `qrtx docs lint` accepts both files and `qrtx docs gen --ch… | seed |  |

**S6 (Q5)**

1. a reader follows the "Drawing a process" section with a two… → `qrtx docs lint` accepts both files and `qrtx docs gen --ch…: WHEN a reader follows the "Drawing a process" section with a two… → THEN `qrtx docs lint` accepts both files and `qrtx docs gen --ch…

![S6 (Q5)](assets/generated/bdd_docs_qrtx_process_flow_s6__s6.svg)

```mermaid
flowchart LR
  when["a reader follows the 'Drawing a process' section with a two…"]
  then["`qrtx docs lint` accepts both files and `qrtx docs gen --ch…"]
  when -->|1 WHEN a reader follows the 'Drawing a process' section with a two… → THEN `qrtx docs lint` accepts both files and `qrtx docs gen --ch…| then
```

[Edit in draw.io](assets/generated/bdd_docs_qrtx_process_flow_s6.drawio)

### S7 (Q6)

| Node | Role | Source |
|---|---|---|
| `docs gen` runs twice | user |  |
| src/core | compute | `src/core` |
| the workflow page and its assets are identical, and the exi… | seed |  |

**S7 (Q6)**

1. `docs gen` runs twice → src/core: WHEN `docs gen` runs twice
2. src/core → the workflow page and its assets are identical, and the exi…: THEN the workflow page and its assets are identical, and the exi…

![S7 (Q6)](assets/generated/bdd_docs_qrtx_process_flow_s7__s7.svg)

```mermaid
flowchart LR
  when["`docs gen` runs twice"]
  src_core["src/core"]
  then["the workflow page and its assets are identical, and the exi…"]
  when -->|1 WHEN `docs gen` runs twice| src_core
  src_core -->|2 THEN the workflow page and its assets are identical, and the exi…| then
```

[Edit in draw.io](assets/generated/bdd_docs_qrtx_process_flow_s7.drawio)

### S8 (Q1)

| Node | Role | Source |
|---|---|---|
| an `opens` of `WorkflowSpecs` names a diagram that is not i… | user |  |
| src/core | compute | `src/core` |
| `TestWorkflowDrilldown` fails, because generated specs neve… | seed |  |

**S8 (Q1)**

1. an `opens` of `WorkflowSpecs` names a diagram that is not i… → src/core: WHEN an `opens` of `WorkflowSpecs` names a diagram that is not i…
2. src/core → `TestWorkflowDrilldown` fails, because generated specs neve…: THEN `TestWorkflowDrilldown` fails, because generated specs neve…

![S8 (Q1)](assets/generated/bdd_docs_qrtx_process_flow_s8__s8.svg)

```mermaid
flowchart LR
  when["an `opens` of `WorkflowSpecs` names a diagram that is not i…"]
  src_core["src/core"]
  then["`TestWorkflowDrilldown` fails, because generated specs neve…"]
  when -->|1 WHEN an `opens` of `WorkflowSpecs` names a diagram that is not i…| src_core
  src_core -->|2 THEN `TestWorkflowDrilldown` fails, because generated specs neve…| then
```

[Edit in draw.io](assets/generated/bdd_docs_qrtx_process_flow_s8.drawio)

### S9 (Q2)

| Node | Role | Source |
|---|---|---|
| the workflow page is generated | user |  |
| src/core | compute | `src/core` |
| its local page `workflow.html` holds `data-opens` on the th… | seed |  |

**S9 (Q2)**

1. the workflow page is generated → src/core: WHEN the workflow page is generated
2. src/core → its local page `workflow.html` holds `data-opens` on the th…: THEN its local page `workflow.html` holds `data-opens` on the th…

![S9 (Q2)](assets/generated/bdd_docs_qrtx_process_flow_s9__s9.svg)

```mermaid
flowchart LR
  when["the workflow page is generated"]
  src_core["src/core"]
  then["its local page `workflow.html` holds `data-opens` on the th…"]
  when -->|1 WHEN the workflow page is generated| src_core
  src_core -->|2 THEN its local page `workflow.html` holds `data-opens` on the th…| then
```

[Edit in draw.io](assets/generated/bdd_docs_qrtx_process_flow_s9.drawio)
<!-- qrtx:end bdd-docs-qrtx-process-flow -->
