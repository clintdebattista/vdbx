---
rfc: 0000
title: <RFC title>
author: <your name>, <@github-handle>
status: draft
created: YYYY-MM-DD
updated: YYYY-MM-DD
related-rfcs:
tracking-issue:
---

# RFC 0000: <title>

## Summary

One paragraph. What does this RFC propose, in terms a reader unfamiliar with the problem can understand?

## Motivation

Why are we doing this? What problem does it solve? What is the cost of not doing it?

Be concrete. Link to specific issues, discussions, benchmarks or incident reports when possible. Avoid vague appeals to "better design" — explain what breaks today.

## Guide-level explanation

Explain the proposal as if you were teaching it to someone who will use vdbx but not necessarily implement it. Use examples. Show the user-visible surface: SQL syntax, configuration knobs, APIs, operational commands, wire format changes.

If the proposal changes existing behavior, describe the migration path for current users.

## Reference-level explanation

The technical specification of the proposal. This section is for implementers and reviewers with deep expertise in the affected area.

Cover at minimum:

- Data structures and storage format changes.
- Wire protocol or API changes, including backwards compatibility.
- Query planner and executor impact (new operators, cost model changes, pushdown rules).
- Transaction, durability and recovery semantics.
- Concurrency and memory model implications.
- Interaction with each of the 8 architectural bricks it touches.
- Observability: metrics, logs, traces added or changed.

Diagrams, pseudocode and worked examples are encouraged. Precision beats brevity here.

## Drawbacks

Why should we *not* do this? Every non-trivial change has costs. Name them:

- Complexity added to the codebase or operational surface.
- Performance regressions for workloads not targeted.
- Maintenance burden.
- Risks to compatibility or stability.

If you cannot find at least one drawback, the RFC is probably underspecified.

## Rationale and alternatives

- Why is this design the best among those considered?
- What alternatives were considered, and why were they rejected?
- What is the impact of not doing this at all?

List concrete alternatives. "Do nothing" counts as an alternative and should be addressed.

## Prior art

What have others done in this space? Cover:

- Relevant work in other database engines (PostgreSQL, DuckDB, Umbra, ClickHouse, etc.).
- Academic research.
- Related RFCs in other communities (Rust, Python, IETF, etc.).
- Prior attempts or partial implementations within vdbx.

Prior art does not have to be successful to be informative. Failed attempts are often the most useful references.

## Unresolved questions

List what is explicitly left open for discussion during the RFC review. This section should shrink over the life of the RFC.

- What parts of the design are most uncertain?
- What should be resolved before merge?
- What should be resolved before stabilization?

## Future possibilities

Extensions, follow-up RFCs, or related work that this proposal makes possible but does not itself specify.

This is not a commitment — it is a sketch of where this might go next, to help reviewers evaluate whether the current design leaves room for sensible evolution.

---

## Review checklist

Before requesting final comment period, confirm:

- [ ] All required sections are filled in (no "TBD" in the reference-level explanation).
- [ ] Affected bricks are listed and their maintainers tagged.
- [ ] Performance implications are quantified or explicitly marked as needing benchmarks.
- [ ] Migration path for existing users is documented, or the RFC is marked as breaking with justification.
- [ ] Security implications have been considered.
- [ ] The RFC has been discussed in a public forum for at least two weeks.
