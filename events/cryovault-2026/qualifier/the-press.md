[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# the-press

**Reverse engineering**  ·  Qualifier  ·  **Local check**

Establish which input produces the press’s stored comparison value.

**Materials**  ·  `chall`

## Investigation

The 36-byte target represents the output of an adaptive encoding step. Reading those bytes as the original input would conflate two stages of the program.

The 10,912-byte x86-64 ELF requested exactly 32 input bytes. A 36-byte comparison object initially appeared inconsistent with that interface. The encoder accounted for the size difference. The analysis environment lacked WSL and its available disassembler could not recognize the ELF, so matching the encoded bytes was the strongest test available in that environment.

## Outcome

The recreated encoder produced an exact byte match. The author says WSL was unavailable, so the original executable was never launched in that environment.

**Team October** · battlemaker · Report entry 4 · pp. 22–24

**Tools recorded in the report** · Python · PowerShell · pyelftools · Capstone · readelf
