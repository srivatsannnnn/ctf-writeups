[All events](../../../README.md) · [Securinets](../README.md) · [Outcomes](../../../OUTCOMES.md)

# bitflip

**Binary exploitation**  ·  **Service response**

Verify the supplied binary challenge against its hosted instance.

**Materials**  ·  `libc.so.6`  ·  `main`  ·  `ld-linux-x86-64.so.2`  ·  `Dockerfile`  ·  `docker-compose.yml`

## Investigation

The prompt heading identifies the task as bitflip even though the original filename only identifies a service. The write-up records a test against the event service.

This was a constrained single-bit change exercise. The retained explanation attributes the result to a change in how a low-level operation was interpreted. The strongest surviving evidence is the response attributed to the hosted program. The old service-based filename obscured the connection to the challenge card, which supplies the canonical title.

## Outcome

The service result was reported as verified. A competition submission is undocumented.
