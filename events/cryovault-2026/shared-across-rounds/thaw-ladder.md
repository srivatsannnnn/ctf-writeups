[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Thaw Ladder

**Industrial control systems**  ·  Shared across rounds  ·  **Service response**

Establish whether a thaw plan awakened Pod 7 on the field controller.

**Materials**  ·  `thaw-ladder.tar`

## Investigation

The 7.2 bench returned a placeholder while the 7.3 field controller initially faulted. A value from an older instance was briefly marked accepted, then the participant corrected that claim.

There are three separate pieces of evidence. The bench supplied a placeholder, an older field instance supplied a value whose acceptance claim was withdrawn, and a new field run reached the requested state. Only the last belongs to the current controller result. Neither the placeholder nor the earlier claim is counted as a solve.

### Controller history

| Environment | Observation | Weight |
| --- | --- | --- |
| Bench 7.2 | Placeholder | Test fixture |
| Older field instance | Initial claim later withdrawn | Excluded from acceptance count |
| Fresh 7.3 field instance | THAWED and a replacement result | Service evidence only |

## Outcome

A fresh field session later reported “THAWED” with a replacement result. Its scoreboard outcome is undocumented.

**Related investigations**  ·  [COLDREAD](../finals/coldread.md)
