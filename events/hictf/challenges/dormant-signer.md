[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Dormant Signer

**Blockchain · 58 points · Team October**

**Team solve** · Investigation notes · [Official October profile](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a)

**Time from event start** · T+1d 41m

Identify the production authorizer’s escrow record after decommissioning.

**Materials**  ·  `dormant-signer.zip`

## Investigation

The initial reconstruction was rejected twice. A later note proposed an event-specific formatting correction based on other challenges, without evidence that this resolved the disagreement.

Readable escrow content appeared to end with two zero bytes. The two submitted representations both failed, so readability and trailing-byte handling were insufficient to settle the expected representation. A later comparison with the event’s naming convention suggested a different wrapper. That was a new hypothesis, for which no new checker verdict survives.

## Original investigation

The original submissions failed. The revised candidate remained untested.

## Team result

The [published results](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a) confirm that October solved **Dormant Signer** for 58 points. The earlier checkpoint above predates that confirmation.
