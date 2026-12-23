[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Ghosts in the Bulb

**Forensics**  ·  Qualifier  ·  **Local check**

Identify the hidden message in a smart-home traffic capture.

**Materials**  ·  `topology.md`  ·  `MQTT capture`

## Investigation

The first pass found an 88-byte stream in the bedroom light traffic and stopped there. The later report describes an independent timing signal from another device and explains why the busiest bulb was a distraction.

The topology described twelve devices publishing MQTT telemetry. The report counted 4,258 packets, 24 streams and 4,198 publications. Bedroom and studio bulb traffic contributed 952 and 720 messages respectively. Traffic volume helped prioritize review but was a poor guide to where independent timing information survived. The 88-byte observation from the early chat remains a partial finding in its own right.

## Outcome

The team report records recovery from the supplied capture. The first pass established only the first stream. Its later discussion of outside material leaves individual attribution unclear.

**Team October** · battlemaker · Report entry 34 · pp. 221–225

**Tools recorded in the report** · Python · Scapy · PowerShell
