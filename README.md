# HyperAI Monorepo

[![CI](https://github.com/Epistetechnician/hyperAI/actions/workflows/ci.yml/badge.svg)](https://github.com/Epistetechnician/hyperAI/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Rust 1.93.1](https://img.shields.io/badge/Rust-1.93.1%20pinned-DEA584)](rust-toolchain.toml)
[![Claims: Bounded Local](https://img.shields.io/badge/claims-bounded%20local-orange)](#governance-claims-and-non-claims)

> **A modular monorepo for buyer-controlled compute markets, inference infrastructure, computational outcome verification, and governed evidence** — sharing a single Git root and operator entrypoints while preserving independent product contracts, workspaces, custody rules, and authority boundaries.

---

## Start Here

- **Research questions:**
  1. Can a computational claim be frozen, observed, verified by pinned validators, disputed, finalized, and prepared for settlement as portable, replayable evidence independent of the settlement backend (with Hyperliquid HIP-4 as the first)?
  2. Can a buyer-controlled compute market (offers, buyer constraints, deals, fulfillment receipts, and mock settlement) be modeled end-to-end locally before any live provider, payment, or fleet action exists?
- **Headline result:** **469 passing workspace tests** (0 failed, 9 opt-in infrastructure tests ignored) on pinned Rust `1.93.1`. Across 16 outcome-protocol end-to-end acceptance scenarios, 9 are `COMPOSED_TESTED`, 5 `CONTRACT_TESTED`, 1 `PARTIAL_COMPOSED`, and 1 `TESTED` by workspace gates. Offers, buyer constraints, deals, fulfillment receipts, and mock settlement run end-to-end on synthetic data across CLI, TUI, and local browser shell.
- **What it does not establish:** No live market has been created or settled; HIP-4 testnet publishing is `UNSUPPORTED_UNVERIFIED` and mainnet mutation is structurally disabled. Local Docker verification is not hostile-code sandbox qualification, and Fleet/Eval/Trade/Data surfaces are advisory and synthetic only.

### At a Glance

| Property | Value |
|---|---|
| Stack | Rust `1.93.1` (pinned via `scripts/with-pinned-rust.sh`) + Node / `corepack pnpm` |
| Research report | [RESEARCH.md](RESEARCH.md) |
| License | Apache-2.0 ([LICENSE](LICENSE); `products/simple-compute-market` retains MIT — see [NOTICE](NOTICE)) |
| Last full acceptance run | 2026-10-14 |
| Evidence ceiling | **Bounded local replay** — no independent, benchmark, financial, or production evidence |

---

## Quick Start

Requires **rustup**, **Corepack**, and **pnpm**. Every pnpm Rust script runs through `scripts/with-pinned-rust.sh`, which resolves the exact channel from `rust-toolchain.toml` so system Rust cannot shadow the pin.

```sh
git clone https://github.com/Epistetechnician/hyperAI.git
cd hyperAI

# Verify the pinned CI gate locally
sh scripts/with-pinned-rust.sh cargo fmt --all -- --check
sh scripts/with-pinned-rust.sh cargo test --workspace --locked
```

### Repository Verification Gates

```sh
corepack pnpm install --ignore-scripts --frozen-lockfile
corepack pnpm run lint:fast
corepack pnpm run test:focused          # add CARGO_NET_OFFLINE=true for offline Cargo
corepack pnpm run verify:contracts
corepack pnpm run verify:full
corepack pnpm run lint
corepack pnpm run verify:monorepo       # import digest check + separate subworkspace gates
```

Opt-in local OCI/Docker verification (never pulls images): preload an image and export `HSAI_TEST_OCI_IMAGE_REPOSITORY`, `HSAI_TEST_OCI_IMAGE_DIGEST`, and `HSAI_TEST_OCI_PLATFORM` (`linux/arm64` or `linux/amd64`), then run `corepack pnpm run verify:infra-oci`.

---

## Product Map

| Path | Ownership & Scope |
|---|---|
| `crates/outcomes-*`, `crates/hyperliquid-hip4/` | Settlement-backend-neutral computational outcome verification & HIP-4 integration (`HSAI_HIP4_END_TO_END_CODEX_PROMPT.md`) |
| `crates/hyperai-market/` | Compute offers, buyer constraints, deal records, fulfillment receipts, and local synthetic mock settlement |
| `products/simple-compute-market/` | Independently built MIT-licensed Python workspace for buyer, registry, seller storefront, negotiation, and seller-owned fulfillment |
| `products/hyperintel/` | Pinned HyperIntel inference-native offer, routing, execution receipt, replay, and reconciliation workspace |
| `products/justai/` | JustAI governance, evidence, disclosure, and custody packages with existing authority limits |
| `references/the-compute-bazaar-main/` | Ignored local-only reference while code/data reuse rights remain unresolved; no HyperAI code depends on it |

Read [docs/provenance.md](docs/provenance.md), [docs/state-slices.md](docs/state-slices.md), and [docs/compute-market-refactor-plan.md](docs/compute-market-refactor-plan.md) before changing source ownership or enabling external behavior.

---

## Key Findings

Summarized from [RESEARCH.md](RESEARCH.md):

- **Outcome protocol vertical slice:** 9 of 16 end-to-end acceptance scenarios are `COMPOSED_TESTED` across all boundaries (valid solution; invalid-then-valid candidate `[FAIL, PASS, PASS]`; no solution -> `FINAL FALSE` with no publication; incomplete observation -> `UNRESOLVED`; nondeterministic validator -> `UNRESOLVED` with `ReplayDivergence`; dispute with counterexample -> superseding `FINAL TRUE` with one idempotent mock effect; tampered evidence -> typed rejection; settlement crash recovery without resubmission; unauthorized operation -> fixed denial before parsing). Remaining gaps: live Docker timeout/flood classification (`PARTIAL_COMPOSED`) and composed stale-binding refusal.
- **Fail-closed protocol discipline:** Incomplete observation, replay divergence, and runner errors all resolve to `UNRESOLVED` with no settlement artifact. Evidence is append-only (corrections supersede rather than rewrite), settlement intents persist before submission for idempotent status recovery, and Docker image/platform/argv/env/mounts/limits are bound into the frozen claim before verification.
- **Compute market & operator surfaces:** CLI, TUI, and local browser shell share one authenticated loopback service. Deals stage synthetic quote previews, explicit approval (fixture key + simulated clock), and mock fulfillment. Fleet previews are `not_authorized`, simulator state is volatile, Eval compares two fixed answer fixtures on 6 synthetic cases (no model runs), and Trade summarizes a fixed synthetic hourly series (not forecasts, orders, or returns).

---

## Five-Minute Local Demo

### Outcome Protocol & Market CLI Walkthrough

```sh
# Outcome protocol scenarios (hermetic, mock settlement only)
corepack pnpm run hsai outcomes demo computational-market --scenario true --artifact-root artifacts/true --json
corepack pnpm run hsai outcomes evidence verify artifacts/true/evidence-bundle.json --blob-root artifacts/true
corepack pnpm run hsai outcomes demo computational-market --scenario invalid-then-valid --artifact-root artifacts/invalid-then-valid --json
corepack pnpm run hsai outcomes demo computational-market --scenario disputed-false-counterexample-true --artifact-root artifacts/disputed-counterexample --json
corepack pnpm run hsai outcomes demo computational-market --scenario incomplete-observation --artifact-root artifacts/incomplete-observation --json
corepack pnpm run hsai outcomes demo computational-market --scenario divergent-replays --artifact-root artifacts/divergent-replays --json
corepack pnpm run hsai outcomes demo computational-market --scenario false --artifact-root artifacts/false --json
corepack pnpm run hsai outcomes demo computational-market --scenario runner-error --artifact-root artifacts/error --json

# Settlement preflight, dry-run publish, reconciliation & corpus profiles
corepack pnpm run hsai outcomes settlement preflight --binding artifacts/true/market-binding.json --resolution artifacts/true/final-resolution.json --metadata fixtures/hip4/outcome-meta.json --capabilities artifacts/true/hip4-capabilities.json
corepack pnpm run hsai outcomes settlement publish artifacts/true/settlement-intent.json --dry-run
corepack pnpm run hsai outcomes settlement reconcile artifacts/true/mock-reconciliation.json
corepack pnpm run hsai outcomes corpus profiles

# Synthetic compute market demo, receipt verification & journal recovery
corepack pnpm run hyperai market demo --output-dir artifacts/market-run
corepack pnpm run hyperai market verify --receipt artifacts/market-run/market-receipt.json
corepack pnpm run hyperai market recover --journal artifacts/market-run/market-journal.json --output artifacts/recovered-market-receipt.json
```

### HyperAI Service, Desk & Browser Shell

```sh
# Initialize local home, start loopback service (127.0.0.1:4317), inspect, and open TUI desk
corepack pnpm run hyperai init
corepack pnpm run hyperai service start
corepack pnpm run hyperai doctor
corepack pnpm run hyperai desk
corepack pnpm run hyperai service stop

# Or launch the local browser shell in the foreground
corepack pnpm run interface:local
```

Use `--home PATH` for a disposable home directory. Browser sessions use an `HttpOnly` cookie, same-origin checks, and an in-memory CSRF token; CLI/TUI access reads an owner-only bearer token from the runtime directory.

<details>
<summary>Additional local CLI workflows (Data, Fleet, Eval, Trade, Storage Backup, Local Install, Controlled Local Beta)</summary>

#### Synthetic Data, Fleet, Eval, and Trade Surfaces

```sh
# Synthetic Data catalog & bounded session-only SQL
corepack pnpm run hyperai data seed-synthetic
corepack pnpm run hyperai data tables
corepack pnpm run hyperai data describe hyperai.synthetic_market_observations_json.v1
corepack pnpm run hyperai data sql hyperai.synthetic_market_observations_json.v1 --query 'SELECT gpu_model, available_count FROM dataset ORDER BY gpu_model' --format csv
corepack pnpm run hyperai data model list
corepack pnpm run hyperai data view list

# Fleet synthetic inventory, fixture doctor, advisory preview & volatile simulator
corepack pnpm run hyperai fleet --home <path> inventory
corepack pnpm run hyperai fleet --home <path> doctor
corepack pnpm run hyperai fleet --home <path> preview --node-id fixture-node-atlas --operation launch
corepack pnpm run hyperai fleet --home <path> simulation show
corepack pnpm run hyperai fleet --home <path> simulation step --operation attach --expected-state-digest <digest> --idempotency-key attach-once

# Eval fixed-fixture harness (no model execution)
corepack pnpm run hyperai eval --home <path> catalog
corepack pnpm run hyperai eval --home <path> run --expected-suite-digest <digest> --idempotency-key eval-once

# Trade fixed synthetic hourly series (not forecasts, orders, or returns)
corepack pnpm run hyperai trade --home <path> instruments
corepack pnpm run hyperai trade --home <path> series --instrument-id a100-us-east
corepack pnpm run hyperai trade --home <path> scenario --primary-instrument-id a100-us-east --comparison-instrument-id a100-us-west --price-shock-bps 500
corepack pnpm run hyperai trade --home <path> paper --baseline-instrument-id a100-us-west --requested-units 1
```

#### Local Metadata Backup & Source Bundle Install

```sh
# Schema-v1 local metadata backup (live) & restore (service stopped)
corepack pnpm run hyperai storage backup --home <path>
corepack pnpm run hyperai storage restore --home <path> --backup-name <basename>

# Disposable local dev install bundle (hyperai, hsai, hyperai-ui, hyperai-mcp)
corepack pnpm run install:local -- --root "$HOME/.local/opt/hyperai-dev" --offline
```

#### Controlled Local Beta Rehearsal

Hermetic, mock-only single-host rehearsal requiring a clean Git tree and fresh `--run-id`:

```sh
corepack pnpm run beta:local --run-id beta-001
corepack pnpm run beta:verify --run-id beta-001
```

Exercises all seven local scenarios serially, tamper rejection, lost-receipt restart recovery over file-backed SQLite, unauthorized API denial audits, and exact-file `beta-artifact-inventory.json` sealing. See [docs/outcomes/local-beta-runbook.md](docs/outcomes/local-beta-runbook.md).

</details>

---

## Verification and CI/CD Acceptance

GitHub Actions ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs on every push and pull request with read-only permissions (`contents: read`):

| Job | Runner | Gate |
|---|---|---|
| `test` | `ubuntu-latest` | `cargo fmt --all -- --check` and `cargo test --workspace --locked` |

**Local acceptance (2026-10-14):** `fmt` clean; **469 tests passed**, 0 failed, 9 ignored (opt-in infrastructure gates).

**Acceptance criteria:**
- The gate exits `0` on a clean checkout of the default branch.
- No claim exceeds the evidence ceiling in [At a Glance](#at-a-glance).
- Failing, skipped, or ignored checks are reported explicitly and never reclassified as passes.
- Commits are authored by the maintainer only.

---

## Documentation Index

| Area | Documents |
|---|---|
| Core Architecture & Status | [docs/outcomes/architecture.md](docs/outcomes/architecture.md), [docs/compute-market-architecture.md](docs/compute-market-architecture.md), [docs/outcomes/acceptance.md](docs/outcomes/acceptance.md), [docs/outcomes/hyperliquid-hip4.md](docs/outcomes/hyperliquid-hip4.md), [docs/outcomes/limitations.md](docs/outcomes/limitations.md), [docs/threat-model.md](docs/threat-model.md), [HSAI_HIP4_END_TO_END_CODEX_PROMPT.md](HSAI_HIP4_END_TO_END_CODEX_PROMPT.md) |
| Runbooks & Plans | [docs/outcomes/local-beta-runbook.md](docs/outcomes/local-beta-runbook.md), [docs/compute-market-refactor-plan.md](docs/compute-market-refactor-plan.md), [docs/bazaar-hyperai-interface-plan.md](docs/bazaar-hyperai-interface-plan.md), [docs/compute-bazaar-rust-port-subplan.md](docs/compute-bazaar-rust-port-subplan.md) |
| Phase Contract Packets | [Phase 1 (Interface)](docs/compute-bazaar-phase-1-contract-packet.md), [Phase 2 (Data)](docs/compute-bazaar-phase-2-data-packet.md), [Phase 3A (Transform)](docs/compute-bazaar-phase-3-synthetic-transform-packet.md), [Phase 4 (Fleet Read-Only)](docs/compute-bazaar-phase-4-fleet-readonly-packet.md), [Phase 5 (Fleet Sim)](docs/compute-bazaar-phase-5-fleet-simulation-packet.md), [Phase 6 (Eval)](docs/compute-bazaar-phase-6-eval-packet.md), [Phase 7 (Trade)](docs/compute-bazaar-phase-7-trade-packet.md), [Phase 8 (ACP)](docs/compute-bazaar-phase-8-acp-packet.md) |
| Governance & Research | [RESEARCH.md](RESEARCH.md), [AGENTS.md](AGENTS.md), [docs/state-slices.md](docs/state-slices.md), [docs/provenance.md](docs/provenance.md) |

---

## Governance, Claims, and Non-Claims

Work proceeds under named state slices recorded in [AGENTS.md](AGENTS.md) and [docs/state-slices.md](docs/state-slices.md).

- No live market creation, external settlement, provider calls, paid execution, remote fleet actions, or financial operations are enabled.
- Development role headers are not authenticated identity; local Docker verification trusts the host/daemon and is not hostile-code sandbox qualification; cross-host determinism, production HA, backup, IAM, and hosted operation remain untested.
- Offline verification of HyperIntel bundles and Simple Compute Market captures accepts only synthetic or explicitly authorized non-sensitive inputs and never contacts registries/providers or promotes imported listings.

See "What this does not establish" in [RESEARCH.md](RESEARCH.md) for the full boundary specification.

---

## Security, Contributing, and License

- **Security:** Report vulnerabilities per [SECURITY.md](SECURITY.md).
- **Contributing:** Read [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md) before opening a pull request.
- **License:** [Apache-2.0](LICENSE) (`products/simple-compute-market` retains its MIT license; see [NOTICE](NOTICE)).
