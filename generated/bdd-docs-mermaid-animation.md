<!-- qrtx:begin bdd-docs-mermaid-animation -->
### S1 (Q1)

| Node | Role | Source |
|---|---|---|
| `docs gen --animate-wiki` runs on a flow of three steps | user |  |
| src/core | compute | `src/core` |
| each step line reads `a E1@-->/1 label/ b` with ids `E1` to… | seed |  |

**S1 (Q1)**

1. `docs gen --animate-wiki` runs on a flow of three steps → src/core: WHEN `docs gen --animate-wiki` runs on a flow of three steps
2. src/core → each step line reads `a E1@-->|1 label| b` with ids `E1` to…: THEN each step line reads `a E1@-->|1 label| b` with ids `E1` to…

![S1 (Q1)](assets/generated/bdd_docs_mermaid_animation_s1__s1.svg)

```mermaid
flowchart LR
  when["`docs gen --animate-wiki` runs on a flow of three steps"]
  src_core["src/core"]
  then["each step line reads `a E1@-->/1 label/ b` with ids `E1` to…"]
  when -->|1 WHEN `docs gen --animate-wiki` runs on a flow of three steps| src_core
  src_core -->|2 THEN each step line reads `a E1@-->/1 label/ b` with ids `E1` to…| then
```

[Edit in draw.io](assets/generated/bdd_docs_mermaid_animation_s1.drawio)

### S7 (Q6)

| Node | Role | Source |
|---|---|---|
| a spec has a node with id `end` | user |  |
| src/core | compute | `src/core` |
| the Mermaid block names it with a prefix in its node line a… | seed |  |

**S7 (Q6)**

1. a spec has a node with id `end` → src/core: WHEN a spec has a node with id `end`
2. src/core → the Mermaid block names it with a prefix in its node line a…: THEN the Mermaid block names it with a prefix in its node line a…

![S7 (Q6)](assets/generated/bdd_docs_mermaid_animation_s7__s7.svg)

```mermaid
flowchart LR
  when["a spec has a node with id `end`"]
  src_core["src/core"]
  then["the Mermaid block names it with a prefix in its node line a…"]
  when -->|1 WHEN a spec has a node with id `end`| src_core
  src_core -->|2 THEN the Mermaid block names it with a prefix in its node line a…| then
```

[Edit in draw.io](assets/generated/bdd_docs_mermaid_animation_s7.drawio)

### S8 (Q4)

| Node | Role | Source |
|---|---|---|
| the architecture and workflow pages are generated with `--a… | user |  |
| src/core | compute | `src/core` |
| src/core/cli | compute | `src/core/cli` |
| their flow Mermaid blocks animate and their goldens are the… | seed |  |

**S8 (Q4)**

1. the architecture and workflow pages are generated with `--a… → src/core: WHEN the architecture and workflow pages are generated with `--a…
2. src/core → src/core/cli
3. src/core/cli → their flow Mermaid blocks animate and their goldens are the…: THEN their flow Mermaid blocks animate and their goldens are the…

![S8 (Q4)](assets/generated/bdd_docs_mermaid_animation_s8__s8.svg)

```mermaid
flowchart LR
  when["the architecture and workflow pages are generated with `--a…"]
  src_core["src/core"]
  src_core_cli["src/core/cli"]
  then["their flow Mermaid blocks animate and their goldens are the…"]
  when -->|1 WHEN the architecture and workflow pages are generated with `--a…| src_core
  src_core -->|2| src_core_cli
  src_core_cli -->|3 THEN their flow Mermaid blocks animate and their goldens are the…| then
```

[Edit in draw.io](assets/generated/bdd_docs_mermaid_animation_s8.drawio)

### S2 (Q1)

| Node | Role | Source |
|---|---|---|
| `docs gen` runs without the flag | user |  |
| src/core | compute | `src/core` |
| the Mermaid block is the same bytes as in the existing gold… | seed |  |

**S2 (Q1)**

1. `docs gen` runs without the flag → src/core: WHEN `docs gen` runs without the flag
2. src/core → the Mermaid block is the same bytes as in the existing gold…: THEN the Mermaid block is the same bytes as in the existing gold…

![S2 (Q1)](assets/generated/bdd_docs_mermaid_animation_s2__s2.svg)

```mermaid
flowchart LR
  when["`docs gen` runs without the flag"]
  src_core["src/core"]
  then["the Mermaid block is the same bytes as in the existing gold…"]
  when -->|1 WHEN `docs gen` runs without the flag| src_core
  src_core -->|2 THEN the Mermaid block is the same bytes as in the existing gold…| then
```

[Edit in draw.io](assets/generated/bdd_docs_mermaid_animation_s2.drawio)

### S3 (Q2)

