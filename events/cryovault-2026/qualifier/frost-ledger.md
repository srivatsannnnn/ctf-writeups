[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Frost Ledger

**Forensics**  ·  Qualifier  ·  **Local check**

Read a live record from a registry after the vendor removed the record-reading commands.

**Materials**  ·  `registry.fvr`  ·  `fvrctl`

## Investigation

The available utility still exposed structural information. The report compares candidate root slots, distinguishes the active tree from stale copies and follows a record that extends onto overflow pages. A readable fragment alone would not identify the active value.

The surviving registry was 12,582,912 bytes, exactly 12 MiB. The accompanying fvrctl was a stripped, statically linked x86-64 executable. Its remaining structural output gave a way to compare roots before following any candidate record. The selected tree also had to account for the bytes stored outside the first page. The reconstructed reader produced the same result on a second pass.

## Outcome

The selected slot, page checksums and assembled length all passed the local checks. The report explicitly leaves remote acceptance unconfirmed.

**Team October** · battlemaker · Report entry 33 · pp. 211–220

**Tools recorded in the report** · Python · fvrctl · zlib

**Related investigations**  ·  [Journal Necromancy](journal-necromancy.md)  ·  [Write Hole](write-hole.md)
