# Architecture Decision Records (ADRs)

The purpose of an ADR is to record the rationale and evidence behind a consequential engineering choice.

## Process

1. Create a focused research or architecture Issue, including uncertainties and constraints.
2. Investigate options, costs, safety and privacy implications, and evidence.
3. Draft an ADR based on [template.md](template.md) with **Proposed** status.
4. Accept only after explicit maintainer review; approval does not imply implementation or verification.
5. Link the accepted ADR to its Issue, implementation PR and test evidence.
6. Supersede historical decisions with a new ADR, preserving the original explanation.

Use filenames such as `0001-task-identity.md` once genuine proposals exist. Do not manufacture accepted decisions just to populate this directory.

**Statuses:** Proposed; Accepted; Superseded. Track **Implemented** and **Verified** separately as evidence-backed progress; neither is implied by Accepted.

Publishable ADRs must explain themselves without disclosing private reports, secret infrastructure, private test cases, or protected data.
