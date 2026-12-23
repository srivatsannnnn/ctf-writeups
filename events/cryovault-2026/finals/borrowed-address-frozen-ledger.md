[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Borrowed Address — Frozen Ledger

**Forensics**  ·  Finals  ·  **Local check**

Reconstruct the closing batch that went missing when the ledger host failed.

**Materials**  ·  `borrowed-address.zip`  ·  `closing.fld (reconstruction)`

## Investigation

The incident bundle preserved the runtime, file format and host evidence. The reconstructed FLD2 batch contained 167 rows in 6,688 bytes.

The recovery target was a complete closing.fld file, so the check had to extend beyond reading plausible ledger entries. The FLD2 identifier, record count and total byte count described the structure of the candidate. Comparing the digest then tested the exact byte representation, catching differences that a row-by-row visual inspection could miss.

## Outcome

The investigation reports a successful structure check and digest match on the reconstructed file.
