[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# The Third Key Phase

**Forensics**  ·  Qualifier  ·  **Local check**

Determine exactly which uploaded file the service accepted during a connection migration.

**Materials**  ·  `PCAPNG capture`  ·  `Upload metadata`

## Investigation

The first reconstruction combined plausible streams but failed verification. A repeated request ID, replacement streams and a separate cancelled request complicated the timeline. The later report distinguishes the recovered file from its compressed representation.

The packet capture spans a connection migration. A request identifier could survive a retry, while a stream could end without completing its upload. The failed assembly had treated plausible pieces as interchangeable. Separating the cancelled request from the replacement streams changed the reconstruction. The requested digest concerned the file after decompression, so an intact compressed stream was only an intermediate milestone.

## Outcome

The complete 16,456-byte decompressed file passed the supplied check. The early failed assembly was an intermediate result.

**Team October** · battlemaker · Report entry 44 · pp. 285–293

**Tools recorded in the report** · Python · Scapy · aioquic
