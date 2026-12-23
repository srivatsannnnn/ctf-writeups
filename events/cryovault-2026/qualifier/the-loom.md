[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# The Loom

**Reverse engineering**  ·  Qualifier  ·  **Local check**

Recover the starting configuration of a circular state machine.

## Investigation

The program keeps two 256-bit states. A single final pattern provides an incomplete picture of the run. The report checks the reconstructed input against the full transition history.

The starting configuration used the 32 input bytes for the current state and zero for the preceding state. The cells form a ring, so neighbors at the ends wrap around. After 1,000,003 updates the report compares both final states in little-endian order. Checking both catches a reconstruction that reproduces one pattern at the wrong point in the run.

## Outcome

A forward simulation reproduced both 32-byte targets after 1,000,003 rounds. This was a local model check.

**Team October** · battlemaker · Report entry 6 · pp. 29–31

**Tools recorded in the report** · Python
