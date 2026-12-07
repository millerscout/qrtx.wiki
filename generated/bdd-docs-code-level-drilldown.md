<!-- qrtx:begin bdd-docs-code-level-drilldown -->
### S1 (Q1)

| Node | Role | Source |
|---|---|---|
| `docs gen` runs on a repository with a package of three non… | user |  |
| src/core | compute | `src/core` |
| the output holds a code diagram of that package with three … | seed |  |

**S1 (Q1)**

1. `docs gen` runs on a repository with a package of three non… → src/core: WHEN `docs gen` runs on a repository with a package of three non…
2. src/core → the output holds a code diagram of that package with three …: THEN the output holds a code diagram of that package with three …

![S1 (Q1)](assets/generated/bdd_docs_code_level_drilldown_s1__s1.svg)

```mermaid
flowchart LR
  when["`docs gen` runs on a repository with a package of three non…"]
  src_core["src/core"]
  then["the output holds a code diagram of that package with three …"]
  when -->|1 WHEN `docs gen` runs on a repository with a package of three non…| src_core
  src_core -->|2 THEN the output holds a code diagram of that package with three …| then
```

[Edit in draw.io](assets/generated/bdd_docs_code_level_drilldown_s1.drawio)

### S2 (Q2)

| Node | Role | Source |
|---|---|---|
| the local page of the architecture is open and the reader c… | user |  |
| src/core | compute | `src/core` |
| the code diagram is shown, and Back returns to the architec… | seed |  |

**S2 (Q2)**

1. the local page of the architecture is open and the reader c… → src/core: WHEN the local page of the architecture is open and the reader c…
2. src/core → the code diagram is shown, and Back returns to the architec…: THEN the code diagram is shown, and Back returns to the architec…

![S2 (Q2)](assets/generated/bdd_docs_code_level_drilldown_s2__s2.svg)

```mermaid
flowchart LR
  when["the local page of the architecture is open and the reader c…"]
  src_core["src/core"]
  then["the code diagram is shown, and Back returns to the architec…"]
  when -->|1 WHEN the local page of the architecture is open and the reader c…| src_core
  src_core -->|2 THEN the code diagram is shown, and Back returns to the architec…| then
```

[Edit in draw.io](assets/generated/bdd_docs_code_level_drilldown_s2.drawio)

### S3 (Q3)

| Node | Role | Source |
|---|---|---|
| a package has 15 Go files | user |  |
| src/core | compute | `src/core` |
| its code diagram has 11 file boxes and one box `4 more file… | seed |  |

**S3 (Q3)**

1. a package has 15 Go files → src/core: WHEN a package has 15 Go files
2. src/core → its code diagram has 11 file boxes and one box `4 more file…: THEN its code diagram has 11 file boxes and one box `4 more file…

![S3 (Q3)](assets/generated/bdd_docs_code_level_drilldown_s3__s3.svg)

```mermaid
flowchart LR
  when["a package has 15 Go files"]
  src_core["src/core"]
  then["its code diagram has 11 file boxes and one box `4 more file…"]
  when -->|1 WHEN a package has 15 Go files| src_core
  src_core -->|2 THEN its code diagram has 11 file boxes and one box `4 more file…| then
```

[Edit in draw.io](assets/generated/bdd_docs_code_level_drilldown_s3.drawio)

### S4 (Q4)

| Node | Role | Source |
|---|---|---|
| `docs gen` runs twice | user |  |
| src/core | compute | `src/core` |
| every code diagram and the local page are identical. | seed |  |

**S4 (Q4)**

1. `docs gen` runs twice → src/core: WHEN `docs gen` runs twice
2. src/core → every code diagram and the local page are identical.: THEN every code diagram and the local page are identical.

![S4 (Q4)](assets/generated/bdd_docs_code_level_drilldown_s4__s4.svg)

```mermaid
flowchart LR
  when["`docs gen` runs twice"]
  src_core["src/core"]
  then["every code diagram and the local page are identical."]
  when -->|1 WHEN `docs gen` runs twice| src_core
  src_core -->|2 THEN every code diagram and the local page are identical.| then
```

[Edit in draw.io](assets/generated/bdd_docs_code_level_drilldown_s4.drawio)

### S5 (Q5)

| Node | Role | Source |
|---|---|---|
| every file of a package fails to parse, for example a broke… | user |  |
| src/core | compute | `src/core` |
| no code diagram is written for it, its box opens nothing, t… | seed |  |

**S5 (Q5)**

1. every file of a package fails to parse, for example a broke… → src/core: WHEN every file of a package fails to parse, for example a broke…
2. src/core → no code diagram is written for it, its box opens nothing, t…: THEN no code diagram is written for it, its box opens nothing, t…

![S5 (Q5)](assets/generated/bdd_docs_code_level_drilldown_s5__s5.svg)

```mermaid
flowchart LR
  when["every file of a package fails to parse, for example a broke…"]
  src_core["src/core"]
  then["no code diagram is written for it, its box opens nothing, t…"]
  when -->|1 WHEN every file of a package fails to parse, for example a broke…| src_core
  src_core -->|2 THEN no code diagram is written for it, its box opens nothing, t…| then
```

