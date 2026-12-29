# Verified remote checkpoint — 2026-12-29

This is a metadata/documentation checkpoint, not a new code-validation or release claim.

## Default branch and current CI

- Default branch: `main`.
- Current main SHA observed through the GitHub branch API: `af3af9d2cc6257e0ff9f1c5236a661c7616b1633`, authored/committed 2026-12-26 11:17:52 UTC. GitHub reports the commit signature as verified.
- Python CI: run [51940058620](https://github.com/splucasaugusto666/OpenActionProof/actions/runs/51940058620), 3/3 jobs successful (Python 3.10, 3.12, 3.13).
- Research preview packaging: run [51940058579](https://github.com/splucasaugusto666/OpenActionProof/actions/runs/51940058579), 5/5 jobs successful (public evidence, controlled Inspect AI integration, installed wheel on Ubuntu, Windows and macOS).
- The above workflows validate this exact main SHA only. They do not validate PR #23's divergent combined tree or close v1.0.0 release gates.

## Open pull request and integration blocker

- PR [#23](https://github.com/splucasaugusto666/OpenActionProof/pull/23), "Add economic trust ledger and budgeted host gateway", remains open and unmerged.
- Head SHA: `17853f0c039ea58d715ea5ea1daa6c252db800da`.
- Compare against current main: 9 commits ahead / 8 behind; merge base `e87487acaae6d14973b946d4e34451c4bfac966e`; status `diverged`.
- The diff still modifies `ROADMAP.md` as well as adding the economic ledger, gateway, docs and tests. The roadmap change needs semantic reconciliation against main; a mechanical ref update could drop one side.
- The earlier PR checks (Python CI 3/3 and packaging 5/5) are tied to the old head and do not validate the combined tree. No merge or branch rewrite was performed.
- The current GitHub integration available in this run does not provide a safe semantic rebase/conflict-resolution operation. Do not force-update the shared branch. Required next step is to reconcile the branch while preserving both roadmap histories, then obtain fresh complete CI on the resulting head.
- Scope limits remain explicit: local SQLite reservations and trusted synchronous callbacks are not payment execution, custody, an actor sandbox, authenticated cost-observer transport, an external billing cap, or a production security boundary. Unknown outcomes must remain held for reconciliation.

## Open research issues

- [#1 — Mock HTTP conformance suite](https://github.com/splucasaugusto666/OpenActionProof/issues/1)
- [#2 — Preregistered adversarial benchmark and baselines](https://github.com/splucasaugusto666/OpenActionProof/issues/2)
- [#3 — Independent observer contract and durable replay protection](https://github.com/splucasaugusto666/OpenActionProof/issues/3)

These remain open research items; their existence is not evidence of completion.

## Release inventory

- The release API currently returns only [v0.9.0rc2](https://github.com/splucasaugusto666/OpenActionProof/releases/tag/v0.9.0rc2), with `draft=false` and `prerelease=true`.
- Assets observed: `open_action_proof-0.9.0rc2-py3-none-any.whl` (38,452 bytes; SHA-256 `647ab5b6cbddccfdb7fecfcdaed3f4fd42407515335be5044e52f4ae9a164a0b`) and `SHA256SUMS.txt` (110 bytes; SHA-256 `b41545dec3ebb468b1daeb44809ab6891bf55126e37b915810e8ce7dd3815fcb`). GitHub reports one download for each asset; this does not identify distinct users.
- No official stable `v1.0.0` release or corresponding assets were observed.
- Preserve the prerelease and its assets; do not overwrite or relabel it.

## Execution limits and next actions

- This run used GitHub metadata and file APIs. No local checkout/runtime was available for executing the repository's test suite; no local test result or changed-source hash verification is claimed.
- Keep the v1.0.0 gates unchanged: genuinely independent held-out evaluation and broader comparable baselines; substantive security/threat review and stronger observer isolation/key custody; reproducible integration/install/protocol documentation; exact release-commit provenance, package validation, full required CI, changelog, and a public stable release with real assets.
- Preserve negative benchmark findings and denominators. Do not infer observer independence from HMAC or signatures alone, and do not claim external scientific validation or category leadership from the narrow 12-case tie.
- Next engineering priority: safely reconcile PR #23 only if its experimental economic scope remains justified; otherwise keep it isolated and focus the stable-release path on independent evaluation, security review, and release provenance.
