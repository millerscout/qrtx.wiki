<!-- qrtx:begin architecture -->
Call finder: syntactic

### Architecture overview: qrtx

| Node | Role | Source |
|---|---|---|
| scripts (1 package) | compute |  |
| src (31 packages) | orch |  |

![Architecture overview: qrtx](assets/generated/ov__top.svg)


**Opens**

- scripts opens [Architecture: scripts](architecture#architecture-scripts)
- src opens [Architecture overview: src](architecture#architecture-overview-src)

### Architecture overview: src

| Node | Role | Source |
|---|---|---|
| src/core (11 packages) | orch |  |
| src/qrtx (1 package) | user |  |
| src/qrtx-kit (2 packages) | ext |  |
| src/qrtx-telemetry (1 package) | compute |  |
| src/qrtx-tracker-github (3 packages) | user |  |
| src/qrtx-tracker-jira (3 packages) | user |  |
| src/qrtx-tracker-kaneo (3 packages) | user |  |
| src/qrtx-tracker-planka (3 packages) | user |  |
| src/qrtx-wiki-gcs (1 package) | user |  |
| src/qrtx-wiki-github (1 package) | user |  |
| src/qrtx-wiki-http (1 package) | user |  |
| src/qrtx-wiki-s3 (1 package) | user |  |

![Architecture overview: src](assets/generated/ov_src.svg)


**Opens**

- src/core opens [Architecture: src/core, src/qrtx](architecture#architecture-srccore-srcqrtx)
- src/qrtx opens [Architecture: src/core, src/qrtx](architecture#architecture-srccore-srcqrtx)
- src/qrtx-kit opens [Architecture: src/qrtx-kit, src/qrtx-telemetry, src/qrtx-tracker-github and 2 more](architecture#architecture-srcqrtx-kit-srcqrtx-telemetry-srcqrtx-tracker-github-and-2-more)
- src/qrtx-telemetry opens [Architecture: src/qrtx-kit, src/qrtx-telemetry, src/qrtx-tracker-github and 2 more](architecture#architecture-srcqrtx-kit-srcqrtx-telemetry-srcqrtx-tracker-github-and-2-more)
- src/qrtx-tracker-github opens [Architecture: src/qrtx-kit, src/qrtx-telemetry, src/qrtx-tracker-github and 2 more](architecture#architecture-srcqrtx-kit-srcqrtx-telemetry-srcqrtx-tracker-github-and-2-more)
- src/qrtx-tracker-jira opens [Architecture: src/qrtx-kit, src/qrtx-telemetry, src/qrtx-tracker-github and 2 more](architecture#architecture-srcqrtx-kit-srcqrtx-telemetry-srcqrtx-tracker-github-and-2-more)
- src/qrtx-tracker-kaneo opens [Architecture: src/qrtx-kit, src/qrtx-telemetry, src/qrtx-tracker-github and 2 more](architecture#architecture-srcqrtx-kit-srcqrtx-telemetry-srcqrtx-tracker-github-and-2-more)
- src/qrtx-tracker-planka opens [Architecture: src/qrtx-tracker-planka, src/qrtx-wiki-gcs, src/qrtx-wiki-github and 2 more](architecture#architecture-srcqrtx-tracker-planka-srcqrtx-wiki-gcs-srcqrtx-wiki-github-and-2-more)
- src/qrtx-wiki-gcs opens [Architecture: src/qrtx-tracker-planka, src/qrtx-wiki-gcs, src/qrtx-wiki-github and 2 more](architecture#architecture-srcqrtx-tracker-planka-srcqrtx-wiki-gcs-srcqrtx-wiki-github-and-2-more)
- src/qrtx-wiki-github opens [Architecture: src/qrtx-tracker-planka, src/qrtx-wiki-gcs, src/qrtx-wiki-github and 2 more](architecture#architecture-srcqrtx-tracker-planka-srcqrtx-wiki-gcs-srcqrtx-wiki-github-and-2-more)
- src/qrtx-wiki-http opens [Architecture: src/qrtx-tracker-planka, src/qrtx-wiki-gcs, src/qrtx-wiki-github and 2 more](architecture#architecture-srcqrtx-tracker-planka-srcqrtx-wiki-gcs-srcqrtx-wiki-github-and-2-more)
- src/qrtx-wiki-s3 opens [Architecture: src/qrtx-tracker-planka, src/qrtx-wiki-gcs, src/qrtx-wiki-github and 2 more](architecture#architecture-srcqrtx-tracker-planka-srcqrtx-wiki-gcs-srcqrtx-wiki-github-and-2-more)

### Architecture: scripts

| Node | Role | Source |
|---|---|---|
| scripts/telemetrybench | compute | `scripts/telemetrybench` |

![Architecture: scripts](assets/generated/arch_scripts.svg)


**Opens**

- scripts/telemetrybench opens [Code: scripts/telemetrybench](architecture#code-scriptstelemetrybench)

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

#### Calls from src/qrtx (syntactic)

1. src/qrtx → src/core: calls NewIndex
2. src/core → src/core/tasksmd: calls ParseTasksMD

![Calls from src/qrtx (syntactic)](assets/generated/arch_src_core__src_qrtx.svg)

_Other boxes of this diagram:_ [src/core/cli](architecture#code-srccorecli) · [src/core/e2e/fakeplugin](architecture#code-srccoree2efakeplugin) · [src/core/skills](architecture#code-srccoreskills) · [src/core/testroot](architecture#code-srccoretestroot) · [src/core/tracker](architecture#code-srccoretracker) · [src/core/wiki](architecture#code-srccorewiki) · [src/core/wiki/fs](architecture#code-srccorewikifs) · [src/core/wiki/objstore](architecture#code-srccorewikiobjstore) · [src/core/wiki/objstore/objstoretest](architecture#code-srccorewikiobjstoreobjstoretest)

```mermaid
flowchart LR
  src_core["src/core"]
  src_core_tasksmd["src/core/tasksmd"]
  src_qrtx["src/qrtx"]
  src_qrtx -->|1 calls NewIndex| src_core
  src_core -->|2 calls ParseTasksMD| src_core_tasksmd
```

[Edit in draw.io](assets/generated/arch_src_core.drawio)


**Opens**

- src/core opens [Code: src/core](architecture#code-srccore)
- src/core/cli opens [Code: src/core/cli](architecture#code-srccorecli)
- src/core/e2e/fakeplugin opens [Code: src/core/e2e/fakeplugin](architecture#code-srccoree2efakeplugin)
- src/core/skills opens [Code: src/core/skills](architecture#code-srccoreskills)
- src/core/tasksmd opens [Code: src/core/tasksmd](architecture#code-srccoretasksmd)
- src/core/testroot opens [Code: src/core/testroot](architecture#code-srccoretestroot)
- src/core/tracker opens [Code: src/core/tracker](architecture#code-srccoretracker)
- src/core/wiki opens [Code: src/core/wiki](architecture#code-srccorewiki)
- src/core/wiki/fs opens [Code: src/core/wiki/fs](architecture#code-srccorewikifs)
- src/core/wiki/objstore opens [Code: src/core/wiki/objstore](architecture#code-srccorewikiobjstore)
- src/core/wiki/objstore/objstoretest opens [Code: src/core/wiki/objstore/objstoretest](architecture#code-srccorewikiobjstoreobjstoretest)
- src/qrtx opens [Code: src/qrtx](architecture#code-srcqrtx)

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

#### Calls from src/qrtx-tracker-github (syntactic)

1. src/qrtx-tracker-github → src/qrtx-kit: calls Main

#### Calls from src/qrtx-tracker-jira (syntactic)

1. src/qrtx-tracker-jira → src/qrtx-kit: calls Main

#### Calls from src/qrtx-tracker-kaneo (syntactic)

1. src/qrtx-tracker-kaneo → src/qrtx-kit: calls Main

![Calls from src/qrtx-tracker-github (syntactic)](assets/generated/arch_src_qrtx_kit__src_qrtx_tracker_github.svg)

_Other boxes of this diagram:_ [src/qrtx-kit/kittest](architecture#code-srcqrtx-kitkittest) · [src/qrtx-telemetry](architecture#code-srcqrtx-telemetry) · [src/qrtx-tracker-github/provider](architecture#code-srcqrtx-tracker-githubprovider) · [src/qrtx-tracker-github/provider/fakeapi](architecture#code-srcqrtx-tracker-githubproviderfakeapi) · [src/qrtx-tracker-jira](architecture#code-srcqrtx-tracker-jira) · [src/qrtx-tracker-jira/provider](architecture#code-srcqrtx-tracker-jiraprovider) · [src/qrtx-tracker-jira/provider/fakeapi](architecture#code-srcqrtx-tracker-jiraproviderfakeapi) · [src/qrtx-tracker-kaneo](architecture#code-srcqrtx-tracker-kaneo) · [src/qrtx-tracker-kaneo/provider](architecture#code-srcqrtx-tracker-kaneoprovider) · [src/qrtx-tracker-kaneo/provider/fakeapi](architecture#code-srcqrtx-tracker-kaneoproviderfakeapi)

```mermaid
flowchart LR
  src_qrtx_kit["src/qrtx-kit"]
  src_qrtx_tracker_github["src/qrtx-tracker-github"]
  src_qrtx_tracker_github -->|1 calls Main| src_qrtx_kit
```

![Calls from src/qrtx-tracker-jira (syntactic)](assets/generated/arch_src_qrtx_kit__src_qrtx_tracker_jira.svg)

_Other boxes of this diagram:_ [src/qrtx-kit/kittest](architecture#code-srcqrtx-kitkittest) · [src/qrtx-telemetry](architecture#code-srcqrtx-telemetry) · [src/qrtx-tracker-github](architecture#code-srcqrtx-tracker-github) · [src/qrtx-tracker-github/provider](architecture#code-srcqrtx-tracker-githubprovider) · [src/qrtx-tracker-github/provider/fakeapi](architecture#code-srcqrtx-tracker-githubproviderfakeapi) · [src/qrtx-tracker-jira/provider](architecture#code-srcqrtx-tracker-jiraprovider) · [src/qrtx-tracker-jira/provider/fakeapi](architecture#code-srcqrtx-tracker-jiraproviderfakeapi) · [src/qrtx-tracker-kaneo](architecture#code-srcqrtx-tracker-kaneo) · [src/qrtx-tracker-kaneo/provider](architecture#code-srcqrtx-tracker-kaneoprovider) · [src/qrtx-tracker-kaneo/provider/fakeapi](architecture#code-srcqrtx-tracker-kaneoproviderfakeapi)

```mermaid
flowchart LR
  src_qrtx_kit["src/qrtx-kit"]
  src_qrtx_tracker_jira["src/qrtx-tracker-jira"]
  src_qrtx_tracker_jira -->|1 calls Main| src_qrtx_kit
```

![Calls from src/qrtx-tracker-kaneo (syntactic)](assets/generated/arch_src_qrtx_kit__src_qrtx_tracker_kaneo.svg)

_Other boxes of this diagram:_ [src/qrtx-kit/kittest](architecture#code-srcqrtx-kitkittest) · [src/qrtx-telemetry](architecture#code-srcqrtx-telemetry) · [src/qrtx-tracker-github](architecture#code-srcqrtx-tracker-github) · [src/qrtx-tracker-github/provider](architecture#code-srcqrtx-tracker-githubprovider) · [src/qrtx-tracker-github/provider/fakeapi](architecture#code-srcqrtx-tracker-githubproviderfakeapi) · [src/qrtx-tracker-jira](architecture#code-srcqrtx-tracker-jira) · [src/qrtx-tracker-jira/provider](architecture#code-srcqrtx-tracker-jiraprovider) · [src/qrtx-tracker-jira/provider/fakeapi](architecture#code-srcqrtx-tracker-jiraproviderfakeapi) · [src/qrtx-tracker-kaneo/provider](architecture#code-srcqrtx-tracker-kaneoprovider) · [src/qrtx-tracker-kaneo/provider/fakeapi](architecture#code-srcqrtx-tracker-kaneoproviderfakeapi)

```mermaid
flowchart LR
  src_qrtx_kit["src/qrtx-kit"]
  src_qrtx_tracker_kaneo["src/qrtx-tracker-kaneo"]
  src_qrtx_tracker_kaneo -->|1 calls Main| src_qrtx_kit
```

[Edit in draw.io](assets/generated/arch_src_qrtx_kit.drawio)


**Opens**

- src/qrtx-kit opens [Code: src/qrtx-kit](architecture#code-srcqrtx-kit)
- src/qrtx-kit/kittest opens [Code: src/qrtx-kit/kittest](architecture#code-srcqrtx-kitkittest)
- src/qrtx-telemetry opens [Code: src/qrtx-telemetry](architecture#code-srcqrtx-telemetry)
- src/qrtx-tracker-github opens [Code: src/qrtx-tracker-github](architecture#code-srcqrtx-tracker-github)
- src/qrtx-tracker-github/provider opens [Code: src/qrtx-tracker-github/provider](architecture#code-srcqrtx-tracker-githubprovider)
- src/qrtx-tracker-github/provider/fakeapi opens [Code: src/qrtx-tracker-github/provider/fakeapi](architecture#code-srcqrtx-tracker-githubproviderfakeapi)
- src/qrtx-tracker-jira opens [Code: src/qrtx-tracker-jira](architecture#code-srcqrtx-tracker-jira)
- src/qrtx-tracker-jira/provider opens [Code: src/qrtx-tracker-jira/provider](architecture#code-srcqrtx-tracker-jiraprovider)
- src/qrtx-tracker-jira/provider/fakeapi opens [Code: src/qrtx-tracker-jira/provider/fakeapi](architecture#code-srcqrtx-tracker-jiraproviderfakeapi)
- src/qrtx-tracker-kaneo opens [Code: src/qrtx-tracker-kaneo](architecture#code-srcqrtx-tracker-kaneo)
- src/qrtx-tracker-kaneo/provider opens [Code: src/qrtx-tracker-kaneo/provider](architecture#code-srcqrtx-tracker-kaneoprovider)
- src/qrtx-tracker-kaneo/provider/fakeapi opens [Code: src/qrtx-tracker-kaneo/provider/fakeapi](architecture#code-srcqrtx-tracker-kaneoproviderfakeapi)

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

#### Imports from src/qrtx-tracker-planka

1. src/qrtx-tracker-planka → src/qrtx-tracker-planka/provider: imports

![Imports from src/qrtx-tracker-planka](assets/generated/arch_src_qrtx_tracker_planka__src_qrtx_tracker_planka.svg)

_Other boxes of this diagram:_ [src/qrtx-tracker-planka/provider/fakeapi](architecture#code-srcqrtx-tracker-plankaproviderfakeapi) · [src/qrtx-wiki-gcs](architecture#code-srcqrtx-wiki-gcs) · [src/qrtx-wiki-github](architecture#code-srcqrtx-wiki-github) · [src/qrtx-wiki-http](architecture#code-srcqrtx-wiki-http) · [src/qrtx-wiki-s3](architecture#code-srcqrtx-wiki-s3)

```mermaid
flowchart LR
  src_qrtx_tracker_planka["src/qrtx-tracker-planka"]
  src_qrtx_tracker_planka_provider["src/qrtx-tracker-planka/provider"]
  src_qrtx_tracker_planka -->|1 imports| src_qrtx_tracker_planka_provider
```

[Edit in draw.io](assets/generated/arch_src_qrtx_tracker_planka.drawio)


**Opens**

- src/qrtx-tracker-planka opens [Code: src/qrtx-tracker-planka](architecture#code-srcqrtx-tracker-planka)
- src/qrtx-tracker-planka/provider opens [Code: src/qrtx-tracker-planka/provider](architecture#code-srcqrtx-tracker-plankaprovider)
- src/qrtx-tracker-planka/provider/fakeapi opens [Code: src/qrtx-tracker-planka/provider/fakeapi](architecture#code-srcqrtx-tracker-plankaproviderfakeapi)
- src/qrtx-wiki-gcs opens [Code: src/qrtx-wiki-gcs](architecture#code-srcqrtx-wiki-gcs)
- src/qrtx-wiki-github opens [Code: src/qrtx-wiki-github](architecture#code-srcqrtx-wiki-github)
- src/qrtx-wiki-http opens [Code: src/qrtx-wiki-http](architecture#code-srcqrtx-wiki-http)
- src/qrtx-wiki-s3 opens [Code: src/qrtx-wiki-s3](architecture#code-srcqrtx-wiki-s3)

### Code: scripts/telemetrybench

| Node | Role | Source |
|---|---|---|
| (0) claude.go | compute | `scripts/telemetrybench/claude.go` |
| (0) guard.go | compute | `scripts/telemetrybench/guard.go` |
| (0) main.go | compute | `scripts/telemetrybench/main.go` |
| (0) proc_unix.go | compute | `scripts/telemetrybench/proc_unix.go` |
| (0) proc_windows.go | compute | `scripts/telemetrybench/proc_windows.go` |
| (2) run.go | compute | `scripts/telemetrybench/run.go` |
| (0) smoke.go | compute | `scripts/telemetrybench/smoke.go` |
| (0) task.go | compute | `scripts/telemetrybench/task.go` |

![Code: scripts/telemetrybench](assets/generated/code_scripts_telemetrybench.svg)

### Code: src/core

| Node | Role | Source |
|---|---|---|
| (13) adapter.go | compute | `src/core/adapter.go` |
| (0) apply_coverage.go | compute | `src/core/apply_coverage.go` |
| (0) ast_exports.go | compute | `src/core/ast_exports.go` |
| (14) change.go | compute | `src/core/change.go` |
| (1) change_validation.go | compute | `src/core/change_validation.go` |
| (2) classify.go | compute | `src/core/classify.go` |
| (0) codeindex_lang.go | compute | `src/core/codeindex_lang.go` |
| (0) codeindex_notreesitter.go | compute | `src/core/codeindex_notreesitter.go` |
| (0) codeindex_treesitter.go | compute | `src/core/codeindex_treesitter.go` |
| (6) config.go | compute | `src/core/config.go` |
| (5) constitution.go | compute | `src/core/constitution.go` |
| 120 more files | compute | `src/core` |

![Code: src/core](assets/generated/code_src_core.svg)

### Code: src/core/cli

| Node | Role | Source |
|---|---|---|
| (0) auto.go | compute | `src/core/cli/auto.go` |
| (1) cli.go | compute | `src/core/cli/cli.go` |
| (0) docs.go | compute | `src/core/cli/docs.go` |
| (0) domain.go | compute | `src/core/cli/domain.go` |
| (0) login.go | compute | `src/core/cli/login.go` |
| (1) plugin.go | compute | `src/core/cli/plugin.go` |
| (0) self_update.go | compute | `src/core/cli/self_update.go` |
| (0) setup.go | compute | `src/core/cli/setup.go` |
| (0) spawn_unix.go | compute | `src/core/cli/spawn_unix.go` |
| (0) spawn_windows.go | compute | `src/core/cli/spawn_windows.go` |
| (0) sync.go | compute | `src/core/cli/sync.go` |
| 2 more files | compute | `src/core/cli` |

![Code: src/core/cli](assets/generated/code_src_core_cli.svg)

### Code: src/core/e2e/fakeplugin

| Node | Role | Source |
|---|---|---|
| (8) main.go | compute | `src/core/e2e/fakeplugin/main.go` |

![Code: src/core/e2e/fakeplugin](assets/generated/code_src_core_e2e_fakeplugin.svg)

### Code: src/core/skills

| Node | Role | Source |
|---|---|---|
| (2) hooks.go | compute | `src/core/skills/hooks.go` |
| (5) skills.go | compute | `src/core/skills/skills.go` |

![Code: src/core/skills](assets/generated/code_src_core_skills.svg)

### Code: src/core/tasksmd

| Node | Role | Source |
|---|---|---|
| (4) tasksmd.go | compute | `src/core/tasksmd/tasksmd.go` |

![Code: src/core/tasksmd](assets/generated/code_src_core_tasksmd.svg)

### Code: src/core/testroot

| Node | Role | Source |
|---|---|---|
| (1) testroot.go | compute | `src/core/testroot/testroot.go` |

![Code: src/core/testroot](assets/generated/code_src_core_testroot.svg)

### Code: src/core/tracker

| Node | Role | Source |
|---|---|---|
| (2) clientref.go | compute | `src/core/tracker/clientref.go` |
| (3) conformance.go | compute | `src/core/tracker/conformance.go` |
| (15) envelope.go | compute | `src/core/tracker/envelope.go` |
| (42) issue.go | compute | `src/core/tracker/issue.go` |
| (8) marker.go | compute | `src/core/tracker/marker.go` |

![Code: src/core/tracker](assets/generated/code_src_core_tracker.svg)

### Code: src/core/wiki

| Node | Role | Source |
|---|---|---|
| (1) svg.go | compute | `src/core/wiki/svg.go` |
| (17) wiki.go | compute | `src/core/wiki/wiki.go` |

![Code: src/core/wiki](assets/generated/code_src_core_wiki.svg)

### Code: src/core/wiki/fs

| Node | Role | Source |
|---|---|---|
| (9) fs.go | compute | `src/core/wiki/fs/fs.go` |

![Code: src/core/wiki/fs](assets/generated/code_src_core_wiki_fs.svg)

### Code: src/core/wiki/objstore

| Node | Role | Source |
|---|---|---|
| (6) mem.go | compute | `src/core/wiki/objstore/mem.go` |
| (11) objstore.go | compute | `src/core/wiki/objstore/objstore.go` |

![Code: src/core/wiki/objstore](assets/generated/code_src_core_wiki_objstore.svg)

### Code: src/core/wiki/objstore/objstoretest

| Node | Role | Source |
|---|---|---|
| (3) conformance.go | compute | `src/core/wiki/objstore/objstoretest/conformance.go` |

![Code: src/core/wiki/objstore/objstoretest](assets/generated/code_src_core_wiki_objstore_objstoretest.svg)

### Code: src/qrtx

| Node | Role | Source |
|---|---|---|
| (0) main.go | compute | `src/qrtx/main.go` |

![Code: src/qrtx](assets/generated/code_src_qrtx.svg)

### Code: src/qrtx-kit

| Node | Role | Source |
|---|---|---|
| (7) credentials.go | compute | `src/qrtx-kit/credentials.go` |
| (10) http.go | compute | `src/qrtx-kit/http.go` |
| (14) login.go | compute | `src/qrtx-kit/login.go` |
| (11) oidc.go | compute | `src/qrtx-kit/oidc.go` |
| (1) place.go | compute | `src/qrtx-kit/place.go` |
| (5) provider.go | compute | `src/qrtx-kit/provider.go` |
| (5) serve.go | compute | `src/qrtx-kit/serve.go` |
| (2) wiki.go | compute | `src/qrtx-kit/wiki.go` |

![Code: src/qrtx-kit](assets/generated/code_src_qrtx_kit.svg)

### Code: src/qrtx-kit/kittest

| Node | Role | Source |
|---|---|---|
| (1) kittest.go | compute | `src/qrtx-kit/kittest/kittest.go` |

![Code: src/qrtx-kit/kittest](assets/generated/code_src_qrtx_kit_kittest.svg)

### Code: src/qrtx-telemetry

| Node | Role | Source |
|---|---|---|
| (7) compare.go | compute | `src/qrtx-telemetry/compare.go` |
| (0) detach_unix.go | compute | `src/qrtx-telemetry/detach_unix.go` |
| (0) detach_windows.go | compute | `src/qrtx-telemetry/detach_windows.go` |
| (7) process.go | compute | `src/qrtx-telemetry/process.go` |
| (2) receiver.go | compute | `src/qrtx-telemetry/receiver.go` |
| (6) report.go | compute | `src/qrtx-telemetry/report.go` |
| (7) runs.go | compute | `src/qrtx-telemetry/runs.go` |
| (5) session.go | compute | `src/qrtx-telemetry/session.go` |
| (6) setup.go | compute | `src/qrtx-telemetry/setup.go` |
| (10) store.go | compute | `src/qrtx-telemetry/store.go` |

![Code: src/qrtx-telemetry](assets/generated/code_src_qrtx_telemetry.svg)

### Code: src/qrtx-tracker-github

| Node | Role | Source |
|---|---|---|
| (0) main.go | compute | `src/qrtx-tracker-github/main.go` |

![Code: src/qrtx-tracker-github](assets/generated/code_src_qrtx_tracker_github.svg)

### Code: src/qrtx-tracker-github/provider

| Node | Role | Source |
|---|---|---|
| (10) github.go | compute | `src/qrtx-tracker-github/provider/github.go` |

![Code: src/qrtx-tracker-github/provider](assets/generated/code_src_qrtx_tracker_github_provider.svg)

### Code: src/qrtx-tracker-github/provider/fakeapi

| Node | Role | Source |
|---|---|---|
| (5) fakeapi.go | compute | `src/qrtx-tracker-github/provider/fakeapi/fakeapi.go` |

![Code: src/qrtx-tracker-github/provider/fakeapi](assets/generated/code_src_qrtx_tracker_github_provider_fakeapi.svg)

### Code: src/qrtx-tracker-jira

| Node | Role | Source |
|---|---|---|
| (0) main.go | compute | `src/qrtx-tracker-jira/main.go` |

![Code: src/qrtx-tracker-jira](assets/generated/code_src_qrtx_tracker_jira.svg)

### Code: src/qrtx-tracker-jira/provider

| Node | Role | Source |
|---|---|---|
| (2) adf.go | compute | `src/qrtx-tracker-jira/provider/adf.go` |
| (10) jira.go | compute | `src/qrtx-tracker-jira/provider/jira.go` |

![Code: src/qrtx-tracker-jira/provider](assets/generated/code_src_qrtx_tracker_jira_provider.svg)

### Code: src/qrtx-tracker-jira/provider/fakeapi

| Node | Role | Source |
|---|---|---|
| (7) fakeapi.go | compute | `src/qrtx-tracker-jira/provider/fakeapi/fakeapi.go` |

![Code: src/qrtx-tracker-jira/provider/fakeapi](assets/generated/code_src_qrtx_tracker_jira_provider_fakeapi.svg)

### Code: src/qrtx-tracker-kaneo

| Node | Role | Source |
|---|---|---|
| (0) main.go | compute | `src/qrtx-tracker-kaneo/main.go` |

![Code: src/qrtx-tracker-kaneo](assets/generated/code_src_qrtx_tracker_kaneo.svg)

### Code: src/qrtx-tracker-kaneo/provider

| Node | Role | Source |
|---|---|---|
| (0) fields.go | compute | `src/qrtx-tracker-kaneo/provider/fields.go` |
| (6) kaneo.go | compute | `src/qrtx-tracker-kaneo/provider/kaneo.go` |
| (2) model.go | compute | `src/qrtx-tracker-kaneo/provider/model.go` |
| (0) relations.go | compute | `src/qrtx-tracker-kaneo/provider/relations.go` |
| (4) write.go | compute | `src/qrtx-tracker-kaneo/provider/write.go` |

![Code: src/qrtx-tracker-kaneo/provider](assets/generated/code_src_qrtx_tracker_kaneo_provider.svg)

### Code: src/qrtx-tracker-kaneo/provider/fakeapi

| Node | Role | Source |
|---|---|---|
| (15) fakeapi.go | compute | `src/qrtx-tracker-kaneo/provider/fakeapi/fakeapi.go` |

![Code: src/qrtx-tracker-kaneo/provider/fakeapi](assets/generated/code_src_qrtx_tracker_kaneo_provider_fakeapi.svg)

### Code: src/qrtx-tracker-planka

| Node | Role | Source |
|---|---|---|
| (0) main.go | compute | `src/qrtx-tracker-planka/main.go` |

![Code: src/qrtx-tracker-planka](assets/generated/code_src_qrtx_tracker_planka.svg)

### Code: src/qrtx-tracker-planka/provider

| Node | Role | Source |
|---|---|---|
| (12) planka.go | compute | `src/qrtx-tracker-planka/provider/planka.go` |

![Code: src/qrtx-tracker-planka/provider](assets/generated/code_src_qrtx_tracker_planka_provider.svg)

### Code: src/qrtx-tracker-planka/provider/fakeapi

| Node | Role | Source |
|---|---|---|
| (16) fakeapi.go | compute | `src/qrtx-tracker-planka/provider/fakeapi/fakeapi.go` |

![Code: src/qrtx-tracker-planka/provider/fakeapi](assets/generated/code_src_qrtx_tracker_planka_provider_fakeapi.svg)

### Code: src/qrtx-wiki-gcs

| Node | Role | Source |
|---|---|---|
| (8) main.go | compute | `src/qrtx-wiki-gcs/main.go` |

![Code: src/qrtx-wiki-gcs](assets/generated/code_src_qrtx_wiki_gcs.svg)

### Code: src/qrtx-wiki-github

| Node | Role | Source |
|---|---|---|
| (12) main.go | compute | `src/qrtx-wiki-github/main.go` |

![Code: src/qrtx-wiki-github](assets/generated/code_src_qrtx_wiki_github.svg)

### Code: src/qrtx-wiki-http

| Node | Role | Source |
|---|---|---|
| (2) main.go | compute | `src/qrtx-wiki-http/main.go` |

![Code: src/qrtx-wiki-http](assets/generated/code_src_qrtx_wiki_http.svg)

### Code: src/qrtx-wiki-s3

| Node | Role | Source |
|---|---|---|
| (8) main.go | compute | `src/qrtx-wiki-s3/main.go` |

![Code: src/qrtx-wiki-s3](assets/generated/code_src_qrtx_wiki_s3.svg)
<!-- qrtx:end architecture -->
