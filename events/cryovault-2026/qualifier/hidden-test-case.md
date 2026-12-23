[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Hidden Test Case

**Web**  ·  Qualifier  ·  **Service response**

Review the distinction between public programming problems and private judge material.

## Investigation

The writeup describes a server response that included internal material outside the intended public dataset. A useful design check is whether the public response contains only fields needed by the public view.

The public problem description and private judge inputs served different audiences. The response made the separation visible by including information beyond what a contestant needed to see. A defensive review would compare the public response schema with the fields required to render the problem. The team report identifies a different contributor for this entry.

## Outcome

Team October credits STAYLEZOMBIE with the result from the challenge server.

**Team October** · STAYLEZOMBIE · Report entry 50 · pp. 319–322

**Tools recorded in the report** · SQLite · JavaScript
