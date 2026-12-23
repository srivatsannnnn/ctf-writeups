[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Ouroboros

**Reverse engineering**  ·  Qualifier  ·  **Local check**

Explain why the executable rejected an otherwise well-formed 32-byte input.

**Materials**  ·  `chall`

## Investigation

The first pass found four stages and no passing input. The follow-up distinguished stage integrity from the final comparison. Each stage had to pass before the final state meant anything.

A baseline of 32 identical letters met the size requirement and still produced “nope.” The handout ran several smaller pieces of code before the last comparison. The early four-stage inventory was therefore useful even though it supplied no passing phrase. The later report identifies both the original program’s message and its return code as checks on the reconstruction.

## Outcome

The later reconstruction passed all four checks and the original program printed “CORRECT” with exit code 0. The original terminal history was unavailable.

**Team October** · battlemaker · Report entry 2 · pp. 9–15

**Tools recorded in the report** · Python · readelf · objdump

**Related investigations**  ·  [Ouroboros · hiCTF](../../hictf/challenges/ouroboros.md)
