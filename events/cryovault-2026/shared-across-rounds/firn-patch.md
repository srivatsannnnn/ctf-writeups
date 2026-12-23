[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# FIRN Patch

**Firmware analysis**  ·  Shared across rounds  ·  **Partial**

Determine whether the cold-store controller could open the vault using evidence from a retired bench unit.

**Materials**  ·  `patchd`

## Investigation

The bench test passed locally, but the live image changed between sessions. An earlier chat with the same controller and retired image records the same limitation.

Three source notes describe a controller and the same retired image. The bench result was reproducible, but each connection supplied a changing live image with a limit of 160 patch queries. Observations from separate sessions could not safely be treated as a single coherent snapshot. That explains why the bench result did not transfer to the field unit.

## Outcome

The live controller did not accept the proposed proof. The complete live image and the release remained unavailable.

**Related investigations**  ·  [Frazil](../finals/frazil.md)  ·  [Rime Scrub](../qualifier/rime-scrub.md)
