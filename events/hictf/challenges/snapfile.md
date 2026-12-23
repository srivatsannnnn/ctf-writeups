[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Snapfile

**Reverse engineering · 59 points · Team October**

**Team solve** · Investigation notes · [Official October profile](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a)

**Time from event start** · T+1d 12m

Determine what the original snapshot utility recognizes as a valid container.

**Materials**  ·  `snaptool`

## Investigation

The handout supplied only a stripped executable and no sample container. The resulting test artifact was evaluated by the original utility, which printed its embedded label and exited successfully.

There was no known-good file to compare with a failing example. The investigation identified a 104-byte container with a fixed 40-byte header, leaving 64 bytes beyond it. The resulting file was passed back to the unmodified snaptool. Its output and exit status agreed, providing a direct check on the format interpretation.

## Original investigation

The original program returned exit code zero. This was a local check.

## Team result

The [published results](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a) confirm that October solved **Snapfile** for 59 points. The event profile credits the team.
