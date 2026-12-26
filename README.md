# Agentic RSI Protocol

```
    ___                    __  _         ____  _____ ____     ____             __                  __
   /   | ____ ____  ____  / /_(_)____   / __ \/ ___//  _/    / __ \_________  / /_____  _________  / /
  / /| |/ __ `/ _ \/ __ \/ __/ / ___/  / /_/ /\__ \ / /     / /_/ / ___/ __ \/ __/ __ \/ ___/ __ \/ / 
 / ___ / /_/ /  __/ / / / /_/ / /__   / _, _/___/ // /     / ____/ /  / /_/ / /_/ /_/ / /__/ /_/ / /  
/_/  |_\__, /\___/_/ /_/\__/_/\___/  /_/ |_|/____/___/    /_/   /_/   \____/\__/\____/\___/\____/_/   
      /____/                                                                                          
```

> **A deterministic runtime specification, cognitive compass, and closed feedback loop designed for modern autonomous coding agents.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Protocol Version](https://img.shields.io/badge/Protocol-v0.5.0-blue.svg)](VERSION)
[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Status](https://img.shields.io/badge/RSI%20Judge-100%2F100%20PASS-brightgreen.svg)]()
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey.svg)]()
[![Encoding](https://img.shields.io/badge/Encoding-Pure%20ASCII%20Safe-success.svg)]()

---

The **Recursive Self-Improvement (RSI) Protocol** is a language-agnostic engineering framework and deterministic runtime specification designed specifically for modern **Agentic Coding Environments** (such as Cursor, Windsurf, Google Antigravity, Claude Code, GitHub Copilot Workspace, and Cline / Roo Code).

It establishes an inviolable operational contract between human developers and autonomous coding agents: eliminating context saturation, preventing unverified mutations, enforcing deterministic evaluation, and enabling agents to distill debugging lessons into durable procedural memory.

> **New:** Read the dedicated **[Agent Operations Guide (`docs/AGENT_OPERATIONS.md`)](docs/AGENT_OPERATIONS.md)** for a complete reference on how Lead and `rsi-specialist` agents collaborate, handle blockers (`[!] BLOCKED`), audit pre-commit security/performance, and capitalize rules. For standalone skills and skill packs, read the **[Skill RSI Interop Contract (`docs/RSI_INTEROP.md`)](docs/RSI_INTEROP.md)** summary in [section 15](#15-skill-rsi-interop-contract-profiles-sidecars--journal-drafts).

---

## Table of Contents

- [The Challenge with Modern Agentic Coding Environments](#the-challenge-with-modern-agentic-coding-environments)
  - [Real-World Failure Scenario 1: Monolithic Prompt Attention Dilution](#real-world-failure-scenario-1-monolithic-prompt-attention-dilution)
  - [Real-World Failure Scenario 2: Multi-File Cascade Regression & Panic Edits](#real-world-failure-scenario-2-multi-file-cascade-regression--panic-edits)
  - [Real-World Failure Scenario 3: Session Amnesia & The Repeated Trap](#real-world-failure-scenario-3-session-amnesia--the-repeated-trap)
  - [Real-World Failure Scenario 4: Accidental Secret Leakage & Incomplete Gitignore](#real-world-failure-scenario-4-accidental-secret-leakage--incomplete-gitignore)
  - [Real-World Failure Scenario 5: Terminal Charset Crash (Windows CP1252 & CI)](#real-world-failure-scenario-5-terminal-charset-crash-windows-cp1252--ci)
  - [Real-World Failure Scenario 6: Uncontrolled Scope Drift & Over-Zealous Refactoring](#real-world-failure-scenario-6-uncontrolled-scope-drift--over-zealous-refactoring)
  - [Real-World Failure Scenario 7: Reinventing the Wheel & Singleton Fragmentation](#real-world-failure-scenario-7-reinventing-the-wheel--singleton-fragmentation)
- [The RSI Architectural Solution](#the-rsi-architectural-solution)
  - [AI Operating System Architecture Mapping](#ai-operating-system-architecture-mapping)
  - [Plan -> Act -> Evaluate -> Improve Closed Loop](#plan---act---evaluate---improve-closed-loop)
  - [What "RSI" Means Here (Applied Harness-Level RSI)](#what-rsi-means-here-applied-harness-level-rsi)
- [End-to-End Operational Lifecycle Diagram](#end-to-end-operational-lifecycle-diagram)
- [Key Guarantees and Capabilities](#key-guarantees-and-capabilities)
  - [1. Inviolable Single Source of Truth](#1-inviolable-single-source-of-truth-ssot)
  - [2. Memory Duality and Anti-Bloat Guardrails](#2-memory-duality-and-anti-bloat-guardrails)
  - [3. Dynamic Contextual Injection](#3-dynamic-contextual-injection)
  - [4. Adaptive Deterministic Judge](#4-adaptive-deterministic-judge)
  - [5. Meta-Cognitive Mutation Loop](#5-meta-cognitive-mutation-loop)
  - [6. Zero-Leak Security Audit](#6-zero-leak-security-audit)
  - [7. Deterministic Pure ASCII & Emoji Hygiene Enforcement](#7-deterministic-pure-ascii--emoji-hygiene-enforcement)
  - [8. Hybrid Pattern Recognition & Fast-Fail Diagnostic Reflex](#8-hybrid-pattern-recognition--fast-fail-diagnostic-reflex)
  - [9. Topological Repo Map & Predictive Blast Radius](#9-topological-repo-map-autonomous-stack-profiler--lossless-skill-pruning)
  - [10. Scope Sizing, Drift Guard & Task Rollover](#10-scope-xsxl-sizing-scope-drift-guard--automated-task-rollover)
  - [11. Telemetry-Native Execution & Observability](#11-telemetry-native-execution--zero-estimation-observability)
  - [12. On-Demand Specialist Agent (`rsi-specialist`) & Pre-Commit Sprint Gate](#12-on-demand-specialist-agent-rsi-specialist--pre-commit-sprint-gate)
  - [13. Agent Handoff Contract v1 (AHC-1) Cross-Skill Bus](#13-agent-handoff-contract-v1-ahc-1-cross-skill-bus)
  - [14. Project Memory Journal (Durable Decisions & Telemetry History)](#14-project-memory-journal-durable-decisions--telemetry-history)
  - [15. Skill RSI Interop Contract (Profiles, Sidecars & Journal Drafts)](#15-skill-rsi-interop-contract-profiles-sidecars--journal-drafts)
- [Protocol Versioning Specification](#protocol-versioning-specification)
- [Quick Start Guide](#quick-start-guide)
  - [Using as a GitHub Template](#using-as-a-github-template)
  - [Integrating into an Existing Codebase](#integrating-into-an-existing-codebase)
- [Agent Slash Commands and Workflows](#agent-slash-commands-and-workflows)
  - [`/rsi-feature` - End-to-End Feature Development](#rsi-feature---end-to-end-feature-development)
  - [`/reset-rsi` - Starting a Fresh Project](#reset-rsi---starting-a-fresh-project)
- [Repository Layout](#repository-layout)
- [CLI Tooling Reference](#cli-tooling-reference)
- [Inviolable Rules for AI Agents](#inviolable-rules-for-ai-agents)
- [Contributing](#contributing)
- [License](#license)

---

## The Challenge with Modern Agentic Coding Environments

Autonomous coding agents (Cursor Agent, Windsurf Cascade, Google Antigravity, Claude Code, Cline) can inspect whole workspaces, edit multiple files simultaneously, and execute terminal commands. However, on production codebases, unconstrained agents consistently degrade across seven documented failure patterns:

### Real-World Failure Scenario 1: Monolithic Prompt Attention Dilution
- **The Problem:** Teams frequently create a monolithic 800-line `.cursorrules` or system prompt containing all database, UI, Tailwind, API, and authentication rules.
- **What happens:** After 10 conversation turns, the agent's attention window is flooded with conversational context. The agent suffers from **attention drift** and violates key rules. For example, it might instantiate `const prisma = new PrismaClient()` directly inside an edge serverless function rather than using a singleton client.
- **Production impact:** In serverless architectures (Vercel, AWS Lambda), each invocation spawns a new connection pool, rapidly exhausting PostgreSQL connection limits (`FATAL: remaining connection slots are reserved`) and bringing down production.
- **The RSI Fix:** Rules are decentralized into tiny, single-domain files in `.agents/rules/modules/` (< 80 lines each). `evals/memory_engine.py` dynamically injects only `db.md` when database files are touched, preserving 100% of the agent's attention on critical invariants.

### Real-World Failure Scenario 2: Multi-File Cascade Regression & Panic Edits
- **The Problem:** A developer asks an agent in Composer or Cascade mode to add a new field to a user profile form.
- **What happens:** The agent modifies the TypeScript schema in `types/user.ts` and the frontend form in `ProfileForm.tsx`, but forgets to update the backend action validator in `actions/user.ts`. When running a quick test, it encounters a validation mismatch. In panic mode, the agent begins touching unrelated files, adding `@ts-ignore` comments, altering utility libraries, and introducing breaking changes across 10+ files.
- **The RSI Fix:** The agent must adhere to the 3-tier Anti-Saturation Cadence. Micro-edits proceed freely, but milestone closure triggers `evals/run_fullstack_eval.py --quick`. The deterministic judge catches the exact schema error and logs at most 10 significant lines in `evals/logs/trajectory_latest.json`. The agent is constrained to a 3-attempt repair loop, preventing uncontrolled code mutations.

### Real-World Failure Scenario 3: Session Amnesia & The Repeated Trap
- **The Problem:** An agent spends 40 minutes diagnosing a subtle race condition in an asynchronous job queue. It finally identifies the solution (making the worker strictly idempotent and verifying the webhook signature).
- **What happens:** The developer finishes the session. The next morning, a different developer (or the same developer in a new chat) asks the agent to implement another webhook handler. Having zero cross-session memory, the agent repeats the exact same vulnerability.
- **The RSI Fix:** The Meta-Cognitive Mutation Loop (Phase 3). Whenever a task resolves an incident, the agent adopts `.agents/prompts/meta_optimizer.md` and distills the lesson into a permanent rule (e.g., `[R-API-04] Make asynchronous jobs strictly idempotent...`) committed to git. Future agents inherit the immunization automatically.

### Real-World Failure Scenario 4: Accidental Secret Leakage & Incomplete Gitignore
- **The Problem:** An agent creates a quick script to test a Stripe webhook or Supabase query, hardcoding a real API key or creating an untracked `.env.local` variant.
- **What happens:** The developer runs `git commit -am "add test"` without reviewing every generated artifact. The private key or secret token is pushed to GitHub, triggering security revoke warnings or exposed cloud infrastructure.
- **The RSI Fix:** [`evals/security_audit.py`](evals/security_audit.py) executes before every commit and build. It validates that `.gitignore` actively blocks `.env*`, `*.pem`, `*.key`, and dependencies, while scanning all files with regex patterns for AWS, OpenAI, GitHub, Slack, and database passwords.

### Real-World Failure Scenario 5: Terminal Charset Crash (Windows CP1252 & CI)
- **The Problem:** Developers or agents decorate terminal scripts and test outputs with emojis and Unicode symbols (`[PASS] <checkmark>`, `[FAIL] <cross>`, `Launching... <rocket>`).
- **What happens:** When executed in default Windows PowerShell (CP1252 / ISO-8859-1) or in minimal Linux Docker containers without UTF-8 locale configuration, Python crashes abruptly:
  `UnicodeEncodeError: 'charmap' codec can't encode characters in position 23-24: character maps to <undefined>`
  The agent cannot read its own test results and gets trapped in an unresolvable loop trying to fix functional code that was never broken.
