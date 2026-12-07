<!-- qrtx:begin architecture -->
Call finder: syntactic

### Architecture overview

| Node | Role | Source |
|---|---|---|
| (1) scripts | compute |  |
| (31) src | orch |  |

![Architecture overview](assets/generated/ov__top.svg)


**Opens**

- (1) scripts opens [Architecture: scripts](generated/architecture.md#architecture-scripts)
- (31) src opens [Architecture overview: src](generated/architecture.md#architecture-overview-src)

### Architecture overview: src

| Node | Role | Source |
|---|---|---|
| (11) src/core | orch |  |
| (1) src/qrtx | user |  |
| (2) src/qrtx-kit | ext |  |
| (1) src/qrtx-telemetry | compute |  |
| (3) src/qrtx-tracker-github | user |  |
| (3) src/qrtx-tracker-jira | user |  |
| (3) src/qrtx-tracker-kaneo | user |  |
| (3) src/qrtx-tracker-planka | user |  |
| (1) src/qrtx-wiki-gcs | user |  |
| (1) src/qrtx-wiki-github | user |  |
| (1) src/qrtx-wiki-http | user |  |
| (1) src/qrtx-wiki-s3 | user |  |

![Architecture overview: src](assets/generated/ov_src.svg)


**Opens**

- (11) src/core opens [Architecture: src/core, src/qrtx](generated/architecture.md#architecture-srccore-srcqrtx)
- (1) src/qrtx opens [Architecture: src/core, src/qrtx](generated/architecture.md#architecture-srccore-srcqrtx)
- (2) src/qrtx-kit opens [Architecture: src/qrtx-kit, src/qrtx-telemetry, src/qrtx-tracker-github and 2 more](generated/architecture.md#architecture-srcqrtx-kit-srcqrtx-telemetry-srcqrtx-tracker-github-and-2-more)
- (1) src/qrtx-telemetry opens [Architecture: src/qrtx-kit, src/qrtx-telemetry, src/qrtx-tracker-github and 2 more](generated/architecture.md#architecture-srcqrtx-kit-srcqrtx-telemetry-srcqrtx-tracker-github-and-2-more)
- (3) src/qrtx-tracker-github opens [Architecture: src/qrtx-kit, src/qrtx-telemetry, src/qrtx-tracker-github and 2 more](generated/architecture.md#architecture-srcqrtx-kit-srcqrtx-telemetry-srcqrtx-tracker-github-and-2-more)
- (3) src/qrtx-tracker-jira opens [Architecture: src/qrtx-kit, src/qrtx-telemetry, src/qrtx-tracker-github and 2 more](generated/architecture.md#architecture-srcqrtx-kit-srcqrtx-telemetry-srcqrtx-tracker-github-and-2-more)
- (3) src/qrtx-tracker-kaneo opens [Architecture: src/qrtx-kit, src/qrtx-telemetry, src/qrtx-tracker-github and 2 more](generated/architecture.md#architecture-srcqrtx-kit-srcqrtx-telemetry-srcqrtx-tracker-github-and-2-more)
- (3) src/qrtx-tracker-planka opens [Architecture: src/qrtx-tracker-planka, src/qrtx-wiki-gcs, src/qrtx-wiki-github and 2 more](generated/architecture.md#architecture-srcqrtx-tracker-planka-srcqrtx-wiki-gcs-srcqrtx-wiki-github-and-2-more)
- (1) src/qrtx-wiki-gcs opens [Architecture: src/qrtx-tracker-planka, src/qrtx-wiki-gcs, src/qrtx-wiki-github and 2 more](generated/architecture.md#architecture-srcqrtx-tracker-planka-srcqrtx-wiki-gcs-srcqrtx-wiki-github-and-2-more)
- (1) src/qrtx-wiki-github opens [Architecture: src/qrtx-tracker-planka, src/qrtx-wiki-gcs, src/qrtx-wiki-github and 2 more](generated/architecture.md#architecture-srcqrtx-tracker-planka-srcqrtx-wiki-gcs-srcqrtx-wiki-github-and-2-more)
- (1) src/qrtx-wiki-http opens [Architecture: src/qrtx-tracker-planka, src/qrtx-wiki-gcs, src/qrtx-wiki-github and 2 more](generated/architecture.md#architecture-srcqrtx-tracker-planka-srcqrtx-wiki-gcs-srcqrtx-wiki-github-and-2-more)
- (1) src/qrtx-wiki-s3 opens [Architecture: src/qrtx-tracker-planka, src/qrtx-wiki-gcs, src/qrtx-wiki-github and 2 more](generated/architecture.md#architecture-srcqrtx-tracker-planka-srcqrtx-wiki-gcs-srcqrtx-wiki-github-and-2-more)

### Architecture: scripts

| Node | Role | Source |
|---|---|---|
| scripts/telemetrybench | compute | `scripts/telemetrybench` |

![Architecture: scripts](assets/generated/arch_scripts.svg)

### Architecture: src/core, src/qrtx

| Node | Role | Source |
|---|---|---|
| src/core | orch | `src/core` |
| src/core/cli | compute | `src/core/cli` |
| src/core/e2e/fakeplugin | compute | `src/core/e2e/fakeplugin` |
| src/core/skills | compute | `src/core/skills` |
| src/core/tasksmd | compute | `src/core/tasksmd` |
| src/core/testroot | compute | `src/core/testroot` |
| src/core/tracker | compute | `src/core/tracker` |
| src/core/wiki | vector | `src/core/wiki` |
| src/core/wiki/fs | vector | `src/core/wiki/fs` |
| src/core/wiki/objstore | vector | `src/core/wiki/objstore` |
| src/core/wiki/objstore/objstoretest | vector | `src/core/wiki/objstore/objstoretest` |
| src/qrtx | user | `src/qrtx` |

**Calls from src/qrtx (syntactic)**

1. src/qrtx → src/core: calls NewIndex
2. src/core → src/core/tasksmd: calls ParseTasksMD

![Calls from src/qrtx (syntactic)](assets/generated/arch_src_core__src_qrtx.svg)

```mermaid
flowchart LR
  src_core["src/core"]
  src_core_tasksmd["src/core/tasksmd"]
  src_qrtx["src/qrtx"]
  src_qrtx -->|1 calls NewIndex| src_core
  src_core -->|2 calls ParseTasksMD| src_core_tasksmd
```

[Edit in draw.io](assets/generated/arch_src_core.drawio)

### Architecture: src/qrtx-kit, src/qrtx-telemetry, src/qrtx-tracker-github and 2 more

| Node | Role | Source |
|---|---|---|
| src/qrtx-kit | ext | `src/qrtx-kit` |
| src/qrtx-kit/kittest | compute | `src/qrtx-kit/kittest` |
| src/qrtx-telemetry | compute | `src/qrtx-telemetry` |
| src/qrtx-tracker-github | user | `src/qrtx-tracker-github` |
| src/qrtx-tracker-github/provider | ext | `src/qrtx-tracker-github/provider` |
| src/qrtx-tracker-github/provider/fakeapi | compute | `src/qrtx-tracker-github/provider/fakeapi` |
| src/qrtx-tracker-jira | user | `src/qrtx-tracker-jira` |
| src/qrtx-tracker-jira/provider | ext | `src/qrtx-tracker-jira/provider` |
| src/qrtx-tracker-jira/provider/fakeapi | compute | `src/qrtx-tracker-jira/provider/fakeapi` |
| src/qrtx-tracker-kaneo | user | `src/qrtx-tracker-kaneo` |
| src/qrtx-tracker-kaneo/provider | ext | `src/qrtx-tracker-kaneo/provider` |
| src/qrtx-tracker-kaneo/provider/fakeapi | compute | `src/qrtx-tracker-kaneo/provider/fakeapi` |

**Calls from src/qrtx-tracker-github (syntactic)**

1. src/qrtx-tracker-github → src/qrtx-kit: calls Main

**Calls from src/qrtx-tracker-jira (syntactic)**

1. src/qrtx-tracker-jira → src/qrtx-kit: calls Main

**Calls from src/qrtx-tracker-kaneo (syntactic)**

1. src/qrtx-tracker-kaneo → src/qrtx-kit: calls Main

![Calls from src/qrtx-tracker-github (syntactic)](assets/generated/arch_src_qrtx_kit__src_qrtx_tracker_github.svg)

```mermaid
flowchart LR
  src_qrtx_kit["src/qrtx-kit"]
  src_qrtx_tracker_github["src/qrtx-tracker-github"]
  src_qrtx_tracker_github -->|1 calls Main| src_qrtx_kit
```

![Calls from src/qrtx-tracker-jira (syntactic)](assets/generated/arch_src_qrtx_kit__src_qrtx_tracker_jira.svg)

```mermaid
flowchart LR
  src_qrtx_kit["src/qrtx-kit"]
  src_qrtx_tracker_jira["src/qrtx-tracker-jira"]
  src_qrtx_tracker_jira -->|1 calls Main| src_qrtx_kit
```

![Calls from src/qrtx-tracker-kaneo (syntactic)](assets/generated/arch_src_qrtx_kit__src_qrtx_tracker_kaneo.svg)

```mermaid
flowchart LR
  src_qrtx_kit["src/qrtx-kit"]
  src_qrtx_tracker_kaneo["src/qrtx-tracker-kaneo"]
  src_qrtx_tracker_kaneo -->|1 calls Main| src_qrtx_kit
```

[Edit in draw.io](assets/generated/arch_src_qrtx_kit.drawio)

### Architecture: src/qrtx-tracker-planka, src/qrtx-wiki-gcs, src/qrtx-wiki-github and 2 more

| Node | Role | Source |
|---|---|---|
| src/qrtx-tracker-planka | user | `src/qrtx-tracker-planka` |
| src/qrtx-tracker-planka/provider | ext | `src/qrtx-tracker-planka/provider` |
| src/qrtx-tracker-planka/provider/fakeapi | compute | `src/qrtx-tracker-planka/provider/fakeapi` |
| src/qrtx-wiki-gcs | user | `src/qrtx-wiki-gcs` |
| src/qrtx-wiki-github | user | `src/qrtx-wiki-github` |
| src/qrtx-wiki-http | user | `src/qrtx-wiki-http` |
| src/qrtx-wiki-s3 | user | `src/qrtx-wiki-s3` |

**Imports from src/qrtx-tracker-planka**

1. src/qrtx-tracker-planka → src/qrtx-tracker-planka/provider: imports

![Imports from src/qrtx-tracker-planka](assets/generated/arch_src_qrtx_tracker_planka__src_qrtx_tracker_planka.svg)

```mermaid
flowchart LR
  src_qrtx_tracker_planka["src/qrtx-tracker-planka"]
  src_qrtx_tracker_planka_provider["src/qrtx-tracker-planka/provider"]
  src_qrtx_tracker_planka -->|1 imports| src_qrtx_tracker_planka_provider
```

[Edit in draw.io](assets/generated/arch_src_qrtx_tracker_planka.drawio)
<!-- qrtx:end architecture -->
