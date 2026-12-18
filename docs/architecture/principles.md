# Working architectural principles

**Status: candidates for validation, not final mandates.**

1. **Authority before autonomy:** models propose; deterministic policy controls consequential effects.
2. **Durability before scale:** model interruption, retries, cancellation and ambiguous results explicitly.
3. **Evidence before claims:** report what was observed, tested and independently verified.
4. **Vertical slice before broad features:** one useful single-user task first.
5. **Contracts before repository fragmentation:** split only for validated ownership, release, privacy or deployment boundaries.
6. **Replaceable implementations:** resist unnecessary model, framework and protocol lock-in.
7. **Privacy by lifecycle:** cover derived summaries, caches, indexes, restores and delayed tasks.
8. **Secure bootstrap:** inspect connector metadata, discovery, authentication and local spawning, not only tool calls.
9. **Adversarial tests:** include task tampering, revocation races, duplicate effects and uncertain outcomes.
10. **Document tradeoffs:** make decisions explicit and reversible where practical.

Accepted ADRs and measured experiments may refine or supersede these hypotheses.
