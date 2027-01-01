# [SSOT] TASKS.md - Central Registry & Task Tracker

> Single Source of Truth (SSOT) for orchestrating technical and functional tasks.
> Absolute rule for AI Agents: Consult before every task, update immediately on completion.
> Strict ceiling: 250 lines.

---

## Synthetic Kanban View

```
+-------------------------+  +-------------------------+  +-------------------------+
| [>] IN PROGRESS (SP 01) |  |   [?] FUTURE BACKLOG    |  |       [X] ARCHIVES      |
+-------------------------+  +-------------------------+  +-------------------------+
|                         |  |                         |  | [x] TASK-REL-07         |
|                         |  |                         |  | [x] TASK-SEC-SKILLS-01  |
|                         |  |                         |  | [x] TASK-REL-06         |
|                         |  |                         |  | [x] TASK-RSI-HYGIENE-01 |
|                         |  |                         |  | [x] TASK-RSI-LOOP-01    |
|                         |  |                         |  | [x] TASK-REL-05         |
|                         |  |                         |  | [x] TASK-SPECIALIST-01  |
|                         |  |                         |  | [x] TASK-REL-04         |
|                         |  |                         |  | [x] TASK-PRECOMMIT-01   |
|                         |  |                         |  | [x] TASK-SPRINT-GATE-01 |
|                         |  |                         |  | [x] TASK-REL-03         |
|                         |  |                         |  | [x] TASK-RULES-SYNC-01  |
|                         |  |                         |  | [x] TASK-REL-02         |
|                         |  |                         |  | [x] TASK-TEST-SECRET-01 |
|                         |  |                         |  | [x] TASK-PRIVACY-MODEL-01|
|                         |  |                         |  | [x] TASK-DOCS-07        |
|                         |  |                         |  | [x] TASK-SYNC-IGNORE-01 |
|                         |  |                         |  | [x] TASK-SYNC-SCOPE-01  |
|                         |  |                         |  | [x] TASK-SEC-HARDEN-01  |
|                         |  |                         |  | [x] TASK-SEC-PERF-01    |
|                         |  |                         |  | [x] TASK-FRICTION-01    |
|                         |  |                         |  | [x] TASK-DOCS-06        |
|                         |  |                         |  | [x] TASK-DOCS-05        |
|                         |  |                         |  | [x] TASK-HONESTY-01     |
|                         |  |                         |  | [x] TASK-MODEL-MAP-01   |
|                         |  |                         |  | [x] TASK-SEC-FIX-01     |
|                         |  |                         |  | [x] TASK-V22-ISOLATE-01 |
|                         |  |                         |  | [x] TASK-SYNC-01        |
|                         |  |                         |  | [x] TASK-GIT-01         |
|                         |  |                         |  | [x] TASK-I18N-01        |
|                         |  |                         |  | [x] TASK-SCRIPTS-01     |
|                         |  |                         |  | [x] TASK-RSI-RESET-01   |
|                         |  |                         |  | [x] TASK-DOCS-01        |
|                         |  |                         |  | [x] TASK-DOCS-02        |
|                         |  |                         |  | [x] TASK-RSI-SPEC-01    |
|                         |  |                         |  | [x] TASK-DECOUPLE-01    |
|                         |  |                         |  | [x] TASK-CI-01          |
|                         |  |                         |  | [x] TASK-CI-FIX-01      |
|                         |  |                         |  | [x] TASK-MEM-01         |
|                         |  |                         |  | [x] TASK-PAT-01         |
|                         |  |                         |  | [x] TASK-TOPO-SCOPE-01  |
|                         |  |                         |  | [x] TASK-ORCH-01        |
|                         |  |                         |  | [x] TASK-DOCS-03        |
|                         |  |                         |  | [x] TASK-TOOL-01        |
|                         |  |                         |  | [x] TASK-PRUNE-SCOPE-01 |
|                         |  |                         |  | [x] TASK-TELEM-01       |
|                         |  |                         |  | [x] TASK-DOCS-04        |
|                         |  |                         |  | [x] TASK-HANDOFF-01     |
+-------------------------+  +-------------------------+  +-------------------------+
```

