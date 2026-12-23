[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Echoes of a Forgotten Canvas

**Steganography · 59 points · Team October**

**Team solve** · Investigation notes · [Official October profile](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a)

**Time from event start** · T+1h 46m

Recover the complete message from the layered image artifact.

**Materials**  ·  `echoes-of-a-forgotten-canvas.zip`

## Investigation

The JPEG supplied only a suffix. After rejection, the extended analysis found that the PNG held 4,500 rows but declared 4,000. The 500 extra rows supplied the missing prefix.

The first path repaired the PNG checksum and followed an appended archive to a JPEG. Extending the JPEG view exposed text below the visible boundary. That explained the suffix but left the beginning missing. Returning to the original PNG revealed a second discrepancy in its decompressed height. The missing rows added 12.5% to the declared image height and supplied the other fragment.

## Original investigation

The two image fragments support a corrected local result. No later checker acceptance is recorded.

## Team result

The [published results](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a) confirm that October solved **Echoes of a Forgotten Canvas** for 59 points. The event profile credits the team.
