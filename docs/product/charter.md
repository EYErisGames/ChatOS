# ChatOS product charter

**Status:** Draft. **Review date:** 2026-12-18. This is a planning document, not a finalized specification.

## Product hypothesis

A personal, general-purpose, ChatGPT-oriented agentic operating environment in which a user can specify tasks, bound their authority, inspect execution, and understand outcomes. "Operating system" is an architectural analogy, not a claim to replace a conventional OS.

## Confirmed constraints

- One intended initial user; no implementation has begun.
- The principal source repository is public. Research, evaluation cases, commercial strategy, or specific components may be kept private on a justified case-by-case basis.
- Broader public adoption and outside contributions are possibilities, not present requirements.
- Technology stack, deployment model, licensing, and interfaces remain undecided.

## Candidate quality goals (to validate)

- **Control:** explicit task intent, permissions, approvals and revocation.
- **Reliability:** bounded work, recoverable state, cancellation, and honest handling of uncertain effects.
- **Evidence:** distinguish tool-reported outcomes from independently checked outcomes.
- **Modularity:** replaceable models, tool adapters, storage and harness components where useful.
- **Privacy:** source provenance, retention, erasure and protection of credentials.
- **Practicality:** solve a real personal task before building broad infrastructure.

These are research-driven goals, **not implemented guarantees**.

## Initial non-goals

Multi-tenant SaaS, a public marketplace, distributed microservices by default, unrestricted background autonomy, irreversible actions without approval, and a stable public API. Avoid separate repositories for conceptual modules until release or access boundaries justify them.

## Open product decisions

1. What specific end-to-end personal task should the first prototype complete?
2. What devices, data, accounts, network boundaries, and tool permissions are in scope?
3. Local-first, hosted or hybrid? What cost envelope?
4. Which operations require user approval and what qualifies as verification?
5. What user information may be retained, revoked, or kept local?
6. Which external platforms and model providers are necessary?
7. What license and contribution model will apply?

## Candidate first vertical slice

Record a user task and its allowed scope; admit or deny a proposed tool action; execute a controlled, preferably read-only or reversible effect; durably record its result or uncertainty; and verify restart/cancellation behavior with explicit tests. Define detailed acceptance criteria through Issues and accepted ADRs before claiming success.
