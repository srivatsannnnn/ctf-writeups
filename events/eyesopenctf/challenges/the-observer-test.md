[All events](../../../README.md) · [EyesOpenCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# The Observer Test

**Reverse engineering**  ·  **Accepted**

Locate the Directorate seal in the courier’s message and verify it with the event platform.

**Materials**  ·  `quiet_relay.zip`

## Investigation

The candidate came from the courier binary. The event platform acknowledged the fragment and confirmed its relay to NORA-7.

The bare links in the initial brief failed. The attachments on the event card resolved correctly and matched the local copies byte for byte. Two independent readings of the ELF agreed on a 25-byte candidate. The acknowledgement described a fragment sent to NORA-7, tying the submission to this challenge rather than another item in the same storyline.

## Outcome

The event checker explicitly marked the submission correct.

**Related investigations**  ·  [Permission to Open](permission-to-open.md)
