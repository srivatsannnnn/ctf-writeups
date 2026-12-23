[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Rime — Pressure gauge

**Binary exploitation**  ·  Finals  ·  **Service response**

Investigate the looping pressure-gauge service on the vault’s rime layer.

## Investigation

The account identifies a pressure-reading interface, distinct from the Rime Seal interlock and Rime Witness logger.

The interface repeatedly supplied pressure readings instead of issuing an attestation or consulting a witness record. That behavior identifies which of the three Rime tasks the notes cover. Repeating the result after reconnecting reduced the chance of mistaking a single session’s transient output for the intended service response.

## Outcome

The reported result was reproduced on two fresh connections. No competition response was preserved.

**Related investigations**  ·  [Rime Seal](rime-seal.md)  ·  [Rime Witness](rime-witness.md)
