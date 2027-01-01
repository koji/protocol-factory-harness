# Design principles

These principles guide decisions when goals conflict. Add a principle only when a concrete trade-off shows the current set is insufficient.

## 1. Evidence over assumptions

Prefer primary sources and observed results to plausible guesses. State when a claim is inferred or unverified. A software check proves only what the check measures.

- Trade-off: gathering evidence takes longer than answering from memory.
- Default: cite the source or mark the uncertainty.
- Invariant: an unverified claim is never presented as a fact.

## 2. Human judgment over automation

The current goal is to help users review and refine protocols, not to remove them from the process. Automation may handle deterministic steps, but it must keep assumptions and decisions visible to the user.

- Trade-off: manual review limits speed and scale.
- Default: surface assumptions and ask for judgment when a choice affects experimental intent.
- Invariant: a passing analysis is not treated as evidence that an experiment will succeed.

## 3. Measured improvement over feature count

Define the problem and a comparison before adding a feature. Claim an improvement only when a baseline and a measurement exist. Keeping the current behavior is a valid outcome when no measurable benefit appears.

- Trade-off: measurement takes effort and can slow delivery.
- Default: state what result would justify the change.
- Invariant: no feature is justified by its existence alone.
