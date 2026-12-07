<!-- qrtx:begin bdd-docs-page-ux -->
### S1 (Q1)

| Node | Role | Source |
|---|---|---|
| a page has boxes that open diagrams | user |  |
| src/core | compute | `src/core` |
| its HTML has no `id="back"`, no `id="up"` and no "Diagram" … | seed |  |

#### S1 (Q1)

1. a page has boxes that open diagrams → src/core: WHEN a page has boxes that open diagrams
2. src/core → its HTML has no `id="back"`, no `id="up"` and no "Diagram" …: THEN its HTML has no `id="back"`, no `id="up"` and no "Diagram" …

![S1 (Q1)](assets/generated/bdd_docs_page_ux_s1__s1.svg)

```mermaid
flowchart LR
  when["a page has boxes that open diagrams"]
  src_core["src/core"]
  then["its HTML has no `id='back'`, no `id='up'` and no 'Diagram' …"]
  when -->|1 WHEN a page has boxes that open diagrams| src_core
  src_core -->|2 THEN its HTML has no `id='back'`, no `id='up'` and no 'Diagram' …| then
```

[Edit in draw.io](assets/generated/bdd_docs_page_ux_s1.drawio)

### S2 (Q1)

| Node | Role | Source |
|---|---|---|
| the reader loads `architecture.html#<code view>` from a link | user |  |
| src/core | compute | `src/core` |
| the breadcrumb shows the overview, the part and the code vi… | seed |  |

#### S2 (Q1)

1. the reader loads `architecture.html#<code view>` from a link → src/core: WHEN the reader loads `architecture.html#<code view>` from a link
2. src/core → the breadcrumb shows the overview, the part and the code vi…: THEN the breadcrumb shows the overview, the part and the code vi…

![S2 (Q1)](assets/generated/bdd_docs_page_ux_s2__s2.svg)

```mermaid
flowchart LR
  when["the reader loads `architecture.html#<code view>` from a link"]
  src_core["src/core"]
  then["the breadcrumb shows the overview, the part and the code vi…"]
  when -->|1 WHEN the reader loads `architecture.html#<code view>` from a link| src_core
  src_core -->|2 THEN the breadcrumb shows the overview, the part and the code vi…| then
```

[Edit in draw.io](assets/generated/bdd_docs_page_ux_s2.drawio)

### S3 (Q2)

| Node | Role | Source |
|---|---|---|
| the reader clicks a box and presses the browser's Back | user |  |
| src/core | compute | `src/core` |
| the earlier view shows again with the zoom it had, and Forw… | seed |  |

#### S3 (Q2)

1. the reader clicks a box and presses the browser's Back → src/core: WHEN the reader clicks a box and presses the browser's Back
2. src/core → the earlier view shows again with the zoom it had, and Forw…: THEN the earlier view shows again with the zoom it had, and Forw…

![S3 (Q2)](assets/generated/bdd_docs_page_ux_s3__s3.svg)

```mermaid
flowchart LR
  when["the reader clicks a box and presses the browser's Back"]
  src_core["src/core"]
  then["the earlier view shows again with the zoom it had, and Forw…"]
  when -->|1 WHEN the reader clicks a box and presses the browser's Back| src_core
  src_core -->|2 THEN the earlier view shows again with the zoom it had, and Forw…| then
```

[Edit in draw.io](assets/generated/bdd_docs_page_ux_s3.drawio)

### S4 (Q3)

| Node | Role | Source |
|---|---|---|
| a spec has one picture | user |  |
| src/core | compute | `src/core` |
| no tab row is written; WHEN it has two to four flows THEN a… | seed |  |

#### S4 (Q3)

1. a spec has one picture → src/core: WHEN a spec has one picture
2. src/core → no tab row is written; WHEN it has two to four flows THEN a…: THEN no tab row is written; WHEN it has two to four flows THEN a…

![S4 (Q3)](assets/generated/bdd_docs_page_ux_s4__s4.svg)

```mermaid
flowchart LR
  when["a spec has one picture"]
  src_core["src/core"]
  then["no tab row is written; WHEN it has two to four flows THEN a…"]
  when -->|1 WHEN a spec has one picture| src_core
  src_core -->|2 THEN no tab row is written; WHEN it has two to four flows THEN a…| then
```

[Edit in draw.io](assets/generated/bdd_docs_page_ux_s4.drawio)

### S5 (Q4)

| Node | Role | Source |
|---|---|---|
| a page has `data-opens` | user |  |
| src/core | compute | `src/core` |
| the guidance line is present; WHEN it has none THEN the lin… | seed |  |

#### S5 (Q4)

1. a page has `data-opens` → src/core: WHEN a page has `data-opens`
2. src/core → the guidance line is present; WHEN it has none THEN the lin…: THEN the guidance line is present; WHEN it has none THEN the lin…

![S5 (Q4)](assets/generated/bdd_docs_page_ux_s5__s5.svg)

```mermaid
flowchart LR
  when["a page has `data-opens`"]
  src_core["src/core"]
  then["the guidance line is present; WHEN it has none THEN the lin…"]
  when -->|1 WHEN a page has `data-opens`| src_core
  src_core -->|2 THEN the guidance line is present; WHEN it has none THEN the lin…| then
