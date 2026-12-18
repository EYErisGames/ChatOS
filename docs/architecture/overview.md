# ChatOS candidate architecture

**Status:** Exploratory. No components below are claimed to exist.

The research direction is a deterministic, durable, permissioned control surface around nondeterministic model behavior. Models may propose actions; trusted code must decide whether they are allowed, execute within appropriate boundaries, and record evidence.

| Responsibility | Candidate focus |
| --- | --- |
| Domain contracts | Principal, agent, workspace, project, task, run, operation, approval, artifact and memory identities |
| Task control | Admission, scheduling, lifecycle, cancellation, deadlines, recovery |
| Authorization | Acting-on-behalf-of delegation, capabilities, approval binding, policy and revocation |
| Tool broker | Connector registration/discovery, credentials, sandbox selection and external effects |
| Model/harness | Replaceable model adapters, bounded model/tool loops and context assembly |
| State and memory | Durable events, checkpoints, receipts, artifacts, provenance, retention and erasure |
| Evaluation | Testable postconditions, fault injection, attack cases, outcome uncertainty |
| Observability | Diagnostic logs/traces/metrics separate from authoritative execution state |

These are **semantic boundaries**, not instructions to create eight repositories or microservices.

## Contracts to investigate

- **Task:** user objective and authority envelope.
- **Run:** one bounded execution attempt.
- **Operation:** a logical external effect stable across relevant retries.
- **Attempt:** one actual invocation; distinguish from Operation.
- **Approval:** scoped consent bound to the exact proposed effect and current authority.
- **Receipt:** verified result, unverified report, confirmed failure, or unknown outcome.

Study crash/retry duplicate effects, stale approvals, connector bootstrap attacks, untrusted content changing task outcomes, derived-memory deletion, and protocol compatibility. Treat MCP/A2A as external interoperability boundaries, not automatic substitutes for internal identities.

Refer to [engineering principles](principles.md) and use [ADRs](../adr/README.md) to approve choices. Begin with one small, testable task path, not a full platform.
