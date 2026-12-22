# Verified remote checkpoint — 2026-12-22

This checkpoint supersedes the 2026-12-20 remote snapshot for the facts below. It does not claim local test execution.

## Repository and main

- Repository: public `splucasaugusto666/OpenActionProof`; default branch: `main`.
- Main commit observed: `d7e8928c2195635453343ba5b324289bd2825da6`, dated 2026-12-21T11:44:30Z. Message: `docs: record verified December 20 engineering and release checkpoint (#26)`.
- Main push CI for that exact SHA:
  - Python CI run [50793289564](https://github.com/splucasaugusto666/OpenActionProof/actions/runs/50793289564): completed, success.
  - Research preview packaging run [50793289434](https://github.com/splucasaugusto666/OpenActionProof/actions/runs/50793289434): completed, success.
- The run-list API confirms both workflows target the exact main SHA. Per-job counts were not separately fetched in this checkpoint, so no job count is asserted.

## Open pull request

- PR [#23](https://github.com/splucasaugusto666/OpenActionProof/pull/23), “Add economic trust ledger and budgeted host gateway”, remains open.
- Head SHA: `17853f0c039ea58d715ea5ea1daa6c252db800da`.
- Compared with current `main`: 9 commits ahead, 7 behind; merge base `e87487acaae6d14973b946d4e34451c4bfac966e`; compare status `diverged`.
- Its earlier CI does not validate the current combined tree. Do not merge until the branch is safely updated/reconciled and fresh CI passes. The economic feature remains an experimental, non-release-gating track.

## Issues and open work

- Open research issues #1 (HTTP conformance), #2 (preregistered adversarial verifier benchmark), and #3 (independent observer/replay contract) remain open.
- The current docs continue to identify genuinely independent held-out evaluation, broader comparable baselines, observer isolation/key custody, independent security review, and release provenance as unresolved.
- No local checkout or test runner was available in this run; no new local test result or source-level code change is claimed.

## Releases and adoption snapshot

- Release inventory contains only [v0.9.0rc2](https://github.com/splucasaugusto666/OpenActionProof/releases/tag/v0.9.0rc2), with `draft=false`, `prerelease=true`.
- Assets: wheel (38,452 bytes; 1 download) and `SHA256SUMS.txt` (110 bytes; 1 download). Downloads are asset counters, not unique users.
- No official stable `v1.0.0` release or stable assets were observed.
- Repository metadata observed: 1 star, 0 forks, no description, no topics. User counts and retention remain unknown.

## Decision

Keep PR #23 unmerged. Continue v1.0.0 work independently: held-out evaluation, fair external comparisons, threat-model/security review, reproducible installation and verification, provenance, and stable release validation on the exact release commit. Preserve negative benchmark findings and do not lower release gates.
