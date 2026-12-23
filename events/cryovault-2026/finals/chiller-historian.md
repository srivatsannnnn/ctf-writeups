[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Chiller Historian

**Industrial control systems**  ·  Finals  ·  **Partial**

Reconstruct the defrost log expected at the end of an acceptance test.

**Materials**  ·  `FH-GW_notes.txt`  ·  `CV_CH3_FC200.st`

## Investigation

The supplied controller export was revision 3.7.1. The live unit ran 3.8.4 and produced a different sequence of scheduled events.

A schedule reconstructed from the export could be internally consistent and still disagree with the actual acceptance run. Comparing the revision identifiers explained why repeated filings based on the export were unreliable. The remaining disagreement concerned intervals in the observed event sequence. A complete sequence from the live revision was never validated.

## Outcome

The proposed filings failed. The record ends while the interval scheduling discrepancy is still under investigation.
