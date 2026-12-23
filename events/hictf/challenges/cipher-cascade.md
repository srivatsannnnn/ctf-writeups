[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Cipher Cascade

**Cryptography · 52 points · Team October**

**Team solve** · Investigation notes · [Official October profile](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a)

**Time from event start** · T+59m

Interpret the layered transmission and establish that the recovered text fits the original data.

## Investigation

The first three layers were named, while the last one was represented by a question mark. A readable result alone would not establish that the full transformation had been understood.

The archive’s hint gave three of the four operations. Reversal exposed Base64 text, which yielded hexadecimal characters. Interpreting the hex as text left an alphabetic substitution. ROT13 accounted for the remaining letters without changing punctuation. Reapplying those transformations in reverse order recreated the input exactly, including its nonletter characters.

## Original investigation

Both the archive checksum and the reconstructed transmission matched locally.

## Team result

The [published results](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a) confirm that October solved **Cipher Cascade** for 52 points. The event profile credits the team.
