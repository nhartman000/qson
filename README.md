# QSON — Runtime audit and independent replay

**QSON** is the runtime-written, ordered audit and independently replayable evidence format in the MG8 engineering standard. It records the checks that ran against declared policy and context and enables an authorized reviewer to re-run and compare them.

## MG8 engineering standard — ownership and responsibilities

MG8 is a portable engineering standard for gated execution, not a domain-specific compliance platform. The container format, runtime and conformance suite are the common engineering contract; the rules and decisions remain with the parties that own them.

| Seat | Owns / controls | Responsibility |
|---|---|---|
| **Rule owner** | `.g8son` — signed, versioned gate definitions | Writes and approves the gates and required coverage. The rule owner does not operate the independent checking process. |
| **Context provider** | `.gst` — structured state, request and evidence | Supplies the context and evidence, never the rule owner's gates. |
| **Operator** | MG8 runtime; resolved `.ork` under the approved profile | Runs the gates in the prescribed sequence and writes the `.qson` record. Does not rewrite the rules or approve the final action. |
| **Container distributor** | `.mg8` — portable execution unit | Binds and exchanges the authorized gate, context, orchestration and trace resources. |
| **Decision authority** | Final approval or release | Retains authority over the consequential action. Admission by MG8 does not itself authorize release. |
| **Independent reviewer** | Authorized container and replay material | Re-runs the checks and verifies the runtime-generated QSON against the bound policy and context, rather than relying on an application self-attestation. |

The rule owner and operator occupy distinct seats when independent operation is claimed. Independence does not require third-party hosting; it requires separation of control and the ability of an authorized reviewer to re-run the declared checks. The runtime runs the gates and **writes** QSON; QSON is the audit record, not the executable gate program.

Case dispositions under the proposed profile are **ADMITTED**, **HELD**, or **NEEDS_MORE** (with the specific evidence gap). The base G8SON gate results remain PASS, FAIL and INTERMEDIATE.

[Policy authority and independent replay profile v0.1](https://github.com/nhartman000/mg8/blob/main/spec/policy_authority_replay_v0.1.md) · [Compatibility and named profiles](https://github.com/nhartman000/mg8/blob/main/docs/COMPATIBILITY.md) · [Format authorities](https://github.com/nhartman000/mg8/blob/main/docs/REPOSITORY_AUTHORITY.md)

An executable MG8 enforcement runtime implementation exists and is available for technical evaluation on request. The profile's cross-implementation conformance suite is a specified development target; current runtime and schema tests cover their declared implementation profiles, not universal certification.

> **Scope:** An authenticated, independently verified QSON record evidences execution order and results, not whether the gates were good rules or whether external claims were true; a schema-valid or unsigned log alone cannot prove historical execution.

## Provenance and broader adoption

**Intelligence should retain its ancestry.**

QSON is a proprietary, JSON-based execution-trace format from Nicholas Hartman / American Milestone Inc. The **Universal QSON Adoption Project** aims to make recorded intellectual contributions portable across human, AI and hybrid workflows — without a paid account, proprietary model or mandatory central service.

Use the existing QSON v1 format to record execution events, actors, evidence and references. Help develop interoperable attribution and verification profiles that preserve declared intellectual lineage across derived artifacts.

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

The current format is available today; cross-provider adapters, signed attribution inheritance and independent cryptographic verification are adoption-project development goals, not features claimed to be complete. Contributions are welcome from AI agent developers, research teams, software supply-chain engineers and independent implementers. See [contributing](CONTRIBUTING.md).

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

QSON is intended as an **append-only execution record**.

A previously committed event should not be silently rewritten to change what the system claims occurred. If an event must be corrected, superseded, reviewed, or overridden, the correction should be represented by a new trace event linked to the prior event.

This semantic immutability does **not** by itself claim a particular cryptographic ledger implementation. Hash chaining, signatures, Merkle structures, or external notarization may be added by profiles that explicitly define them.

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

- [`spec/qson_v1.md`](spec/qson_v1.md) — canonical QSON v1 trace specification
- [`schema/qson.schema.json`](schema/qson.schema.json) — minimum interoperable event-ledger schema
- [`examples/basic.qson`](examples/basic.qson) — minimal trace example
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — execution and provenance architecture
- [`docs/PROVENANCE.md`](docs/PROVENANCE.md) — scope and provenance baseline

## Status

This repository establishes the generic QSON trace contract. Domain-specific evidence payloads, cryptographic sealing, storage engines, retention policies, and external notarization belong to explicit profiles rather than being assumed by the base format.

## License

Copyright (c) 2026 American Milestone Inc. All rights reserved. QSON's code and specifications are proprietary; no copying, modification, redistribution or use is permitted without prior written permission. See [LICENSE](LICENSE). Third-party materials remain subject to their respective licenses.
