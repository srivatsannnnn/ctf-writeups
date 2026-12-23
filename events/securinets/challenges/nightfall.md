[All events](../../../README.md) · [Securinets](../README.md) · [Outcomes](../../../OUTCOMES.md)

# NightFall

**Reverse engineering**  ·  **Partial**

Understand how the Windows handout judges an input.

**Materials**  ·  `0xNightFALL.rar`

## Investigation

The archive contained an obfuscated .NET executable with a separate native validator. Inspection distinguished two input constraints from the logic that decides success.

The managed program handled presentation and some input screening. A separate native component made the eventual decision. The two visible fields were a username and a 64-character uppercase hexadecimal value. A later correction changed the boundaries of a 16-byte marker. A crash during observation was traced to the diagnostic setup, so it could not serve as evidence against the candidate.

## Outcome

No accepted value or final answer was recovered.

**Related investigations**  ·  [Backdrop](backdrop.md)  ·  [Misdirection — Part 1](misdirection-part-1.md)
