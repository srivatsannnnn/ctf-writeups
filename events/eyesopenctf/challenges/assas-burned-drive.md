[All events](../../../README.md) · [EyesOpenCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Assa’s Burned Drive

**Forensics · 400 points · battlemaker**

**Accepted** · Writeup · [CTFd team record](https://eyesopenctf26-094858-91fd03.ctf.ctffactory.com/teams/141) · Challenge 39

**Solve time** · 21 November 2026 at 23:30 IST (UTC+05:30)

The task was to recover Dr Assa Abene’s conclusion from a damaged drive in Douala. The workbench held a 1 KB disk image, `abene_journal_backup.img`, associated with reality fragment F-11.

## A drive with no visible partitions

Disk Explorer showed an empty partition list. That ruled out starting from an ordinary directory view, but it said little about the bytes in such a small image. I moved to the Strings view at offset zero so the search covered the entire image.

Four lines survived. Three were short fragments. The fourth consisted of exactly 68 hexadecimal digits, enough to represent 34 bytes with no leftover half-byte.

## Reading direction

The last four bytes formed the opening marker in reverse order. That distinction matters. Reversing the hexadecimal characters themselves would swap the two halves of each byte. Reading the sequence in reverse **byte** order retained the character values. The reconstructed line was the one that answered the prompt.

## Verification

The saved Disk Explorer extracts, the screenshot of the second check and the competition response document different stages of the recovery. CTFd recorded the solve on 21 November 2026 at 18:00:54 UTC.
