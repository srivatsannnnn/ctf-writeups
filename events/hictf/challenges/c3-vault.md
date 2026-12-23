[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# C3 Vault

**Hardware · 59 points · Team October**

**Team solve** · Investigation notes · [Official October profile](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a)

**Time from event start** · T+1h 11m

Verify the retired ESP32-C3 gateway against its enrollment service.

**Materials**  ·  `c3_vault.zip`

## Investigation

The lab preserved both flash and a register snapshot. The brief reserved the final result for the live verifier, distinguishing this case from the offline Tasmota recovery.

The gateway image and register dump describe a device at rest. The enrollment service issued a fresh challenge for each connection, so there was no fixed reply in the archive that could stand in for the final exchange. The positive verifier decision belongs to the live part of the investigation. Tasmota Vault used a different acceptance criterion.

## Original investigation

The live verifier accepted the gateway and returned a result. Scoreboard acceptance is undocumented.

**Related investigations**  ·  [Tasmota Vault](tasmota-vault.md)

## Team result

The [published results](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a) confirm that October solved **C3 Vault** for 59 points. The event profile credits the team.
