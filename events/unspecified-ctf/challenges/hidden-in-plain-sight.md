[All events](../../../README.md) · [Unspecified CTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Hidden in Plain Sight

**Image forensics**  ·  **Partial**

Determine whether a gradient image preserved its concealed message.

## Investigation

The file bore a BMP extension but contained a 69,181-byte JPEG. The distinction affects any investigation that depends on recovering the original pixel values.

The mismatch was between the filename and the bytes inside the file. A viewer can display a JPEG under a BMP name while the low-order pixel values have already changed during compression. Renaming it cannot restore them. The requested original, packaged without another image conversion, was missing when the conversation ended.

The opening bytes FF D8 FF E0 and the JFIF identifier identify the received format independently of the extension.

## Outcome

The available copy did not support a reliable result. The original lossless image and event name were absent.
