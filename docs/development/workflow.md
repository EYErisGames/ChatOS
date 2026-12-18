# Development workflow

GitHub manages **development of ChatOS**, not the product's future task execution or memory.

## Research → decision → implementation → verification

1. **Frame an Issue:** objective, constraints, dependencies, acceptance criteria and evidence.
2. **Investigate:** distinguish external findings, hypotheses and unknowns; use targeted experiments.
3. **Decide:** record consequential accepted choices as ADRs; proposals are not accepted by default.
4. **Implement:** isolated branch/worktree, minimal diff, relevant docs and tests.
5. **Verify:** record actual checks, negative cases, environments and limits. Never invent passing tests.
6. **Review:** PR linked to the Issue, human maintainer approval, no agent auto-merge.
7. **Finish:** close an Issue only after its acceptance criteria have been met.

## GitHub Project stages

- **Backlog:** recorded, not yet actionable.
- **Research:** evidence gathering / uncertainty reduction.
- **Ready:** bounded objective and acceptance criteria established.
- **In progress:** actively being addressed.
- **In review:** implementation or evidence awaiting inspection.
- **Done:** accepted completion, linked to evidence.

Priority is separate from status: P0 essential or blocking; P1 near-term; P2 useful later; P3 speculative or deferred.

## PR expectations

Link Issue and ADR, state scope, changes, test commands/results, security and disclosure implications, and unresolved decisions. Use `Refs #123` unless the PR itself fully satisfies a closing criterion.

## Public/private boundary

The public repository holds publishable code, specifications, decisions and public tests. Confidential research, privileged evaluations, credentials, personal data and commercial planning stay outside its history. Public GitHub Issues and PR text are themselves public.

## Tooling

No language, package manager or CI commands have yet been selected. Add repeatable checks after the initial technology decision; do not impose empty CI or speculative directories.

## Agents

Follow [AGENTS.md](../../AGENTS.md). Agents prepare scoped work and PRs; human review determines integration.
