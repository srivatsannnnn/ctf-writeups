[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Cipher

**Mobile**  ·  **Local check**

Determine whether a recovered record belonged to the Android vault.

**Materials**  ·  `cipher.zip`

## Investigation

The transcript records a successful application check and consistent authentication across all 64 records. One record contained a spelling anomaly that was preserved as evidence.

The application’s own verifier gave one check. Consistency across the full vault gave a second, much broader one. Record 47 stood out because its wording included an apparent typo. Correcting the spelling during transcription would have silently changed the record, so the original spelling was treated as evidence.

## Outcome

Local verification covered the full set of records. No scoreboard confirmation appears.
