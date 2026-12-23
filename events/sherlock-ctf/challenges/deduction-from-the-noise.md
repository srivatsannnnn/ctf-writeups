[All events](../../../README.md) · [Sherlock CTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Deduction From the Noise

**Image forensics**  ·  **Local check**

Read the calling card obscured by noise in repeated camera exposures.

## Investigation

The repeated camera exposures showed a fixed wall and changing static. A photograph from any single exposure made it difficult to separate the two.

Every frame showed the same wall underneath changing static. At each pixel position, the persistent markings contributed to all 100 samples while random fluctuations tended to cancel. Under an independent-noise model, averaging 100 frames reduces the noise standard deviation by a factor of ten. The recovered image made the lettering legible without selecting a particularly clean photograph.

### Why the averaging worked

Let each recorded pixel be a fixed wall value plus a changing noise term. The mean preserves the wall value. For independent noise with equal variance, the noise in the mean has standard deviation σ/√N.

| Exposures | Expected noise relative to one frame |
| ---: | ---: |
| 1 | 100% |
| 4 | 50% |
| 25 | 20% |
| 100 | 10% |

These are model predictions. The observed check was the readable wall marking. The calculation assumes corresponding pixels describe the same point in every frame.

## Outcome

The image supplied a readable answer. No scoreboard result accompanies it.