- **The RSI Fix:** The protocol mechanically enforces **pure ASCII output** in executable scripts. The judge in `evals/security_audit.py` actively scans all Python scripts (`evals/**/*.py`) for any non-ASCII or emoji characters, failing with exit code 1 if any agent commits an emoji, while preserving accented prose in Markdown documentation.

### Real-World Failure Scenario 6: Uncontrolled Scope Drift & Over-Zealous Refactoring
- **The Problem:** An agent is asked to fix a typo or add a small validation rule in a controller. While reading adjacent code, the agent decides to refactor utility files, change function names in unrelated modules, and rewrite tests.
- **What happens:** A simple 1-line change turns into a 15-file pull request, invalidating open PRs, triggering regression bugs, and requiring massive manual review.
- **The RSI Fix:** The **Scope Drift Guard** (`python evals/rsi_orchestrator.py --scope`). The orchestrator matches `git status --porcelain` against the declared `Target files:` in `docs/TASKS.md`. Any modification outside the task scope is detected immediately and blocked.

### Real-World Failure Scenario 7: Reinventing the Wheel & Singleton Fragmentation
- **The Problem:** An agent needing to execute a Redis query or interact with S3 object storage writes a new helper file (`src/utils/myRedis.ts`), creating an unpooled client connection that duplicates an existing, properly configured singleton in `src/lib/redis.ts`.
- **What happens:** The codebase fragments into multiple competing client wrappers with inconsistent configurations, missing environment variable validations, and connection leakages.
- **The RSI Fix:** The **Topological Repo Map** (`python evals/stack_inspector.py --map`). In $O(1)$ and under 25 lines, the agent inspects canonical singletons, core infrastructure, and top hubs before writing code, strictly obeying rule `[R-PAT-02]` (Structural Mimicry).

---

## The RSI Architectural Solution

The **Agentic RSI Protocol** introduces a deterministic, self-contained closed feedback loop for coding agents:

- **Strict Task Governance:** The agent cannot write or edit code without an explicit task registered in `docs/TASKS.md`.
- **Instant Situational Awareness:** A 1-command cold-start cockpit briefing (`evals/rsi_orchestrator.py --pulse`) delivers repo health, active tasks, git status, and matched rules in `< 50ms`.
- **Topological Discovery & Blast Radius:** Identifies singletons in $O(1)$ (`--map`) and computes reverse-dependency impact (`--impact <file>`) before altering shared interfaces.
- **Dynamic Context Injection:** Rather than loading all engineering rules into every prompt, rules are split into modular sub-playbooks (`< 80 lines` each) in `.agents/rules/modules/`. The engine inspects target files and injects only relevant rules.
- **Deterministic Judge & Fast-Fail Reflex:** A lightweight evaluation harness (`evals/run_fullstack_eval.py`) validates typecheck, linters, schemas, and security while timing every check (`duration_ms`). On failure, `--diagnose` maps known error signatures to 1-line fixes in `< 10ms`.
- **Scope Discipline & Automated Rollover:** Changes must match the active task's `Target files` (`--scope`), and completed tasks are archived deterministically (`--rollover`) to maintain `docs/TASKS.md` under 250 lines.
- **Telemetry-Native Observability & Rule ROI:** Tracks injected rule IDs in `.agents/telemetry/active_session.json`, persists structured `scope_report` metrics, credits `prevented_errors_count` when rules hold on passing runs, and extracts real token/tool counts from local IDE session transcripts (`evals/telemetry_hook.py`) with an autonomous `cognitive_state.json` fallback.

