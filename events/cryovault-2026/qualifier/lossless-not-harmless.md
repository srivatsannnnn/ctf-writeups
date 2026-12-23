[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Lossless, Not Harmless

**Forensics**  ·  Qualifier  ·  **Local check**

Explain why a valid indexed PNG contained multiple plausible messages.

**Materials**  ·  `mosaic_0417.png`

## Investigation

The decoded pixels did not resolve which message was genuine. The image consisted of nine data chunks. Its compressed representation retained information absent from the rendered picture. Metadata and a visible pixel-level candidate were decoys.

The file mosaic_0417.png was a 256 × 300 indexed image with a 768-byte palette. Inflating the nine IDAT chunks yielded exactly 77,100 bytes, one filter byte and 256 indices per row. That accounts for the entire displayed raster. The remaining distinction lay in how the data had been represented before inflation, explaining why rendering the file discarded useful evidence.

### Checking the decoded size

~~~python
width, height = 256, 300
palette_bytes = 256 * 3
row_size = 1 + width  # one filter byte followed by the palette indices
assert palette_bytes == 768
assert row_size * height == 77_100
~~~

That size check explains the full raster. It leaves the choice of representation in the compressed stream unconstrained.

## Outcome

The report records a successful integrity check on the recovered content. That check distinguishes the selected result from the competing messages.

**Team October** · battlemaker · Report entry 38 · pp. 244–249

**Tools recorded in the report** · Python · Pillow · zlib
