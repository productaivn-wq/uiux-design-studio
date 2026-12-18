# System Architecture: Uiux Design Studio (`UDS`)

- **Identifier**: `[CANARY:ARCHITECTURE:GOVERNED]`
- **Project Key**: `UDS` | **Owner (`HUM`)**: `Phương Võ`
- **Profile**: `spoke-software` | **Mode**: `create` | **Effective Date**: `2026-12-18`
- **Governing SOP**: `SOP-CODING-01` (mounted on `SOP-GENERIC-7P`, `53.REF.07`, `53.REF.100`)

---

## 1. System Identity, Scope & Non-Goals
- **Summary**: Standalone UI/UX design intelligence, OKLCH design-system token compiler, Layer 0 typography/layout validator, and 6-phase product architecture toolkit packaged with a zero-dependency Python 3.10+ cross-client skill installer (`install.py`).
- **Primary Actors**: Product engineers & UI designers (`HUM`), agent runtime client adapters consuming `skills/`, and design-contract linters (`DET`).
- **In Scope**: BM25 design-system generator and OKLCH token compiler (`skills/UIUXProMax/`), 6-phase product/UI pipeline and Pydantic Layer 0 schema validation (`skills/ProductArchitectureKit/`), cross-client skill installer (`install.py`), reusable layout/contract starters (`starter-templates/`), and live HTML/CAD reference demos (`examples/`).
- **Explicit Non-Goals**: Hosted SaaS backend APIs, user authentication services, live database persistence, and unleased cross-spoke repository mutations.
- **Domain Invariants**: Core BM25 search, design-system synthesis, OKLCH compilation, and `install.py` require zero external pip packages (Python 3.10+ stdlib); Layer 0 typography governance enforces `<= 3` font families, `<= 8` scale steps, `>= 11.0px` minimum font size, and zero arbitrary size classes (`skills/ProductArchitectureKit/core/schemas.py`); `Operate` surface density targets `>= 85%` fill with `Rule of 6` grouping (`DESIGN_PLAYBOOK.md`).

## 2. Repository Topology, Tech Stack & Dependency Rules
### 2.1 Workspace & Directory Layout (Installer, Skills, Templates & Examples)
| Path / Zone | Responsibility | Ownership / Governance Tier |
|---|---|---|
| `install.py` & `DESIGN_PLAYBOOK.md` | Cross-client CLI installer (`--list`, `--ide`, `--project`, `--global`, `--init-contracts`, `--force`) and 4-surface/OKLCH design playbook | `Tier 1 (AGT/DET)` |
| `skills/` (`UIUXProMax/`, `ProductArchitectureKit/`) | BM25 search (`skills/UIUXProMax/scripts/search.py`), `DESIGN.md` token compiler (`skills/UIUXProMax/scripts/design_md_linter.py`), 21 datasets, and Pydantic Layer 0 schemas (`skills/ProductArchitectureKit/core/schemas.py`) | `Tier 1 (AGT/DET)` |
| `starter-templates/` (`PRODUCT.md`, `DESIGN.md`, `spatial_layout_primitives.css`, `stageshow_production_primitives.css`, `luxury_maritime_preset.json`, `html_in_canvas_shaders.html`) | Starter project contracts, CSS subgrid/stack/split layout primitives, and OKLCH presets | `Tier 1 (Templates)` |
| `examples/` (`cad-dimensional-spec.html`, `compiled-tokens/`, `healthcare-dashboard/`, `portfolio-dark/`, `saas-landing/`, `uiux-proposal-demo.md`), `20_ACTIVE_CONTINUOUS/`, `.agent/capabilities.yaml` | Reference UI implementations, compiled tokens, and governance capability manifests | `Tier 1 (Reference & Docs)` |

