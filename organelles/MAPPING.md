# lanectl — organelle mapping decisions

Wave 4b-1, corrected doctrine: decompose the 108-lane compute control plane's
ACTUAL subsystems, map-or-design per unit, justified. No blind templating.

## Capability units found (from the 13-crate workspace)

| Unit | Source | Ops | Decision |
|---|---|---|---|
| provider-registry | `crates/provider-registry` (Registry::import_json/get/classify/snapshot/transition_enrollment) | import, get, classify, snapshot, transition_enrollment | **Bespoke** (`pr`). Provider-candidate import with loss-less accounting, free-tier classification, and the enrollment state machine. No ref organelle imports/classifies provider candidates. |
| enrollment-checkpoints | `crates/enrollment-checkpoints` (CheckpointQueue) | enqueue, advance, pending_human, list | **Bespoke** (`ec`). Human-gated enrollment checkpoints with explicit resumable states; human-required steps cannot advance without `human_confirmed`. Not a kv-store: the queue semantics + human gates are the computation. |
| credential-vault | `crates/credential-vault` (Vault: SecretRef registry) | register, get, list | **Bespoke** (`cv`). Considered the ref `vault` (codon `va`, E2EE sealed boxes): that vault STORES secret values in zeroizing memory. This vault stores only REFERENCES (`env:`/`file:`/`keychain:`) and never sees a value — opposite trust shape. Genuinely different; `register` fail-closes on anything that is not a reference. |
| provisioning-engine | `crates/provisioning-engine` (Engine::plan/provision/destroy/mark_operational) | add_lane, plan, provision, destroy, mark_operational, lane | **Bespoke** (`pe`). plan→approve→provision lifecycle with idempotency-key reconciliation, cost/quota gates before side effects. ExternalEffect. No ref organelle does lifecycle orchestration. |
| quota-accounting | `crates/quota-accounting` (QuotaLedger + SafeEnvelope) | record, remaining, reserve, check | **Bespoke** (`qa`). Considered ref `kv-store` (`kv`): this is not generic storage — `SafeEnvelope` enforces the 0.8× fabric prevention envelope and the measured-not-advertised rule (`reserve` fails closed on unknown state). Domain accounting, not kv. |
| cost-governor | `crates/cost-governor` (CostGovernor::gate) | gate, policy, from_toml | **Bespoke** (`cg`). Considered ref `failclosed` (codon `fd`, deny-by-default rule engine): failclosed decides principal/action/resource against rules; the cost governor evaluates SPEND against ceilings (max_expected vs max_unapproved_spend/hard_ceiling). Different computation (arithmetic gating vs rule matching). Pure → ReadOnly, Proven. |
| health-monitor | `crates/health-monitor` (HealthMonitor::check) | register_lane, check, last_report | **Bespoke** (`hm`). Independent lane health measurement via provider adapters; degraded lanes reported, never hidden. No ref organelle measures provider health. |
| workload-scheduler | `crates/workload-scheduler` (Scheduler::assign) | register_lane, assign, evacuate_lane, lane_count | **Bespoke** (`ws`). Assigns workloads to OPERATIONAL lanes only, with data-sensitivity gating (never schedules sensitive data onto unapproved providers). Scheduling policy, not a ref primitive. |
| provider-adapter | `crates/cf-adapter` + `crates/provider-adapter-api` (ManualAdapter, CloudflareAdapter over the ProviderAdapter trait) | capabilities, auth_status, eligibility, quota, plan, provision, destroy, health | **Bespoke** (`pd`). The provider boundary: two backends (manual, cloudflare) behind one contract. Manual backend honestly returns Unsupported for everything automated (verified in tests). Cloudflare backend shells to the skill's vendored Python CLIs and never sees credential values. Not ref `model-call`: this is provider infrastructure control, not inference. |
| evidence-ledger | `crates/evidence-ledger` (Ledger: SQLite hash-chained audit) | append, verify, count | **Bespoke** (`el`). Considered ref `ledger-append` (codon `la`): that appends one canonical JSON line to a JSONL file. This maintains a SQLite chain where every receipt commits to the previous digest, with domain receipt types (actor, input/result digests, evidence refs, ReceiptOutcome) and replay verification. Genuinely different storage + chaining semantics. |

## Deliberate exclusions

- `crates/lane-core`: canonical types + total state machines only. A type
  library, not an independently callable capability (same reasoning as the
  pilot's `bench` exclusion).
- `crates/provider-adapter-api`: the ProviderAdapter TRAIT contract. A
  contract is not computation; both real backends (Manual, Cloudflare) are
  covered under the `provider-adapter` organelle above.
- `crates/lanectl` (CLI `main.rs`): the human composition surface. Its
  subcommands delegate to these subsystem organelles; wrapping the CLI
  itself would add a facade with no new contract.

## Reference-organelle check (all 12 considered)

- `ref-kv-store`: no generic key-value unit exists here (quota/vault/registry are all domain-typed).
- `ref-ledger-append`: considered for evidence-ledger; rejected — SQLite chain vs JSONL line (above).
- `ref-json-validate`: registry import validates against domain structs, not a JSON schema.
- `ref-hash-seal`, `ref-time-oracle`, `ref-geo-point`, `ref-text-transform`, `ref-http-fetch`, `ref-scrape-extract`, `ref-model-call`, `ref-notify`, `ref-file-cas`: no overlap with any unit.
- Verdict: 10 bespoke organelles, 0 adoptions. Nothing reinvented: the one near-miss (ledger-append) was genuinely different.

## Execution facts

- Authority: Write/ExternalEffect organelles carry `lanectl.*` capabilities;
  the host fail-closes registration without them (proven by the test suite:
  capability-gated contexts required for every mutating call).
- Valence: 9 Candidate (stateful / live provider boundary), 1 Proven
  (cost-governor: pure deterministic spend math).
- credential-vault: references only — `register` refuses any source that is
  not `env:`/`file:`/`keychain:`; no secret values in manifests (verified).
- Evidence: `cargo test --workspace` green — 20 suites, 0 failures.
  Every organelle test proves register → call → verify_chain.
