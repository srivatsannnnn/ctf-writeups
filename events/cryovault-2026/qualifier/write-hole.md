[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Write Hole

**Forensics**  ·  Qualifier  ·  **Local check**

Restore a missing record after an interrupted RAID5 write.

**Materials**  ·  `bay0.img`  ·  `bay1.img`  ·  `bay2.img`

## Investigation

The parity reconstruction recovered almost the entire record. A recorded write intent supplied an independent reference for what should have been written. The report identifies a single-byte discrepancy in record 3.

The NAS evidence consisted of three images, bay0.img through bay2.img. An ext4 superblock signature helped anchor the filesystem layout. The interrupted update left parity and the intended data inconsistent at one byte. The recorded intent supplied a reason to prefer the corrected byte in record 3, and the complete digest provided a check beyond the repaired location.

## Outcome

The repaired copy matched the full expected digest and passed the separate authentication check. Both checks support the correction.

**Team October** · battlemaker · Report entry 45 · pp. 294–299

**Tools recorded in the report** · Python · NumPy · PowerShell

**Related investigations**  ·  [Frost Ledger](frost-ledger.md)  ·  [Journal Necromancy](journal-necromancy.md)
