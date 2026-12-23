[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# The Last Committed Message

**Forensics**  ·  Qualifier  ·  **Local check**

Recover a note and attachment as they existed at the acknowledged export.

**Materials**  ·  `SQLite database`  ·  `WAL`  ·  `Export log`

## Investigation

The same export identifier appeared in a timeout and an acknowledgement. The report identifies the committed operation corresponding to the acknowledgement. The snapshot at WAL frame 455 contains the operation, note and attachment together.

The timeout and the acknowledgement referred to different operations under a shared export identifier. The SQLite log contained a 32-byte header and a 24-byte header on each page frame. Reconstructing the committed view at the acknowledgement kept the note and attachment on the same revision. A digest check on the attachment and the recorded destination constrained the reconstruction further.

## Outcome

The investigation and report agree on revision 5. The supplied checker accepted the reconstructed fields, including the attachment digest and destination.

**Team October** · battlemaker · Report entry 43 · pp. 280–284

**Tools recorded in the report** · Python · SQLite · PowerShell

**Related investigations**  ·  [End Mark](end-mark.md)
