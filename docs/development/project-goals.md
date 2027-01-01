# Project goals

Project goals define what success means and what the project does not attempt. Metrics without a baseline or target are marked TBD until evidence supports a value.

## Goals

### User control

Users can draft Opentrons protocols from natural language, review the result, and refine it through feedback.

- Priority: P0
- Metric: intent alignment and feedback incorporation in human-reviewed protocol revisions
- Baseline: TBD
- Target: TBD

### Reliable evaluation

The same inputs and versions produce reproducible results, and evaluator errors are distinguishable from protocol failures.

- Priority: P0
- Metric: analysis pass rate, run-to-run repeatability, and the share of results recorded as Error rather than Pass or Fail
- Baseline: TBD
- Target: TBD

### Agent portability

The same repository guidance and user-facing skills work with Claude Code, Codex, OpenCode, and other compatible coding agents without requiring an editor extension.

- Priority: P1
- Metric: number of supported agents with a passing baseline run
- Baseline: TBD
- Target: TBD

## Non-goals

- Full automation is not a current goal. It may be considered later.
- The harness does not track a protocol from the editor through robot execution to measured experimental outcomes. Software analysis cannot establish that an experiment succeeded. Room temperature, reagents, and local conditions affect results.
- An editor extension is optional. The Protocol Factory extension is supported in VS Code and Cursor but is not required.
