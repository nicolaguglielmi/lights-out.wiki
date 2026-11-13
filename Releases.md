# Releases

> Generated from [`lights-out`](https://github.com/nicolaguglielmi/lights-out/blob/v0.6.0/lights-out) at v0.6.0. Edit that file in the repository, not this page.

The current release is **0.6.0**: [its release on GitHub](https://github.com/nicolaguglielmi/lights-out/releases/tag/v0.6.0), with the images' digests and how to verify their signatures. [Every release](https://github.com/nicolaguglielmi/lights-out/releases).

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
