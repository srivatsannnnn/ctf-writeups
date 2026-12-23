[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Read Receipt

**Forensics**  ·  Finals  ·  **Local check**

Identify the receipt the client accepted during an interrupted handover.

**Materials**  ·  `read-receipt.zip`

## Investigation

The reconstruction connected the client confirmation to the corresponding server commit in a 24-node ledger. That distinction matters when several records describe the same handover.

A server could record several steps while the connection was interrupted. The client’s CONFIRM identified which server COMMIT mattered. Matching those events before reading the final receipt avoided choosing a later entry simply because it appeared at the end of the ledger. This is an application-level acknowledgement inside the reconstructed incident.

## Outcome

The final receipt passed its authentication check. The client’s acceptance is part of the evidence inside the challenge.
