[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# GHOST-13

**IoT**  ·  Qualifier  ·  **Local check**

Identify the committed PLC program and the diagnostic state after a brownout.

**Materials**  ·  `plc_traffic.pcap`  ·  `uart_log.txt`  ·  `plc_program.bin`  ·  `plc_firmware.bin`  ·  `field_service_excerpt.txt`  ·  `alarm_buzzer.wav`

## Investigation

Slot 5 survived the journal and slot integrity checks. Some later-looking entries were corrupt. A conflicting duplicate in the network trace also failed a checksum. The report then documents six changed regions in the firmware update.

The UART log tied the incident to a power interruption. The program image and journal identified the last coherent PLC slot, while the traffic capture contained a conflicting duplicate. Its failed checksum explained why a later-looking network record was a poor substitute for the committed copy. The update review then accounted for all six revised regions.

## Outcome

The report records checking the updated sections after reconstruction. The account agrees on the active slot and final outcome.

**Team October** · battlemaker · Report entry 55 · pp. 344–352

**Tools recorded in the report** · Python · NumPy · Scapy · PowerShell

**Related investigations**  ·  [ECHO-9](echo-9.md)  ·  [PHANTOM-15](phantom-15.md)
