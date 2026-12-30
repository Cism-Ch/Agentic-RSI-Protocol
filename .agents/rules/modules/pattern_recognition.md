# Module: Pattern Recognition & Operational Reflexes
<!-- triggers: pattern, architecture, core, utils, lib, helper, config, eval -->

> Anti-Bloat Rule: This module must NEVER exceed **80 lines**.

- [R-PAT-01] Cognitive Routing (System 1 vs System 2): Route routine CRUD, UI boilerplate, and standard tests to fast execution without redundant exploration; reserve deep architectural reasoning strictly for security boundaries, state synchronization, and concurrency.
- [R-PAT-02] Structural Mimicry (O(1) Reuse): Never invent a new architectural pattern (auth wrapper, DB singleton, API error response) if one already exists in the codebase; locate and replicate the canonical reference pattern.
- [R-PAT-03] Fast-Fail Diagnostic Reflex: Before manually debugging a test or CI failure, run `python evals/memory_engine.py --diagnose` to match known error signatures against deterministic 1-line fixes.
- [R-PAT-04] Operational Anti-Pattern Blockade: Never expose secret keys in public frontend variables (`NEXT_PUBLIC_*`, `VITE_*`, `PUBLIC_*`), never instantiate ORM clients outside a dedicated singleton, and never execute dynamic code (`eval`, `new Function`).
- [R-PAT-05] Topological & Blast Radius Awareness: Run `python evals/stack_inspector.py --map` to locate existing singletons before creating new helpers, and run `python evals/stack_inspector.py --impact [file]` before altering shared interfaces.
- [R-PAT-06] Strict Scope Discipline: Modify only files declared in the active `[-]` task's `Target files` in `docs/TASKS.md`; verify working tree alignment via `python evals/rsi_orchestrator.py --scope`.
- [R-PAT-07] Static Scanner False-Positive Hygiene: When static security scanners inspect skill trees or rule catalogs, exempt only Python docstrings, skill unit-test fixtures (`test_*.py`), and documented rule-catalog table rows rather than disabling the underlying security rule.
