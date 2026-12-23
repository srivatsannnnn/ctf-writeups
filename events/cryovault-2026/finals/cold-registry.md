[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Cold Registry

**Forensics**  ·  Finals  ·  **Unverified**

Reconstruct the release associated with a deleted replication job from the registry image and logs.

**Materials**  ·  `frost-n04-cold.tar.gz`

## Investigation

The first reconstruction used 48 receipts, but four transfers had replayed after controller restarts. Their later committed receipts changed the result.

A watchdog restart could produce several receipts for one logical transfer. The replacement commits were unusually short-lived in the index, appearing in just one root before another segment began. Tracking the later committed versions changed four of the 48 choices. That resolves a flaw in the first reconstruction without proving the revised release correct.

## Outcome

The participant rejected the first answer. The revised reconstruction remained offline and was never checked with escrow.