### 2.2 Internal Tech Stack & Dependency Boundaries
- **Internal Stack**: Python `3.10+` (standard library for `install.py` and `skills/UIUXProMax/` BM25/OKLCH tooling; Pydantic v2 in `skills/ProductArchitectureKit/core/schemas.py`), HTML5, CSS (OKLCH color space, CSS Subgrid, custom properties), Markdown.
- **Layering & Import Rules**: `install.py` operates purely via filesystem copying (`shutil`) from `skills/` and `starter-templates/` with zero runtime coupling to skill internals; `UIUXProMax` scripts stay dependency-free on Python stdlib while `ProductArchitectureKit` isolates Pydantic IPO models inside `skills/ProductArchitectureKit/core/schemas.py`; cross-repo writes are forbidden without explicit lease (Section `10`).
- **Coding Conventions**: `from __future__ import annotations`, typed CLI arguments via `argparse`, strict Pydantic v2 `BaseModel` validation (`ConfigDict(extra="allow")` on `DesignElement` / `DesignState`), and deterministic exit codes (`0` on success).

## 3. Structural Architecture (C4 Context, Container & Component)
```mermaid
flowchart TD
    subgraph C1["C1: System Context"]
        HUM["Designer / Engineer / Agent Runtime"] -->|"CLI Flags / Design Brief"| SYS["Uiux Design Studio"]
        SYS -->|"Installed Skills & Compiled CSS Tokens"| TARGET["Target Client Workspace (.agents/skills & Contracts)"]
    end
    subgraph C2["C2: Containers"]
        INST["Skill Installer CLI (install.py)"] -->|"Copies Skills & Starters"| TARGET
        BM25["Design Engine (skills/UIUXProMax/scripts/search.py)"] -->|"Synthesizes DESIGN.md"| LINT["Token Compiler & Layer 0 Validator"]
    end
    subgraph C3["C3: Core Components"]
        MOD["Surface Mode & OKLCH World Selector"] --> Check{"Layer 0 Typography & Bounds Valid?"}
        Check -->|"Yes"| TOK["OKLCH CSS & Tailwind Token Emitter"]
        Check -->|"No"| ERR["Fail-Closed Layer0ValidationResult ERROR"]
        TOK --> PRIM["Spatial & StageShow CSS Primitives"]
    end
```

## 4. Runtime Flows & Failure Modes
- **Primary Synchronous Flow**: User invokes `install.py --ide agents --project TARGET_PROJECT_PATH --init-contracts` -> installer copies `UIUXProMax` and `ProductArchitectureKit` into target skill folder and seeds `PRODUCT.md` / `DESIGN.md` -> engineer runs `skills/UIUXProMax/scripts/search.py` to generate a design system or `skills/UIUXProMax/scripts/design_md_linter.py` to compile OKLCH tokens -> `ProductArchitectureKit` validates `DesignState` against `TypographyGovernanceContract` and `Layer0Rule`.
- **Background / Event Flows**: Pure on-demand CLI/library execution; no background daemons, schedulers, or persistent network listeners.
- **Failure & Degradation Matrix**:
| Failure Scenario | Detection Signal | Fail-Closed / Degraded Behavior | Recovery Path |
|---|---|---|---|
| Destination skill folder already exists | `dst.exists()` without `--force` in `install.py` | Emit `[SKIP]` and preserve existing folder without overwriting | Pass `--force` explicitly after verifying local edits |
| Missing `--project` and `--global` flags | Argument check in `install.py` `main()` | Print supported adapter list and exit cleanly (`0`) without disk writes | Re-run with `--project PATH` or `--global` |
| Layer 0 typography/density violation | `Layer0ValidationResult(passed=False, severity="ERROR")` | Block downstream UI handoff (`P5` QualityGate fails) | Reduce font families (`<=3`), scale steps (`<=8`), or raise size (`>=11px`) |

## 5. Data Architecture & Lifecycle
- **Owned Data Stores & Entities**: Static curated datasets inside `skills/UIUXProMax/` (`21` datasets covering `79` UI styles, `192` color palettes, `74` font pairings, `22` stacks, `24` motion recipes), JSON presets (`starter-templates/luxury_maritime_preset.json`), and Pydantic IPO models (`DesignElement`, `TypographyGovernanceContract`, `DesignState`, `Layer0Rule`, `Layer0ValidationResult` in `skills/ProductArchitectureKit/core/schemas.py`). No relational DB.
- **Schema Evolution & Migrations**: Pydantic contract evolution governed in `skills/ProductArchitectureKit/core/schemas.py`; dataset/schema migration test checklist: `TBD (verification required)`.
- **Retention, Backup & Disaster Recovery**: Version-controlled static datasets and templates in Git; `SPEC-PORTFOLIO-UDS` tracks upgrading `install.py`'s `shutil.rmtree` overwrite path to atomic staging.
- **PII & Data Classification**: Public/internal design tooling assets with zero user PII or credential storage.

