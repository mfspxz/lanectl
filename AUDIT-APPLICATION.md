# AUDIT-APPLICATION

**Repository:** `~/workspace/lanectl`  
**Date:** 2026-10-10  
**Auditor:** brutal-audit rollout slice 7/8 (parent orchestrator)
**Workspace:** Rust workspace, 14 crates + `contracts/`, `inventory/`, `policies/`, `tests/`

## Disposition

| ID | Area | Disposition | Label |
|----|------|-------------|-------|
| R-1 | Fix-verification claims | Conformant (policy only) | PROVEN |
| R-2 | Honest bounds | Conformant | PROVEN |
| R-3 | Out-of-band head / tamper-evident | Applied; integrity UNKNOWN until first checkpoint | UNKNOWN |
| R-4 | Backlog triage | Conformant with gaps; one QUEUED item | PROVEN / UNKNOWN |
| R-5 | Signature/denylist/strip games | N/A | N/A |
| R-6 | Detector consumer | Conformant | PROVEN |
| R-7 | Property vs change-detection tests | Conformant by policy | PROVEN |
| R-8 | Unsigned provenance | Conformant; honestly-unsigned | PROVEN |
| R-9 | Frozen claim log schema | Conformant | PROVEN |
| R-10 | Record-keeping timing | N/A | N/A |
| R-11 | Explicit UNKNOWN list | Conformant | PROVEN |
| R-12 | Unsourced oral footnotes | Conformant (spot check) | PROVEN |

## R-1 — Fix-verification claims

No fix-verification claims exist in this repository.

Policy: any future fix claim is instance-only until a dedicated re-attack signs off. SUPERSEDED-BY-BYPASS applies when a claim log exists.

**Status:** Conformant.  
**Label:** PROVEN.

## R-2 — Honest bounds

The `evidence-ledger` crate docstring now states honest bounds:

- `verify_chain` detects in-domain tampering via the API only.
- It does not stop a dual rewrite of the SQLite file.
- The chain is not tamper-evident against anyone with write access to the DB on the same VM.
- Until a checkpoint exists, the chain is a structured claim log.

No hardening is claimed past that bound.

**Status:** Conformant.  
**Label:** PROVEN.

## R-3 — Out-of-band head and tamper-evident language

Added:

- Public `Ledger::head()` returning `(seq, chain_digest)`.
- Out-of-band head store at `~/workspace/dogfood/audit/oob-heads/lanectl.json`.
- The repo's own machinery never writes to that store.
- `checkpoints[]` is currently empty.
- Take-procedure documented: open prod DB read-only, copy `seq` + `head_digest`, commit.

Integrity status is UNKNOWN until the first checkpoint lands. The same-VM limitation is documented honestly.

**Status:** Applied.  
**Label:** UNKNOWN.

## R-4 — Backlog triage

No backlog doc exists in this repository. `tests/` is empty.

Triage:

- Unused-import warnings across crates: WONT-FIX, zero budget, cosmetic.
- Empty `tests/` dir: QUEUED, not HIGH.

**Status:** Conformant with noted gaps.  
**Label:** PROVEN for triage policy; UNKNOWN for backlog completeness.

## R-5 — Signature/denylist/strip games

No signature, denylist, or strip best-effort machinery is present in scope.

**Status:** N/A.  
**Label:** N/A.

## R-6 — Detector without consumer

`quota-accounting` and `cost-governor` are ENFORCERS, not detectors. The distinction is documented.

No detector-without-consumer pattern found.

**Status:** Conformant.  
**Label:** PROVEN.

## R-7 — Property tests vs change-detection tests

Evidence-ledger tests are unit/property style:

- `append_and_verify_chain`
- `tampering_is_detected`
- `empty_chain_verifies`
- `head_returns_seq_and_chain_digest`

`tampering_is_detected` and related tampering tests are property tests. Policy: property test expectations must never be rewritten to match behavior changes without adversarial sign-off.

**Status:** Conformant by policy.  
**Label:** PROVEN.

## R-8 — Unsigned provenance

Receipts are unsigned SQLite rows. They are declared honestly-unsigned.

Verification power is stated plainly:

- `verify_chain()` in-domain.
- Out-of-band head comparison once checkpoints exist.

**Status:** Conformant.  
**Label:** PROVEN.

## R-9 — Claim log schema

`ReceiptOutcome` is a frozen enum: `Pass`, `Fail`, `Blocked`, `Unknown`.

No SUPERSEDED-BY-BYPASS status is needed because no fix-claim log exists in this repository.

**Status:** Conformant.  
**Label:** PROVEN.

## R-10 — Record-keeping timing

Repository is a library, not an event record.

**Status:** N/A.  
**Label:** N/A.

## R-11 — Explicit UNKNOWN list

Explicit UNKNOWN list maintained below. No "probably" is promoted to PROVEN.

**Status:** Conformant.  
**Label:** PROVEN.

## R-12 — Unsourced oral footnotes

README spot check found no unsourced claims in this pass. Oral footnotes must be evidence or marked UNVERIFIED.

**Status:** Conformant.  
**Label:** PROVEN.

## Changes made today

1. Added public `Ledger::head()` returning `(seq, chain_digest)`; doc comment states a head copy is only useful outside the ledger's write domain.
2. Crate docstring gained HONEST BOUNDS for R-2/R-3.
3. New test `head_returns_seq_and_chain_digest`.
4. Wrote `~/workspace/dogfood/audit/oob-heads/lanectl.json`; `checkpoints[]` empty; take-procedure documented; first real checkpoint pending a deployed ledger.

## Commits

- Submodule commit (crates/evidence-ledger): `b975a8e` (R-3 head() + bounds)
- Parent commit: `f2c21fe` (submodule bump + AUDIT-APPLICATION.md)

## Test counts

Measured 2026-10-10:

- `evidence-ledger` crate: 7/7 green, including `head_returns_seq_and_chain_digest`.
- Full workspace `cargo test`: 73 passed, 0 failed, 14 targets with 0 tests.
- Warnings: pre-existing unused imports.

## UNKNOWN list

- No production ledger DB has ever existed in this repository. `head()` is tested against in-memory only.
- Whether `verify_chain` is called by any production path is UNKNOWN.
- First out-of-band checkpoint is pending; integrity status remains UNKNOWN until then.

## Wont-fix / backlog triage

- Unused-import warnings across crates — WONT-FIX, zero budget, cosmetic.
- Empty `tests/` dir — QUEUED, not HIGH.
- No backlog doc exists — noted gap, not backlog.
