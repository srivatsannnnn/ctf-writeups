[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Titan Relay

**Binary exploitation**  ·  **Service response**

Establish whether the relay console produced the intended completion result.

**Materials**  ·  `titan-relay.zip`

## Investigation

The recorded test covered both the supplied executable and the hosted instance, distinguishing a local test from the actual service result.

The local console established the normal shape of a session and the kind of output the program could produce. A later interaction with the hosted relay provided the result recorded here. Keeping those environments separate avoids treating an output observed in a supplied test executable as a response from the remote service.

## Outcome

The live relay returned the result. No scoreboard receipt appears.
