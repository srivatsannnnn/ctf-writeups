[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Resurrection

**Forensics · 59 points · Team October**

**Team solve** · Investigation notes · [Official October profile](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a)

**Time from event start** · T+1h 55m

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

## Original investigation

All five segments were recovered and checked locally. The earlier three-segment status is superseded.

## Team result

The [published results](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a) confirm that October solved **RESURRECTION (Operation Eclipse Void)** for 59 points. The event profile credits the team.
