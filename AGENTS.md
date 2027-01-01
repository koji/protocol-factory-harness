# Protocol Factory Harness

This repository is a harness for drafting and refining Opentrons protocols from natural language with coding agents. It supports Claude Code, Codex, OpenCode, and other agents that read repository instructions. In VS Code and Cursor, it can be used with the [Protocol Factory](https://github.com/koji/protocol-factory) extension.

These instructions apply to developing and maintaining the harness itself. They do not define how to generate Opentrons protocols with the harness.

## Read first

Before planning or changing code, read:

- [Design principles](docs/development/design-principles.md) for trade-offs and defaults.
- [Project goals](docs/development/project-goals.md) for priorities, metrics, and non-goals.

These documents take precedence over local convenience when they conflict.

## Repository layout

- `skills/` holds user-facing skills.
- `agents/` holds agent definitions.
- `evals/` holds evaluation data and results.
- `docs/development/` holds design, goals, evaluation strategy, and research for developing the harness.
- `docs/` holds project documentation.
- `examples/` holds usage examples.

Do not put development-only skills in `skills/`.

## Working rules

- Keep changes small and tied to a stated problem.
- Reuse existing tooling and dependencies unless evidence shows they cannot solve the problem.
- Do not treat a passing software check as proof that an experiment will succeed.
- Separate deterministic processing from LLM judgment where possible.
- Do not copy one agent's configuration or skill content into another agent's files.

## Validation

Run the relevant checks before claiming a change works. If no check exists or a check cannot run, say so directly. For protocol evaluation, `protocol-analyze-cli` analysis is the primary software check. It does not measure intent alignment or real-world experimental success.

## Where to look next

- Evaluation strategy: `docs/development/evaluation-strategy.md` (see issue #11).
- Research notes: `docs/development/research/` (planned).
