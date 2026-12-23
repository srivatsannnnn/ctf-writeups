[All events](../../../README.md) · [EyesOpenCTF](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Seven Missing Minutes

**Forensics · 400 points · battlemaker**

**Accepted** · Investigation notes · [CTFd team record](https://eyesopenctf26-094858-91fd03.ctf.ctffactory.com/teams/141) · Challenge 10

**Solve time** · 20 November 2026 at 20:29 IST (UTC+05:30)

Rebuild the seven-minute gap in the Port Aurora logs and identify the Act 3 pivot.

## Investigation

Six service-ticket requests pointed to one workstation, while the SIEM highlighted an external source. The unlocked F-14 briefing explained why the collector could not reconcile three simultaneous event sequences.

The ordinary table view hid a reference at the end of a raw LDAP record. Reading the underlying event put the reference on the same timeline as the ticket requests. Correlation then separated the machine initiating those requests from the external address emphasized in the alert. The briefing unlocked after submission supplied the narrative explanation for the clock discrepancy.

The workstation reference was encoded in Base64 in the raw record. The SIEM view and the directory record described different points of the same sequence. The platform also acknowledged a fragment for the next narrative stage.

## Outcome

CTFd marked the submission correct for 400 points. The earlier access failure was resolved.

**Related investigations**  ·  [Meridian’s Shadow](meridians-shadow.md)
