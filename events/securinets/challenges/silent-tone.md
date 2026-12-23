[All events](../../../README.md) · [Securinets](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Silent Tone

**Forensics**  ·  **Rejected**

Determine what the captured beacon and bench log concealed.

**Materials**  ·  `capture.sal`  ·  `bench.pcap`

## Investigation

The channel label contained nonprinting characters and the metadata also included an untrusted instruction. Later tests of the radio recording produced inconsistent identifiers.

The first lead came from a channel label rather than the waveform. Its hidden characters looked intentional, but the bench log also carried misleading text. In the later signal analysis, unsigned arithmetic made a bad comparison look like a match. Fixing the signedness error removed that result. No stable beacon identity survived the correction.

## Outcome

The metadata answer was a decoy. No replacement passed verification.
