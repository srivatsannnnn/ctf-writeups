[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Kelpie

**Reverse engineering**  ·  Qualifier  ·  **Local check**

Determine what the Kelpie firmware accepts as an activation key.

**Materials**  ·  `kelpie`

## Investigation

The first pass matched the self-test but stopped at the second validation stage. The report distinguishes the small visible interpreter from a second program with 308 instructions. Matching the self-test alone could only establish the first part.

Kelpie was a 269-point file challenge. A 100-point hint consisted of 64 hexadecimal characters. The first implementation used the executable’s self-test as a reference and matched its behavior. The second program had a separate decision to make. The account stopped there, while the report records the original binary accepting an activation under Linux compatibility support. The later script documents a reconstruction of that work.

## Outcome

The report records an “Activation accepted” response from the original executable in WSL. The standalone solver was reconstructed later.

**Team October** · battlemaker · Report entry 1 · pp. 3–8

**Tools recorded in the report** · Python · PowerShell · pyelftools · Capstone · WSL