### AI Operating System Architecture Mapping

Rather than duplicating your IDE runtime, the protocol acts as a deterministic **governance and cognitive layer** on top of it:

| AI OS Layer | Status | Implementation in Agentic-RSI-Protocol | Scope / Boundary |
| :--- | :--- | :--- | :--- |
| **Memory** | Built-in | **Procedural:** modular rules in `.agents/rules/modules/` (`< 80L`), indexed by `evals/memory_engine.py` (`--inject`, `--audit`).<br>**Working (SSOT):** `docs/TASKS.md` (`< 250L`, `--rollover`).<br>**Episodic:** `active_session.json`, `cognitive_state.json`, and IDE Artifacts. | Keyword/path-based routing (no built-in vector/RAG store). |
| **Planner** | Built-in | `docs/TASKS.md` enforces formalized tasks (`TASK-DOMAIN-XX`), `Target files`, and acceptance criteria; `evals/rsi_orchestrator.py` computes `[Scope: XS..XL]` and Blast Radius. | Task decomposition is authored by the agent/human using topological hints (`--map`, `--impact`). |
| **Scheduler** | Partial | `evals/rsi_orchestrator.py` sequences the workflow (`--pulse`, `--eval --attempt 1..3`, `--guardrail`, `--sync-to`). | Sequential execution driven by the active agent or CI; no background cron/multi-agent daemon. |
| **Tool Router** | Partial | `evals/stack_inspector.py` profiles the stack, MCP servers, and skills; `evals/memory_engine.py` routes domain rules (`MODULE_TRIGGERS`) and error signatures (`--diagnose`). | Advisory routing; actual tool execution (shell, file edits, MCP calls) is handled by the host IDE runtime. |
| **Evaluator** | Built-in | `evals/run_fullstack_eval.py` runs deterministic checks (`typecheck`, `lint`, DB schema, memory hygiene, `security_audit.py`, `build`) with compact JSON output and `evals/telemetry_hook.py --verify-contract`. | Strictly enforces Zero Reward Hacking (validators/tests cannot be weakened to force `100/100`). |
| **Interface** | CLI + Docs | Structured ASCII/JSON CLI (`--pulse`, `--quick`, `--guardrail`) for agents; synthetic Kanban in `docs/TASKS.md` and `CHANGELOG.md` for humans. | Optional external observability UI via `cognitive-rsi-ops`. |

### Plan -> Act -> Evaluate -> Improve Closed Loop

The 4-phase `/rsi-feature` workflow (`.agents/workflows/rsi-feature.md`) implements an explicit **Plan -> Act -> Evaluate -> Improve** cycle:

1. **Plan:** Run `--pulse`, register `[-]` in `docs/TASKS.md`, inspect singletons and reverse dependencies (`stack_inspector.py --map / --impact`), and load targeted rules (`memory_engine.py --inject`).
2. **Act:** Implement incrementally using the anti-saturation cadence (micro-edits without running full suites on every line).
3. **Evaluate:** Run the deterministic judge (`--quick` at milestones, full mode before closure) in a bounded loop (max 3 attempts). On external/structural blockers or after 3 failed attempts, **fail loud** without reward hacking: mark `[!] BLOCKED` in `docs/TASKS.md` and escalate with exact facts and options.
4. **Improve:** Distill resolved incidents (`> 1 attempt`) or audits into `< 80L` preventive rules via `.agents/prompts/meta_optimizer.md`, record token/rule ROI in `telemetry_hook.py`, verify `--guardrail`, and seal the release with `version_manager.py`.

### What "RSI" Means Here (Applied Harness-Level RSI)

In this protocol, **Recursive Self-Improvement (RSI)** refers to **applied, harness-level self-improvement** of the agentic system (`LLM + Procedural Memory + Deterministic Validators`), not autonomous retraining of model weights:

- **What self-improves:** Agents continuously enrich and compact their own procedural memory (`.agents/rules/modules/*.md`), refine error-pattern signatures, and propagate protocol upgrades across repositories (`--sync-to`) so future sessions avoid past mistakes on the first pass.
- **Explicit safety boundaries:**
  - **Frozen model weights:** The underlying LLM is never fine-tuned or retrained; improvements live in versioned rules, workflows, and scripts.
  - **Human-gated core rules:** By design (*Zero Reward Hacking*), an agent cannot unilaterally weaken `evals/` judges, tests, or `.agents/rules/system_core.md` during a task without explicit human approval.
  - **Reactive improvement:** Learning triggers on resolved incidents, audits, or explicit tasks rather than unsupervised background A/B self-rewriting.

---

## End-to-End Operational Lifecycle Diagram

```mermaid
flowchart TD
    ColdStart["0. Cold-Start Session Pulse\nrsi_orchestrator.py --pulse (< 50ms)"] --> TaskCheck{"Task Registered in\ndocs/TASKS.md?"}
    
    TaskCheck -->|No| RegisterTask["Phase 1: Formalize TASK-DOMAIN-XX\nDeclare Target files: and Set Status to [-]"]
    TaskCheck -->|Yes| RegisterTask
    
    RegisterTask --> TopoCheck["Topological Discovery & Impact\nstack_inspector.py --map & --impact <file>"]
    TopoCheck --> InjectRules["Dynamic Contextual Injection\nmemory_engine.py --inject <files> (< 80L modules)"]
    InjectRules --> Implement["Phase 1: Implementation\nAnti-Saturation Cadence (Micro-edits)"]
    
    Implement --> FastEval["Phase 2: Deterministic Judge\nrun_fullstack_eval.py --quick"]
    
    FastEval --> ScoreCheck{"Evaluation Score\n100 / 100?"}
    
    ScoreCheck -->|Fail < 100| DiagnoseReflex["Fast-Fail Diagnostic Reflex\nmemory_engine.py --diagnose (< 10ms)"]
    DiagnoseReflex --> RetryCount{"Attempt Count\n<= 3?"}
    RetryCount -->|Yes| PatchCode["Targeted Deterministic Fix"]
    PatchCode --> FastEval
    
    RetryCount -->|No| HumanEscalation["Halt & Report Roadblock\nRequest Human Guidance"]
    
    ScoreCheck -->|Pass 100| ScopeGuard["Scope Drift Guard Verification\nrsi_orchestrator.py --scope -> scope_report"]
    ScopeGuard --> TelemetryHook["Telemetry Extraction & Rule ROI\ntelemetry_hook.py (LIVE_TRANSCRIPT / cognitive_state.json)"]
    TelemetryHook --> IncidentCheck{"Bug Fixed or\nSecurity Finding?"}
    
    IncidentCheck -->|Yes| MetaCognition["Phase 3: Meta-Cognitive Mutation\nAssume meta_optimizer.md role"]
    MetaCognition --> DistillRule["Extract Actionable [R-DOM-XX] Rule\nUpdate module (< 80 lines ceiling)"]
    DistillRule --> GuardrailCheck["Phase 4: Guardrail Verification\nrsi_orchestrator.py --guardrail"]
    
    IncidentCheck -->|No| GuardrailCheck
    
    GuardrailCheck --> FullEval["Full Verification Suite\nrun_fullstack_eval.py (Mode: FULL)"]
    FullEval --> SemVerBump["SemVer Auto-Bump\nversion_manager.py --bump patch"]
    SemVerBump --> TaskClose["Close Task in docs/TASKS.md [x]\nMove to Completed History"]
    TaskClose --> RolloverCheck{"docs/TASKS.md\n> 250 Lines?"}
    RolloverCheck -->|Yes| Rollover["rsi_orchestrator.py --rollover\nArchive [x] tasks to docs/archive/tasks/"]
    RolloverCheck -->|No| FinalReport["Report Deliverables to Developer"]
    Rollover --> FinalReport
```

