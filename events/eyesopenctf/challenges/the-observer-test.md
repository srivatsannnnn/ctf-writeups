[All events](../../../README.md) · [EyesOpenCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# The Observer Test

**Reverse engineering · 0 points · battlemaker**

**Accepted** · Investigation notes · [CTFd team record](https://eyesopenctf26-094858-91fd03.ctf.ctffactory.com/teams/141) · Challenge 17

**Solve time** · 20 November 2026 at 20:06 IST (UTC+05:30)

Locate the Directorate seal in the courier’s message and verify it with the event platform.

**Materials**  ·  `quiet_relay.zip`

## Investigation

The candidate came from the courier binary. The event platform acknowledged the fragment and confirmed its relay to NORA-7.

The bare links in the initial brief failed. The attachments on the event card resolved correctly and matched the local copies byte for byte. Two independent readings of the ELF agreed on a 25-byte candidate. The acknowledgement described a fragment sent to NORA-7, tying the submission to this challenge rather than another item in the same storyline.

## Outcome

The event checker explicitly marked the submission correct.

**Related investigations**  ·  [Permission to Open](permission-to-open.md)

The solve appears in CTFd with a final value of **0 points**. It counts toward the 31 solves.