[Edit in draw.io](assets/generated/bdd_docs_code_level_drilldown_s5.drawio)

### S7 (Q5)

| Node | Role | Source |
|---|---|---|
| one file of a package has an error in a function body | user |  |
| src/core | compute | `src/core` |
| that package still gets its code diagram with all its files… | seed |  |

**S7 (Q5)**

1. one file of a package has an error in a function body → src/core: WHEN one file of a package has an error in a function body
2. src/core → that package still gets its code diagram with all its files…: THEN that package still gets its code diagram with all its files…

![S7 (Q5)](assets/generated/bdd_docs_code_level_drilldown_s7__s7.svg)

```mermaid
flowchart LR
  when["one file of a package has an error in a function body"]
  src_core["src/core"]
  then["that package still gets its code diagram with all its files…"]
  when -->|1 WHEN one file of a package has an error in a function body| src_core
  src_core -->|2 THEN that package still gets its code diagram with all its files…| then
```

[Edit in draw.io](assets/generated/bdd_docs_code_level_drilldown_s7.drawio)

### S8 (Q7)

| Node | Role | Source |
|---|---|---|
| `src/core-cli` and `src/core_cli` are both packages | user |  |
| src/core | compute | `src/core` |
| their code specs have different ids, each box opens its own… | seed |  |

**S8 (Q7)**

1. `src/core-cli` and `src/core_cli` are both packages → src/core: WHEN `src/core-cli` and `src/core_cli` are both packages
2. src/core → their code specs have different ids, each box opens its own…: THEN their code specs have different ids, each box opens its own…

![S8 (Q7)](assets/generated/bdd_docs_code_level_drilldown_s8__s8.svg)

```mermaid
flowchart LR
  when["`src/core-cli` and `src/core_cli` are both packages"]
  src_core["src/core"]
  then["their code specs have different ids, each box opens its own…"]
  when -->|1 WHEN `src/core-cli` and `src/core_cli` are both packages| src_core
  src_core -->|2 THEN their code specs have different ids, each box opens its own…| then
```

[Edit in draw.io](assets/generated/bdd_docs_code_level_drilldown_s8.drawio)

### S9 (Q7)

| Node | Role | Source |
|---|---|---|
| `docs gen` runs with the LLM prose step enabled | user |  |
| src/core | compute | `src/core` |
| the prompt holds only the architecture specs, not the code … | seed |  |

**S9 (Q7)**

1. `docs gen` runs with the LLM prose step enabled → src/core: WHEN `docs gen` runs with the LLM prose step enabled
2. src/core → the prompt holds only the architecture specs, not the code …: THEN the prompt holds only the architecture specs, not the code …

![S9 (Q7)](assets/generated/bdd_docs_code_level_drilldown_s9__s9.svg)

```mermaid
flowchart LR
  when["`docs gen` runs with the LLM prose step enabled"]
  src_core["src/core"]
  then["the prompt holds only the architecture specs, not the code …"]
  when -->|1 WHEN `docs gen` runs with the LLM prose step enabled| src_core
  src_core -->|2 THEN the prompt holds only the architecture specs, not the code …| then
```

[Edit in draw.io](assets/generated/bdd_docs_code_level_drilldown_s9.drawio)

### S10 (Q1)

| Node | Role | Source |
|---|---|---|
| a package has two files whose names normalise to the same i… | user |  |
| src/core | compute | `src/core` |
| their boxes have different ids. | seed |  |

**S10 (Q1)**

1. a package has two files whose names normalise to the same i… → src/core: WHEN a package has two files whose names normalise to the same i…
2. src/core → their boxes have different ids.: THEN their boxes have different ids.

![S10 (Q1)](assets/generated/bdd_docs_code_level_drilldown_s10__s10.svg)

```mermaid
flowchart LR
  when["a package has two files whose names normalise to the same i…"]
  src_core["src/core"]
  then["their boxes have different ids."]
  when -->|1 WHEN a package has two files whose names normalise to the same i…| src_core
  src_core -->|2 THEN their boxes have different ids.| then
```

[Edit in draw.io](assets/generated/bdd_docs_code_level_drilldown_s10.drawio)

### S6 (Q6)

| Node | Role | Source |
|---|---|---|
| the repository has 400 packages | user |  |
| src/core | compute | `src/core` |
| 60 code diagrams are written, for the 60 most imported pack… | seed |  |

**S6 (Q6)**

1. the repository has 400 packages → src/core: WHEN the repository has 400 packages
2. src/core → 60 code diagrams are written, for the 60 most imported pack…: THEN 60 code diagrams are written, for the 60 most imported pack…

![S6 (Q6)](assets/generated/bdd_docs_code_level_drilldown_s6__s6.svg)

```mermaid
flowchart LR
  when["the repository has 400 packages"]
  src_core["src/core"]
  then["60 code diagrams are written, for the 60 most imported pack…"]
  when -->|1 WHEN the repository has 400 packages| src_core
  src_core -->|2 THEN 60 code diagrams are written, for the 60 most imported pack…| then
```

[Edit in draw.io](assets/generated/bdd_docs_code_level_drilldown_s6.drawio)
<!-- qrtx:end bdd-docs-code-level-drilldown -->
