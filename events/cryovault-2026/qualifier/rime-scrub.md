[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Rime Scrub

**Firmware analysis**  ·  Qualifier  ·  **Partial**

Investigate a controller paired with a decommissioned bank image.

**Materials**  ·  `README.txt`  ·  `bench.img`  ·  `scrubd`

## Investigation

The live rig restarted for each connection. The available observations changed between sessions and could not establish a stable bank state.

An earlier connection and a later connection described different initial conditions. Each fresh start made it unsafe to combine their readings into a single state for the bank. The retired image provided a reference for the investigation, but the changing live observations never established that it represented the active unit.

## Outcome

The protected vault remained closed. No verified release was recorded.

**Related investigations**  ·  [FIRN Patch](../shared-across-rounds/firn-patch.md)  ·  [Frazil](../finals/frazil.md)