## 6. External Interfaces & Spoke-Hub Contract
- **External Integrations**: Local filesystem skill directories of supported agent runtime client adapters configured via `install.py --ide` (`.agent/skills/`, `.agents/skills/`, and standard adapter directories).
- **Hub & Sibling-Spoke Isolation Contract**: Read-only governance sync with Control Tower (`53_PROJECT_MANAGEMENT`); cross-repo writes to sibling spokes are strictly prohibited unless the operator explicitly invokes `install.py --project TARGET_PATH` under an authorized task/lease (Section `10`).

## 7. Security, Trust Boundaries & Secrets
- **Authentication & Authorization**: Local CLI utility with zero network authentication or API keys required for core BM25 search, OKLCH compilation, or installation.
- **Trust Boundaries & Input/Output Guards**: `install.py` validates `--ide` choices against an explicit allowlist (`IDE_TARGETS` + `"all"`) and skips existing destinations unless `--force` is passed; pending hardening in `SPEC-PORTFOLIO-UDS` (`SWP-DST-05`) replaces `shutil.rmtree` with atomic staging.
- **Secrets Management**: Zero secrets, tokens, or API keys stored or required at runtime.

## 8. Deployment, Environments & Configuration
- **Environments (`local` / `staging` / `prod`)**: Local CLI execution and project/global skill distribution via `install.py`; static HTML/CSS demos viewable directly in browser (`examples/`). No hosted cloud runtime or CI workflow files currently configured (`TBD (verification required)`).
- **Configuration Contract (Keys Only)**: CLI flags `--ide`, `--project`, `--global`, `--init-contracts`, `--force` (`install.py`) and `--design-system`, `--project-name`, `--variance`, `--motion`, `--density`, `--persist`, `--output-dir` (`skills/UIUXProMax/scripts/search.py`); env vars: none required.
- **CI/CD Promotion Pipeline**: Local verification follows Section `11.1` and Section `11.5`; automated CI pipeline: `TBD (verification required)`.

## 9. Observability, SLOs & Non-Functional Requirements
- **Telemetry & Health Checks**: Deterministic `[OK]` / `[SKIP]` stdout status lines and exit codes from `install.py`; structured JSON output support (`--json`) in `skills/UIUXProMax/scripts/search.py`.
- **Alerting & Incident Triage**: Surface install or Layer 0 validation errors directly to caller stdout/stderr; escalate breaking starter-contract regressions to `Phương Võ`.
- **SLOs & NFR Budgets**: Zero external pip dependencies for core search/compilation/installer; target UI outputs enforce `>= 85%` `Operate` surface fill and WCAG 2.1 AA contrast compliance (`DESIGN_PLAYBOOK.md`).

## 10. Three-Node Socio-Technical Boundary & Autonomy Tiers (`53.REF.100`)
| Node | Nature | Canonical Responsibilities in `UDS` |
|---|---|---|
| `HUM` (Human Operator) | `1.0` Intent & Accountability | Approves Tier-2 escalations, picks Surface Mode & OKLCH Design World, and confirms target `--project` installs |
| `DET` (Deterministic Code) | `P=1` Certainty | Enforces `install.py` CLI flag allowlists, `TypographyGovernanceContract` / `Layer0Rule` validation, and OKLCH token compilation |
| `AGT` (Autonomous Agent) | `P in (0,1)` Reasoning | Executes context lookup, `SPEC`/`TC` authoring, design-system generation, and template/skill updates |

