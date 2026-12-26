# Changelog

All notable project changes are documented here. Earlier version history should be added only after verifying the corresponding historical packages.

## [4.0.0] - 2026-12-26

### Added
- Dedicated Professional Bug Hunter workflow.
- Pre-change investigation of callers, consumers, state ownership, event wiring, lifecycle, data shapes, API versions, and reported errors.
- Expanded review of missing instances, wrong types, invalid values, stale references, asynchronous ordering, yielding, duplicate events, re-entrancy, race conditions, cleanup, authorization, retries, partial failures, and resource limits.
- Stronger static review and regression-testing guidance.
- Expanded Luau correctness, networking, security, data, gameplay, world art, UX, performance, and architecture guidance.
- Blender mastery and asset-production guidance.
- Intent interpretation and usage-efficiency guidance.
- Anti-AI-slop quality criteria and verification/release gates.
- Package validation utilities, examples, and structured reference documentation.

### Changed
- Strengthened the workflow from understanding and inspection through planning, implementation, verification, and reporting.
- Clarified the difference between static inspection, tests actually executed, and runtime behavior verified in Roblox Studio.
- Reinforced safe defaults, explicit authorization, scoped changes, and honest reporting.

### Validation notes
Package checks cover structure, metadata, references, tests, compile checks, ZIP integrity, and manifest checksums as applicable to the release artifact. They do not prove all future AI-generated code is bug-free or runtime-tested in every environment.
