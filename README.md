# QSON — Open AI provenance and intelligence attribution

**Intelligence should retain its ancestry.**

QSON (Queriable Structured Ordered Notation) is a proprietary, JSON-based execution-trace format from Nicholas Hartman / American Milestone Inc. The **Universal QSON Adoption Project** aims to make recorded intellectual contributions portable across human, AI and hybrid workflows — without requiring a paid account, proprietary model or mandatory central service at the technical level (license terms still apply).

QSON v1.1 defines a portable representation of execution events, actors, evidence and references. Help develop interoperable attribution and verification profiles that preserve declared intellectual lineage across derived artifacts.

[Read the specification](spec/qson_v1.md) · [Inspect an example](examples/basic.qson) · [Join the adoption project](CONTRIBUTING.md) · [License](LICENSE)

## Try QSON now

Clone the repository and validate the supplied execution ledger against its JSON Schema:

```sh
git clone https://github.com/nhartman000/qson.git
cd qson
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install jsonschema
python -c "import json,jsonschema; jsonschema.validate(json.load(open('examples/basic.qson')),json.load(open('schema/qson.schema.json'))); print('QSON schema: PASS')"
```

Schema validation checks structure, not authorship, signatures, execution truth or completeness of lineage.

## Universal adoption

The public specification is available for inspection today; implementation and use remain subject to the license below. Cross-provider adapters, signed attribution inheritance and independent cryptographic verification are adoption-project development goals, not features claimed to be complete. Contributions are welcome from AI agent developers, research teams, software supply-chain engineers and independent implementers. See [contributing](CONTRIBUTING.md).

## QSON execution trace

**QSON** is Nicholas Hartman / American Milestone Inc.'s immutable/auditable execution-trace layer within the MG8 file family.

A `.qson` record captures **what actually happened during execution**. It links the state presented to a gate, the gate definition that was attempted, the runtime execution identity, the result, the selected continuation, and the resulting state when one is produced.

## Role in MG8

```text
.gst state/context
      ↓
.g8son gate/operator
      ↓
PASS / FAIL / INTERMEDIATE
      ↓
.ork routing / sequencing
      ↓
.qson realized execution event
```

At `.mg8` unit scope, QSON is the audit/provenance layer for realized execution.

## Identity model

QSON preserves the identity distinction established by G8SON:

```text
file_id != gate_id != trace_id
```

- `file_id` identifies the `.g8son` file containing the gate definition.
- `gate_id` identifies the gate definition.
- `trace_id` identifies **one attempted execution** of that gate.

Repeated execution of the same gate MUST produce a new `trace_id` for every attempt.

A larger run may also carry a `run_id` or equivalent pipeline/session identity so multiple gate events can be grouped without collapsing their event identities.

## Core event relationship

A QSON event should make this chain reconstructable:

```text
input .gst state
      ↓
file_id + gate_id
      ↓
unique trace_id
      ↓
operation / transform attempt
      ↓
PASS / FAIL / INTERMEDIATE
      ↓
selected action / branch
      ↓
resulting .gst state (when produced)
```

## Append-only / immutable semantics

QSON specifies a **semantically append-only execution record**.

A previously committed event MUST NOT be silently rewritten. Corrections, supersessions, reviews and overrides MUST append a new trace event linked to the prior event. The schema validates event structure, not storage history; a conforming runtime must enforce append-only persistence, identity uniqueness and ordering separately.

This semantic immutability does **not** by itself claim a particular cryptographic ledger implementation. Hash chaining, signatures, Merkle structures, or external notarization may be added by profiles that explicitly define and verify them. Optional hash/signature fields in the base schema do not implement these mechanisms.

## Minimum event fields

The canonical minimum event model includes:

- `trace_id`
- `run_id` when events belong to a larger run
- execution `sequence`
- source `.g8son` `file_id`
- `gate_id`
- input `.gst` `state_id`
- gate `result`: `PASS`, `FAIL`, or `INTERMEDIATE`
- selected `action` / branch
- resulting `state_id` when a new state is produced
- actor/evaluator identity or type where relevant
- timestamp and/or deterministic execution index
- metadata/evidence references when required

## INTERMEDIATE provenance (v1.1)

The canonical result enum remains `PASS`, `FAIL`, `INTERMEDIATE`. Every `INTERMEDIATE` event MUST carry `result_provenance`: `U` (unresolved evaluation) or `AUTHORED_INTERMEDIATE` (deliberate authored intermediate result). `U` MUST also carry a nonblank `unresolved_reason`; the schema rejects missing, empty or whitespace-only reasons and conflicting result/provenance pairs. An INTERMEDIATE is not implicit permission to continue. Historical v1.0 records with missing provenance remain ambiguous; validate them against the archived v1.0 schema, do not rewrite them or infer provenance.

## QSON and overrides

An override does not erase the original gate result.

Conceptually:

```text
trace A: gate result = FAIL
       ↓
trace B: authorized override of trace A
       ↓
trace C: continuation executed under override
```

This preserves the difference between the system's original evaluation and the later decision to supersede it.

## Relationship to TCTA / CIIU

Where MG8 is used to record a realized state transformation, a QSON event can carry the evidence required to reconstruct the transformation relationship represented by a TCTA CIIU:

```text
SR_in → T → SR_out + metadata/evidence
```

QSON is the runtime trace artifact; it is not itself the complete TCTA algebra.

## Repository structure

- [`spec/qson_v1.md`](spec/qson_v1.md) — canonical QSON v1.1 trace specification
- [`schema/qson.schema.json`](schema/qson.schema.json) — current interoperable event-ledger schema (v1.1)
- [`examples/basic.qson`](examples/basic.qson) — minimal trace example
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — execution and provenance architecture
- [`docs/PROVENANCE.md`](docs/PROVENANCE.md) — scope and provenance baseline

## Status

This repository establishes the generic QSON trace contract. Domain-specific evidence payloads, cryptographic sealing, storage engines, retention policies, and external notarization belong to explicit profiles rather than being assumed by the base format.

## License

Copyright (c) 2026 American Milestone Inc. All rights reserved. QSON's code and specifications are proprietary; no copying, modification, redistribution or use is permitted without prior written permission. See [LICENSE](LICENSE). Third-party materials remain subject to their respective licenses.