---

## Active Sprint 01: Project Setup & Initialization

- [x] **`TASK-REL-07` - Seal & Publish Protocol Release v0.5.0**
  - **Priority:** HIGH
  - **Target files:** `CHANGELOG.md`, `docs/TASKS.md`
  - **Acceptance criteria:**
    - [x] `TASK-REL-07.01`: Fold the `[Unreleased]` Skill RSI Interop Contract entries into `[0.5.0] - 2026-12-26` and keep an empty `[Unreleased]` section.
    - [x] `TASK-REL-07.02`: Validate `100/100 PASS` + `--guardrail`, commit, and push tag `v0.5.0` (triggers the GitHub Release workflow).

- [x] **`TASK-MEMORY-01` - Project Memory Journal, Local Telemetry History & RSI Skill Interop Contract**
  - **Priority:** HIGH
  - **Target files:** `evals/memory_journal.py`, `evals/telemetry_hook.py`, `evals/rsi_orchestrator.py`, `evals/version_manager.py`, `evals/security_audit.py`, `evals/tests/test_evals.py`, `.gitignore`, `AGENTS.md`, `.agents/workflows/rsi-feature.md`, `README.md`, `CHANGELOG.md`, `VERSION`, `docs/ARCHITECTURE.md`, `docs/AGENT_OPERATIONS.md`, `docs/TASKS.md`, `docs/archive/tasks/sprint_archive_2026_12.md`
  - **Acceptance criteria:**
    - [x] `TASK-MEMORY-01.01`: Implement pure-ASCII stdlib `evals/memory_journal.py` (append-only `docs/memory/journal.jsonl`, `add`/`decide`/`append`/`resolve`/`list`/`show`/`summary`/`render`/`validate`, derived status, evidence sha256, task/handoff checks, secret scan) with unit tests.
    - [x] `TASK-MEMORY-01.02`: Append rotated local run telemetry to `.agents/telemetry/telemetry_history.jsonl`, integrate memory into `--pulse`/`--guardrail`/Scope Drift/sync/security allowlists, update docs, and pass `run_fullstack_eval.py` (`100/100 PASS`).

- [x] **`TASK-INTEROP-01` - Skill RSI Interop Contract Documentation & Protocol Cross-Links**
  - **Priority:** MEDIUM
  - **Target files:** `docs/RSI_INTEROP.md`, `docs/AGENT_OPERATIONS.md`, `docs/ARCHITECTURE.md`, `README.md`, `AGENTS.md`, `CHANGELOG.md`, `docs/TASKS.md`
  - **Acceptance criteria:**
    - [x] Author canonical `docs/RSI_INTEROP.md` covering profile schema, `--tasks-out`/`--handoff-out`/`--journal-out` formats, gate mapping, host merge workflow, security rules, reference implementations, and pack mirroring.
    - [x] Link and summarize the contract in `README.md`, `docs/AGENT_OPERATIONS.md`, `docs/ARCHITECTURE.md`, and `AGENTS.md`; record changes in `CHANGELOG.md`.
    - [x] Pass `python evals/run_fullstack_eval.py` (`100/100 PASS`), `evals/security_audit.py`, `--guardrail`, and `--sprint-gate`.

- [x] **`TASK-INTEROP-02` - Make RSI Interop Contract Link & Section Visible in Protocol README**
  - **Priority:** HIGH
  - **Target files:** `README.md`, `docs/TASKS.md`
  - **Acceptance criteria:**
    - [x] Add a top-of-README callout linking `docs/RSI_INTEROP.md` and README section 15 (Skill RSI Interop Contract); verify the section, TOC entry, layout entry and remote raw README all contain it.
    - [x] Pass `python evals/run_fullstack_eval.py` (`100/100 PASS`), `evals/security_audit.py`, `--guardrail`, and `--sprint-gate`; push to `origin/main`.

