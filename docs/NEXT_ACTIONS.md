# Next actions

1. Freeze an independent held-out fixture set; include stale authoritative observations, malformed evidence, crash/restart, and concurrent unrelated effects.
2. Design generic adapter interface and separate actor/observer processes. Implement durable replay storage and key lifecycle.
3. Compare with independent external verifiers (Inspect AI and AgentVerify where compatible); report failures and overhead.
4. Validate CI on supported platforms and publish a versioned release only after review.
5. Research external reproducibility and official Guinness eligibility separately.

Proposed v0.5 PR addresses the local durable replay portion of item 2. Next: validate CI, separate the observer interface from the actor, bind fresh observations to the requested intent, and test stale observations. Key rotation, crash/power-loss validation and external evaluation are still pending.

Current priority after authenticated pairs: end-to-end trusted observer subprocess integration with key custody and fresh challenge issuance, external verifier adapter and held-out evaluation, then packaging and documented release criteria. Recheck this PR's CI before merging. Do not mistake matched state for actor attribution. Security isolation, durable intent lifecycle, key rotation and storage rollback resistance remain open.

After the authenticated worker PR passes CI: add real framework integration with a deterministic offline tool-use path, freeze a held-out benchmark corpus and comparison methodology before evaluation, measure false-positive/negative rates and overhead, and verify installation on clean environments. Prioritize meaningful evidence over commit counts. Independent review and stronger key custody/isolation remain necessary.

Next: confirm CI of the tool-session/benchmark PR, test a real framework integration with pinned dependencies in an available environment, add independent challenge cases and external baseline adapters, and measure observation latency/cost separately from suite runtime. Improve trust isolation and key lifecycle, then validate packaging and supported platforms. Do not treat the developer-authored corpus as a held-out evaluation or the tool adapter as a deployed LLM integration.

Next after scope PR: check all seven CI jobs; preserve the frozen negative findings. Build a genuinely separate evaluation corpus and comparable external baseline, strengthen observer/actor trust boundaries and authenticated reconciliation, review dependencies and versioned release provenance, then publish an official release only when the saved criteria are verified. The current connector has no direct GitHub release creation action; investigate supported release workflows without bypassing gates. Do not claim tag/release creation without verifying the actual GitHub release page.


## Verified next actions — 2026-12-20

1. Keep PR #23 unmerged until its author updates the branch on current `main`, resolves the `ROADMAP.md` divergence without dropping either side, and obtains fresh CI for the resulting head. The old 8/8 result belongs only to its old SHA.
2. Continue the v1.0 path independently of the experimental economic track: obtain a genuinely independent held-out evaluation, broaden like-for-like external comparisons, and preserve negative scope findings and denominators.
3. Complete a substantive threat-model/security review covering observer isolation, key custody and policy distribution, replay/storage rollback assumptions, and failure recovery. Do not claim external review unless an independent reviewer actually performs it.
4. Align source, package version, provenance, install/verification instructions and changelog; run all required checks on the exact release commit before a legitimate stable release workflow.
5. Confirm the public `v1.0.0` release page and actual package/checksum assets before marking any release gate complete. The existing `v0.9.0rc2` remains a prerelease only.