---

## Key Guarantees and Capabilities

### 1. Inviolable Single Source of Truth (SSOT)
- Tracked strictly in `docs/TASKS.md`.
- Tasks must specify an identifier (`TASK-DOMAIN-XX`), priority, target files (`Target files: `), and checkable acceptance criteria (`[ ]`).
- Strict ceiling: `docs/TASKS.md` must never exceed **250 lines**. Completed sprints are archived automatically via `python evals/rsi_orchestrator.py --rollover` into `docs/archive/tasks/`.

### 2. Memory Duality and Anti-Bloat Guardrails
- **Episodic Memory (IDE Artifacts):** Volatile scratchpads, task checklists, and architectural outlines remain in IDE Brain artifacts rather than chat messages, saving token context.
- **Procedural Memory (Modular Rules):** Permanent engineering rules live in `.agents/rules/modules/`. Each module is strictly limited to **< 80 lines** to prevent LLM attention dilution (*"Lost in the Middle"* effect) and append-only rule rot. When a module nears this ceiling, the agent follows a **2-step lossless consolidation strategy**:
  1. **Synthesize (Merge):** Consolidate only redundant or overlapping directives without sacrificing technical precision (never water down distinct rules into vague generalizations).
  2. **Split (Modularize):** If all rules are distinct and atomic, split the module into finer domain sub-modules (e.g., splitting `api_backend.md` into `api_routes.md` and `async_queues.md`) and register the new triggers in `evals/memory_engine.py` and `.agents/rules/fullstack_playbook.md`.

### 3. Dynamic Contextual Injection
Instead of overwhelming the LLM with generic manuals, `evals/memory_engine.py` maps file paths to domain rules:

```bash
# Example: Injecting rules relevant to an API route and user session
python evals/memory_engine.py --inject src/app/api/auth/route.ts
```

Output:
```
[RSI Dynamic Memory Injection]
--- [Module: api_backend.md] ---
- [R-API-01] Consistently return predictable structures matching { success: true, data } | { success: false, error }.
- [R-API-02] Protect sensitive endpoints and submission forms with rate-limiting.
...
--- [Module: security_auth.md] ---
- [R-SEC-01] Strictly validate sessions and permissions server-side at the start of every controller or action.
...
```

### 4. Adaptive Deterministic Judge
The evaluation engine (`evals/run_fullstack_eval.py`) automatically discovers project tooling without manual configuration and executes every check with `shell=False` (resolving package manager binaries via `shutil.which()`):
- Package manager detection (`pnpm`, `bun`, `yarn`, `npm`).
- TypeScript static analysis (`tsc --noEmit`).
- Code style and linting (invokes project `lint` script).
- ORM and database verification (confined Prisma schema validation, Drizzle checks).
- Security and supply-chain audits (`evals/security_audit.py`).
- Protocol engine unit tests (`eval_unit_tests` via `evals/tests/test_*.py`).
- Granular per-step timing: measures `duration_ms` per check (`checks`) and wall-clock `total_duration_ms` in `evals/logs/trajectory_latest.json`.
- Compact failure filtering: captures and outputs at most 10 significant lines per failed step to avoid overflowing prompt context.

### 5. Meta-Cognitive Mutation Loop
When an agent encounters a bug and resolves it, it runs **Phase 3**:
1. Adopts the `.agents/prompts/meta_optimizer.md` persona.
2. Identifies the root architectural failure.
3. Distills a concise, imperative rule (`[R-DOM-XX] Always...`).
4. Updates the matching file in `.agents/rules/modules/` ensuring the file stays under 80 lines (merging redundant rules or splitting into finer domain sub-modules when full).
5. In subsequent sessions, any agent touching related files will receive the distilled rule, preventing regression.

### 6. Zero-Leak Security Audit
[`evals/security_audit.py`](evals/security_audit.py) executes fast, whole-file pre-filtered static analysis (skipping lockfiles, binary extensions, and ephemeral telemetry files to prevent timeouts):
- Scans for private cryptographic keys (RSA, EC, OpenSSH), provider API tokens (OpenAI, Anthropic, AWS Access Keys, GitHub PATs, Slack), and unmasked database connection strings (`postgres://...`), while ignoring documented template placeholders and `.env.example`.
- Verifies `.gitignore` blocks `.env*`, `*.pem`, `*.key`, and dependencies.
- **Supply-Chain & Agent Integrity Guard (`audit_supply_chain_and_agent_integrity()`):** Scans `.agents/` (including third-party skills), `evals/`, and `package.json` for remote pipe-to-shell payloads (`curl|sh`, `iwr|iex`), encoded PowerShell commands, destructive host/disk commands (`rm -rf /`, `Format-Volume`, `dd of=/dev/`), prompt-injection / guardrail-subversion directives, unsafe symlinks, and (on the source protocol repo) enforces `ALLOWED_EVAL_SCRIPTS`.
- **Host & Path Hardening:** `version_manager.py` enforces `validate_safe_target_dir()` and `ALLOWED_SYNC_EVAL_FILES` during `--sync-to`; `stack_inspector.py` enforces path confinement (`is_relative_to`) in `restore_skill.py` and caps file size/count (`512 KB`, `1500` files) to prevent RAM/CPU exhaustion.

### 7. Deterministic Pure ASCII & Emoji Hygiene Enforcement
Does the protocol really prevent agents from writing emojis in CLI tools? **Yes, mechanically.**
- `evals/security_audit.py` includes a dedicated `audit_ascii_hygiene()` function that executes on every test run.
- It scans all executable Python scripts (`evals/**/*.py`) to prevent Windows CP1252 / CI encoding crashes while allowing accented prose (e.g., French documentation) in Markdown files.
- If an agent inserts an emoji (such as checkmarks, rocket icons, or smileys) or non-ASCII typography (such as em-dashes or smart quotes) inside `evals/**/*.py`, the test fails deterministically with exit code 1:
  ```
  [FAIL] 1 non-ASCII / emoji violation(s) detected:
    - [Non-ASCII Character in Python Script] evals/script.py:12 -> print("Done [emoji]")
  [FAIL] SECURITY & HYGIENE AUDIT: FAILED
  ```
- Because the deterministic judge score drops below 100/100, the task CANNOT be closed until the agent replaces the emoji with standard ASCII tags (`[OK]`, `[FAIL]`, `[WARN]`, `[INFO]`).

