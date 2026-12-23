[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# End Mark

**Forensics**  ·  Qualifier  ·  **Local check**

Six readers fetched 24 fragments while a writer kept changing a ledger. The trace recorded each requested slot and the order of operations. It omitted the bytes returned. A query against the final database could show what survived at capture time. The investigation needed to establish what each reader had seen earlier.

**The key finding** was that three readers acquired their view of the ledger on their first fetch, even though the trace showed an earlier read for each one.

## When did the view become fixed?

The handout contained a database, its write-ahead log (WAL), a brief, and a trace covering 90 writer commits. The original archive stayed untouched because opening an extracted database could change the log beside it.

The readers used deferred transactions. In this capture, beginning a transaction left the main database snapshot undecided until the connection actually read from that database. The trace grouped several operations under the same heartbeat label, which obscured a crucial difference between their SQL statements.

The report describes a small experiment with two connections and a value initially set to zero.

~~~text
Reader     begins a deferred transaction ── runs one test statement ─────────── reads the value
Writer                                                          commits 0 → 1
~~~

If the reader saw **0**, its earlier statement had fixed the snapshot. If it saw **1**, the update was still visible to it. Reading the schema or the database's user version preserved the old value. Asking for a constant, checking the SQLite version, or querying a temporary table allowed the new value through.

Applying that distinction to the trace gave the following timeline. The last column is the most recent writer commit visible to each reader.

| Reader | First operation that fixed the main snapshot | Commit |
| --- | --- | ---: |
| C1 | Read the main heartbeat table | 38 |
| C2 | First fetch, after a constant expression | 42 |
| C3 | Read the database user version | 44 |
| C4 | First fetch, after reading a temporary table | 65 |
| C5 | Count entries in the main schema | 67 |
| C6 | First fetch, after asking for the SQLite version | 71 |

## Why the earlier commit was farther into the file

The database occupied just three 1,024-byte pages. The WAL contained 120 frames, each holding a page image and a 24-byte header. Every transaction in this capture wrote the fragments page and then the heartbeat page, which marked the commit.

After commit 60, a checkpoint allowed the writer to reuse the beginning of the log. The frame headers split into two groups with different generation markers, called salts. Their physical order now ran against the timeline.

| Physical frames | Writer commits | Evidence |
| --- | --- | --- |
| 1–60 | 61–90 | Salts matched the current WAL header |
| 61–120 | 31–60 | Earlier salts survived in the tail |

That placed C1's fragment page for commit 38 in **frame 75**, and C4's later page for commit 65 in **frame 9**. An independent check linked the two generations. The page in old frame 119 matched the fragments page in the checkpointed database byte for byte.

## Reconstructing the 24 reads

The schema occupied page 1, and the entire fragments table fit on page 2. That layout let the investigation use a separate copy for each reader, substituting only its historical page 2. SQLite then decoded the rows in each copy. This shortcut depends on the table fitting on a single page and the schema staying consistent.

Two orders mattered. **Trace order** determined which snapshot supplied each row. **Slot order** determined how the payloads were assembled. The revisions helped distinguish rows, but only the payload bytes contributed to the result.

The reconstructed output covered slots 0 through 23 exactly once. Each held 24 bytes, giving **576 bytes** in total. A second local run reproduced the digest recorded in the report. The account notes agree on the resulting answer. No platform verdict is documented.

## Evidence from the earlier investigation

The first question was when a reader acquired a view of the database. The second was where the corresponding page still survived in the log. Treating those as separate timelines explained why the most recent physical frames were sometimes the wrong evidence for a reader.

The second database page in old frame 119 agrees with the transaction-60 baseline. The team reports repeating the reconstruction and obtaining the same ordered result.

**Team October** · battlemaker · Report entry 32 · pp. 207–210

**Tools recorded in the report** · Python · SQLite · PowerShell

**Related investigations**  ·  [The Last Committed Message](the-last-committed-message.md)
