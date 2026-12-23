[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# DeadBit Thermostat

**Embedded forensics**  ·  Finals  ·  **Local check**

Identify the last committed journal entry after a thermostat lost power during a write.

**Materials**  ·  `deadbit-thermostat.zip`

## Investigation

The evidence included flash, firmware, a cold memory image and a voltage trace. The reconstruction identified epoch 0000 as the last committed record.

There were several competing notions of recency after the interrupted write. Flash records described persistent state, the cold image showed a point in memory and the voltage trace supplied context for the interruption. An epoch labeled zero was therefore not automatically an empty slot. The readable, authenticated archive corroborated the selected commit.

## Outcome

The associated archive passed its authentication check and yielded readable contents.
