# Changelog

All notable changes to `@stackbilt/evidence-core` will be documented in this file.

## [Unreleased]

## [0.1.1] - 2026-12-22

### Fixed
- The package now loads in Node's ES module loader and in webpack 5. Relative imports lacked `.js` extensions, so `import '@stackbilt/evidence-core'` failed with a module-not-found error. TypeScript projects using `node16` or `nodenext` got errors, or lost the types silently with `skipLibCheck` on. `tsconfig.json` now uses `NodeNext`, which makes a missing extension a compile error (#4).
- README: the audit example imported `getChainHead`, which `@stackbilt/audit-chain` doesn't export, and the schema import used syntax that current Node rejects.
- The `./audit` adapter tests now run with the rest of the suite.

## [0.1.0] - 2026-05-05

### Added
- Initial extraction from `aegis-daemon` (`web/src/lib/evidence/`).
- `validateEvidence(content, options)` — async validator emitting pillar-scoped gap reports with actionable suggestions.
- `mergeEvidence(content, evidence)` — pure, deterministic helper for injecting library-retrieved evidence (case studies, citations, visuals, metadata) into a draft. No LLM call, no input mutation, no null coercion for absent fields.
- Typed asset shapes `EvidenceCaseStudy`, `EvidenceCitation`, `EvidenceVisual`, and the `MergeableEvidence` input type (supersedes the looser `SubmittedEvidence`, kept as a deprecated alias).
- Three built-in policy presets tied to real Google algorithm updates:
  - `google_baseline_2023` — pre-update baseline.
  - `google_march_2024_core` — scaled content abuse + helpful content integration.
  - `google_november_2024_reputation` — adds editorial-process requirements for reputation-sensitive content (default).
- Four E-E-A-T pillars × thirteen requirement types covering Experience, Expertise, Authoritativeness, and Trustworthiness.
- Evidence library JSON Schema (`@stackbilt/evidence-core/schema`) for validating consumer asset stores.
- `./audit` subpath export — `toAuditPayload()` / `toAssetsAuditPayload()` transform a `validateEvidence()` / `mergeEvidence()` result into a `{namespace, event_type, actor, payload}` record shape-compatible with `@stackbilt/audit-chain`'s `writeRecord()` options. `EvidenceAuditEvent` — union of 8 event types spanning the validate → merge → redraft → approve → publish lifecycle. No dependency on audit-chain; wire it at the application layer.

### Notes
- Pre-1.0; API may still change.
