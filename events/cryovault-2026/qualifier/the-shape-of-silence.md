[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# The Shape of Silence

**Machine learning**  ·  Qualifier  ·  **Local check**

A model accepted six inputs and returned one rational number. The challenge asked for 24 predictions in order, each written as a reduced fraction or integer. A very accurate approximation could still fail the entire batch.

The best clue was how the examples had been grouped. Every active capture contained two small clouds of seven points. Seven is exactly the number of coefficients needed to describe an affine function of six variables.

## How close was a single curve?

The data mixed two model versions. Separating them left 18 active captures, or 252 observations, plus 16 additional examples called anchors. The older version contributed another 56 observations.

The first experiment fit a single polynomial to all 252 active observations. Each design matrix had full column rank. The errors below are rounded from the October report.

| Degree | Terms | Maximum absolute error | Root mean square error |
| ---: | ---: | ---: | ---: |
| 1 | 7 | 28.87136 | 13.11035 |
| 2 | 28 | 2.40693 | 0.87184 |
| 3 | 84 | 0.18942 | 0.05972 |

Increasing the degree improved the fit substantially, yet even the cubic missed some known outputs. These results gave a reason to revisit the sampling pattern. On their own, they could not identify the model.

## What changed across a pair of clouds?

An affine function has a constant offset and a weight for each input. Seven independent equations determine those seven numbers. The report used exact fractions for this step to prevent rounding noise from turning identical coefficients into slightly different ones.

The first active capture illustrates the comparison.

| Local fit | Offset | w₁ | w₂ | w₃ | w₄ | w₅ | w₆ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Cloud A | −19 | −6 | −25 | −6 | −9 | −13 | 18 |
| Cloud B | −13 | −16 | −23 | −2 | −19 | −11 | 26 |
| B − A | 6 | −10 | 2 | 4 | −10 | 2 | 8 |

Fitting the seven points used to determine seven coefficients offers little independent evidence. The stronger observation came from repeating the comparison. The 36 local fits yielded 32 distinct coefficient sets, yet the 18 paired changes reduced to **nine distinct differences**.

## A model with nine hinges

Imagine two straight lines meeting at a bend. On one side, the first line describes the output. On the other side, adding the difference between the lines gives the second line. At the bend the difference is zero.

The same idea applies in six dimensions. Each paired difference defines a boundary where the two local predictions agree. A hinge term contributes on one side of that boundary and vanishes on the other. Looking at the sign of the difference on each cloud identified seven terms that kept the positive part and two that kept the negative part.

Removing the active terms from a known local fit exposed a shared affine base. The result was one model that could be checked against every group.

| Evidence | Exact matches | What it tested |
| --- | ---: | --- |
| Active captures | 252 / 252 | Whether the combined model reproduced every point used in the analysis |
| Additional anchors | 16 / 16 | Whether it also worked outside the paired clouds |
| Earlier model version | 0 / 56 | Whether the older observations belonged in the same fit |

The older group was informative precisely because it disagreed. Combining versions at the start would have obscured a model that explained every recorded active observation.

## What the final check established

The supplied local checker accepted all 24 ordered predictions in their reduced forms. This supports the reconstruction on the requested inputs. Other functions could agree on a finite set of examples, so the evidence leaves the original model's implementation open. No platform verdict is documented.

## Evidence from the earlier investigation

A simple fit looked promising until it was tested on observations outside the fit. The decisive change was to use exact arithmetic throughout and reserve the older samples as a deliberately mismatched control. The resulting model accounted for the current observations and anchors while disagreeing with the retired version.

The reconstruction matched all 252 active observations and all 16 anchors. None of the 56 older samples matched. The supplied checker accepted the 24 outputs in order.

**Team October** · battlemaker · Report entry 31 · pp. 201–206

**Tools recorded in the report** · Python · NumPy · PowerShell

**Related investigations**  ·  [The Aggregate Remembers](the-aggregate-remembers.md)  ·  [The Deletion Echo](the-deletion-echo.md)
