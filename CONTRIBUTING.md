# Contributing to vdbx

vdbx at v0.1 is a **specification**. The work that matters today is reading the spec, finding what is wrong, and saying so in public. Code contributions start at v0.3.

This document covers: how to report, how to propose changes, the RFC process, the DCO sign-off, and the review workflow.

## Four ways to contribute

1. **Technical review.** Read the spec, find what is wrong, open an issue or discussion.
2. **Implementation (from v0.3).** Engineers willing to write code against a spec that may still change.
3. **Early production partners.** Organizations willing to run pre-v1.0 code in real settings.
4. **Community.** Documentation, translations, meetups, integration maintenance.

Full contributor path: Chapter 6 of the [Ecosystem document](docs/en/vdbx_ecosystem_en.pdf). The path is **read → report → contribute → maintain**. Most contributors stay in the middle rungs, and that is healthy.

## Reporting a problem

- **Something is wrong in the spec** → open a [Spec issue](.github/ISSUE_TEMPLATE/spec_issue.md). Cite the document, section, and page. Quote the passage verbatim. Argue with the idea.
- **A link is broken or a file is missing** → open a [Bug report](.github/ISSUE_TEMPLATE/bug_report.md).
- **You have a design idea** → if it is small, open a [Feature request](.github/ISSUE_TEMPLATE/feature_request.md). If it is substantive, open an RFC (see below).
- **You found a security problem** → see [`SECURITY.md`](SECURITY.md). Do not open a public issue.

## RFC process

Significant changes go through a lightweight RFC process modeled on the Rust RFC mechanism. Full lifecycle: Chapter 3 of the [Ecosystem document](docs/en/vdbx_ecosystem_en.pdf).

Short version:

1. Copy [`rfcs/0000-template.md`](rfcs/0000-template.md) to `rfcs/NNNN-short-slug.md` (leave `0000` until a number is assigned).
2. Open a pull request. Discussion happens on the PR.
3. The final comment period (FCP) begins when the TSC judges discussion has converged.
4. After FCP the RFC is accepted (merged, number assigned), postponed, or rejected (closed with reasoning).

Not every change needs an RFC. Bug fixes, typo corrections, and changes that compose cleanly with existing behavior go through standard pull requests.

## Pull request workflow

1. Fork the repo and create a branch off `main`.
2. Make your change. Keep commits focused and the message readable (imperative subject, explanatory body if non-trivial).
3. **Sign off every commit** (see DCO below).
4. Open a PR. Fill out the template. Link any issue or RFC it addresses.
5. Respond to review comments. Force-pushes to your branch during review are fine.
6. A maintainer merges once the review is settled. Squash is the default for editorial PRs; merge commits are used for RFC landings so the discussion stays linkable.

## DCO, not CLA

All commits must carry a `Signed-off-by:` trailer, certifying that you have the right to submit the work under the project's license. Same mechanism as the Linux kernel. **No CLA is required and none will be introduced.**

Sign off with git:

```bash
git commit -s -m "your message"
```

The trailer looks like:

```
Signed-off-by: Jane Doe <jane@example.org>
```

The full text of the certification is at <https://developercertificate.org>. By adding the trailer you assert you have read and agree to it.

If you forget on a commit, amend with `git commit --amend --signoff`. On multiple commits, rebase with `git rebase --signoff <base>`.

## Style

- **Argue with ideas, not with people.** See [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).
- **Be specific.** Cite documents, sections, line numbers, commit SHAs. "This is wrong" without a citation is not actionable.
- **Defer to others on their expertise.** The spec spans database internals, vector retrieval, LLM serving, CXL, DPUs, computational storage, and query compilation. Nobody has all of it.
- **Prefer prose to bullets in design documents.** Bullets are for lists, not arguments.

## Governance

Five-layer model: Community → Contributors → Committers → Technical Steering Committee → Trademark foundation. Full model: Chapter 2 of the [Ecosystem document](docs/en/vdbx_ecosystem_en.pdf).

The TSC resolves technical disputes and approves major RFCs. Contributors elect committers; committers elect the TSC. Terms are rotating.

## License

By contributing you agree that your contribution is licensed under the [Apache License 2.0](LICENSE), the project's license. The foundation charter makes this licensing commitment irrevocable: vdbx cannot be relicensed to a more restrictive license, ever.
