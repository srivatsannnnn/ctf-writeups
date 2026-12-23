[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Hall of Mirrors

**Audio steganography**  ·  **Rejected**

Distinguish the intended message from misleading traces in the atrium recording.

**Materials**  ·  `hall-of-mirrors.zip`

## Investigation

A spectral image between 19 minutes 40 seconds and 20 minutes 45 seconds showed a structured clue. Another apparently complete answer failed the player’s check.

The interval of interest spans 65 seconds. A clue visible in frequency space gave a reason to inspect that section separately from the audible recording. A later audit found that several earlier checks examined only the first 32 to 256 bytes of their output. Their failure could not establish that the rest of the recording was empty.

## Outcome

The tested result was incorrect. Later inspection found no verified replacement.
