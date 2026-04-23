# Contributing

This repository hosts a **specification**, not a product. Changes are accepted
as long as they strengthen clarity, correctness, or interoperability without
breaking compatibility with existing conformant implementations.

## What we accept

- Editorial fixes (typos, clarifications, broken links).
- Additional worked examples demonstrating a subtle corner.
- Translations of `SPEC.md` into other languages (as `SPEC.<lang>.md`).
- Test vectors for signature canonicalisation and VC verification.
- Corrections to JSON Schemas where they disagree with the prose spec.

## What we discuss before accepting

- New layers or new message types — must come with a rationale and at least one
  reference implementation willing to ship it.
- Changes to signature semantics or canonicalisation.
- Changes to the required/recommended status of any existing field.

## What we decline

- Changes whose purpose is to promote a single vendor or product.
- Changes that expand the protocol's scope into areas named out-of-scope in §1.5.
- Changes that remove anti-spam or audit requirements.

## How to propose a change

1. Open an issue describing the problem, ideally with a link to behaviour in a
   running implementation.
2. For editorial fixes, a PR against `SPEC.md` is fine without a preceding issue.
3. For substantive changes, include:
   - The current behaviour you believe is incorrect or incomplete.
   - The proposed replacement, in full normative language.
   - At least one concrete impact on an implementation.
   - A note on whether the change is backward-compatible.

## Voting / consensus

At Draft stage, the authors retain edit rights. Once the specification leaves
Draft, change control moves to a set of named participants. The move from Draft
to Proposed is itself a significant version change.

## Review cadence

The authors commit to reviewing open issues and PRs on a best-effort weekly
cadence during Draft. This is not a guarantee.

## Do not

- Do not open PRs that batch many unrelated changes.
- Do not include personally identifying information in issues unless it is
  central to the concern.
- Do not use this repository as a marketing channel.
