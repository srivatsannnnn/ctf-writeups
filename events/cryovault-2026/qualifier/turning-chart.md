[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Turning Chart

**Reverse engineering**  ·  Qualifier  ·  **Local check**

Identify the correct course for an executable containing a retired dial.

**Materials**  ·  `turning_chart`

## Investigation

The visible dial was labelled obsolete. The embedded chart marker and a separate route description pointed to the active validation routine. The report distinguishes a plausible phrase from the full input the program actually checks.

The Linux executable was statically linked and stripped. Its help display exposed an attractive dial, but the challenge itself marked that display as retired. The chart and route belonged to the current instrument. The decisive comparison used the complete proposed course in the supplied executable, which is stronger evidence than a phrase that happened to fit the retired display.

## Outcome

The original binary produced a success message.

**Team October** · STAYLEZOMBIE · Report entry 8 · pp. 35–37

**Tools recorded in the report** · readelf · objdump
