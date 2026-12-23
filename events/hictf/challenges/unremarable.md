[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Unremarable

**Steganography**  ·  **Partial**

Assess an apparently ordinary image for a concealed message.

**Materials**  ·  `unremarkable.zip`

## Investigation

The handout spells the title Unremarable while the archive uses Unremarkable. A readable message identified itself as a decoy. The first 345 scanline filters formed an unusual pattern whose significance remained uncertain.

The red-channel low bits contained the self-identified decoy. A separate reading of the 345 filter choices as base-five digits produced a 100-byte object, but no independently recognizable message. A comparison of altered pixels also weakened a proposed single-path interpretation because successive points were too far apart.

## Outcome

The archive hash matched, but further examination did not establish an answer.