### 8. Hybrid Pattern Recognition & Fast-Fail Diagnostic Reflex
To prevent AI agents from wasting tokens on solved problems or introducing operational vulnerabilities, the protocol combines an *a priori* **Cognitive Compass** with an *a posteriori* **Reflex Nervous System**:
- **Cognitive Routing (`.agents/rules/modules/pattern_recognition.md`):** Instructs the agent to route routine boilerplate (`System 1`) to fast execution, reuse existing canonical patterns in $O(1)$ (`[R-PAT-02]`), and reserve deep reasoning (`System 2`) for security boundaries and state concurrency.
- **Fast-Fail Diagnostic Reflex (`--diagnose`):** When an evaluation fails, `python evals/memory_engine.py --diagnose` inspects `evals/logs/trajectory_latest.json` in `< 10ms` and maps known error signatures directly to 1-line deterministic fixes before the agent burns tokens guessing.
- **Operational Anti-Pattern Guard:** `evals/security_audit.py` scans application code to block public frontend secret exposure (`NEXT_PUBLIC_.*SECRET`, `VITE_.*SECRET`), non-singleton ORM instantiations (`new PrismaClient()` strictly scoped to application code under `src/`, excluding `SINGLETON_ALLOWED_FILES`), and unsafe dynamic code execution (`eval`, `new Function`).

### 9. Topological Repo Map, Autonomous Stack Profiler & Lossless Skill Pruning
- **$O(1)$ Topological Map (`--map`):** `python evals/stack_inspector.py --map` scans the codebase and outputs existing singletons (ORM, Supabase, Auth, Redis, Storage) and top dependency hubs in `< 25 lines`. The agent immediately knows where existing building blocks live without performing 15 blind `grep` searches.
- **Predictive Blast Radius (`--impact <file>`):** `python evals/stack_inspector.py --impact <file>` computes reverse dependencies across source files, classifying the edit as `LOW` (0-2 dependents), `MEDIUM` (3-7 dependents), or `HIGH / CRITICAL` (8+ dependents), alerting the agent to exercise System 2 reasoning before changing shared signatures.
- **Autonomous Stack Profiler & 4-Step Lossless Skill Pruner (`--profile` / `--prune-skills`):** `evals/stack_inspector.py` autonomously discovers the project's active languages, frameworks, bundlers, and installed packages from root manifests and source files. Running `python evals/stack_inspector.py --prune-skills` filters `.agents/skills/` against the real stack (removing unused language SDKs, incompatible bundler scaffolds, unused cloud sub-products, out-of-scope marketing docs, and upstream maintainer metadata while preserving every `SKILL.md` entrypoint). All pruned files are backed up losslessly in `backups/skills/skills_pruned.bak` (ZIP) and `backups/skills/unpacked/` ($O(1)$ mirror), alongside `PRUNED_SKILLS.log`, `RESTORE_MANIFEST.json`, and an auto-generated `backups/skills/restore_skill.py` utility (`--list`, `--find`, `--restore`, `--restore-all`).

### 10. `[Scope: XS..XL]` Sizing, Scope Drift Guard & Automated Task Rollover
- **Automatic `[Scope: XS / S / M / L / XL]` Sizing & Blast Radius:** Both `--pulse` and `--scope` automatically compute the Blast Radius of all declared `Target files:` and assign a task scope badge (`XS`, `S`, `M`, `L`, or `XL`). Tasks reaching `[Scope: XL]` (9+ target files or 2+ `HIGH` Blast Radius hubs) trigger an automatic warning advising the agent to split the task into smaller sub-tasks (`TASK-DOM-XXa/b`).
- **Scope Drift Guard (`--scope` / `--strict-scope`):** `python evals/rsi_orchestrator.py --scope` cross-checks `git status --porcelain -uall` against the active `[-]` task's declared `Target files:` in `docs/TASKS.md` and exposes `get_scope_drift_report()`. In consumer projects, synced protocol files (`evals/*`, `AGENTS.md`, `system_core.md`, `.agents/workflows/*`) are exempt from false drift warnings after `--sync-all`, while remaining strictly guarded on the source protocol repo. Use `--guardrail --strict-scope` to enforce line ceilings and strict scope alignment together.
- **Cold-Start Pulse (`--pulse`):** `python evals/rsi_orchestrator.py --pulse` gives any new agent session an instant cockpit briefing (< 50ms) detailing protocol version, judge health, active `[-]` and `[!] Blocked` tasks with `[Scope: XS..XL]`, sprint ID, Blast Radius, git workspace status, auto-resolved rule modules, missing official tooling, and registered sync targets, while initializing `.agents/telemetry/active_session.json`.
- **Automated Rollover (`--rollover`):** When `docs/TASKS.md` nears 250 lines, `python evals/rsi_orchestrator.py --rollover` archives completed `[x]` sprint tasks to `docs/archive/tasks/sprint_archive_YYYY_MM.md` while leaving active tasks and historical tables completely intact.

### 11. Telemetry-Native Execution & Zero-Estimation Observability
To prevent ephemeral runtime telemetry from disappearing into terminal scrollback, the protocol records deterministic telemetry across every phase:
- **Active Session Tracking (`.agents/telemetry/active_session.json`):** `rsi_orchestrator.py --pulse` initializes `task_id`, `task_title`, `sprint_id`, and `session_started_at`; `memory_engine.py --inject` records queried files, loaded modules, and extracted `[R-DOM-XX]` rule IDs; `--diagnose` logs error rule matches in `last_diagnosis_matches`. Passing runs automatically reset `active_session.json` for the next task.
- **Orchestrated Trajectory Enrichment (`--eval --attempt <N>`):** After running `run_fullstack_eval.py --quick --no-telemetry`, `rsi_orchestrator.py` enriches `evals/logs/trajectory_latest.json` with `attempt`, `task_id`, `task_title`, `sprint_id`, `scope_report`, `injected_rule_ids`, and `task_elapsed_sec` before invoking the telemetry hook once.
- **Live Transcript Extraction & Autonomous Fallback (`evals/telemetry_hook.py`):** Inspects local IDE session logs (`transcript.jsonl` / `transcript_full.jsonl`) to extract real `prompt_tokens` (`input_tokens + cache_read_tokens`), `cached_tokens`, `output_tokens`, `useful_actions`, `wasted_actions`, and dynamically slugifies any active LLM model name (with tier-based fallback pricing, `"telemetry_source": "LIVE_TRANSCRIPT"`). In headless CI or external terminals, it marks `"telemetry_source": "ESTIMATED_FALLBACK"` explicitly. It forwards telemetry to `cognitive-rsi-ops` CLI when available or autonomously updates `.agents/telemetry/cognitive_state.json` and increments `prevented_errors_count` on injected rules when runs pass.

