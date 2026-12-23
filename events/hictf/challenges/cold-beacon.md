[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Cold Beacon

**Reverse engineering · 54 points · Team October**

**Team solve** · Investigation notes · [Official October profile](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a)

**Time from event start** · T+59m

Examine the single Linux executable in the incident evidence package and verify its configuration.

**Materials**  ·  `cold-beacon.zip`

## Investigation

The archive matched the supplied hash. The reconstructed configuration also passed the integrity check embedded in the artifact, providing a separate check on the interpretation.

The executable was a small Nim-built ELF. The archive digest established the identity of the sample before inspection. A separate consistency check came from the configuration format itself. Those checks answer different questions, whether the correct file was examined and whether its configuration was interpreted coherently. No execution of the incident sample was necessary.

## Original investigation

The result was verified offline without running the Linux executable. No scoreboard submission is documented.

## Team result

The [published results](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a) confirm that October solved **Cold Beacon** for 54 points. The event profile credits the team.
