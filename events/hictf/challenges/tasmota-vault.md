[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Tasmota Vault

**Hardware forensics**  ·  **Local check**

Identify the valid sealed record from a retired farm gateway’s flash and broker capture.

**Materials**  ·  `tasmota_vault.zip`

## Investigation

The two rotation epochs supplied a useful comparison. The older epoch failed authentication while the newer one passed against the preserved record.

The gateway’s LittleFS partition contained a Berry agent and vault data. The broker recording added a timeline that the flash contents alone lacked. Comparing the retained record against both rotation periods gave one negative and one positive check. The older period served as a control for the newer result. No live enrollment service was required.

## Outcome

The evidence supports the newer epoch. This challenge was explicitly designed for offline verification.

**Related investigations**  ·  [C3 Vault](c3-vault.md)