- **Interaction Edges**: `H-A` (`HUM <-> AGT` escalation on ambiguity/Tier-2), `H-D` (`HUM <-> DET` contract templates & Layer 0 checks), `A-D` (`AGT <-> DET` pre/post runtime tool gates).
- **Autonomy Tiers**:
  - **Tier 0 (`AGT`/`DET`)**: Read-only search, `install.py --list`, BM25 queries, and non-mutating validation.
  - **Tier 1 (`AGT`/`DET`)**: Scoped `skills/`, `starter-templates/`, `examples/`, spec, and test edits in isolated branches/worktrees passing Section `11.3` gates.
  - **Tier 2 (`HUM` Sign-Off Required)**: Scope >30%, `install.py --global --force` overwrites on host adapters, destructive data deletion, cross-project writes, Ring-0 governance mutations, and `git push --force` — escalate to `Phương Võ` via the configured HITL channel before mutation.

## 11. Software Development SOP (`SOP-CODING-01`)
### 11.1 Local Setup & Verification Commands
- **Local Bootstrap & Run**: `python install.py --list` and `python install.py --ide agents --project TARGET_PROJECT_PATH --init-contracts`.
- **Verification Suite**: `python install.py --list` and `python skills/UIUXProMax/scripts/search.py "fintech dark dashboard" --design-system --project-name "demo"` (automated test suite: `TBD (verification required)`).

### 11.2 Work-Size Triage & Definition of Ready (`DoR`)
| Work Class | Trigger Bounds | Governing Lifecycle & Artifacts |
|---|---|---|
| Non-Code Knowledge Work | Docs, research, ops, strategy with `0` production code files | `SOP-GENERIC-7P` (outline + `DoD` checklist; no `UTOP` overhead) |
| Surgical Existing Fix | Single existing code file, `<= 30` LOC diff, no schema/API change | `SOP-CODING-01` fast-path (active `DoD` + mandatory post-edit test run) |
| Tier-1 `Micro-UTOP` | New module or `<= 3` code files / `<= 30m` | `10_SPECS/SPEC-*.md` + `tests/data/TC-*_data.json` (`MinTC >= 12`, `>= 40%` adversarial) |
| Tier-2 `Macro-UTOP` | `> 3` new modules, public API/schema change, or `>= 2` specs | Full 17-artifact `docs/UC-*.md` + `.feature` behavioral suite + `TC-*_data.json` |

- **Definition of Ready (`DoR`)**: Clear problem statement and `DoD-1..N`, verified upstream dependencies, known target verification command (`install.py` / `search.py` / `design_md_linter.py`), and confirmed Tier-0/1 vs. Tier-2 authority (per Section `10`).

### 11.3 7-Phase Coding Lifecycle (`P1`–`P7`, `53.REF.07`)
| Phase | Name | Required Actions & Embedded BDI Steps | Deterministic Gates & Proofs |
|---|---|---|---|
| `P1` | Intake & Register | Run `Step -3 (Beliefs)` context discovery (`hot.md`, `log.md`, `DESIGN_PLAYBOOK.md`) and triage work class per Section `11.2` | `GW-DELIV-SANITY-01`, `GW-DOC-FIRST-01` |
| `P2` | Plan & UTOP Spec | Run `Step -2 (Desires)` via `GW-OPT-NEUTRAL-01`, Pre-Mortem Stress Test & `360°` Feedback; reference `ARCHITECTURE.md` and trigger `SDLC:project_architecture_md_prompt` (`v2`) on structural changes; author `SPEC-*.md` + `tests/data/TC-*_data.json` (`MinTC >= 12`); execute `Step -1 (Intentions)` WBS & Kahn DAG waves with locked `DoD-1..N` | `GW-UTOP-01/02`, `GW-OPT-NEUTRAL-01`, `GW-P2-STRESS-360-01` |
| `P3` | Authorize | Verify Tier-0/1 vs. Tier-2 authority per Section `10`, provision `.worktrees/feat-*` isolated branch, and lock disjoint file write-sets | `GW-GIT-BRANCH-01`, `GW-DOD-LOOP-01` |
| `P4` | Parallel Execute | Apply **Iron Law of TDD** (write failing test/assertion first, verify fail, implement minimal code, refactor), execute Section `11.1` checks, and run `RF-001` | `GW-HEADLESS-01`, `GW-UTOP-01`, `EX-003` |
| `P5` | Validate & Review | Run strictly ordered checks: `Lint/Layer 0 -> SAST -> CLI & Schema Verification -> QualityGate (EAI >= 0.98) -> 1:1 DoD Matrix (0 FAIL)`, plus `RF-002` | `GW-QG-01`, `GW-DOD-LOOP-01`, `GW-PROOF-01` |
| `P6` | Approve & Integrate | Obtain independent Separation of Duties (`SoD`: `approver_id != executor_id`) review, confirm `0 FAIL`, and integrate per Section `11.5` | `GW-SOD-01`, `GW-GIT-BRANCH-01` |
| `P7` | Close & Learn | Verify zero canary/temp residuals, update `hot.md` (`<= 500w`), append `log.md`, and run `RF-003` crystallization | `GW-CANARY-01`, `GW-CACHE-01` |

