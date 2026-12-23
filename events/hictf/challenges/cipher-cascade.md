[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Cipher Cascade

**Encoding**  ·  **Local check**

Interpret the layered transmission and establish that the recovered text fits the original data.

## Investigation

The first three layers were named, while the last one was represented by a question mark. A readable result alone would not establish that the full transformation had been understood.

The archive’s hint gave three of the four operations. Reversal exposed Base64 text, which yielded hexadecimal characters. Interpreting the hex as text left an alphabetic substitution. ROT13 accounted for the remaining letters without changing punctuation. Reapplying those transformations in reverse order recreated the input exactly, including its nonletter characters.

## Outcome

Both the archive checksum and the reconstructed transmission matched locally.
