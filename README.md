[Active R&D Lab] — no CI wired to this repo; active development, expect rough edges.

# lanectl — 108-lane compute control plane

Rust implementation of the 108-lane provider enrollment + compute scheduler spec.
Standalone organelles, local VM runtime, SQLite persistence, hash-chained audit
receipts, fail-closed by default.

## Layout

```
crates/
  lane-core/               canonical types + enrollment/provisioning state machines
  provider-registry/       import / validate / classify / inspect providers
  provider-adapter-api/    ProviderAdapter trait (spec §6); ManualAdapter default
  enrollment-checkpoints/  human-gated enrollment queue, resumable checkpoints
  credential-vault/        secret REFERENCES only — values are refused, never stored
  provisioning-engine/     plan -> approve -> provision; idempotent, receipted
  quota-accounting/        verified snapshots, 0.8x safe envelopes, reservations
  cost-governor/           default-deny cost ceiling (0.0 unapproved)
  health-monitor/          measured health; degraded lanes reported, not hidden
  workload-scheduler/      assigns to OPERATIONAL lanes only; sensitive-data rules
  evidence-ledger/         append-only hash-chained SQLite receipts; tamper-evident
  cf-adapter/              Cloudflare Workers provider adapter (Phase C, live)
  lanectl/                 CLI implementing the spec §9 command contract
contracts/                 JSON schemas + provider-adapter OpenAPI
policies/                  enrollment / cost / concurrency / data-classification TOML
inventory/                 providers.json (109 living providers, fabric A/B/C)
```

## Build & test

```bash
export PATH="$HOME/.cargo/bin:$PATH"
cargo build
cargo test          # 36 tests, all green
```

## CLI

State lives in `$LANECTL_STATE` (default `./lanectl-state`): `ledger.db` + JSON.

```bash
export LANECTL_STATE=./state
lanectl inventory import inventory/providers.json   # 109/109, zero silently dropped
lanectl inventory validate
lanectl providers classify
lanectl providers inspect <provider-id>
lanectl enrollment list
lanectl enrollment verify <provider-id>
lanectl enrollment advance <provider-id> <STATE> --human-confirmed
lanectl credentials register <provider-id> --source env:PROVIDER_KEY --kind api_key
lanectl credentials test <provider-id>
lanectl lanes plan <provider-id> --cpu 1 --ram-mib 512
lanectl lanes provision --plan <plan-id> --approve
lanectl lanes health
lanectl lanes reconcile
lanectl lanes report --format json
lanectl receipts verify
lanectl costs report
lanectl lanes destroy --plan <plan-id> --allow-destruction
```

## Standing guardrails (enforced in code, not docs)

- No automated account creation, CAPTCHA handling, identity rotation, or quota evasion.
- Prohibited candidates can never reach `ACCOUNT_CONFIRMED`; the validator rejects
  automated enrollment modes for them at import.
- Human checkpoints (`ACCOUNT_CONFIRMED`, `CREDENTIALS_REGISTERED`,
  `API_ACCESS_VERIFIED`) require `--human-confirmed`.
- Cost governor defaults to 0.0 unapproved spend; non-finite estimates block.
- The vault refuses anything that looks like a raw secret value.
- The scheduler consumes only `OPERATIONAL` lanes and never treats advertised
  allowances as capacity.
- Unsupported adapter operations return `Unsupported`, never fabricated success.
- With only manual providers on record, plan/provision fail closed by design;
  Phase-C provider adapters plug into the `ProviderAdapter` trait.

## Provenance

Built 2026-10-08/09 per Zack's "get all layers done" order, from the 108-lane
spec + the free-compute-fabric registry. Spec phases: A (inventory) and B
(control plane) implemented and tested; C (provider adapters) has the trait +
manual default; D–F are the operational rollout.

## Phase C: Cloudflare Workers adapter (live)

`crates/cf-adapter` is the first real provider adapter. Transport goes through
the skill's vendored CLIs (`~/workspace/skills/cloudflare/bin/cf-lanectl.py`,
`cf-worker-deploy.py`), which own the credential surrogate flow — the crate
never sees a key.

```bash
lanectl lanes plan cf-workers-free --cpu 1 --ram-mib 128
# -> plan cfplan-<hash> generated, lane in APPROVAL_REQUIRED

lanectl lanes provision --plan <plan-id> --approve
# -> deploys the probe worker (gated: requires --approve)
```

`provision` deploys `crates/cf-adapter/probe-worker.js` (a minimal status
endpoint, no secrets/PII) under a `lanectl-` namespaced script name.
`health_check` verifies via API + live fetch of the workers.dev URL.
`destroy` removes the script (requires the destruction policy flag).
Quotas report the 0.8x safe envelope (80k req/day), never the max.

Proven live 2026-10-09: token verify active, account resolved, real plan
generated with digest against the production account. No worker deployed
without explicit `--approve`.
