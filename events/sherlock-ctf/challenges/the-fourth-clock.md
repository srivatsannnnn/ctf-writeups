[All events](../../../README.md) · [Sherlock CTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# The Fourth Clock

**Reverse engineering**  ·  **Local check**

Interpret the four-clock machine and verify the recovered verdict.

## Investigation

The handout described a custom virtual machine with a preserved terminal state. The follow-up records a test of the recovered input against the original Windows executable.

The machine had already completed 1,024 turns. Its final state allowed the sequence of turns to be traced back to a 64-byte starting input. Running that input through the supplied program closed the loop. The later screenshot showed a horizontally scrolled text box, explaining why only part of the entry was visible without establishing how the platform scored it.

## Outcome

The executable returned an acceptance message. A later screenshot concerned the entry field and did not establish a scoreboard verdict.
