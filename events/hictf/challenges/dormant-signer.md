[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Dormant Signer

**Blockchain**  ·  **Unverified**

Identify the production authorizer’s escrow record after decommissioning.

**Materials**  ·  `dormant-signer.zip`

## Investigation

The initial reconstruction was rejected twice. A later note proposed an event-specific formatting correction based on other challenges, without evidence that this resolved the disagreement.

Readable escrow content appeared to end with two zero bytes. The two submitted representations both failed, so readability and trailing-byte handling were insufficient to settle the expected representation. A later comparison with the event’s naming convention suggested a different wrapper. That was a new hypothesis, for which no new checker verdict survives.

## Outcome

The original submissions failed. The revised candidate remained untested.