```

[Edit in draw.io](assets/generated/bdd_docs_page_ux_s5.drawio)

### S6 (Q5)

| Node | Role | Source |
|---|---|---|
| the architecture of a module with more than 12 packages in … | user |  |
| src/core | compute | `src/core` |
| no node label or title contains `part ` or the id `arch`, a… | seed |  |

#### S6 (Q5)

1. the architecture of a module with more than 12 packages in … → src/core: WHEN the architecture of a module with more than 12 packages in …
2. src/core → no node label or title contains `part ` or the id `arch`, a…: THEN no node label or title contains `part ` or the id `arch`, a…

![S6 (Q5)](assets/generated/bdd_docs_page_ux_s6__s6.svg)

```mermaid
flowchart LR
  when["the architecture of a module with more than 12 packages in …"]
  src_core["src/core"]
  then["no node label or title contains `part ` or the id `arch`, a…"]
  when -->|1 WHEN the architecture of a module with more than 12 packages in …| src_core
  src_core -->|2 THEN no node label or title contains `part ` or the id `arch`, a…| then
```

[Edit in draw.io](assets/generated/bdd_docs_page_ux_s6.drawio)

### S7 (Q6)

| Node | Role | Source |
|---|---|---|
| a flow of 4 steps is shown in a spec of 20 boxes | user |  |
| src/core | compute | `src/core` |
| its picture holds those boxes only and the same group has t… | seed |  |

#### S7 (Q6)

1. a flow of 4 steps is shown in a spec of 20 boxes → src/core: WHEN a flow of 4 steps is shown in a spec of 20 boxes
2. src/core → its picture holds those boxes only and the same group has t…: THEN its picture holds those boxes only and the same group has t…

![S7 (Q6)](assets/generated/bdd_docs_page_ux_s7__s7.svg)

```mermaid
flowchart LR
  when["a flow of 4 steps is shown in a spec of 20 boxes"]
  src_core["src/core"]
  then["its picture holds those boxes only and the same group has t…"]
  when -->|1 WHEN a flow of 4 steps is shown in a spec of 20 boxes| src_core
  src_core -->|2 THEN its picture holds those boxes only and the same group has t…| then
```

[Edit in draw.io](assets/generated/bdd_docs_page_ux_s7.drawio)

### S8 (Q6)

| Node | Role | Source |
|---|---|---|
| a spec has five or more flows | user |  |
| src/core | compute | `src/core` |
| the flow choice is one `select` with each flow title and "A… | seed |  |

#### S8 (Q6)

1. a spec has five or more flows → src/core: WHEN a spec has five or more flows
2. src/core → the flow choice is one `select` with each flow title and "A…: THEN the flow choice is one `select` with each flow title and "A…

![S8 (Q6)](assets/generated/bdd_docs_page_ux_s8__s8.svg)

```mermaid
flowchart LR
  when["a spec has five or more flows"]
  src_core["src/core"]
  then["the flow choice is one `select` with each flow title and 'A…"]
  when -->|1 WHEN a spec has five or more flows| src_core
  src_core -->|2 THEN the flow choice is one `select` with each flow title and 'A…| then
```

[Edit in draw.io](assets/generated/bdd_docs_page_ux_s8.drawio)

### S9 (Q7)

| Node | Role | Source |
|---|---|---|
| the reader presses Next | user |  |
| src/core | compute | `src/core` |
| the `.say` text is the step's own label, the position reads… | seed |  |

#### S9 (Q7)

1. the reader presses Next → src/core: WHEN the reader presses Next
2. src/core → the `.say` text is the step's own label, the position reads…: THEN the `.say` text is the step's own label, the position reads…

![S9 (Q7)](assets/generated/bdd_docs_page_ux_s9__s9.svg)

```mermaid
flowchart LR
  when["the reader presses Next"]
  src_core["src/core"]
  then["the `.say` text is the step's own label, the position reads…"]
  when -->|1 WHEN the reader presses Next| src_core
  src_core -->|2 THEN the `.say` text is the step's own label, the position reads…| then
```

[Edit in draw.io](assets/generated/bdd_docs_page_ux_s9.drawio)

### S10 (Q7)

| Node | Role | Source |
|---|---|---|
| a label is longer than one line | user |  |
| src/core | compute | `src/core` |
| it is wrapped to two lines and only the end of the second i… | seed |  |

#### S10 (Q7)

1. a label is longer than one line → src/core: WHEN a label is longer than one line
2. src/core → it is wrapped to two lines and only the end of the second i…: THEN it is wrapped to two lines and only the end of the second i…

![S10 (Q7)](assets/generated/bdd_docs_page_ux_s10__s10.svg)

```mermaid
flowchart LR
  when["a label is longer than one line"]
  src_core["src/core"]
  then["it is wrapped to two lines and only the end of the second i…"]
  when -->|1 WHEN a label is longer than one line| src_core
  src_core -->|2 THEN it is wrapped to two lines and only the end of the second i…| then