### 12. On-Demand Specialist Agent (`rsi-specialist`) & Pre-Commit Sprint Gate
To eliminate self-validation bias without introducing multi-agent bureaucracy, the protocol follows a **Single Strong Lead (Maker) + On-Demand Isolated Checker** pattern documented in [`docs/AGENT_OPERATIONS.md`](docs/AGENT_OPERATIONS.md):
- **Single Tagged Persona Catalog (`.agents/prompts/rsi_specialist.md`):** Houses a shared neutral Checker core plus 6 tagged personas (`architect`, `db`, `security`, `ui`, `qa`, `meta`), each strictly capped under **40 lines** and audited by `evals/memory_engine.py --audit`.
- **Zero-Bloat Persona Extraction:** Running `python evals/memory_engine.py --persona <role>` injects only the common core + requested persona (`~45 lines`), keeping `XS`/`S` tasks friction-free while giving `M`/`L`/`XL` and security/UI-sensitive work an independent senior review.
- **Closed-Loop Capitalization:** Read-only reviewer personas emit optional 1-line `CAPITALIZATION_CANDIDATE` rules when catching defects that bypassed `tsc`/`lint`, feeding the `meta` persona in Phase 3.
- **Net-New Pre-Commit Sprint Gate (`--sprint-gate`):** `python evals/rsi_orchestrator.py --sprint-gate` executes only non-duplicated sprint-end checks (prod dependency CVE audit, oversized `public/` assets `> 500 KB`, static N+1 DB loop patterns in `src/`, and modified UI page LCP reminders).
- **Non-Destructive `AGENTS.md` Sync:** `evals/version_manager.py` updates only the bounded `<!-- RSI-PROTOCOL:START / END -->` section while preserving `## Project-Specific Rules`, and automatically backs up any pre-existing unmarked `AGENTS.md` into `evals/backups/AGENTS.md.<timestamp>.bak` for human-guided rule evaluation.

### 13. Agent Handoff Contract v1 (AHC-1) Cross-Skill Bus
Skills and agents exchange structured handoffs through immutable JSON manifests stored in `docs/handoffs/HO-YYYYMMDD-NNNN.json` using `evals/handoff_bus.py` (stdlib only, pure ASCII):
- **Immutable Event Log:** Each `emit` creates a new manifest (`schema_version`, `id`, `thread_id`, `reply_to`, `created_at`, `type`, `from`, `to`, `gate`, `domain`, `outcome`, `summary`, `artifacts`, `findings`, `actions`, `limitations`); replies are new manifests linked via `thread_id`/`reply_to`, never in-place edits.
- **Strict Validation:** Rejects unknown `task_id` (must exist in `docs/TASKS.md`), unregistered skill actors, artifact paths escaping the workspace or traversing symlinks, `sha256` mismatches, and secret-like content (reusing `security_audit.py` patterns).
- **Derived Thread Status:** `OPEN -> ACKNOWLEDGED -> RESOLVED | ESCALATED` is computed from the latest reply, never stored mutably. `docs/handoffs/*` is exempt from Scope Drift, and `--pulse` reports open handoffs (`Handoffs: N open (M to <skill>)`).
- **CLI:** `emit --file <draft.json>`, `reply <HO-ID> --outcome <...> --summary <...> [--gate ALLOW|WARN|BLOCK|ESCALATE]`, `inbox --to <skill> [--all] [--json]`, `thread <HO-ID>`, `list [--open] [--json]`, `validate [paths...]`.

### 14. Project Memory Journal (Durable Decisions & Telemetry History)
Durable project memory extends tasks and procedural rules with an append-only ledger in `docs/memory/journal.jsonl` plus a generated human view `docs/memory/MEMORY.md`, managed by `evals/memory_journal.py` (stdlib only, pure ASCII):
- **Event Types:** `DECISION`, `FINDING`, `LESSON`, `QUESTION`, `TELEMETRY`, and `STATUS`. Every event has `id` (`MEM-YYYYMMDD-NNNN`), `created_at`, `actor` (`human|agent|skill` + optional `model`), `title`, `summary`, optional `rationale`, `alternatives` (rejected options and reasons), `evidence` (workspace-confined paths + `sha256`), `tags`, `confidence`, `open_questions`, `next_review`, and links (`task_id`, `sprint_id`, `handoff_id`, `rule_ids`).
- **Derived Status (No In-Place Mutations):** `OPEN` -> `RESOLVED | SUPERSEDED | ESCALATED | ABANDONED` via appended `STATUS` events (`supersedes` + `resolution` with `note` and `ref`). `list --open` exposes actionable memory; `--pulse` and `--guardrail` surface and validate it.
- **Validation:** Rejects unknown tasks (when `task_id` is supplied), paths escaping the workspace or traversing symlinks, `sha256` mismatches, unknown fields, malformed dates, and secret-like content. `docs/memory/*` is Scope-Drift exempt.
- **Local Telemetry History:** `telemetry_hook.py` appends full local run records (tokens, cost, model, attempts, `telemetry_source`, scope drift, injected rules, failed steps) to gitignored `.agents/telemetry/telemetry_history.jsonl` (rotated; no raw prompts). `docs/memory/journal.jsonl` remains the versioned, shareable memory ledger readable by external dashboards.
- **CLI:** `add --type <TYPE> --title ... --summary ...`, `decide --title ... --summary ... --rationale ...`, `append --file <draft.json|drafts.jsonl>`, `resolve <MEM-ID> --status <...> --note ... [--ref ...]`, `list [--open] [--type T] [--task-id T] [--json]`, `show <MEM-ID>`, `summary [--json]`, `render [--out PATH]`, `validate [paths...]`.

### 15. Skill RSI Interop Contract (Profiles, Sidecars & Journal Drafts)
Standalone skills and skill packs integrate with the protocol through an optional, file-based contract. The complete normative specification is [`docs/RSI_INTEROP.md`](docs/RSI_INTEROP.md):
- **Profile (`resources/rsi-profile.json`):** `schema_version: "1.0"`, `skill`, `domain`, `task_prefix`, `record_prefix`, `handoff_target`, and boolean `capabilities` (`tasks_out`, `handoff_out`, `journal_out`). Capabilities may be `false`; read-only aggregators such as `cognitive-heartbeat` declare all `false`.
- **Standalone outputs:** `--tasks-out <path>` writes a deterministic `TASK-<DOMAIN>-XX` Markdown backlog snippet; `--handoff-out <path>` writes an `rsi-handoff.json` sidecar with hashed artifacts, `learning_candidates`, `journal_events`, and an emit-ready AHC-1 `handoff` draft; `--journal-out <path>` writes JSONL memory journal drafts (`FINDING`/`TELEMETRY`, `actor`, `status: "OPEN"`).
- **Host-only merge:** Skills never write `docs/TASKS.md`, `docs/handoffs/`, or `docs/memory/`. Hosts merge reviewed backlog snippets after `--rollover`, emit the sidecar's `handoff` via `handoff_bus.py emit --file <draft>`, and append journal drafts via `memory_journal.py append --file <drafts.jsonl>` then `render`.
- **Gates and safety:** Gates are `ALLOW`, `WARN`, `BLOCK`, `ESCALATE`; `BLOCK`/`ESCALATE` are never silently downgraded without a verified re-run or human resolution. Artifacts are workspace-confined with `sha256`, secrets are redacted/rejected, and scripts are stdlib-only pure ASCII.

---

## Protocol Versioning Specification

The Agentic RSI Protocol engine adheres to strict **Semantic Versioning (SemVer 2.0.0)** tracked independently from any application codebase:
- [`VERSION`](VERSION): Single Source of Truth for the protocol specification and workflow version.
- Application manifests (such as `package.json` for Node, `pyproject.toml` for Python, or `Cargo.toml` for Rust) are reserved strictly for the application layer created during project scaffolding (`TASK-INIT-01`).

