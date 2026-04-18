# RFCs

Substantive changes to vdbx go through a lightweight RFC process modeled on the Rust RFC mechanism. Full lifecycle is in Chapter 3 of the [Ecosystem document](../docs/en/vdbx_ecosystem_en.pdf).

## When you need an RFC

- New SQL surface, operators, or wire-protocol changes
- Changes to any of the 8 architectural bricks or the interfaces between them
- Governance, licensing, or process changes
- Anything that breaks backwards compatibility after v1.0

## When you do not need an RFC

- Typo fixes, formatting, broken links
- Clarifying wording in existing sections
- Additions that compose cleanly with existing behavior
- Tooling and repo infrastructure

Open a regular issue or pull request for these.

## How to file an RFC

1. Copy [`0000-template.md`](0000-template.md) to `NNNN-short-slug.md`. Keep `0000` as the RFC number until the TSC assigns one at merge time.
2. Fill in every section. "TBD" is allowed in `Unresolved questions`; it is not allowed in `Reference-level explanation`.
3. Open a pull request against `main`. All discussion happens on the PR.
4. Discuss for at least two weeks in public before requesting the final comment period (FCP).
5. The TSC announces the FCP (typically 10 days). During FCP, only blocking objections or new information should change the design.
6. After FCP the RFC is:
   - **Accepted** — merged, a number is assigned, a tracking issue is created for implementation.
   - **Postponed** — closed with a reason; may be reopened when preconditions are met.
   - **Rejected** — closed with a reason; the reasoning stays available as prior art.

## Active and accepted RFCs

None yet. The first batch will land during the v0.1 public review period.

## Review checklist

See the bottom of [`0000-template.md`](0000-template.md).
