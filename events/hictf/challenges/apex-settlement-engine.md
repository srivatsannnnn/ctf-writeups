[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Apex Settlement Engine

**Binary exploitation**  ·  **Service response**

Assess the fictional vault’s settlement guarantees and determine whether the live challenge completed.

**Materials**  ·  `pwn-apex-engine.zip`

## Investigation

The initial attempt stopped during secure connection setup. The follow-up records a later successful service session, resolving the earlier connectivity issue.

The matching handout and settlement objective tie the two accounts together. The first connection failed during TLS setup, before the engine could make any application decision. The follow-up established a working session. The underlying question concerned whether a balance observation remained valid when settlement completed later, a distinction obscured in the first connection log.

## Outcome

The live engine returned a result. The two source chats describe the same challenge.
