[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# PHANTOM-15

**IoT**  ·  Qualifier  ·  **Local check**

Explain why the gateway missed an event present in three wireless captures.

**Materials**  ·  `Three PCAPNG files`  ·  `Scope traces`  ·  `Qualification vectors`  ·  `Service notes`

## Investigation

The gateway displayed a shortened identifier. Two distinct full message identifiers shared that shortened value, so the event history appeared to contain a duplicate. The transport record showed separate events.

Three independent sniffer files were accompanied by scope data, qualification vectors and an incident report. The measurement archive contained 4,400 traces with 344 samples each across sessions 31 and 32. Comparing the complete transport identifiers resolved the apparent duplication. The gateway had discarded a distinction that the captured messages still preserved.

## Outcome

The report ties the recovered diagnostic event to the supplied captures. The gateway’s abbreviated log alone would have led to a different conclusion.

**Team October** · battlemaker · Report entry 56 · pp. 353–356

**Tools recorded in the report** · Python · NumPy · PowerShell

**Related investigations**  ·  [ECHO-9](echo-9.md)  ·  [GHOST-13](ghost-13.md)
