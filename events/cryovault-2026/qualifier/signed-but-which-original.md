[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Signed, But Which Original?

**Forensics**  ·  Qualifier  ·  **Local check**

Establish the provenance of an edited asset from its signed history.

**Materials**  ·  `case.json`  ·  `Evidence log`

## Investigation

Several candidate histories contained valid signatures. The relevant cutoff was a 46-record primary snapshot. Applying later revocations to an earlier snapshot incorrectly removed one valid derivative.

The 1,821-byte case description set the decision rules. A 12,786-byte log preserved the candidate histories. The checker required six ordered fields, including the derivative’s digest, its manifest and a chain from original capture to derivative. Applying the trust decisions at the correct time was essential before selecting those fields. A valid signature on one manifest did not settle its ancestry.

## Outcome

Only one ancestry remained consistent with the selected snapshot and the transformations it recorded. The supplied local checker confirmed that selection.

**Team October** · battlemaker · Report entry 40 · pp. 255–264

**Tools recorded in the report** · Python