```

[Edit in draw.io](assets/generated/bdd_docs_page_ux_s10.drawio)

### S11 (Q8)

| Node | Role | Source |
|---|---|---|
| a view is written | user |  |
| src/core | compute | `src/core` |
| its svg has `<title>` and `<desc>` and the view has a list … | seed |  |

#### S11 (Q8)

1. a view is written → src/core: WHEN a view is written
2. src/core → its svg has `<title>` and `<desc>` and the view has a list …: THEN its svg has `<title>` and `<desc>` and the view has a list …

![S11 (Q8)](assets/generated/bdd_docs_page_ux_s11__s11.svg)

```mermaid
flowchart LR
  when["a view is written"]
  src_core["src/core"]
  then["its svg has `<title>` and `<desc>` and the view has a list …"]
  when -->|1 WHEN a view is written| src_core
  src_core -->|2 THEN its svg has `<title>` and `<desc>` and the view has a list …| then
```

[Edit in draw.io](assets/generated/bdd_docs_page_ux_s11.drawio)

### S12 (Q9)

| Node | Role | Source |
|---|---|---|
| the standalone SVG or the wiki asset of a spec is rendered | user |  |
| src/core | compute | `src/core` |
| it is byte-identical to before, and `TestThemeContrast` sti… | seed |  |

#### S12 (Q9)

1. the standalone SVG or the wiki asset of a spec is rendered → src/core: WHEN the standalone SVG or the wiki asset of a spec is rendered
2. src/core → it is byte-identical to before, and `TestThemeContrast` sti…: THEN it is byte-identical to before, and `TestThemeContrast` sti…

![S12 (Q9)](assets/generated/bdd_docs_page_ux_s12__s12.svg)

```mermaid
flowchart LR
  when["the standalone SVG or the wiki asset of a spec is rendered"]
  src_core["src/core"]
  then["it is byte-identical to before, and `TestThemeContrast` sti…"]
  when -->|1 WHEN the standalone SVG or the wiki asset of a spec is rendered| src_core
  src_core -->|2 THEN it is byte-identical to before, and `TestThemeContrast` sti…| then
```

[Edit in draw.io](assets/generated/bdd_docs_page_ux_s12.drawio)

### S13 (Q9)

| Node | Role | Source |
|---|---|---|
| a box opens `other.html#v-x-y` | user |  |
| src/core | compute | `src/core` |
| clicking it still loads that page; WHEN the browser's Back … | seed |  |

#### S13 (Q9)

1. a box opens `other.html#v-x-y` → src/core: WHEN a box opens `other.html#v-x-y`
2. src/core → clicking it still loads that page; WHEN the browser's Back …: THEN clicking it still loads that page; WHEN the browser's Back …

![S13 (Q9)](assets/generated/bdd_docs_page_ux_s13__s13.svg)

```mermaid
flowchart LR
  when["a box opens `other.html#v-x-y`"]
  src_core["src/core"]
  then["clicking it still loads that page; WHEN the browser's Back …"]
  when -->|1 WHEN a box opens `other.html#v-x-y`| src_core
  src_core -->|2 THEN clicking it still loads that page; WHEN the browser's Back …| then
```

[Edit in draw.io](assets/generated/bdd_docs_page_ux_s13.drawio)

### S16 (Q1)

| Node | Role | Source |
|---|---|---|
| two diagrams open each other | user |  |
| src/core | compute | `src/core` |
| the breadcrumb of either lists each diagram once and the pa… | seed |  |

#### S16 (Q1)

1. two diagrams open each other → src/core: WHEN two diagrams open each other
2. src/core → the breadcrumb of either lists each diagram once and the pa…: THEN the breadcrumb of either lists each diagram once and the pa…

![S16 (Q1)](assets/generated/bdd_docs_page_ux_s16__s16.svg)

```mermaid
flowchart LR
  when["two diagrams open each other"]
  src_core["src/core"]
  then["the breadcrumb of either lists each diagram once and the pa…"]
  when -->|1 WHEN two diagrams open each other| src_core
  src_core -->|2 THEN the breadcrumb of either lists each diagram once and the pa…| then
```

[Edit in draw.io](assets/generated/bdd_docs_page_ux_s16.drawio)

### S14 (Q10)

| Node | Role | Source |
|---|---|---|
| the reader prefers reduced motion | user |  |
| src/core | compute | `src/core` |
| the page's new rules add no transition or animation. | seed |  |

#### S14 (Q10)

1. the reader prefers reduced motion → src/core: WHEN the reader prefers reduced motion
2. src/core → the page's new rules add no transition or animation.: THEN the page's new rules add no transition or animation.

![S14 (Q10)](assets/generated/bdd_docs_page_ux_s14__s14.svg)

```mermaid
flowchart LR
  when["the reader prefers reduced motion"]
  src_core["src/core"]
  then["the page's new rules add no transition or animation."]
  when -->|1 WHEN the reader prefers reduced motion| src_core
  src_core -->|2 THEN the page's new rules add no transition or animation.| then
```

[Edit in draw.io](assets/generated/bdd_docs_page_ux_s14.drawio)
<!-- qrtx:end bdd-docs-page-ux -->
