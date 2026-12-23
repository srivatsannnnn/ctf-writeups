[All events](../../../README.md) · [hiCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Memory Liar

**Memory forensics**  ·  **Local check**

Explain why an automated process audit reported a clean workstation.

**Materials**  ·  `memory.raw`

## Investigation

The memory capture contained eleven process objects while the ordinary list showed ten. The additional object referred back to itself. Its associated record provided evidence independent of the misleading incident log.

The extra process was winxnet.exe, PID 1337. Its list entry at physical offset 0x35D0C0 had forward and backward links pointing to itself. A traversal starting from the normal list would therefore miss the isolated entry. Comparing an object inventory with list membership explained the apparently clean audit and exposed the discrepancy in the log.

### Reconciling the two inventories

| View | Count | Observation |
| --- | ---: | --- |
| Normal traversal | 10 | Only objects reachable from the list head |
| Physical object inventory | 11 | Includes an isolated process object |
| Difference | 1 | Both links on the extra object return to its own entry |

A list traversal answers a reachability question. Searching memory for intact objects answers a different question about what still exists in the capture.

## Outcome

Reconstruction reproduced the original bytes exactly. The result was validated locally.

**Related investigations**  ·  [Ghost in RAM](ghost-in-ram.md)
