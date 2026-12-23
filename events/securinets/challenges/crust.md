[All events](../../../README.md) · [Securinets](../README.md) · [Outcomes](../../../OUTCOMES.md)

# crust

**Binary exploitation**  ·  **Service response**

Complete the remote binary challenge and distinguish live output from local behavior.

**Materials**  ·  `libgcc_s.so.1`

## Investigation

The notes compare the state of the application with its internal registry. The recorded outcome came from the hosted instance.

The handout was a Rust program driven by a menu. Its visible collection of nodes and its shadow registry represented the same objects in different places. The investigation tracked where their views of an object’s lifetime disagreed. The important evidence boundary is between local observations of that inconsistency and the result recorded in the hosted session.

## Outcome

The remote service returned the result. No separate scoreboard verdict appears.
