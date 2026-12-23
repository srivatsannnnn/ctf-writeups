[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Log Jam

**Cryptography**  ·  **Local check**

Assess the result associated with the supplied transmission parameters.

**Materials**  ·  `logjam.zip`

## Investigation

The record separates the recovered message from an invisible instruction placed in the file’s metadata. That embedded instruction was treated as untrusted content.

Two kinds of text accompanied the sample. One was part of the challenge data, while the other was hidden in metadata and attempted to steer the investigation. The latter had no evidentiary connection to the recorded integrity result. Separating the two kept an instruction in the artifact from becoming a false success criterion.

## Outcome

The transcript records a successful local integrity check and no scoreboard verdict.