### Version Management CLI
To bump protocol versions after closing a milestone:
```bash
# Bump patch release (e.g., 0.1.0 -> 0.1.1)
python evals/version_manager.py --bump patch

# Bump minor release (e.g., 0.1.0 -> 0.2.0)
python evals/version_manager.py --bump minor

# Bump with pre-release tag (e.g., 0.2.0 -> 0.3.0-beta)
python evals/version_manager.py --bump minor --mention beta
```
This updates `VERSION`, synchronizes `package.json` if an application is installed, and seals the `[Unreleased]` block in `CHANGELOG.md` with today's date.

---

## Quick Start Guide

### Using as a GitHub Template

1. Click **Use this template** > **Create a new repository** on GitHub.
2. Clone your repository:
   ```bash
   git clone https://github.com/your-username/your-project.git
   cd your-project
   ```
3. Reset template task memory to start fresh:
   ```bash
   python evals/reset_rsi.py --force
   ```
4. Check immediate repository pulse:
   ```bash
   python evals/rsi_orchestrator.py --pulse
   ```
5. Verify baseline health:
   ```bash
   python evals/run_fullstack_eval.py --quick
   ```

### Integrating into an Existing Codebase

#### Option A: One-Command Automated Sync & Update (Recommended)

From your `Agentic-RSI-Protocol` repository, use `evals/version_manager.py` to synchronize the core engine to any target application workspace in one step:

```bash
# Update an existing project (updates engine, preserves target TASKS.md & learned modules)
python evals/rsi_orchestrator.py --sync-to /path/to/target-project

# Or initialize a brand new project workspace
python evals/rsi_orchestrator.py --init-target /path/to/new-project

# List locally registered target workspaces (stored in git-ignored sync_targets.json)
python evals/rsi_orchestrator.py --sync-targets

# Synchronize all registered targets (after human confirmation post-commit)
python evals/rsi_orchestrator.py --sync-all
```

What `--sync-to` does automatically:
- **Validates Target Safety:** Blocks filesystem roots, user home, system/credential paths (`.ssh`, `.gemini`, `System32`, etc.), symlinks, and uninitialized directories without project markers (`validate_safe_target_dir()`).
- **Updates Engine (Allowlisted):** Synchronizes approved `evals/` scripts (`ALLOWED_SYNC_EVAL_FILES`), `.agents/workflows/`, `.agents/prompts/`, `AGENTS.md`, and `VERSION`.
- **Updates Base Rules:** Updates `.agents/rules/system_core.md` and `fullstack_playbook.md`.
- **Preserves Target Backlog & Memories:** Never overwrites existing `docs/TASKS.md`, completed task archives, custom `.agents/rules/modules/`, or project telemetry.
- **Injects Scripts & `.gitignore` Hygiene:** Automatically registers the 9 standard `rsi:*` scripts in `package.json` (when present) and idempotently adds ephemeral RSI entries (`evals/logs/`, `evals/backups/`, `backups/skills/`, `.agents/telemetry/*.tmp`, `active_session.json`, `cognitive_state.json`, `sync_targets.json`, `__pycache__/`, `*.pyc`) to the target `.gitignore`.
- **Registers Target Locally:** Saves the target workspace path locally in git-ignored `.agents/telemetry/sync_targets.json` so agents prompt you after future protocol commits to sync known targets (`--sync-all`) or any additional unsynchronized workspace path you provide.

#### Option B: Manual Cross-Platform Copy

If running manually (e.g. via PowerShell on Windows):
```powershell
$SOURCE = "C:\path\to\Agentic-RSI-Protocol"
$TARGET = "C:\path\to\target-project"

# 1. Update engine & workflows
Copy-Item -Path "$SOURCE\evals\*" -Destination "$TARGET\evals\" -Recurse -Force
Copy-Item -Path "$SOURCE\.agents\workflows\*" -Destination "$TARGET\.agents\workflows\" -Recurse -Force
Copy-Item -Path "$SOURCE\AGENTS.md", "$SOURCE\VERSION" -Destination "$TARGET\" -Force

# 2. Verify target workspace
cd $TARGET
python evals/rsi_orchestrator.py --pulse
python evals/run_fullstack_eval.py --quick
```

Standard scripts injected automatically into a target project's `package.json` by `--sync-to`:
```json
{
  "scripts": {
    "rsi:pulse": "python evals/rsi_orchestrator.py --pulse",
    "rsi:eval": "python evals/run_fullstack_eval.py --quick",
    "rsi:eval:full": "python evals/run_fullstack_eval.py",
    "rsi:scope": "python evals/rsi_orchestrator.py --scope",
    "rsi:guardrail": "python evals/rsi_orchestrator.py --guardrail",
    "rsi:map": "python evals/stack_inspector.py --map",
    "rsi:memory": "python evals/memory_engine.py --audit",
    "rsi:security": "python evals/security_audit.py",
    "rsi:verify": "python evals/telemetry_hook.py --verify-contract"
  }
}
```

---

## Agent Slash Commands and Workflows

### `/rsi-feature` - End-to-End Feature Development
Triggers the structured 4-phase engineering cycle (with an official **Fast-Track `[Scope: XS]`** for `<= 2`-file low-risk edits outside DB/Auth/API/security):
1. **Preparation:** Runs `python evals/rsi_orchestrator.py --pulse`, registers the task in `docs/TASKS.md` with declared `Target files:`, sets status to `[-]`, checks the topological map (`--map`), and injects auto-discovered context rules (`--inject`).
2. **Implementation:** Micro-edits without global check bloat, followed by `python evals/run_fullstack_eval.py --quick`.
3. **Reflexive Loop:** Up to 3 attempts with failure log diagnostics (`memory_engine.py --diagnose`, matching both static signatures and project rules).
4. **Closed Learning Loop:** On `FAIL -> PASS` recovery (`rsi_learning_trigger`) or specialist `CAPITALIZATION_CANDIDATE`, runs `python evals/memory_engine.py --propose` and `--persona meta` when a structural lesson applies.
5. **Closure:** Verifies scope alignment (`--scope`), guardrails (`--guardrail`), and pre-commit `--sprint-gate`, runs full evaluation (`100/100 PASS`), seals `docs/TASKS.md` (triggering `--rollover` if > 250 lines), and optionally seals a SemVer release when requested.

### `/reset-rsi` - Starting a Fresh Project
Resets the template state so you can begin work without carrying over past task archives:
- Generates a zip backup in `evals/backups/rsi_backup_<timestamp>.zip`.
- Restores `docs/TASKS.md` to initial task `TASK-INIT-01`.
- Purges `docs/archive/tasks/`.
- Resets `CHANGELOG.md` to version `0.1.0` `[Unreleased]`.
- Purges `evals/logs/`.

---

## Repository Layout