### 11.4 Testing Strategy
- **Pyramid**: Fast isolated **unit** tests (Pydantic `Layer0Rule` / `TypographyGovernanceContract` validation, BM25 dataset queries) > **integration** tests (`install.py` dry/temp-dir installations with `--init-contracts`, `design_md_linter.py` token compilation) > **visual & WCAG E2E** verification (rendering `examples/` HTML specs and verifying contrast/layout primitives).
- **Fixture & Adversarial Policy**: Store declarative test vectors in `tests/data/TC-*_data.json` with `>= 40%` negative/adversarial cases validating invalid `--ide` targets, non-forced overwrites, and Layer 0 typography violations.

### 11.5 Git, Release, Hotfix & Rollback SOP
- **Branching & Commits**: Develop on `.worktrees/feat-*` branches using conventional commits; prohibit direct commits to protected `main` or `git push --force`.
- **Versioning & Release**: Tag releases with `SemVer` (`MAJOR.MINOR.PATCH`) after Section `11.3` `P5` and `P6` pass; synchronize skill version metadata across `skills/` and `README.md`.
- **Hotfix & Rollback**: For severity-1 incidents, branch `hotfix/TICKET-ID` from the latest release tag, add a regression check proving the fix, fast-track `P5`+`P6` checks, or revert the offending merge commit immediately (`rollback`).

### 11.6 Exception & Reflection Loops
| Code | Trigger | Mandatory Action |
|---|---|---|
| `EX-001` | Phase `P2` Spec/Plan rejection or missing `DoR` | Re-negotiate scope and rework `SPEC`/`TC` in `P2` |
| `EX-002` | Tier-2 boundary reached (per Section `10`) | Halt mutation and escalate to `Phương Võ` via HITL |
| `EX-003` | AST / Git merge conflict across parallel waves | Decouple conflicting write-sets and re-order Kahn DAG |
| `EX-004` | Test failure or quality gate breach in `P5` | Return failing stream to `P4` for targeted fix |
| `RF-001` / `RF-002` / `RF-003` | Subtask (`30s`), Task (`1m`), Sprint closure | Distill defects and reusable heuristics into specs, skills, or `DET` guards |

## 12. Decisions, Traceability & Maintenance
### 12.1 Architecture Decision Records (`ADR`) & Open Decisions
| ADR ID | Decision | Status | Rationale & Trade-offs | Traces |
|---|---|---|---|---|
| `ADR-001` | Keep `install.py` and `UIUXProMax` BM25/OKLCH scripts dependency-free on Python 3.10+ stdlib while enforcing strict Pydantic v2 Layer 0 contracts in `ProductArchitectureKit` | `Accepted` | Enables zero-friction cross-client installation without pip bootstrap failures while preserving deterministic Layer 0 validation | `UC-86-01` / `S01` |

### 12.2 Upstream Traceability
- **Use Case 3.0 Spec**: `53_PROJECT_MANAGEMENT/10_SPECS/SPEC-PORTFOLIO-UDS.md` (`UC-86-01` / `S01`)

### 12.3 Maintenance Triggers & Revision History
- **Update Triggers**: Update `ARCHITECTURE.md` via `SDLC:project_architecture_md_prompt` (`v2`) in the same PR whenever adding/removing containers, external integrations, data stores, security boundaries, or build/test commands.
- **History**: `2026-12-18 | v1.0.0 | Initial governed architecture baseline (create).`
