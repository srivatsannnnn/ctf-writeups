[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# tearing

**Binary exploitation**  ·  Qualifier  ·  **Service response**

Review the ticket counter and prize condition in the service record.

## Investigation

The report distinguishes an individual ticket’s state from the aggregate prize count. The recorded outcome concerns the service’s view of the total.

The ticket challenge came with a TCP service and no source package. Several short connection attempts did not immediately receive the banner, so the earliest empty reads were inconclusive. The later successful claim concerns the service’s aggregate count. It is a stronger observation than an individual ticket merely appearing in the interface.

## Outcome

A successful claim response appears in the report. This establishes a reported service result only.

**Team October** · battlemaker · Report entry 28 · pp. 171–176

**Tools recorded in the report** · Python · PowerShell