- [x] **`TASK-RSI-CAP-01` - Promote RSI Capability Expansion (Lifecycle Status, Evidence Consolidation, Heartbeat Convergence, Gate Ingest, CI Reports)**
  - **Priority:** HIGH
  - **Target files:** `evals/memory_engine.py`, `evals/cognitive_heartbeat.py`, `evals/rsi_orchestrator.py`, `evals/run_fullstack_eval.py`, `evals/security_audit.py`, `evals/version_manager.py`, `evals/tests/test_evals.py`, `evals/tests/test_memory_autocap.py`, `.agents/rules/modules/rsi_autocap.md`, `.agents/rules/modules/pattern_recognition.md`, `docs/TASKS.md`, `docs/memory/journal.jsonl`, `docs/memory/MEMORY.md`
  - **Acceptance criteria:**
    - [x] Promote validated lab capabilities: `--status [--format]`, evidence-weighted consolidation, review-only `cognitive_heartbeat.py` convergence, `--ingest-gates`, and JSON/SARIF outputs for status/heartbeat/sprint-gate.
    - [x] Restore `closed_sprint_tasks[-1:]` guardrail fallback with regression test and align memory journal evidence hashes.
    - [x] Pass `python evals/run_fullstack_eval.py` (`100/100 PASS`), `evals/security_audit.py`, `--guardrail`, and `--sprint-gate`; push to `origin/main`.

- [x] **`TASK-INTEROP-03` - Document Agent Contract Extension and Arbiter Findings in RSI Interop Guide**
  - **Priority:** MEDIUM
  - **Target files:** `docs/RSI_INTEROP.md`, `docs/TASKS.md`
  - **Acceptance criteria:**
    - [x] Document optional `contract` / `contract_version` profile fields and validator checks, structured bias/reach finding refs, updated arbiter gate mapping, and contract CLI flags.
    - [x] Pass `python evals/run_fullstack_eval.py` (`100/100 PASS`), `evals/security_audit.py`, `--guardrail`, and `--sprint-gate`; push to `origin/main`.


---

## Completed Tasks History

