[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# The Image That Forgot

**Forensics**  ·  Qualifier  ·  **Local check**

Identify which container served a request at a particular instant.

**Materials**  ·  `Deployment log`  ·  `Image index`  ·  `Registry blobs`

## Investigation

A mutable image tag could point to different content over time. The investigation correlated the registry history, deployment timeline and migration event. Two account conversations describe this same incident.

The deployment history contained 27 JSON Lines entries covering tag changes, activations and failures. The image index identified content, but a tag assignment did not prove that a running container had adopted it. The investigation matched request time to the migration and activation records first, then linked the selected container back to the registry evidence.

The target time of 10:10:08.555 at UTC+05:30 corresponds to 04:40:08.555 UTC. The earlier rollback at 04:25:54 UTC preceded that request by 14 minutes and 14.555 seconds. Comparing the two clocks without normalizing them would have misplaced the request in the deployment timeline.

### Clock comparison

| Event | UTC |
| --- | --- |
| Rollback | 04:25:54.000 |
| Target request | 04:40:08.555 |
| Elapsed time | 00:14:14.555 |

## Outcome

Both chats and the report link the chosen service instance to a successful local evidence check. No submission to the competition platform was documented.

**Team October** · battlemaker · Report entry 42 · pp. 271–279

**Tools recorded in the report** · Python
