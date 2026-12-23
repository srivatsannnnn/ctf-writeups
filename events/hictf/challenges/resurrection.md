[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Resurrection

**Disk forensics**  ·  **Local check**

Reassemble five ordered fragments from the damaged volume.

**Materials**  ·  `resurrection.zip`

## Investigation

The first review recovered positions two, three and five from filesystem structures. The follow-up adds the missing executable overlay and event-log evidence, bringing the set to five.

Positions two, three and five came from NTFS runlist lengths, gaps in journal timestamps and orphaned allocation-bitmap bits. The marker for the third position had one inconsistent character, although its content was readable. A second pass identified data in an executable overlay and 32-bit character values in an event-log record. Together those filled the two gaps.

### What changed between passes

| Evidence | Contribution |
| --- | --- |
| NTFS runlist lengths | Second segment |
| Journal timestamp intervals | Third segment, with a discrepancy in its ordinal marker |
| Orphan allocation bits | Fifth segment |
| Executable overlay and binary event-log data | Two outstanding segments recovered on review |

## Outcome

All five segments were recovered and checked locally. The earlier three-segment status is superseded.
