[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Palimpest

**Reverse engineering**  ·  Qualifier  ·  **Local check**

Identify the seal for the active restoration job in a small Linux executable.

**Materials**  ·  `palimpsest`

## Investigation

The catalogue included a self-test seal and a superseded seal. The first pass correctly excluded both, but stopped before validating Job 04. The report ties the outcome to the changing state of the restoration press.

The attachment was a 4,200-byte x86-64 Linux ELF. Its catalogue exposed multiple historical entries, including a diagnostic and an obsolete seal. Those were real catalogue records with the wrong job context. Narrowing the evidence to the active job made the press’s evolving state relevant. The successful run in the report goes beyond the stopping point in the earlier chat.

## Outcome

The team records the executable accepting the seal for Job 04. The archive uses the report’s spelling “Palimpest” and retains the distinction from the file named palimpsest.

**Team October** · battlemaker · Report entry 3 · pp. 16–21

**Tools recorded in the report** · Python · PowerShell · Z3 · pyelftools · Capstone · WSL
