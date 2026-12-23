[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Canonical Sin

**Web**  ·  Qualifier  ·  **Service response**

Review how a capability broker and a vault interpreted the same authorization record.

## Investigation

The writeup compares how two components represent one record. The defensive lesson is to agree on a single validated interpretation before making an access decision.

The 500-point case placed the decision across two components. The broker’s view explained why a capability looked valid at issuance. The vault’s interpretation determined the resulting application state. A useful defensive regression check is whether both components agree on the identity and scope of every accepted record, including records that admit more than one representation.

## Outcome

The report attributes the result to a response from the deployed vault. No independent scoreboard verdict appears.

**Team October** · battlemaker · Report entry 46 · pp. 300–305

**Tools recorded in the report** · Python
