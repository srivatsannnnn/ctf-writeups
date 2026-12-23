[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# The Alphabet That Wasn't There

**Forensics**  ·  Qualifier  ·  **Local check**

The first reading of a damaged PDF produced exactly 256 symbols, enough to fill the requested 16 × 16 grid. The supplied checker rejected it. The eventual explanation lay in the last instruction used to paint the page.

## Was this the right document?

The handout paired a damaged document with a reference sheet containing 16 custom symbols. The brief identified the required document by a case identifier in its catalog, the object at the root of the PDF's structure.

Three observations narrowed the problem before any more symbols were transcribed.

| Observation | Consequence for the investigation |
| --- | --- |
| Two copies of the handout had identical file digests and passed archive integrity checks. | Downloading the second copy had preserved the same evidence. |
| More PDF objects followed the second end-of-file marker. | Stopping at that marker would omit material needed to identify the document. |
| An earlier catalog carried a different case identifier. | The catalog recovered by PyMuPDF was the one that matched the brief. |

The page also specified a 90° display rotation. The brief defined reading order in the page's original coordinate system. Rows therefore followed decreasing baseline height, and columns followed increasing horizontal position. An individual symbol could also turn independently without changing its meaning.

## A complete grid can hide another grid

The reference sheet used Type 3 glyphs, custom drawings embedded in the PDF. Matching those drawings to the visible cells produced a plausible transcription. The account notes preserve the failed local check. The October report documents what changed when the investigation moved from the rendered image to the drawing instructions.

The PDF drew the grid inside a reusable group of instructions called a form. At the very end, that form invoked another one. The second form repeated the same pair of actions 14 times.

~~~text
Earlier drawing           Later drawing                 Visible cell
original glyph     →      white rectangle       →       replacement glyph
                          covers the glyph              occupies the same spot
~~~

The original drawing was still present underneath. Counting visible symbols could never expose this substitution because every covered cell received another glyph.

The investigation suppressed only the final form in an in-memory copy. The original file, underlying glyphs, and page coordinates stayed intact. This made it possible to compare two renderings that differed in one controlled way.

## Checking the shapes

The recovered page was rendered at 600 dpi. A 5 × 5 dilation joined small breaks in the ink so that connected-component analysis could separate the symbols. That produced 256 components.

Each component was compared with all 16 reference shapes at four quarter-turn orientations. The comparison used **intersection over union**, the fraction of the combined ink area shared by both shapes. An exact overlap scores 1. The weakest selected match scored **0.93**.

That score described visual similarity. The separate test of the complete evidence came from the supplied local checker.

| Reading | Symbol count | Local outcome |
| --- | ---: | --- |
| Final visible page | 256 | Rejected |
| Underlying grid in the matching catalog | 256 | Passed |

The most useful control was keeping the underlying page fixed while changing a single drawing operation. Both readings met the size requirement. Only one passed the final check. The report documents a successful local rerun, with no recorded platform verdict.

## Evidence from the earlier investigation

The grid held all 256 positions, so merely counting the symbols failed to uncover the error. The page description preserved an earlier drawing underneath the visible layer. Matching those shapes against the reference alphabet gave a way to test the full page independently of the rendered overlay.

The corrected reconstruction found 256 glyphs with a minimum template overlap score of 0.93. The supplied check passed. The original failed reading is retained as an earlier attempt.

**Team October** · battlemaker · Report entry 41 · pp. 265–270

**Tools recorded in the report** · Python · NumPy · SciPy · Pillow · PyMuPDF · Poppler · pypdf · PowerShell

**Related investigations**  ·  [Paper Trail · hiCTF](../../hictf/challenges/paper-trail.md)
