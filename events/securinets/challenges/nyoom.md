[All events](../../../README.md) · [Securinets](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Nyoom

**Web**  ·  **Partial**

Distinguish the local browser simulation from an actual event run.

## Investigation

The Chromium simulation completed with a test value. Name resolution failed for the live instance, leaving the simulation as the only successful run.

The working example ran inside Chromium against a controlled fixture. It demonstrated that the browser could complete the expected interaction and display the fixture’s result. The remote attempt stopped earlier, at hostname resolution. No equivalent request reached the event instance, so there was no live response with which to compare the simulation.

## Outcome

The test value belongs to the fixture. No live answer was recovered.
