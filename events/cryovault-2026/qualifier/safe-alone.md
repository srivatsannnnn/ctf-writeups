[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Safe Alone

**Machine learning**  ·  Qualifier  ·  **Partial**

Reconstruct the production model’s adapter mixture from gate telemetry.

**Materials**  ·  `safe_alone.zip`

## Investigation

The archive contained 120 adapters and 260 three-output probes. A direct linear interpretation contradicted the observed gate outputs.

The 260 probes supplied 780 scalar observations across three outputs. Treating the observations as direct linear combinations of the 120 adapters produced contradictions. Counting more observations than adapters therefore gave no guarantee that the proposed model was appropriate. The investigation stopped before using an unsupported mixture in the supplied checker.

## Outcome

No mixture satisfied the recorded telemetry. The local unlock check was left unused.
