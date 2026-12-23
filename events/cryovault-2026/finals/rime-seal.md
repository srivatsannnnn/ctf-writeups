[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Rime Seal

**Cryptography**  ·  Finals  ·  **Service response**

Determine whether the vault’s thaw interlock released its seal.

**Materials**  ·  `interlock-4.2.py`  ·  `PROTOCOL-4.2.md`  ·  `RELEASE-4.3.txt`  ·  `bench-session.log`

## Investigation

The brief imposed a session limit and defined a specific thaw state as the release condition.

The challenge imposed a limit on the session and attached the reward to a defined state transition. An ordinary reply while the vault was still cold would have carried little weight. The recorded response names the thaw state and includes the corresponding result. It belongs to the interlock, distinct from the similarly named logger and pressure gauge.

## Outcome

The live vault reported a successful thaw and returned a result. Competition acceptance was not recorded.

**Related investigations**  ·  [Rime Witness](rime-witness.md)  ·  [Rime — Pressure gauge](rime-pressure-gauge.md)