```
Agentic-RSI-Protocol/
|-- .agents/
|   |-- prompts/
|   |   |-- meta_optimizer.md        # Reflexive role for post-mortem rule distillation
|   |   \-- rsi_specialist.md        # Single Checker agent catalog (6 tagged personas < 40L)
|   |-- rules/
|   |   |-- system_core.md           # Invariant engineering rules
|   |   |-- fullstack_playbook.md    # Index & routing layer for procedural memory
|   |   \-- modules/                 # Atomic domain playbooks (< 80 lines each)
|   |       |-- api_backend.md       # API design, async jobs, caching, idempotency
|   |       |-- db.md                # ORM validation, connection pooling, migrations
|   |       |-- integration_ai.md    # LLM inference, structured output, fallbacks
|   |       |-- pattern_recognition.md # Cognitive routing (System 1/2) & O(1) mimicry
|   |       |-- security_auth.md     # Secrets, sessions, permissions, encryption
|   |       \-- ui_frontend.md       # Responsive UI, accessibility, 4 visual states
|   |-- workflows/
|   |   |-- rsi-feature.md           # 4-phase feature development workflow
|   |   \-- reset-rsi.md             # Clean-slate project reset workflow
|   \-- telemetry/                   # Active session state & cognitive KPIs (runtime)
|-- evals/
|   |-- handoff_bus.py                # AHC-1 immutable JSON handoff bus (emit/reply/inbox/validate)
|   |-- memory_engine.py             # Memory auditor, rule injector & --diagnose reflex
|   |-- memory_journal.py            # Append-only project memory journal CLI (decide/add/resolve/render)
|   |-- reset_rsi.py                 # Pure ASCII task & changelog reset engine
|   |-- rsi_orchestrator.py          # Session pulse, scope guard, retries & auto-rollover
|   |-- run_fullstack_eval.py        # Adaptive deterministic judge (multi-package managers)
|   |-- security_audit.py            # Static secret scanner, operational audit & ASCII guard
|   |-- stack_inspector.py           # O(1) topological map & predictive blast radius analyzer
|   |-- telemetry_hook.py            # Live transcript extractor & standalone ROI recorder
|   |-- version_manager.py           # SemVer version bump, target sync & gitignore hygiene
|   \-- tests/
|       \-- test_evals.py            # Standard-library unittest suite for protocol engine
|-- docs/
|   |-- AGENT_OPERATIONS.md          # How Lead & rsi-specialist agents behave and collaborate
|   |-- ARCHITECTURE.md              # In-depth architectural guide & diagrams
|   |-- RSI_INTEROP.md               # Skill RSI interop contract (profiles, sidecars, journal drafts)
|   |-- TASKS.md                     # Single Source of Truth task registry (< 250L)
|   |-- handoffs/                    # Immutable AHC-1 handoff manifests (HO-YYYYMMDD-NNNN.json)
|   |-- memory/                      # Versioned memory ledger (journal.jsonl + generated MEMORY.md)
|   \-- archive/tasks/               # Rollover folder for completed sprint archives
|-- .gitignore                       # Production-grade secret, log, and cache exclusion
|-- AGENTS.md                        # Formal AI agent contract & behavioral charter
|-- CHANGELOG.md                     # Keep-a-Changelog SemVer tracking
|-- CONTRIBUTING.md                  # Open-source contribution standards (ASCII, tests, PRs)
|-- LICENSE                          # MIT License
|-- VERSION                          # Protocol SemVer version indicator
\-- README.md                        # Documentation & onboarding guide
```

---

## CLI Tooling Reference

All tools are in `evals/` and require Python 3.10+:

| Command | Purpose | Flags / Options |
| :--- | :--- | :--- |
| `python evals/run_fullstack_eval.py` | Runs all deterministic checks (`shell=False`) including `eval_unit_tests` with per-step `duration_ms` timing | `--quick` (skips prod build), `--no-telemetry` |
| `python evals/security_audit.py` | Scans for leaked secrets, operational anti-patterns, pure ASCII (`evals/**/*.py`), and supply-chain/agent integrity | *(None)* |
| `python evals/handoff_bus.py` | AHC-1 immutable JSON handoff bus across skills/agents (`docs/handoffs/`) with confined artifact hashes and secret/task validation | `emit --file`, `reply <HO-ID>`, `inbox --to <skill>`, `thread <HO-ID>`, `list`, `validate` |
| `python evals/memory_journal.py` | Project memory journal: durable decisions/rationale, findings, lessons, questions, evidence hashes, and derived resolution status (`docs/memory/`) | `add`, `decide`, `append --file`, `resolve <MEM-ID>`, `list`, `show`, `summary`, `render`, `validate` |
| `python evals/memory_engine.py` | Audits module (`<80L`), persona (`<40L`) & unique rule IDs, auto-discovers/injects modules, proposes Phase 3 rules, extracts personas, or diagnoses failures | `--audit`, `--inject [files...]`, `--diagnose`, `--propose`, `--persona NAME`, `--list-personas` |
| `python evals/stack_inspector.py` | Autonomous stack profiler, O(1) topological map, Blast Radius, and lossless skill pruner | `--map`, `--impact <file>`, `--profile`, `--prune-skills`, `--dry-run` |
| `python evals/reset_rsi.py` | Resets task registry and changelog to a clean template baseline | `--dry-run`, `--force`, `--no-backup` |
| `python evals/rsi_orchestrator.py` | Session pulse, evaluation retry loop, guardrails, scope guard, sprint gate, task rollover, and target project sync | `--pulse`, `--eval`, `--attempt N`, `--guardrail`, `--scope`, `--strict-scope`, `--sprint-gate`, `--rollover`, `--dry-run`, `--sync-to TARGET_DIR`, `--init-target TARGET_DIR`, `--sync-targets`, `--sync-all` |
| `python evals/telemetry_hook.py` | Records trajectory telemetry, real transcript tokens, rule ROI, and verifies JSON contract | `--verify-contract`, `--target TARGET_DIR` |
| `python evals/version_manager.py` | Increments SemVer release, seals changelog, or syncs protocol to target projects | `--bump [major\|minor\|patch]`, `--sync-to TARGET_DIR`, `--init-target TARGET_DIR`, `--sync-targets`, `--sync-all` |

---

## Inviolable Rules for AI Agents

All AI agents interacting with this repository must strictly adhere to the guidelines codified in [`AGENTS.md`](AGENTS.md):

1. **No Unregistered Coding:** Every modification must correspond to a formalized task in `docs/TASKS.md` with explicit criteria and declared `Target files`.
2. **Deterministic Validation Before Closure:** No task may be marked completed `[x]` without achieving a 100/100 score on `run_fullstack_eval.py`.
3. **Fail-Loud Honesty & Zero Reward Hacking:** Never hide errors, fake success, or silently weaken tests, linters, or `evals/` validators to force `100/100`. On external/structural blockers or after 3 failed attempts, halt, mark the task `[!] BLOCKED` in `docs/TASKS.md`, and report exact facts without penalty.
4. **Strict Size Ceilings:** `docs/TASKS.md` must not exceed **250 lines**; sub-modules in `.agents/rules/modules/` must not exceed **80 lines**.
5. **Universal ASCII Output:** All executable scripts (`evals/**/*.py`) and terminal outputs must be pure ASCII to avoid charset encoding failures on Windows or headless CI environments.
6. **Absolute Secret & Supply-Chain Protection:** Never commit or unmask environment variables, tokens, private keys, credentials, symlinks, or unsafe remote shell payloads.
7. **Post-Commit Target Sync:** On the source protocol repository, after committing changes, always ask the user before running `--sync-all` / `--sync-to <dir>` on registered targets and prompt for any other unsynchronized project disk paths.

---

## Contributing

Please review [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines, conventional commit formats, and the mandatory pure ASCII compliance test.

---

## License

This project is licensed under the [MIT License](LICENSE).
