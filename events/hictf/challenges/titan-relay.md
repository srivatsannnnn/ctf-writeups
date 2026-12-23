[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Titan Relay

**Binary exploitation · 65 points · Team October**

**Team solve** · Investigation notes · [Official October profile](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a)

**Time from event start** · T+1d 21m

Establish whether the relay console produced the intended completion result.

**Materials**  ·  `titan-relay.zip`

## Investigation

The recorded test covered both the supplied executable and the hosted instance, distinguishing a local test from the actual service result.

The local console established the normal shape of a session and the kind of output the program could produce. A later interaction with the hosted relay provided the result recorded here. Keeping those environments separate avoids treating an output observed in a supplied test executable as a response from the remote service.

## Original investigation

The live relay returned the result. No scoreboard receipt appears.

## Team result

The [published results](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a) confirm that October solved **Titan Relay** for 65 points. The event profile credits the team.
