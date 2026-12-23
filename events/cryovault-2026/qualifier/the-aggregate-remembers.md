[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# The Aggregate Remembers

**Machine learning**  ·  Qualifier  ·  **Local check**

Recover the two target examples for the specified client and cohort.

**Materials**  ·  `data.json`  ·  `unlock.py`

## Investigation

The report uses two 16-byte records and requires a particular ordering. The ordering matters even if both records are individually correct. The companion account note records reproduction using the original data.

The challenge’s unit of evidence was the pair associated with one client in acquisition A. The checker expected each fixed-width record in lowercase hexadecimal and the pair in ASCII sort order. An otherwise correct pair in collection order could therefore produce a misleading failure. The privacy finding concerns what several aggregate releases revealed when considered together.

## Outcome

The original unlock program reportedly accepted the ordered pair. The broader privacy lesson is that repeated aggregate releases may reveal individual contributions.

**Team October** · battlemaker · Report entry 29 · pp. 177–187

**Tools recorded in the report** · Python · NumPy

**Related investigations**  ·  [The Deletion Echo](the-deletion-echo.md)  ·  [The Shape of Silence](the-shape-of-silence.md)
