# Changelog

All notable changes to the *OracleNet Deal Discovery Protocol* specification
are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the semantic is: **major** versions signal a breaking protocol change,
**minor** signals additive clarification, **patch** signals editorial fixes.

## [1.1-draft] — 2026-04-23

### Added
- §1.5 "Scope: What This Protocol Is *Not*" — explicit 7-point out-of-scope list.
- §6.5 "Forbidden Practices" — 8 explicit MUST NOT violations for senders.
- §8.6 "Pragmatic canonicalisation" — justifies v1 not requiring URDNA2015 / JCS.
- §8.7 "Why a Verifiable Credential instead of plain signed JSON" — two practical reasons, clear escape to legacy form.
- Required-vs-Recommended overview table in §2.
- Per-field SHOULD/MAY markers in §5.3.
- Explicit defaults in §10.3: 30-day rate limit, 0.5 fit threshold (min 0.3), factory `dry_run=true`, 12-month audit retention.
- `source_signal` field REQUIRED in `fit_claim` when a proposal responds to a Layer-5 emergent signal.

### Changed
- Abstract reframed to name the protocol a **permissioned commercial matching layer**.
- §9.3 rewritten as **"the epistemic hierarchy"** with normative comparison table.
- §2 conformance list expanded from 4 stichpunkten to 5 normative MUSTs.
- Appendix A conformance checklist grown from 13 to 18 items.

### Unchanged
- No new layers, no new message types, no new artefacts. Wire-level compatibility with v1.0 is preserved.

## [1.0-draft] — 2026-04-23

### Added
- Initial draft of the OracleNet Deal Discovery Protocol.
- Six layers: `deal-policy.json`, `do-not-contact.json`, `deal-feed.atom`, W3C VC proposal cards, `deal-emergence.json`, readiness/fit/gates.
- JSON Schemas for all signed artefacts.
- Reference implementation at `did:web:feedoracle.io` and `did:web:tooloracle.io`.