| Node | Role | Source |
|---|---|---|
| `docs gen --animate-local` runs | user |  |
| src/core | compute | `src/core` |
| src/core/cli | compute | `src/core/cli` |
| the Mermaid block has no animation lines and the local page… | seed |  |

**S3 (Q2)**

1. `docs gen --animate-local` runs → src/core: WHEN `docs gen --animate-local` runs
2. src/core → src/core/cli
3. src/core/cli → the Mermaid block has no animation lines and the local page…: THEN the Mermaid block has no animation lines and the local page…

![S3 (Q2)](assets/generated/bdd_docs_mermaid_animation_s3__s3.svg)

```mermaid
flowchart LR
  when["`docs gen --animate-local` runs"]
  src_core["src/core"]
  src_core_cli["src/core/cli"]
  then["the Mermaid block has no animation lines and the local page…"]
  when -->|1 WHEN `docs gen --animate-local` runs| src_core
  src_core -->|2| src_core_cli
  src_core_cli -->|3 THEN the Mermaid block has no animation lines and the local page…| then
```

[Edit in draw.io](assets/generated/bdd_docs_mermaid_animation_s3.drawio)

### S4 (Q3)

| Node | Role | Source |
|---|---|---|
| `docs gen --animate-wiki` runs | user |  |
| src/core | compute | `src/core` |
| src/core/cli | compute | `src/core/cli` |
| its output has the Mermaid 11 warning, and every Mermaid li… | seed |  |

**S4 (Q3)**

1. `docs gen --animate-wiki` runs → src/core: WHEN `docs gen --animate-wiki` runs
2. src/core → src/core/cli
3. src/core/cli → its output has the Mermaid 11 warning, and every Mermaid li…: THEN its output has the Mermaid 11 warning, and every Mermaid li…

![S4 (Q3)](assets/generated/bdd_docs_mermaid_animation_s4__s4.svg)

```mermaid
flowchart LR
  when["`docs gen --animate-wiki` runs"]
  src_core["src/core"]
  src_core_cli["src/core/cli"]
  then["its output has the Mermaid 11 warning, and every Mermaid li…"]
  when -->|1 WHEN `docs gen --animate-wiki` runs| src_core
  src_core -->|2| src_core_cli
  src_core_cli -->|3 THEN its output has the Mermaid 11 warning, and every Mermaid li…| then
```

[Edit in draw.io](assets/generated/bdd_docs_mermaid_animation_s4.drawio)

### S5 (Q4)

| Node | Role | Source |
|---|---|---|
| a sequence spec is generated with `--animate-wiki` | user |  |
| src/core | compute | `src/core` |
| its Mermaid block is unchanged. | seed |  |

**S5 (Q4)**

1. a sequence spec is generated with `--animate-wiki` → src/core: WHEN a sequence spec is generated with `--animate-wiki`
2. src/core → its Mermaid block is unchanged.: THEN its Mermaid block is unchanged.

![S5 (Q4)](assets/generated/bdd_docs_mermaid_animation_s5__s5.svg)

```mermaid
flowchart LR
  when["a sequence spec is generated with `--animate-wiki`"]
  src_core["src/core"]
  then["its Mermaid block is unchanged."]
  when -->|1 WHEN a sequence spec is generated with `--animate-wiki`| src_core
  src_core -->|2 THEN its Mermaid block is unchanged.| then
```

[Edit in draw.io](assets/generated/bdd_docs_mermaid_animation_s5.drawio)

### S6 (Q5)

| Node | Role | Source |
|---|---|---|
| `docs gen --animate-wiki` runs and then `docs gen` runs | user |  |
| src/core | compute | `src/core` |
| src/core/cli | compute | `src/core/cli` |
| the second run's wiki page has no animation lines. | seed |  |

**S6 (Q5)**

1. `docs gen --animate-wiki` runs and then `docs gen` runs → src/core: WHEN `docs gen --animate-wiki` runs and then `docs gen` runs
2. src/core → src/core/cli
3. src/core/cli → the second run's wiki page has no animation lines.: THEN the second run's wiki page has no animation lines.

![S6 (Q5)](assets/generated/bdd_docs_mermaid_animation_s6__s6.svg)

```mermaid
flowchart LR
  when["`docs gen --animate-wiki` runs and then `docs gen` runs"]
  src_core["src/core"]
  src_core_cli["src/core/cli"]
  then["the second run's wiki page has no animation lines."]
  when -->|1 WHEN `docs gen --animate-wiki` runs and then `docs gen` runs| src_core
  src_core -->|2| src_core_cli
  src_core_cli -->|3 THEN the second run's wiki page has no animation lines.| then
```

[Edit in draw.io](assets/generated/bdd_docs_mermaid_animation_s6.drawio)
<!-- qrtx:end bdd-docs-mermaid-animation -->
