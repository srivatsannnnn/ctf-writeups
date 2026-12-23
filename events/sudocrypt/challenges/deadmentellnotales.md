[All events](../../../README.md) · [SudoCrypt](../README.md) · [Outcomes](../../../OUTCOMES.md)

# deadmentellnotales

**Audio forensics**  ·  **Partial**

Recover the message carried by a session-specific audio recording.

## Investigation

Two recordings yielded different partial values, showing that the sessions could not be treated as interchangeable. A second image-like component had a readable header but remained incomplete.

The first extraction left two distinguishable components, a partial value and something recognizable as an image container. A second unlocked run produced a fresh carrier. Comparing corresponding pieces showed that the session mattered. Filling the missing part of one recording with bytes from the other would have created an artifact that neither session supplied.

## Outcome

Neither session yielded the complete material needed to verify an answer.
