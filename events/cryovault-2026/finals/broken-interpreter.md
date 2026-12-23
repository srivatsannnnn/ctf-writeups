[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Broken Interpreter

**Reverse engineering**  ·  Finals  ·  **Local check**

Identify the value recognized by a sealed verifier and its bundled interpreter.

## Investigation

The interpreter is part of the challenge artifact. The recorded check used that runtime together with the supplied verifier.

The supplied runtime was itself part of what the challenge tested. A reading based solely on how a standard interpreter might treat the verifier would leave that difference unresolved. The decisive observation came from running the packaged pair together, which tied the positive message to the intended execution environment.

## Outcome

The bundled interpreter printed “ACCESS GRANTED”. No competition submission appears in the record.
