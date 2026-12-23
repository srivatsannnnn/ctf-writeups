[All events](../../../README.md) · [Sherlock CTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Ticketmaster

**Network forensics**  ·  **Partial**

Identify the file that the fictional vault actually accepted.

**Materials**  ·  `capture.pcap`

## Investigation

The capture contained a series of numbered DNS fragments with apparent parity data. Reconstruction was still in progress when the notes ended.

The investigation started with the apparent encrypted connection in a network capture. A second trail in DNS contained numbered pieces from the workstation. Some pieces looked redundant, so blindly joining everything in arrival order would have mixed potential recovery information with file content. The distinction between reconstructing a candidate and showing the vault received it remained open.

## Outcome

The record contains neither a complete file nor a vault acceptance response.
