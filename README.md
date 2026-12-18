# ChatOS

**Status: Research and planning / pre-implementation.** The source is public, but technical choices, interfaces, and the distribution model are provisional.

ChatOS explores a general-purpose, ChatGPT-oriented agentic operating environment: a structured system for user-directed tasks with tools, persistent state, recoverable execution, and explicit user control. The creator is its first intended user. A broader open developer platform is a future possibility, not an established product requirement.

## Aims

- Deliver one useful, bounded, single-user workflow before expanding autonomy.
- Study reliable execution, scoped permissions, understandable approvals, auditable outcomes, and recoverability.
- Keep model providers, harnesses, tools, and other technology choices replaceable when practical.
- Turn research into testable specifications, experiments, documented decisions, and evidence.

**Open choices:** first use case; local versus hosted operation; programming language; storage; frameworks; models; integration scope; business model and license. Nothing here claims working ChatOS software exists.

## Start here

- [Product charter](docs/product/charter.md) — confirmed constraints, hypotheses, non-goals, questions.
- [Candidate architecture](docs/architecture/overview.md) and [engineering principles](docs/architecture/principles.md).
- [Architecture Decision Records](docs/adr/README.md) — how decisions become accepted.
- [Development workflow](docs/development/workflow.md) and [AI agent instructions](AGENTS.md).
- [Contributing](CONTRIBUTING.md) and [security reporting](SECURITY.md).

Source packages, applications, tests, and build tooling will be added only when a real vertical slice and stack justify them.

## First milestone

Define one practical user task, then prototype a minimal trusted path: admit a task, establish authority, perform a bounded operation, persist a receipt or explicit uncertainty, and test interruption/recovery. Validate the result before expanding the platform.

GitHub Issues and the ChatOS organization Project track **development work**; they are not ChatOS's eventual task engine. Confidential research and held-out evaluations remain outside this public repository.

## Licensing and contributions

**No open-source license has been selected.** Public visibility does not itself grant general rights to reuse, modify or redistribute the code. External contributions are not currently solicited; we will establish licensing and contributor terms before opening the project to outside development.

Never commit credentials, real user data, private test corpora, or confidential strategy.

> Experimental development foundation; not an implemented or supported software release.
