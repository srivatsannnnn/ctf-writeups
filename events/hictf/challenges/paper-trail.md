[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Paper Trail

**Document forensics**  ·  **Local check**

Explain why an archived PDF contained evidence absent from the displayed pages.

**Materials**  ·  `PDF document`

## Investigation

Additional content streams on pages 3, 6 and 9 affected text positioning without displaying new words. The concealed record had a recognizable marker, a length field and an internal checksum.

The PDF used invisible text mode, written as 3 Tr, alongside TJ arrays containing empty strings and numeric offsets. A text extractor saw almost nothing because the numbers normally move the text position. Comparing the additional streams on every third page exposed their pattern. The marker established the boundary, and the stored length and checksum independently checked the reading.

## Outcome

The recovered 40-byte content matched the stored checksum. This is an artifact-level verification.

**Related investigations**  ·  [The Alphabet That Wasn't There · CryoVault 2026](../../cryovault-2026/qualifier/the-alphabet-that-wasnt-there.md)
