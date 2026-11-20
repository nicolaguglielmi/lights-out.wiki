# Releases

> Generated from [`lights-out`](https://github.com/nicolaguglielmi/lights-out/blob/v0.8.1/lights-out) at v0.8.1. Edit that file in the repository, not this page.

The current release is **0.8.1**: [its release on GitHub](https://github.com/nicolaguglielmi/lights-out/releases/tag/v0.8.1), with the images' digests and how to verify their signatures. [Every release](https://github.com/nicolaguglielmi/lights-out/releases).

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
