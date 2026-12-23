[All events](../../../README.md) · [EyesOpenCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# The Second Observer

**Reverse engineering · 200 points · battlemaker**

**Accepted** · Writeup · [CTFd team record](https://eyesopenctf26-094858-91fd03.ctf.ctffactory.com/teams/141) · Challenge 31

**Solve time** · 21 November 2026 at 20:48 IST (UTC+05:30)

The workbench program had to produce the Directorate seal. With no argument it printed a diagnostic message. That established baseline behavior but did not explain how to reach the intended output.

## Input representation

The first radare2 listing covered `main`. It showed the command-line argument reaching `strtoul` with the base set to 16. The important distinction was between a number as written on the command line and the integer the program would compare.

The second listing covered the comparison and the output function. The program compared a 32-bit value with an immediate constant. The byte order in the x86 listing was little-endian. A mismatch skipped the call, while the matching branch printed the response one character at a time.

## Evidence timeline

| Time on 21 November 2026 (UTC) | Observation |
| --- | --- |
| 13:04:34 | The workbench log records the run with the matching argument |
| 13:04:39 | A terminal screenshot captures the output |
| 13:05:07 | The file viewer shows a single line in the result file |
| 15:18:00 | CTFd records acceptance |

The program output and the platform decision were separated by more than two hours. Keeping both timestamps avoids treating the first local run as the time of submission. This is challenge 31, distinct from [The Observer Test](the-observer-test.md).
