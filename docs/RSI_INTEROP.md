# Skill RSI Interop Contract (v1.0)

> Canonical, optional integration contract between standalone skills, skill packs, and the Agentic RSI Protocol host.

This document specifies how a skill exposes deterministic RSI artifacts (task backlog snippets, AHC-1 handoff sidecars, and memory journal drafts) without depending on protocol internals at runtime. Operational summary: [`docs/AGENT_OPERATIONS.md`](AGENT_OPERATIONS.md) sections 6-8.

---

## 1. Purpose and Guarantees

- **Standalone-first:** a skill remains fully usable without the protocol repository. RSI outputs are opt-in CLI flags.
- **No direct protocol mutation:** skills never write `docs/TASKS.md`, `docs/handoffs/`, or `docs/memory/`. They write caller-selected output paths; the host merges those outputs through protocol commands.
- **Deterministic:** identical inputs produce identical task IDs, verdicts, gates, and journal drafts. No network calls or external dependencies are required.
- **Safe by default:** artifacts are workspace-confined and hashed with `sha256`; secrets are redacted or rejected by the host validators; Python scripts are pure ASCII.
- **Capability-honest:** a skill declares exactly which outputs it supports, including `false` for unsupported outputs. Read-only aggregators declare all capabilities `false`.

---

## 2. Required Profile: `resources/rsi-profile.json`

Every participating skill ships a JSON profile at `resources/rsi-profile.json` inside its skill directory.

```json
{
  "schema_version": "1.0",
  "skill": "ship-integrity-gate",
  "domain": "ship_integrity",
  "task_prefix": "TASK-SHIP",
  "record_prefix": "SHIP",
  "handoff_target": "lead",
  "capabilities": {
    "tasks_out": true,
    "handoff_out": true,
    "journal_out": true
  }
}
```

| Field | Requirement | Meaning |
| :--- | :--- | :--- |
| `schema_version` | `"1.0"` | Profile contract version. |
| `skill` | equals the skill folder name | AHC-1 `from.id` and profile identity. |
| `domain` | non-empty string | AHC-1 `domain` (for example `ship_integrity`). |
| `task_prefix` | non-empty string | Prefix for generated backlog IDs (`TASK-<DOMAIN>-XX`). |
| `record_prefix` | non-empty string | Short deterministic record prefix for skill-owned IDs. |
| `handoff_target` | skill/agent id | Default AHC-1 `to.id` for emitted gate drafts (`lead` or a downstream skill). |
| `capabilities.tasks_out` | boolean | Whether the skill supports `--tasks-out`. |
| `capabilities.handoff_out` | boolean | Whether the skill supports `--handoff-out`. |
| `capabilities.journal_out` | boolean | Whether the skill supports `--journal-out`. |
| `contract` | optional workspace-relative path | Agent contract JSON bundled with the skill (for example `resources/agent-contract.json`). |
| `contract_version` | optional string | Version of the referenced agent contract (`schema_version` in the contract file). |

Pack validators enforce the required core keys (`schema_version`, `skill`, `domain`, `task_prefix`, `record_prefix`, `capabilities` with all three booleans) and profile parity between `skills/<name>/` and `.agents/skills/<name>/`. All reference skills also provide `handoff_target`; the default is `lead`. When a profile declares an optional `contract`, validators also check that the contract stays inside the skill directory, is valid JSON with matching `skill` and a non-empty `schema_version`, and is synced to the mirror. Unsupported outputs must be omitted or rejected by the skill CLI (for example `--handoff-out` is only valid with `--record` for `cognitive-persona-arbiter`).

---

## 3. Optional CLI Outputs and File Formats

Flags are optional and independent; a caller may request any subset. Skills must not create files outside the explicit paths passed by the caller.

### 3.1 Task backlog snippet (`--tasks-out <path>`)

Writes a standalone Markdown snippet containing deterministic `TASK-<DOMAIN>-XX` backlog entries with priority, location/check context, and acceptance criteria. It is formatted for human review and manual merge into `docs/TASKS.md` after `--rollover`; the skill never edits `docs/TASKS.md` itself. If there are no actionable findings, the snippet states that no tasks are required.

### 3.2 Handoff sidecar (`--handoff-out <path>`)

Writes a JSON document (`rsi-handoff.json` convention) containing an emit-ready AHC-1 `handoff` draft plus metadata:

```json
{
  "schema_version": "1.0",
  "skill": "ship-integrity-gate",
  "mode": "full",
  "target": "workspace-target",
  "generated_at": "2026-12-26T00:00:00Z",
  "outcome": "FAIL",
  "gate": "BLOCK",
  "artifacts": [
    {
      "path": "backlog.md",
      "kind": "file",
      "sha256": "2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824"
    }
  ],
  "task_ids": ["TASK-SHIP-01"],
  "handoff": {
    "type": "gate",
    "from": { "kind": "skill", "id": "ship-integrity-gate" },
    "to": { "kind": "agent", "id": "lead" },
    "gate": "BLOCK",
    "domain": "ship_integrity",
    "outcome": "FAIL",
    "summary": "Concise gate summary (max 500 chars).",
    "findings": [
      {
        "ref": "src/example.ts:12",
        "severity": "high",
        "status": "fail",
        "evidence": "Redacted finding summary."
      }
    ],
    "actions": [
      {
        "id": "TASK-SHIP-01",
        "description": "Remediate the failing check.",
        "priority": "HIGH"
      }
    ],
    "artifacts": [],
    "limitations": ["Static checks only; verify runtime behavior manually."]
  },
  "learning_candidates": [
    {
      "kind": "rule_candidate",
      "summary": "Recurring finding that may justify a preventive rule.",
      "rationale": "Use memory_engine.py --propose before capitalization.",
      "tags": ["ship_integrity", "rsi"]
    }
  ],
  "journal_events": [
    {
      "type": "FINDING",
      "actor": { "kind": "skill", "id": "ship-integrity-gate" },
      "title": "Ship Integrity Gate: BLOCK (1 issue)",
      "summary": "Concise summary.",
      "status": "OPEN",
      "tags": ["ship_integrity", "rsi", "audit"],
      "confidence": "HIGH",
      "source": "ship-integrity-gate/scripts/gate_rsi.py"
    }
  ]
}
```

Required sidecar keys: `schema_version`, `skill`, `mode`, `target`, `generated_at`, `outcome`, `gate`, `artifacts`, `task_ids`, `handoff`, `learning_candidates`, `journal_events`. Skills may add domain-specific keys (for example `verdict` and `proof_level` for `response-integrity-auditor`).

`handoff` is an AHC-1 manifest draft with `type: "gate"`, `from` (`kind: "skill"`, skill id), `to` (from `handoff_target`), `gate`, `domain`, `outcome` (max 80 chars), `summary` (max 500 chars), `findings[]` (`ref`, `severity` in `critical|high|medium|low`, optional `status`, `evidence`, `notes`), `actions[]` (`id`, `description`, optional `priority`/`owner`/`due`), `artifacts[]` (workspace-confined `path`, `kind`, `sha256`), and string `limitations[]`. `emit` fills `schema_version`, `id`, `thread_id`, `reply_to`, `created_at`, and missing arrays before validation. Skills may add structured finding refs (for example `arbiter:bias:<id>` and `arbiter:reach:<factor>` from `cognitive-persona-arbiter`).

### 3.3 Memory journal drafts (`--journal-out <path>`)

Writes JSONL lines (one draft object per line) compatible with `python evals/memory_journal.py append --file <path>`. Drafts contain `type` (`FINDING` or `TELEMETRY` typically), `actor` (`kind: "skill"` + skill id), `title` (<= 200 chars), `summary`, optional `rationale`, `status: "OPEN"`, `tags`, `confidence` (`LOW|MEDIUM|HIGH`), and `source`. Drafts do not include `id`, `created_at`, or `evidence`; the host assigns IDs/timestamps and validates workspace evidence requirements on append. Never include raw prompts or secrets.

---

## 4. Gate Mapping and Non-Downgrade Rule

AHC-1 uses four gates: `ALLOW`, `WARN`, `BLOCK`, `ESCALATE`. Skills map their domain verdict deterministically to `(gate, outcome)`:

| Skill | `ALLOW` | `WARN` | `BLOCK` | `ESCALATE` |
| :--- | :--- | :--- | :--- | :--- |
| `ship-integrity-gate` | clean gate | warnings only | FAIL checks not requiring escalation | Secret Shield FAIL, CRITICAL CVE, or `destructive-sql` migration |
| `response-integrity-auditor` | `PASS` | `PASS WITH RESERVATIONS` | `BLOCKED` with `P0` | `BLOCKED` with `P2` |
| `cognitive-persona-arbiter` | override only | bottleneck, bias flag, or reach gap detected | sycophancy blocked | unverified premise (`sycophancy_risk` without override) |
| `cognitive-heartbeat` | read-only aggregator | - | - | reports `ESCALATED` threads without emitting drafts |

`BLOCK` and `ESCALATE` gates are never silently downgraded. Resolution requires either a verified re-run producing a newer manifest or an explicit human decision/reply recorded through the handoff bus.

---

## 5. Host Integration Workflow

Example from the protocol repository root using `ship-integrity-gate`:

```bash
# 1. Emit standalone outputs (skill-specific flags shown; paths are caller-selected)
python .agents/skills/ship-integrity-gate/scripts/ship_integrity_gate.py \
  --tasks-out ship-backlog.md --handoff-out rsi-handoff.json --journal-out journal-drafts.jsonl

# 2. Review and merge the TASK-SHIP-XX snippet into docs/TASKS.md after rollover
python evals/rsi_orchestrator.py --rollover

# 3. Extract the emit-ready draft and publish an immutable AHC-1 manifest
python -c "import json; d=json.load(open('rsi-handoff.json', encoding='utf-8')); json.dump(d['handoff'], open('handoff-draft.json', 'w', encoding='utf-8'), indent=2)"
python evals/handoff_bus.py emit --file handoff-draft.json

# 4. Append journal drafts, validate, and regenerate the human view
python evals/memory_journal.py append --file journal-drafts.jsonl
python evals/memory_journal.py validate
python evals/memory_journal.py render
```

`--rollover` archives completed task blocks; it does not import backlog snippets. Reviewing the snippet and merging it into `docs/TASKS.md` remains an explicit host action. Track replies with `handoff_bus.py reply <HO-ID> --outcome ACKNOWLEDGED|RESOLVED|ESCALATED --summary "..."` and resolve journal entries with `memory_journal.py resolve <MEM-ID> --status ...`.

---

## 6. Security, Determinism, and Packaging Requirements

- **Stdlib-only, pure ASCII Python:** scripts must run without third-party packages and avoid non-ASCII source/output (Windows CP1252 and CI safe).
- **Workspace confinement:** artifact and draft paths are relative to the host workspace; absolute paths, `..` traversal, and symlink escapes are rejected by protocol validators.
- **Hashing:** every artifact entry carries a `sha256` of the file bytes; host validators re-check the hash.
- **Redaction:** never emit secret values, tokens, credentials, or raw prompts in sidecars, backlog snippets, or journal drafts. Secret-like content is rejected by `handoff_bus.py` and `memory_journal.py`.
- **Progressive disclosure:** keep `SKILL.md` under 200 lines; put detailed schemas in `references/` or documentation.

---

## 7. Reference Implementations

| Skill | Profile (`resources/rsi-profile.json`) | CLI helper / flags | Outputs |
| :--- | :--- | :--- | :--- |
| `ship-integrity-gate` | `domain: ship_integrity`, `TASK-SHIP` / `SHIP`, `handoff_target: lead`, all capabilities `true` | `ship_integrity_gate.py --tasks-out/--handoff-out/--journal-out`; `scripts/gate_rsi.py` builder | backlog, sidecar, journal JSONL |
| `response-integrity-auditor` | `domain: response_integrity`, `TASK-RESP` / `RESP`, `handoff_target: lead`, all `true` | `scripts/response_sidecar.py --findings ... --tasks-out/--handoff-out/--journal-out/--artifact` | backlog, sidecar, journal JSONL |
| `cognitive-persona-arbiter` | `domain: cognitive_arbitration`, `TASK-ARB` / `ARB`, `handoff_target: lead`, `tasks_out: false`, `handoff_out/journal_out: true`, optional agent contract (`resources/agent-contract.json`) | `arbiter_audit.py --contract/--validate-contract`; `--record [--biases ...] [--reach-gaps ...] --handoff-out/--journal-out` | sidecar, journal JSONL (no tasks) |
| `cognitive-heartbeat` | `domain: cognitive_heartbeat`, `TASK-HB` / `HB`, `handoff_target: lead`, all `false` | read-only host inspection (`handoff_bus.py list`, `memory_journal.py summary/list`) | none (aggregator) |

---

## 8. Pack Integration and Mirroring

A skill pack may host modular skills under `skills/<name>/` and mirrors of native skill repositories under `.agents/skills/<name>/`.

- Modular skills sync into `.agents/skills/<name>/` via the pack sync script; profile and `SKILL.md` parity are validated.
- Native RSI skills are single-source-owned by their own repositories; mirrors are copied byte-for-byte (excluding `__pycache__`, `*.pyc`, and other local caches) and validated for profile contract, `SKILL.md` frontmatter/line ceiling/links, and pure ASCII Python scripts.
- Validation and delivery gates typically include a pack validator, `security_audit.py`, `rsi_orchestrator.py --guardrail` / `--sprint-gate`, and `run_fullstack_eval.py` (`100/100 PASS`).

---

## 9. Versioning and Compatibility

- Contract version is carried by `schema_version` (`"1.0"`) in both profiles and sidecars.
- Additive fields are backwards-compatible within `1.x`; breaking changes require a new schema version and validator updates.
- Skills remain usable without the protocol; hosts may ignore unsupported capabilities based on the profile booleans.
