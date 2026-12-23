[All events](../../../README.md) · [SudoCrypt](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Pandora’s Box

**Cryptography**  ·  **Service response**

Verify whether the live challenge accepted the final result.

## Investigation

The transcript records a successful final exchange with the hosted puzzle. The body included the answer alongside the successful HTTP status.

There are two observations in the final exchange. The server completed the request normally, and the application returned the requested result in the response body. A normal transport status on its own would also have been possible for a page describing a failed attempt. Here the application supplied the stronger evidence.

## Outcome

The service returned the requested result. A competition scoreboard verdict is absent.
