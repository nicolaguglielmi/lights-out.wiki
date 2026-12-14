# Releases

> Generated from [`lights-out`](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/lights-out) at v1.1.0. Edit that file in the repository, not this page.

The current release is **1.1.0**: [its release on GitHub](https://github.com/nicolaguglielmi/lights-out/releases/tag/v1.1.0), with the images' digests and how to verify their signatures. [Every release](https://github.com/nicolaguglielmi/lights-out/releases).

## v1.1.0

**lights-out 1.1.0** is 1.0.0 run on other people's code. Eight pinned open-source repositories now go from init to the automatic rollback of a bad commit every week, on GitHub's runners, and the fixes they asked for are in. The release from the wrapper builds what you committed, and a first install on your own repository says what it is doing. The workload contract stays frozen at schema `v1.0` ([ADR 0138](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0138-portfolio-federation-hook-and-contract-v1.md)): a contract written for 1.0.0 still passes.

### Install

```sh
uv tool install lights-out-gates==1.1.0
```

### What is new

- **The release builds what you committed (M98).** `lights-out release` builds, SBOM-attests, signs and pushes the committed HEAD when its tag is absent, and refuses the stable that `up` published as its own canary. The `wrapper-canary` job in `stranger.yml` runs install, init, up, a bad commit, release and the automatic rollback from `workloads/plain` as a repository of its own: 138 s on its first green run, against the owner's 30 minutes ([ADR 0140](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0140-wrapper-canary-from-the-users-repo.md)).
- **Eight real repositories, weekly (M99).** `real-repos.yml` runs eight pinned open-source repositories, each on its own runner, and [the board](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/scoreboard/real-repos.md) says where each one stops. The first board, 2026-12-10, had 1 of 8 at the rollback ([ADR 0142](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0142-real-repository-corpus-and-coverage-scoreboard.md)).
- **What the board found, fixed (M100).** init hands over a draft without a mutation baseline and says so, with a 900 s limit on the default baseline; the toolchain image has python3 and is built from git's files plus the contract, never from the app's `.dockerignore`; Go's scope is the module and JavaScript's comes from package.json's `main`; the port is resolved from `EXPOSE` variables; `ready.sh` needs no token. The second board, run 48779341937: 8 of 8 measured, 5 of 8 at the rollback ([ADR 0143](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0143-real-repository-fixes.md)).
- **A read-only GCP investigation, opt-in (M101).** `./go investigate` runs two pinned [sre-plugin](https://github.com/GoogleCloudPlatform/sre-plugin) skills on the `gemini-cli` harness behind a recording `gcloud` shim under a viewer identity, and core admits a finding into the incident only when its quote is what a recorded command printed. It is proven against a scripted model and a stand-in `gcloud`, not against a real project: [ADR 0141](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0141-sre-plugin-investigation-source.md) stays `proposed`.
- **Engineering skills for the coding roles, off (M102).** The `tdd` skill of [mattpocock/skills](https://github.com/mattpocock/skills) (MIT) is vendored unmodified at `v1.3.2`, hash-pinned and credited, and composed after the dev-worker's and test-reviewer's prompts behind `ROLE_SKILLS`. It is `off` in every profile. On M24's ten tickets with Gemini, off merged 7 of 10 and on 8 of 10 (m24-skills.yml run 49243856204) ([ADR 0144](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0144-vendored-engineering-skills-for-coding-roles.md)).
- **The first day on your own repository.** Read as a newcomer from a clean 1.0.0 install ([ADR 0093](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0093-the-first-run-flawless.md), amended 2026-12-14):
  - `lights-out help` prints the first day's five commands, and `lights-out help --all` the reference.
  - The first run of an image says what it pulls and its download size, once.
  - `lights-out init --apply --commit` is the contract step, and it commits the applied files even when a `.gitignore` covers `.*`.
  - Without a contract, the light tier's line says that init needs podman or docker.
  - `lights-out-gates --version` prints the version, as the wrapper's `lights-out --version` already did.

### Fixes

- The gcloud token goes only to https endpoints in the Pub/Sub, Firestore, Cloud Workflows and Managed Prometheus adapters: a signed-in gcloud sent it to any plain-http URL ([ADR 0128](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0128-managed-l2-l3-cloud-adapters-and-live-conformance.md), amended 2026-12-07).
- semver 3.1.3 in `app/backend` and `workloads/minimal`, for GHSA-3qgw-g8j9-rcg4.
- The wrapper's `up` on podman writes the `localhost:5050` insecure-registry entry, as `./go up` does; without it rootless podman could not push the stable to the plane.
- envoy-canary's TCP probe runs python3 as the probe container's entrypoint, so it works under the wrapper's full image.
- `./go demo-loop`'s sandbox drops the caller's `BASE`, `HEAD`, `JUDGED` and `STAGED`.

### Not done at this release

These are named here and in the ROADMAP rather than measured:

- **OpenAI and Z.ai** for M24: not run, there is no key.
- **The end-to-end on GitHub** ([ADR 0043](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0043-github-code-host-and-attached-release.md) §5) is the owner's run and has not happened.
- **The GCP investigation against a real project** (ADR 0141): there is no lights-out deployment on GCP for it to investigate yet.
- **3 of 8 real repositories** stop before the rollback; the board says where and why.

Everything in 1.0.0 is described in the [1.0.0 notes](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/releases/v1.0.0.md).

## v1.0.0

**lights-out 1.0.0** is 0.9.0 with three live proofs it lacked, a judge that can finish on this repository again, and the decision records brought in line with the code. It adds no command and no flag. The workload contract stays frozen at schema `v1.0` ([ADR 0138](https://github.com/nicolaguglielmi/lights-out/blob/v1.0.0/docs/adr/0138-portfolio-federation-hook-and-contract-v1.md)).

### Install

```sh
uv tool install lights-out-gates==1.0.0
```

### What 1.0.0 proves that 0.9.0 did not

- **Anthropic at L1, live.** The ADK evals of the three roles that have them (ops-triage, product, release: 8 cases in 4 evalsets) ran on `claude-code` with `claude-sonnet-5-5` on GitHub Actions and all passed: `GO: record-evals` (record.yml run 46412534188, 2026-11-30). On 2026-11-25 the same run had stopped on the account's credit.
- **GCP, live.** The cloud conformance ran against a real GCP project through keyless OIDC (cloud-conformance.yml run 45873384128, 2026-11-26): `GO: statestore-conformance — firestore, 8 cases` and `GO: eventbus-conformance — pubsub, 5 cases`, where case 5 (redelivery) did not run because `CONFORMANCE_ACK_DEADLINE` was unset. The project, the identity provider and the deployer come from repository secrets, so a public log does not show them.
- **The self judgement, green again.** `self` judges each push to `main` from the last green first-parent commit ([ADR 0074](https://github.com/nicolaguglielmi/lights-out/blob/v1.0.0/docs/adr/0074-judge-what-was-never-judged.md)). After 13a08de no run had finished inside GitHub's 6 h, because about 30,000 `core/` lines had never been judged. A push can now run on a self-hosted runner, named by the `SELF_RUNNER` variable and never used by a pull request, within 900 minutes. On 32 shards, with 35,891 mutants, the run took 12 h 05 min and was green (self.yml run 46307397592). With the variable unset, nothing changes.

### Fixes

- The tests that copy the repository skip the `test-<hex>` directory another test makes and removes in the running checkout. On 32 processors the copy raced its removal.
- `cloud-conformance.yml` passes `FIRESTORE_DATABASE`, so the live suite keeps to a database of its own.
- Eight ADRs whose features shipped in 0.9.0 (0113, 0114, 0115, 0117, 0118, 0123, 0124, 0127) are `accepted`, which [ADR 0139](https://github.com/nicolaguglielmi/lights-out/blob/v1.0.0/docs/adr/0139-v1-0-0-contract-and-adr-lifecycle-reconciliation.md) had left open.

### Not done at this release

These are named here and in the ROADMAP rather than measured:

- **OpenAI and Z.ai:** not run, there is no key. `openai` stays `not_run` in `docs/scoreboard/m24-tenacity.json`, and no provider score is synthetic.
- **The end-to-end on GitHub** ([ADR 0043](https://github.com/nicolaguglielmi/lights-out/blob/v1.0.0/docs/adr/0043-github-code-host-and-attached-release.md) §5) is the owner's run and has not happened. The nightly `nightly-github` proves the eight verbs of `adapters/github/` on a throwaway repository, not the full tower.
- **Live Terraform `apply`** on an owner-provisioned GCP project ([ADR 0027](https://github.com/nicolaguglielmi/lights-out/blob/v1.0.0/docs/adr/0027-l2-on-gcp-terraform-and-cloud-deploy.md)) is still not executed.
- [ADR 0050](https://github.com/nicolaguglielmi/lights-out/blob/v1.0.0/docs/adr/0050-antigravity-cli-harness.md) (`antigravity-cli`) stays `experimental`.

Everything from `M65` to `M97` is described in the [0.9.0 notes](https://github.com/nicolaguglielmi/lights-out/blob/v1.0.0/docs/releases/v0.9.0.md).

## v0.9.0

**lights-out 0.9.0** adds `M65`–`M97`: verification from the proxy, one install, init drafting the plane half, more stacks, the unified CLI, the ADR lifecycle, signed provenance, epics and spec split, the self-healing loop, the modular console with OIDC roles, managed GCP adapters, the jury across providers, a conformance suite for every port, the reviewer's catch rate and a read-only portfolio. The `.lights-out/` contract is frozen at schema `v1.0` (ADR 0138). What has not been run live is listed at the end.

### Install

One install, no clone needed to gate a repository:

```sh
uv tool install lights-out-gates==0.9.0
```

Quick start on an existing repository:

```sh
lights-out start
lights-out init --apply
lights-out verify
```

### `M65`–`M90`

- **One install via `lights-out-gates`** ([ADR 0099](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0099-one-install-via-lights-out-gates.md)). `uv tool install lights-out-gates` now ships both the POSIX `lights-out` container wrapper (with `--version`) and the containerless stdlib `lights-out-gates` (`--light`) CLI in one distribution, verified inside the built wheel and on `stranger`.
- **Unified power-user CLI, zero-copy `init --apply`, and terminal cockpit (`M72`–`M74`)** ([ADR 0112](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0112-unified-cli-grammar-json-and-completions.md), [ADR 0113](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0113-zero-copy-init-apply-and-incremental-baseline.md), [ADR 0114](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0114-interactive-terminal-cockpit-tui.md)).
  - `lights-out <domain> <verb>` (`repo`, `ticket`, `release`, `ops`, `config`, `completion`) brings wrapper parity with `./go`, POSIX flags, `--json`/`--jsonl` envelopes, exit codes `0`–`4`, and `bash`/`zsh`/`fish` completions while preserving flat commands and the one-line gate contract.
  - `./go init --apply` drafts and optionally commits `.lights-out/` zero-copy into attached repositories (`--branch`, `--commit`, `--force`), paired with `--baseline-mode incremental` for large legacy codebases.
  - `./go top` (`lights-out top`) adds a zero-dependency `curses` TUI with five live views, `ETag` polling, and `--once`/`--json` non-TTY modes.
- **Full governance and traceability (`M75`–`M77`)** ([ADR 0115](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0115-autonomous-adr-lifecycle-and-policy.md), [ADR 0116](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0116-tracker-conformance-and-external-adapters.md), [ADR 0117](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0117-signed-agent-provenance-attestations.md)).
  - Autonomous ADR lifecycle checks (`./go adr-check`, `RISK_REQUIRE_ADR=off` opt-in policy) and role guidance for structural diffs.
  - Six-case `Tracker` port conformance (`./go tracker-conformance`), bidirectional `sync.sh`, and `github-issues` / `linear` adapters alongside `outside/<name>` tracker admission.
  - `cosign`-signed in-toto `Statement/v1` provenance attestations (`./go provenance`) binding commit/image digests, ticket specs, ADR SHA-256 digests, spend, gate verdicts, and `go-for-launch`, linked additively in release evidence packs.
- **Greenfield genesis, Epic DAGs, autonomous spec-split, and parallel fleet (`M78`–`M80`)** ([ADR 0118](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0118-greenfield-app-builder-genesis.md), [ADR 0119](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0119-epics-dag-and-multi-service-monorepos.md), [ADR 0120](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0120-auto-spec-split-parallel-fleet-and-m24-harness.md)).
  - `./go genesis` scaffolds an empty repository and brief into ADR `0001`, stack starter code, baseline tests, `Containerfile`, `.lights-out/` contract, and initial backlog.
  - `./go epics` manages `depends_on` ticket DAG waves with automatic downstream unblocking on `main-green` and coordinated `--workspace` monorepo manifests.
  - `./go spec-split` (`INTAKE_NETWORK_SPLIT=on`, `NETWORK_AUTO_SPLIT=on`) proposes disjoint `impl`/`tests` network perimeters; `./go watch --workers 1..8` dispatches disjoint tickets concurrently while `ReleaseTrainLock` serializes `merge`/`mainline`/`release`; `./go m24-check` evaluates multi-provider benchmarks deterministically while keeping unexecuted `openai` and `zai` runs honestly marked `not_run`.
- **Closed self-healing, enterprise observability, and migration safety (`M81`–`M83`, `M38`)** ([ADR 0121](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0121-closed-deterministic-self-healing-loop.md), [ADR 0122](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0122-enterprise-observability-probes-and-charts-port.md), [ADR 0123](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0123-database-expand-contract-migration-gate.md)).
  - Bounded redacted rollback log/exemplar capture, automatic post-mortem ticket perimeters, policy-gated triage mitigation (`AUTO_MITIGATE_ON_TRIAGE=off`), and the closed M38 demo-loop (`./go` `demo-loop`, [ADR 0132](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0132-closed-self-healing-demo-loop.md)) running the full L0 self-healing cycle (`alert -> rollback -> postmortem -> ticket -> gates -> canary -> 100% + provenance + frozen console`) in one cold zero-key command.
  - Continuous stage `smoke.sh` probing, saturation/restart/burn-rate SLO checks, W3C `trace:` anchors, and the five-case `Charts` conformance suite (`./go charts-conformance`) with `grafana` and `cloud-monitoring` adapters.
  - `./go migration-safety` checks changed SQL, Python, and Ruby migrations for rollback-unsafe DDL (`DROP`, `TRUNCATE`, `RENAME`, un-defaulted `NOT NULL`) unless anchored to an expand commit.
- **Modular SSE workstation console and adaptive Guided vs. Cockpit UX (`M84`–`M86`)** ([ADR 0124](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0124-modular-console-build-and-sse-streaming.md), [ADR 0125](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0125-control-plane-web-workstation.md), [ADR 0126](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0126-adaptive-persona-ux-and-impeccable-polish.md)).
  - Nine modular `console/src/` sources bundle deterministically via `./go console-build` into zero-CDN `console/index.html`, paired with authenticated `GET /v1/events` SSE streaming in live mode and zero SSE in snapshots.
  - `Cmd+K` command palette, authenticated control actions (`init`, `assign`, `resume`, `rollback`, `freeze`), Epic DAG and ADR viewers, PR diff/mutant panel, canary charts, and `Guided` (junior) vs. `Cockpit` (senior) adaptive persona modes verified across light/dark WCAG AA themes and desktop/mobile viewports.
- **Cryptographic OIDC/RBAC, managed L2/L3 cloud adapters, and polyglot enterprise stacks (`M87`–`M89`)** ([ADR 0127](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0127-cryptographic-oidc-jwt-and-console-rbac.md), [ADR 0128](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0128-managed-l2-l3-cloud-adapters-and-live-conformance.md), [ADR 0129](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0129-polyglot-enterprise-stacks-and-hygiene.md)).
  - Pure-stdlib RS256/ES256/HS256 + JWKS JWT verification and four-tier RBAC (`viewer`, `developer`, `operator`, `launcher`) with redacted audit logging in `console/serve.py`.
  - Managed L2/L3 GCP adapters (`pubsub`, `firestore`, `artifact-registry`, `managed-prometheus`, `cloud-deploy`, `cloud-workflows`) with stdin-only Bearer auth and fork-safe keyless OIDC nightly conformance (`.github/workflows/cloud-conformance.yml`), verified locally against HTTP/CLI mocks.
  - Five new stack runners (`dotnet`, `kotlin`, `swift`, `php`, `ruby`), 36-shape `./go corpus`, `outside/<name>` `EventBus` conformance, and retired `ci/` shell debt.
- **Cross-Provider Jury, external `AgentHarness`, and zero `core/` shell debt (`M37`, `M90`)** ([ADR 0130](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0130-cross-provider-jury-and-outside-harness.md), [ADR 0131](https://github.com/nicolaguglielmi/lights-out/blob/v0.9.0/docs/adr/0131-retire-core-shell-boundary-debt.md)):
  - Cross-Provider Jury (`auto` mode by default) deterministically routes `medium`/`high` risk PR reviews to an alternate configured vendor when two or more provider keys are available, recording jury metadata in provenance receipts.
  - External `outside/<name>` `AgentHarness` admission joins the conformance-gated outside adapter lifecycle alongside `fixtures/outside-adapters/` and external orchestrator recipes.
  - All ten remaining `core/` shell-boundary debt scripts migrated to stdlib Python modules, retiring `core/` shell debt in `ci/shell-boundary.sh` to zero while preserving every script entrypoint and gate contract.
- **Live L1 & Map Pre-Release Measurements**:
  - `core/map_brief_eval.py` and `core/live_preflight.py` provide non-destructive, secret-safe footprint measurement (`MAP_BRIEF=off` vs `MAP_BRIEF=on`) and provider/CLI/cloud readiness matrices; see `docs/plans/live-validation-2026-11-25.md` for exact measured L1 and map numbers.

### `M91`–`M94`: port parity, CodeHost attestations, threshold governance and the `ci/` ratchet

- **11 of 11 ports have a conformance suite (`M91`, [ADR 0133](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0133-unleash-antigravity-sdk-and-full-port-conformance.md)):**
  - Added the missing `Metrics` (`gates/metrics-conformance.sh`, `core/gates/metrics.py`) and `Orchestrator` (`gates/orchestrator-conformance.sh`, `core/gates/orchestrator.py`) suites with `outside/*` fixtures (`fixtures/outside-adapters/file-metrics/`, `fixtures/outside-adapters/file-orchestrator/`), closing every gap across all `11/11` platform ports (`NO_SUITE = ()`).
  - Shipped the [`adapters/unleash/`](https://github.com/nicolaguglielmi/lights-out/tree/v1.1.0/adapters/unleash) `Flags` adapter (6/6 `gates/flags-conformance.sh` against local HTTP mock) and the [`adapters/antigravity-sdk/`](https://github.com/nicolaguglielmi/lights-out/tree/v1.1.0/adapters/antigravity-sdk) non-container Python `AgentHarness` adapter integrating `PreToolCall` guard hooks (`adapters/gemini-cli/hooks/guard.sh`) and ADR 0087 stop/spend emission.
- **CodeHost merge attestations (`M36` / `M92`, [ADR 0134](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0134-codehost-merge-attestations.md)):**
  - Added `attest.sh` across [`adapters/github/`](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/adapters/github/attest.sh) (GitHub Attestations API with stdin-only Bearer auth), [`adapters/gitlab/`](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/adapters/gitlab/attest.sh) (signed digest comment receipt), and [`adapters/gitea/`](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/adapters/gitea/attest.sh) (honest local sidecar receipt noting no remote attestation API exists).
  - Wired `attach` / `--attach` / `--attach-required` into `core/provenance.py` (`core/provenance.sh`), emitting additive `.attestation-receipt.json` files without mutating signed `.intoto.json` statements.
- **Threshold governance and the complete worker ledger (`M17` / `M93`, [ADR 0135](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0135-m17-thresholds-and-complete-worker-ledger.md)):**
  - Added `core/thresholds.py` and `core/thresholds.sh` (`./go thresholds`, `make thresholds`, `lights-out thresholds`) governing `43` policy and role keys with provenance comments, override precedence (`workload.env`, `policy.env`, `.crew/start-plan.env`, env), and optional `git log` history.
  - Propagated partial member spend and failure/budget-stop records in `adapters/network/run.sh` + `core/spend.py`, logged release-role spend and `brief_run` into `.crew/releases.jsonl` from `core/promote_cmd.py`, added TUI View `6` (`Thresholds & Provenance`), and upgraded Console `#thresholds` and ticket provenance/jury badges.
- **The `ci/` shell-boundary ratchet, active (`M94`, [ADR 0136](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0136-activate-ci-shell-boundary-ratchet.md)):**
  - Migrated `10` CI checks plus `ci/shell-boundary.sh` into [`ci/checks/`](https://github.com/nicolaguglielmi/lights-out/tree/v1.1.0/ci/checks) (`716` -> `47` non-blank, non-comment shell wrapper code lines across those `11` scripts) and activated the `ci/` `LIMIT = 30` line-count ratchet in `ci/checks/shell_boundary.py` while keeping `core/` and `gates/` at `0` shell debt.

### `M95`–`M97`: the reviewer's catch rate, the portfolio hook and the ADR reconciliation

- **A labeled-diff reviewer and its catch rate (`M95`, [ADR 0137](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0137-labeled-diff-reviewer-and-catch-rate-eval.md)):**
  - Introduces a self-contained `12`-case labeled diff evaluation suite (`6` defective cases spanning test weakening, silent exception swallow, perimeter escape, off-by-one boundary defects, missing boundary regression tests, and destructive rollback-unsafe SQL migrations, plus `6` valid clean diffs) with replay (`L0`) and live Gemini (`L1`) evaluation plus `MAP_BRIEF` impact measurement (`./go reviewer-eval`, `lights-out ops reviewer-eval`).
  - Live Gemini (`L1`) results recorded in [`docs/scoreboard/reviewer-catch-rate.json`](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/scoreboard/reviewer-catch-rate.json) and [live-validation-0.9.0.md](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/plans/live-validation-0.9.0.md): deterministic gates alone caught `2/6` defects with `0/6` false positives (precision `1.0000`, recall `0.3333`, F1 `0.5000`); the `gemini-3.8-flash` reviewer alone caught `5/6` with `0/6` false positives (precision `1.0000`, recall `0.8333`, F1 `0.9091`; `69,675` tokens, `$0.189212` list USD); combined, `6/6` caught with `0/6` false positives (precision, recall and F1 `1.0000`). The replay (`L0`) run in CI reproduces the combined line: `GO: reviewer-eval — 6/6 defects caught, 0/6 false positives (replay)`.
  - `MAP_BRIEF` comparison (`architect`, `6` repository cases): `off` resolved `6/6` with `48,069 B` of prompt and `35,449` tokens (`$0.069229` list USD); `on` resolved `6/6` with `65,618 B` (`+17,549 B`) and `43,095` tokens (`+7,646`; `$0.079490` list USD), `4.895 s` faster wall-clock. On this suite the brief adds cost without changing the outcome.
- **A read-only multi-repository portfolio and the contract frozen at `v1.0` (`M96`, [ADR 0138](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0138-portfolio-federation-hook-and-contract-v1.md)):**
  - Introduces a strictly read-only multi-repository portfolio aggregator reporting per-repo and fleet health (`open_tickets`, `held_canaries`, `your_turn_count`, `mainline_red`, `spend_day_usd`, `spend_total_usd`, and measured DORA telemetry) without touching any target repo.
  - Freezes the `.lights-out/workload.env` schema as contract `v1.0` with planted-failure CI verification.
- **ADR reconciliation ([ADR 0139](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0139-v1-0-0-contract-and-adr-lifecycle-reconciliation.md)):**
  - Audited all `108` ADRs in `ADR 0001`–`0111`: reconciled `55` previously `proposed` ADRs to `accepted`, normalized `- Status: accepted` header syntax on `ADR 0098` and `ADR 0101` for `core/map.py` and `package/wiki.py`, marked [`ADR 0028`](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0028-workbench-cloud-image-split.md) superseded by [`ADR 0057`](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0057-the-stepped-way-in.md), marked [`ADR 0031`](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0031-worker-brief-report-and-durable-tower-documents.md) partially superseded, marked [`ADR 0050`](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0050-antigravity-cli-harness.md) `experimental` (unredistributed binary and open §7 workspace-hook gap), and recorded explicit status notes on [`ADR 0027`](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0027-l2-on-gcp-terraform-and-cloud-deploy.md) (adapters shipped in `ADR 0128`; live GCP apply unexecuted) and [`ADR 0036`](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0036-the-dev-worker-step-as-a-network.md).

### Verification and what is not done

- **Baseline after `M94` (`d4f47f9`):** `57/57` `make ci` checks (`GO: ci`), `2,791/2,791` unit tests (`sh ci/core-tests.sh`), `0` `core/`/`gates/` shell debt (`sh ci/shell-boundary.sh`), `36/36` corpus onboarding shapes, `0` leaks across git history via `gitleaks`.
- **At the release commit:** measured in Podman (`localhost/lights-out-workbench:4150781479`) on clean clones of the integration branch: `58/58` `make ci` checks (`GO: ci`, `1,214 s`), `2,812/2,812` unit tests (`sh ci/core-tests.sh`: `2,459` core + `25` `stacks/python` UI + `328` CI), `GO: demo-loop — closed loop (alert -> rollback -> postmortem -> ticket -> gates -> canary -> 100%) in 10s (budget 300s)`, `GO: reviewer-eval — 6/6 defects caught, 0/6 false positives (replay)`, `GO: portfolio — 1 repos, 0 held, 0 your-turn`, `GO: contract-v1 — v1.0 frozen, 9/9 contracts valid`, `28/28` ADRs `0112`–`0139` valid under `core/adr_gov.py`, `uv build --wheel` producing `lights_out_gates-1.0.0-py3-none-any.whl`, and `gitleaks` reporting no leaks across the full history.
- **Not run at this release:**
  - Live cloud `apply` against an owner-provisioned GCP project (`ADR 0027`) remains unexecuted at release time; all six managed GCP L2/L3 adapters (`ADR 0128`) are verified locally against HTTP/CLI conformance mocks and accompanied by a fork-safe keyless OIDC nightly workflow.
  - Paid commercial LLM runs (`anthropic` credit-blocked; `openai` and `zai` unrun) remain honestly marked `not_run` in `docs/scoreboard/m24-tenacity.json` — zero synthetic provider scores exist.
  - [`ADR 0050`](https://github.com/nicolaguglielmi/lights-out/blob/v1.1.0/docs/adr/0050-antigravity-cli-harness.md) (`antigravity-cli`) remains `experimental` until an L1 replay recording and §7 workspace-hook containment close.

## v0.8.1

**lights-out 0.8.1** adds a start with nothing installed and two plain git hooks, and fixes three things that cost hours or a false NO-GO. It adds no command and no flag.

- **From zero to hero, with nothing installed** ([ADR 0097](https://github.com/nicolaguglielmi/lights-out/blob/v0.8.1/docs/adr/0097-from-zero-to-hero-and-a-start-with-nothing-installed.md)).
  - The tutorial opens with seven levels, each ending on a real `GO`.
  - An Open in Codespaces button in the README starts a dev container that runs `./go demo`. Proven on Actions: 668 s to the rollback.
  - The site's first screen is the frozen console of a real run.
- **Plain git hooks** ([the guide](https://github.com/nicolaguglielmi/lights-out/blob/v0.8.1/docs/use-on-your-repo.md#plain-git-hooks)). With git alone, a `pre-commit` runs the light tier on what the commit stages, `commit -a` included, and a `pre-push` runs the full gates on each branch the push sends. Verified on a Mac; `core/tests/test_git_hooks.py` runs both from the guide's text on every `./go ci`.
- **The gates image waits for a `.git` file a podman machine shows late.** On macOS, for 4 to 5 s after a commit or a `git switch`, the container did not see `.git/HEAD` or the branch's ref, and `lights-out gates` answered `NO-GO: gates — the current directory is not a git repository with a commit`. The image now waits for HEAD, up to 15 s, with one line on stderr.
- **The mutation runner stops with one line** ([ADR 0076, amendment](https://github.com/nicolaguglielmi/lights-out/blob/v0.8.1/docs/adr/0076-a-mutant-runs-the-tests-that-reach-it.md)). A Python suite that passes without the coverage hook and fails with it used to turn test selection off quietly, so every mutant ran the whole suite. That cost hours twice. The runner now stops before any mutant and says why. `MUTATION_SELECT=off` is still the explicit way to run the whole suite.
- **DAST scans the stable again when its report lost whole paths** ([ADR 0072, amendment 2026-11-17](https://github.com/nicolaguglielmi/lights-out/blob/v0.8.1/docs/adr/0072-security-scanning-sast-sca-dast-sbom.md)). If every new canary alert is on a path the stable's report has nothing for, the stable is scanned once more, and the canary is judged against both reports. This flake was measured once in 203 jobs.
- **Fixes and proofs:**
  - `stranger` runs `./go try` after the demo, on a copy of `workloads/minimal-js` with no contract, and the tutorial's level 2 quotes that run;
  - the site's frozen console follows main again: it comes from the ci run that judged main's commit, on any branch ([ADR 0089, amendment](https://github.com/nicolaguglielmi/lights-out/blob/v0.8.1/docs/adr/0089-a-read-only-console-snapshot.md));
  - the README and the guide state what M24 proved on tenacity, and the tutorial says the intake's confirm needs the plane.

## v0.8.0

**lights-out 0.8.0** makes the first run hassle-free, adds GLM as a fourth provider, screens requests before any agent reads them, and lets lights-out sit on your delivery instead of its own.

- **The first run, flawless** ([ADR 0093](https://github.com/nicolaguglielmi/lights-out/blob/v0.8.0/docs/adr/0093-the-first-run-flawless.md)).
  - A preflight starts a stopped podman machine and moves busy ports by itself. A busy 3000 or 8080 no longer breaks the demo.
  - `./go demo` shows seven numbered steps with estimates instead of about 3,000 lines.
  - The demo ends on the run's console, opened on the canary that rolled back.
  - On a clean runner it takes 370–480 s, against 700–805 s before.
  - `./go try <repo>` tries the gates on your own repository in one command.
- **GLM by Z.ai, and a budget per provider** ([ADR 0092](https://github.com/nicolaguglielmi/lights-out/blob/v0.8.0/docs/adr/0092-glm-by-zai-and-a-budget-per-provider.md)). `MODEL_PROVIDER=zai` runs GLM-5.3 through Claude Code on Z.ai's Anthropic-compatible endpoint, and through LiteLLM for the ADK roles. `TOKEN_BUDGET` can differ per provider. Cached input is priced at the vendor's cached rate, so M24's ten Gemini runs cost $3.55 in the ledger, not $20.85.
- **Closed decisions** ([ADR 0091](https://github.com/nicolaguglielmi/lights-out/blob/v0.8.0/docs/adr/0091-closed-decisions-the-perimeter-and-the-injection-screen.md)). A `Decide` port with two adapters: the Gemini Decisions API, or the profile's own model through structured output, so it works with any provider. It drives two things:
  - every request and ticket is screened for instructions aimed at an AI agent before any agent reads it (12 of 12 labelled injections stopped, 12 of 12 benign passed);
  - the intake can ask, file by file, which ones a ticket touches.
  Replayed at L0.
- **Your CI/CD instead of ours** ([ADR 0095](https://github.com/nicolaguglielmi/lights-out/blob/v0.8.0/docs/adr/0095-flagger-under-the-launchpads-gates-and-two-more-ci-surfaces.md)).
  - `DELIVERY=flagger` keeps Flagger's own analysis and automatic rollback, while 100% still waits for a person. Proven on k3s.
  - GitLab CI joins Jenkins as a surface, proven with a real runner.
  - The CircleCI recipe is validated and its step run; it has not run on CircleCI itself.
- **More of the harness in Python** ([ADR 0094](https://github.com/nicolaguglielmi/lights-out/blob/v0.8.0/docs/adr/0094-ci-under-the-shell-boundary-later.md)). The harness conformance suites and the toolchain check moved to Python with unit tests, and left the shell debt list. `ci/`'s debt is measured, and it joins the ratchet next.
- **Fixes:**
  - antigravity-cli now counts Gemini's cached tokens;
  - the jenkins job runs the commit's own gates image;
  - a test that broke the mutation runner's coverage hook is fixed.

## v0.7.0

**lights-out 0.7.0** turns a client's raw request into tickets, shows each ticket's whole path at a glance, and publishes what the agents did on a real codebase, numbers and stops included.

- **The intake interview** ([ADR 0090](https://github.com/nicolaguglielmi/lights-out/blob/v0.7.0/docs/adr/0090-the-intake-interview.md)). `./go intake` takes a request in free text. The product role asks one question at a time, at most five, then proposes tickets with Given/When/Then criteria, a feature and a priority. The architect proposes each perimeter from the workload's files. A person confirms, edits or drops each ticket, and the spec gate judges the confirmed ones, unchanged. Every ADK role now has a turn cap, `ADK_MAX_TURNS`, and a capped run is in the spend ledger.
- **The flow strip** ([ADR 0085](https://github.com/nicolaguglielmi/lights-out/blob/v0.7.0/docs/adr/0085-the-flow-strip.md)). Every card carries its ticket's path in one row: the request, the perimeter, the eight gates in the order the tower runs them, the PR, the canary, the human gate and 100%. Each node shows its verdict, its time and its reason.
- **The role matrix** ([ADR 0086](https://github.com/nicolaguglielmi/lights-out/blob/v0.7.0/docs/adr/0086-the-role-matrix.md)). The six roles side by side: provider, harness, thinking and tokens against the budget.
- **The burn and the run in flight** ([ADR 0087](https://github.com/nicolaguglielmi/lights-out/blob/v0.7.0/docs/adr/0087-burn-projection-and-the-run-in-flight.md)). `./go spend` and the console show the spend per hour, the day's projection against its limit, and the attempt in flight against `TOKEN_BUDGET`, with a warning from 80%. A run stopped by its budget is in the ledger. Gemini's thinking tokens are priced as output.
- **The provider scoreboard** ([ADR 0088](https://github.com/nicolaguglielmi/lights-out/blob/v0.7.0/docs/adr/0088-the-provider-scoreboard.md)). `./go scoreboard` puts the providers side by side from sourced results. It is seeded with M24's ten tenacity tickets: 10 of 10 merged on Anthropic, 7 of 10 on Gemini with three `TOKEN_BUDGET` stops, and OpenAI not run. It is published on the site, and it is not a benchmark.
- **A read-only console snapshot** ([ADR 0089](https://github.com/nicolaguglielmi/lights-out/blob/v0.7.0/docs/adr/0089-a-read-only-console-snapshot.md)). `./go evidence` freezes the console of a real run into one signed, self-contained page. The site links the latest one.
- **Adapters outside the repository** ([ADR 0058](https://github.com/nicolaguglielmi/lights-out/blob/v0.7.0/docs/adr/0058-outside-adapters-and-other-cis-as-surfaces.md)), admitted by the exact hash of their tree and a conformance GO. GitLab can be the code host (`./go gitlab-conformance`), and Jenkins is a surface that shows the gates' line and never judges (`./go demo-jenkins`).
- **The gates' logic in Python** ([ADR 0084](https://github.com/nicolaguglielmi/lights-out/blob/v0.7.0/docs/adr/0084-gates-under-the-shell-boundary.md)). Ten gates moved to `core/gates/`, with unit tests. Shell in `gates/` went from 4,074 to 2,489 lines.
- **Fixes:**
  - The Python scorer fails the run when cosmic-ray cannot start the test command, instead of a GO by absence.
  - gemini-cli's token budget counts each model call once.
  - OpenTelemetry is at 1.45.2, past GHSA-mf5v-w3w3-f6cg, and google-adk is at 2.14.0.
  - The site and the board meet WCAG AA in both themes.
  - The logbook is at 1.7, additions only.

## v0.6.0

**lights-out 0.6.0** shows why a gate said no, puts the one human decision on the card, and measures what delivery costs and how fast it goes.

- **The why of a NO-GO, one click away** ([ADR 0078](https://github.com/nicolaguglielmi/lights-out/blob/v0.6.0/docs/adr/0078-the-why-of-a-no-go-one-click-away.md)). Every rejected attempt carries its gate, its line, its details and, for `sast`, the new findings. A click or Enter on a red gate opens one panel with the attempt, the attempts left and the next move. The details stay withheld until that attempt's `secrets` gate said GO.
- **The human gate on the card** ([ADR 0079](https://github.com/nicolaguglielmi/lights-out/blob/v0.6.0/docs/adr/0079-the-human-gate-on-the-card.md)). The held release's card is the one card that drags, onto "Promote to 100%" or "Rollback". The drop opens the same confirmation panel as the launch screen; nothing moves without it, a NO-GO needs a reason, and the record keeps the reason and the brief that was answered.
- **The live canary** ([ADR 0080](https://github.com/nicolaguglielmi/lights-out/blob/v0.6.0/docs/adr/0080-the-live-canary.md)). Each stage records when it started, when it was judged and its numbers; the console shows the stage in course and, on a rollback, its reason.
- **An evidence pack per release** ([ADR 0081](https://github.com/nicolaguglielmi/lights-out/blob/v0.6.0/docs/adr/0081-the-evidence-pack-per-release.md)). `./go evidence VERSION=<v>` writes one signed file with the release, its stages, the image and SBOM digests, the DAST line, the human answer and the PR's gates, each value with its source and every gap named.
- **The delivery measures** ([ADR 0082](https://github.com/nicolaguglielmi/lights-out/blob/v0.6.0/docs/adr/0082-delivery-measures-from-the-logbook.md)). `./go dora` gives DORA's four keys over a window, from the logbook; a measure the record cannot give is printed as not measured, with its reason.
- **Cost and time per ticket, with a budget** ([ADR 0083](https://github.com/nicolaguglielmi/lights-out/blob/v0.6.0/docs/adr/0083-cost-and-time-per-ticket-with-a-budget.md)). `./go spend` prices each run from a dated table in `profiles/prices.json`. `SPEND_BUDGET_TICKET_USD` and `SPEND_BUDGET_DAY_USD` stop the next attempt and send the ticket to needs-human with the budget's line on its card. Off by default.
- **The console's Overview** shows the delivery measures and the spend in the words of `./go dora` and `./go spend`. The logbook is at 1.5.

## v0.5.0

**lights-out 0.5.0** adds security scanning to the gates and to the release, and is the first release cut by its own tag.

- **SAST judges the diff** ([ADR 0072](https://github.com/nicolaguglielmi/lights-out/blob/v0.5.0/docs/adr/0072-security-scanning-sast-sca-dast-sbom.md) §1). A finding the base already had is listed, never blocking; a finding the change adds is a NO-GO. A repository with an old `assert` or a jitter `random` no longer waits for a human to add `# nosec`. `SAST_CMD` now prints `items`; a runner that does not keeps the whole-tree verdict until `lights-out init` refreshes it.
- **An SPDX 2.3 SBOM per released image** (§2), made by the pinned osv-scanner and attested with cosign beside the signature: `cosign verify-attestation --type spdxjson`.
- **Passive DAST at staging** (§3, §4): ZAP's baseline scan on the stable and on the canary before any traffic, NO-GO only for an alert the canary raises and the stable does not. Off by default (`DAST=off`): its cold pull would take the first `./go demo` past 15 minutes. `./go demo-dast` shows both verdicts.
- **The tag releases itself** ([ADR 0075](https://github.com/nicolaguglielmi/lights-out/blob/v0.5.0/docs/adr/0075-the-tag-releases-itself.md)): the wheel to PyPI by trusted publishing, the two Action repositories synced, the drafts written, and the wiki rendered from the repository at the tag ([ADR 0077](https://github.com/nicolaguglielmi/lights-out/blob/v0.5.0/docs/adr/0077-the-wiki-is-rendered-at-the-tag.md)).
- **Faster mutation testing in `self`**: a mutant runs only the tests that reach it ([ADR 0076](https://github.com/nicolaguglielmi/lights-out/blob/v0.5.0/docs/adr/0076-a-mutant-runs-the-tests-that-reach-it.md)).
