# Security policy

## Scope at v0.1

vdbx v0.1 is a **specification**, not running code. There is no binary to exploit and no deployment to compromise. The useful security work at this stage is reviewing the spec for design-level weaknesses: authentication assumptions, isolation boundaries, KV-cache cross-tenant leakage, DPU trust model, CXL pool coherence attacks, and so on.

Once the reference implementation starts at v0.3, this document will be revised to cover running code.

## Reporting a vulnerability

**Do not open a public GitHub issue for security problems.**

Two private channels:

1. **GitHub Security Advisories.** Preferred. Open a draft advisory at <https://github.com/vdbx/vdbx/security/advisories/new>. Only maintainers can see it.
2. **Email.** `security@vdbx.dev` (address active once the v0.1 review period opens). PGP key will be published at that URL.

Please include:

- The document, section, and page (for spec-level issues), **or** the commit SHA and code path (for implementation issues, from v0.3 onward).
- A clear description of the weakness and its impact.
- Reproduction steps or a proof-of-concept if you have one.
- Any suggested mitigation.

## What to expect

- **Acknowledgement within 72 hours.** If you do not hear back, escalate by emailing a maintainer directly (see `CODEOWNERS` once published).
- **Triage within 7 days.** We will tell you whether we accept the finding, need more information, or believe it is out of scope, with reasoning.
- **Coordinated disclosure.** We prefer a 90-day window from acknowledgement to public disclosure, negotiable based on severity and fix availability.
- **Credit.** Reporters are credited in the advisory and release notes unless they request otherwise.

## Out of scope

- Findings against vendor-managed services running vdbx (report to the vendor).
- Social-engineering or physical attacks against contributors or infrastructure providers.
- Vulnerabilities in dependencies that are already tracked upstream (please report to the upstream project; link us if we should track it).

## Safe harbor

Good-faith security research on the spec, on future reference-implementation code, or on infrastructure operated by the project (once it exists) is welcome. We will not pursue legal action against researchers who act in good faith, report privately, and avoid privacy violations, service disruption, or data destruction.
