[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Tasmota Vault

**Hardware · 56 points · Team October**

**Team solve** · Investigation notes · [Official October profile](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a)

**Time from event start** · T+1h 26m

Identify the valid sealed record from a retired farm gateway’s flash and broker capture.

**Materials**  ·  `tasmota_vault.zip`

## Investigation

The two rotation epochs supplied a useful comparison. The older epoch failed authentication while the newer one passed against the preserved record.

The gateway’s LittleFS partition contained a Berry agent and vault data. The broker recording added a timeline that the flash contents alone lacked. Comparing the retained record against both rotation periods gave one negative and one positive check. The older period served as a control for the newer result. No live enrollment service was required.

## Original investigation

The evidence supports the newer epoch. This challenge was explicitly designed for offline verification.

**Related investigations**  ·  [C3 Vault](c3-vault.md)

## Team result

The [published results](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a) confirm that October solved **Tasmota Vault** for 56 points. The event profile credits the team.
