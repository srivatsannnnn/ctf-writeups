[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Ledger

**Reverse engineering**  ·  Qualifier  ·  **Local check**

Check a 16-byte candidate against the Ledger executable.

## Investigation

The two sources describe different verification environments. The written report compares the candidate with a reconstruction of the addition and comparison logic. The account note separately describes running the program.

The stripped x86-64 program read 16 bytes yet compared a computed 64-byte object with a constant in read-only data. This accounts for the different lengths in the two records. A successful comparison of the computed object and an observed program response check different links in that chain. The report’s execution caveat applies to its own environment.

## Outcome

Both records agree on the result. The investigation quotes a success message, while the PDF explicitly says its author did not execute the ELF in that environment.

**Team October** · battlemaker · Report entry 5 · pp. 25–28

**Tools recorded in the report** · Python · pyelftools · Capstone · SymPy
