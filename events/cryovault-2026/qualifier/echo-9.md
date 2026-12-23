[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# ECHO-9

**IoT**  ·  Qualifier  ·  **Local check**

Reconstruct the gateway’s diagnostic event after a watchdog reset.

**Materials**  ·  `uart_capture.log`  ·  `incident_note.txt`  ·  `maintenance_update.ota`  ·  `gateway_traffic.pcap`  ·  `echo9_firmware.bin`  ·  `echo9_eeprom.bin`

## Investigation

The EEPROM contained several plausible records. The valid commit and serial console evidence established which state survived the reset. The team correlated it with the diagnostic section of the supplied update.

The incident bundle included firmware, EEPROM, UART output, gateway traffic, an update and a note. A clock reading just 37 seconds after the Unix epoch suggested reset-relative time. Aligning the serial evidence with the retained EEPROM commit gave a stronger ordering than sorting timestamps. The MQTT capture and diagnostic section of the update supplied additional context.

## Outcome

The report describes checking the reconstructed event against the device artifacts. The account names the same retained state.

**Team October** · battlemaker · Report entry 53 · pp. 331–335

**Tools recorded in the report** · Python · Scapy · PowerShell · pyelftools · Capstone

**Related investigations**  ·  [GHOST-13](ghost-13.md)  ·  [PHANTOM-15](phantom-15.md)
