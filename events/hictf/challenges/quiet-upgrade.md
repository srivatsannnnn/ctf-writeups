[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Quiet Upgrade

**Blockchain · 64 points · Team October**

**Team solve** · Investigation notes · [Official October profile](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a)

**Time from event start** · T+1d 26m

Determine whether a private settlement chain met the reserve threshold in the challenge brief.

**Materials**  ·  `quiet-upgrade.zip`

## Investigation

The instance recorded a zero reserve against a target below one percent. Its own completion indicator and the separate instance checker agreed.

The challenge specified a strict inequality. A remaining reserve of zero was unambiguously below the threshold, avoiding any rounding question at the one-percent boundary. A second check came from the instance-level completion response. Both observations concern the private challenge deployment and establish no activity outside that environment.

## Original investigation

The private-chain checker returned the result. The record does not establish a competition scoreboard submission.

## Team result

The [published results](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a) confirm that October solved **Quiet Upgrade** for 64 points. The event profile credits the team.
