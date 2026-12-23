[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Ghost in RAM

**Forensics · 63 points · Team October**

**Team solve** · Investigation notes · [Official October profile](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a)

**Time from event start** · T+1d 16m

Identify what survived in the Linux memory image after the host was wiped.

**Materials**  ·  `ghost-in-ram.zip`

## Investigation

A structured record in anonymous process memory yielded a message. Two prominent readable strings were decoys. The archive hash matched the supplied value.

Two strings were easy to locate in printable output. The more useful lead was a structured GVM1 object in an anonymous memory region belonging to process 130. That context tied the record to a running process. A second reconstruction reproduced the result, giving it support that the two free-standing strings lacked.

## Original investigation

The recovery was local and the transcript explicitly records no submission.

**Related investigations**  ·  [Memory Liar](memory-liar.md)

## Team result

The [published results](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a) confirm that October solved **Ghost in RAM** for 63 points. The event profile credits the team.