| Date | Task ID | Title & Description | Created / Modified Files |
| :--- | :--- | :--- | :--- |
| 2026-11-03 | TASK-GIT-01 | Git Initialization & Security Audits | `.gitignore`, `evals/security_audit.py`, `evals/run_fullstack_eval.py`, `docs/TASKS.md` |
| 2026-11-03 | TASK-I18N-01 | Complete Repository Internationalization (EN) | `README.md`, `AGENTS.md`, `CHANGELOG.md`, `docs/TASKS.md`, `.agents/**/*`, `evals/**/*`, `.gitignore` |
| 2026-11-03 | TASK-SCRIPTS-01 | Clean Emojis & Pure ASCII Output in Scripts | `evals/memory_engine.py`, `evals/rsi_orchestrator.py`, `evals/security_audit.py`, `evals/stack_inspector.py`, `evals/version_manager.py`, `docs/TASKS.md` |
| 2026-11-03 | TASK-RSI-RESET-01 | RSI Reset Engine & `/reset-rsi` Workflow | `evals/reset_rsi.py`, `.agents/workflows/reset-rsi.md`, `docs/TASKS.md` |
| 2026-11-03 | TASK-DOCS-01 | GitHub Documentation Suite & Open Source Readiness | `README.md`, `docs/ARCHITECTURE.md`, `CONTRIBUTING.md`, `LICENSE`, `docs/TASKS.md` |
| 2026-11-04 | TASK-DOCS-02 | Production-Grade Docs, Pure ASCII, Modern Agentic IDEs & Mermaid | `README.md`, `docs/ARCHITECTURE.md`, `AGENTS.md`, `CONTRIBUTING.md`, `.agents/**/*`, `docs/TASKS.md` |
| 2026-11-04 | TASK-RSI-SPEC-01 | Protocol Versioning, Battle-Tested IDE Use Cases & Deterministic Emoji Guard | `VERSION`, `package.json`, `evals/security_audit.py`, `evals/version_manager.py`, `.agents/rules/system_core.md`, `README.md`, `docs/TASKS.md` |
| 2026-11-04 | TASK-DECOUPLE-01 | Decouple Protocol from Application Layer, Remove Premature package.json | `VERSION`, `evals/version_manager.py`, `README.md`, `docs/TASKS.md` |
| 2026-11-04 | TASK-CI-01 | GitHub Actions CI & Automated Release Pipelines | `.github/workflows/ci.yml`, `.github/workflows/release.yml`, `docs/TASKS.md` |
| 2026-11-04 | TASK-CI-FIX-01 | Fix Linux CI Subprocess Execution in Deterministic Judge | `evals/run_fullstack_eval.py`, `docs/TASKS.md` |
| 2026-11-05 | TASK-MEM-01 | Refine 2-Step Lossless Memory Consolidation & Module Splitting | `README.md`, `docs/ARCHITECTURE.md`, `.agents/prompts/meta_optimizer.md`, `.agents/workflows/rsi-feature.md`, `docs/TASKS.md` |
| 2026-11-05 | TASK-PAT-01 | Hybrid Pattern Recognition & Operational Security Engine | `.agents/rules/modules/pattern_recognition.md`, `.agents/rules/fullstack_playbook.md`, `evals/memory_engine.py`, `evals/security_audit.py`, `README.md`, `docs/ARCHITECTURE.md`, `docs/TASKS.md` |
| 2026-11-05 | TASK-TOPO-SCOPE-01 | Topological Repo Map, Blast Radius Analyzer & Scope Drift Guard | `evals/stack_inspector.py`, `evals/rsi_orchestrator.py`, `.agents/rules/modules/pattern_recognition.md`, `.agents/workflows/rsi-feature.md`, `README.md`, `docs/ARCHITECTURE.md`, `docs/TASKS.md` |
| 2026-11-05 | TASK-ORCH-01 | Cold-Start Session Pulse (`--pulse`) & Automated Task Rollover (`--rollover`) | `evals/rsi_orchestrator.py`, `.agents/workflows/rsi-feature.md`, `README.md`, `docs/ARCHITECTURE.md`, `docs/TASKS.md` |
| 2026-11-05 | TASK-DOCS-03 | Comprehensive README Overhaul with Hero Header & Full Protocol Cycle | `README.md`, `docs/TASKS.md` |
| 2026-11-05 | TASK-TOOL-01 | Tooling Status & Conversational Installation Request in Pulse | `evals/stack_inspector.py`, `evals/rsi_orchestrator.py`, `docs/TASKS.md` |
| 2026-11-06 | TASK-PRUNE-SCOPE-01 | Autonomous Stack Profiler, Lossless Skill Pruning & `[Scope: XS..XL]` Sizing | `evals/stack_inspector.py`, `evals/rsi_orchestrator.py`, `.gitignore`, `README.md`, `docs/ARCHITECTURE.md`, `docs/TASKS.md` |
| 2026-11-12 | TASK-TELEM-01 | Telemetry-Native Execution & Real Transcript Extraction (v2.1) | `evals/memory_engine.py`, `evals/run_fullstack_eval.py`, `evals/rsi_orchestrator.py`, `evals/telemetry_hook.py`, `.gitignore`, `docs/TASKS.md` |
| 2026-11-12 | TASK-DOCS-04 | Update README for v2.1 Telemetry-Native Capabilities | `README.md`, `docs/TASKS.md` |
| 2026-12-25 | TASK-SEC-SKILLS-01 | Harden Skill-Pack Compatibility: Scan Skills Tests & Remove Audit False Positives | `evals/security_audit.py`, `evals/tests/test_evals.py`, `docs/TASKS.md` |
| 2026-12-25 | TASK-HANDOFF-01 | Agent Handoff Contract v1 (`AHC-1`) Bus for Cross-Skill Communication | `evals/handoff_bus.py`, `evals/version_manager.py`, `evals/security_audit.py`, `evals/rsi_orchestrator.py`, `evals/tests/test_evals.py`, `AGENTS.md`, `README.md`, `docs/*.md` |
