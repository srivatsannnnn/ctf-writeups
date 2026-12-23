[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Journal Necromancy

**Forensics**  ·  Qualifier  ·  **Local check**

Recover evidence of deleted content from a filesystem image.

**Materials**  ·  `NTFS image`

## Investigation

The directory entries gave an incomplete account of what survived. The report found three internally consistent records in data clusters, including one interrupting a set of scratch notes. This explains why relying on the visible filenames was misleading.

The ZIP contained one NTFS image. The boot sector established the sector size, cluster layout and location of the file table before the directory listing was interpreted. The useful evidence survived outside the obvious filenames. One record interrupted otherwise ordinary scratch material, illustrating how a file can contain remnants that its current name and directory entry fail to describe.

## Outcome

The team describes a successful check against the original image. The evidence comes from bytes still present in the image.

**Team October** · battlemaker · Report entry 36 · pp. 234–239

**Tools recorded in the report** · Python · NumPy · pytsk3 · PowerShell

**Related investigations**  ·  [Frost Ledger](frost-ledger.md)  ·  [Write Hole](write-hole.md)
