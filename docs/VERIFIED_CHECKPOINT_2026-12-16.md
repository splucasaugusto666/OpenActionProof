# Verified engineering checkpoint — 2026-12-16

This checkpoint records remote facts observed through the GitHub API on 2026-12-16. It is not a release certification.

## Repository baseline

- Default branch: `main`; latest observed commit: `fd6735c874794f7d72c2144d57e113d4b7fc6e5c` (merge of PR #24, rejecting ambiguous SQLite observations and non-standard JSON constants).
- PR #22 is merged at `e87487acaae6d14973b946d4e34451c4bfac966e`.
- PR #23 remains open: [Add economic trust ledger and budgeted host gateway](https://github.com/splucasaugusto666/OpenActionProof/pull/23).
- Open research issues #1, #2 and #3 remain open.

## PR #23 — verified but not integration-ready

Head at inspection: `17853f0c039ea58d715ea5ea1daa6c252db800da`; base recorded by the PR: `e87487acaae6d14973b946d4e34451c4bfac966e`.

The PR head's associated checks completed successfully:
- Python CI run [45623422518](https://github.com/splucasaugusto666/OpenActionProof/actions/runs/45623422518): 3/3 jobs (Python 3.10, 3.12, 3.13).
- Research preview packaging run [45623422628](https://github.com/splucasaugusto666/OpenActionProof/actions/runs/45623422628): 5/5 jobs (public-key evidence, controlled Inspect integration, installed wheel on Windows, macOS and Ubuntu).

These green checks apply to the PR head as tested, not to its merge with current `main`. The comparison against current main is `diverged`: PR head is 9 commits ahead and 5 commits behind; merge base is `e87487acaae6d14973b946d4e34451c4bfac966e`. Current main has since incorporated PR #24. Do not merge PR #23 until its changes are reconciled with current main without overwriting shared history, then all required checks run again on the reconciled head.

The PR's economic ledger is local SQLite reservation accounting plus a trusted synchronous callback interface. It is not a payment gateway, bank integration, external billing cap, agent sandbox, authenticated cost-observer transport, or production security boundary. Cost evidence references are not independently authenticated proofs. Unknown outcomes must retain holds for manual reconciliation.

## Current main CI observed

For current main commit `fd6735c874794f7d72c2144d57e113d4b7fc6e5c`:
- Python CI run [47095181402](https://github.com/splucasaugusto666/OpenActionProof/actions/runs/47095181402): 3/3 jobs passed.
- Research preview packaging run [47095181390](https://github.com/splucasaugusto666/OpenActionProof/actions/runs/47095181390): 5/5 jobs passed, including Windows/macOS/Ubuntu installed-wheel jobs and controlled Inspect integration.

These are CI checks for main, not evidence that PR #23 is integrated.

## Release and research gates

The public [v0.9.0rc2 prerelease](https://github.com/splucasaugusto666/OpenActionProof/releases/tag/v0.9.0rc2) remains a prerelease and predates later merged changes. It is not v1.0.0.

The stable release gates remain open:
1. A genuinely independent held-out evaluation and broader like-for-like external comparisons, preserving negative scope findings and unsupported cases.
2. Independent threat-model/security review; stronger observer isolation, private-key custody and current-policy distribution; resolve known critical issues.
3. Reproducible integration and documented protocol/operational boundaries.
4. Final source/version alignment, release provenance, package validation, all relevant tests and CI on the release commit, changelog, and a real public stable release with verified assets.

The existing Verieffect comparison is narrow: both systems scored 100/100 on 12 final-file cases. It does not establish broad superiority or independent validation. Keep that limitation explicit. HMAC remains symmetric authentication, not proof of observer independence.

## Next action

Reconcile PR #23's economic feature set against current main in a fresh non-destructive branch or updated PR; rerun all checks on the exact reconciled head. In parallel, prioritize the held-out independent evaluation and security review needed for the unchanged v1.0.0 gates. Do not merge on the strength of stale green checks and do not publish v1.0.0 until every gate is evidenced.
