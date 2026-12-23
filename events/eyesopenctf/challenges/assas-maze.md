[All events](../../../README.md) · [EyesOpenCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Assa’s Maze

**Reverse engineering**  ·  **Accepted**

Complete the maze and verify the result with the competition platform.

## Investigation

The original request referred only to an open browser tab. The later workbench session supplied the name and the challenge file.

The challenge card described seven layers. The workbench initially failed to start, then exposed a mounted file of about 14 KB. That file ties the generic browser request to the named puzzle. The evidence has two stages. The first is the program’s own “Activated” response. The second is the independent decision recorded against the event entry.

## Outcome

The scoreboard marked Assa’s Maze correct.
