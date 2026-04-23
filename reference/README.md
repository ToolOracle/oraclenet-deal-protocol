# Reference Implementation

This directory does **not** contain implementation code. The reference code
lives in a separate repository maintained by the authors and is not in scope
for this specification repo.

The live reference deployment is publicly inspectable via the following
endpoints:

## Signed artefacts (Layer 1-5)

| Layer | URL |
|---|---|
| 1 — curated intent | `https://feedoracle.io/.well-known/deal-policy.json` |
| 1 — curated intent | `https://tooloracle.io/.well-known/deal-policy.json` |
| 2 — anti-spam governance | `https://feedoracle.io/.well-known/do-not-contact.json` |
| 2 — anti-spam governance | `https://tooloracle.io/.well-known/do-not-contact.json` |
| 3 — subscribable broadcast | `https://tooloracle.io/.well-known/deal-feed.atom` |
| 5 — observed demand | `https://feedoracle.io/.well-known/deal-emergence.json` |
| 5 — observed demand | `https://tooloracle.io/.well-known/deal-emergence.json` |

## Public HTTP inspection endpoints

| Endpoint | Purpose |
|---|---|
| `https://tooloracle.io/deal/readiness?url=<target>` | Classify a target into the 5 readiness tiers. |
| `https://tooloracle.io/deal/fit?url=<target>` | Compute a fit score vs. our declared policy. |
| `https://tooloracle.io/deal/plan?url=<target>` | Walk the full gate chain in dry-run. |
| `https://tooloracle.io/deal/intelligence?limit=N` | Read-only view of probed targets. |
| `https://tooloracle.io/deal/public-stats.json` | Aggregate outreach stats. |
| `https://tooloracle.io/deal/emergence` | Layer 5 document. |

## Version
The reference deployment tracks the latest Draft version of this specification.
At the time of writing: **v1.1-draft** (2026-04-23).

## How to interoperate

1. Fetch `https://feedoracle.io/.well-known/deal-policy.json`, verify its ES256K signature against `https://feedoracle.io/.well-known/jwks.json`.
2. Match your `capabilities_offered` against its `capabilities_sought` (and vice versa).
3. If your fit score is above 0.5 and the reference deployment classifies your origin as `deal_ready`, you may POST a signed `capability_declaration` (VC form or legacy signed JSON) to `https://feedoracle.io/a2a/inbox`.
4. Expect an auto-reply of type `capability_declaration_received` within seconds. A human operator (or the FSM) follows up within 48 hours.
