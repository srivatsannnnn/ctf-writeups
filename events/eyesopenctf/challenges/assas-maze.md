[All events](../../../README.md) · [EyesOpenCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Assa’s Maze

**Reverse engineering · 400 points · battlemaker**

**Accepted** · Investigation notes · [CTFd team record](https://eyesopenctf26-094858-91fd03.ctf.ctffactory.com/teams/141) · Challenge 13

**Solve time** · 20 November 2026 at 20:24 IST (UTC+05:30)

Complete the maze and verify the result with the competition platform.

## Investigation

The original request referred only to an open browser tab. The later workbench session supplied the name and the challenge file.

The challenge card described seven layers. The workbench initially failed to start, then exposed a mounted file of about 14 KB. That file ties the generic browser request to the named puzzle. The evidence has two stages. The first is the program’s own “Activated” response. The second is the independent decision recorded against the event entry.

## Outcome

The scoreboard marked Assa’s Maze correct.
