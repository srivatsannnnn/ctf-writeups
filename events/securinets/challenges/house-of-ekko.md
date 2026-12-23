[All events](../../../README.md) · [Securinets](../README.md) · [Outcomes](../../../OUTCOMES.md)

# House of ekko

**Binary exploitation**  ·  **Partial**

Assess the challenge program and establish whether the objective was reached.

## Investigation

The last note documents intermediate observations about memory behavior. It contains no evidence that the application reached its reward state.

Repeated tests showed that some displayed bytes still looked like the original input even after the application had released the associated object. Later notes establish overlapping storage. The distinction mattered because reproducing an unexpected memory state says little about whether the challenge’s final condition was reached. The last update explicitly says it was still outstanding.

## Outcome

The investigation stopped before a final result.
