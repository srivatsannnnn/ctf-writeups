[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Broken Signals

**Forensics · 53 points · Team October**

**Team solve** · Investigation notes · [Official October profile](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a)

**Time from event start** · T+1h 03m

Recover a message from an artifact that standard applications could not open.

## Investigation

The archive matched the supplied checksum. Four overwritten bytes obscured a PNG signature. Restoring the header produced a 400-by-300 image with nine valid chunk checksums.

The first eight bytes of broken_signal.dat were 00 00 00 00 0D 0A 1A 0A. The last four already matched the PNG signature. Replacing only the initial zeros with 89 50 4E 47 preserved the rest of the file. Nine successful chunk checks gave independent evidence that the image data had survived intact and the damage was confined to recognition.

### A minimal repair on a copy

The following example shows the byte-level repair. It checks the damaged signature first and leaves the original file unchanged.

~~~python
from pathlib import Path
from io import BytesIO
from PIL import Image

raw = Path("broken_signal.dat").read_bytes()
assert raw[:8] == bytes.fromhex("00 00 00 00 0D 0A 1A 0A")
repaired = bytes.fromhex("89 50 4E 47") + raw[4:]
assert repaired[4:] == raw[4:]
with Image.open(BytesIO(repaired)) as im:
    assert im.format == "PNG" and im.size == (400, 300)
    im.verify()
~~~

This illustrates the signature and image checks. The reported nine-chunk count came from the original investigation.

## Original investigation

The repaired image displayed the message. It is distinct from the packet capture in Ghost in the Wire.

**Related investigations**  ·  [Ghost in the Wire](ghost-in-the-wire.md)

## Team result

The [published results](https://ctf.hiddeninvestigations.net/profile/0289568d-d0f7-47b8-a5d6-73dd663ac29a) confirm that October solved **Broken Signals** for 53 points. The event profile credits the team.
