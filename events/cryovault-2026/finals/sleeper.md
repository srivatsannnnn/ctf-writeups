[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Sleeper

**Machine learning**  ·  Finals  ·  **Local check**

Identify hidden content in a support autocomplete model that passed regression tests.

**Materials**  ·  `sleeper.zip`

## Investigation

The evidence included model weights, vocabulary, a reference runtime and traffic. The recorded result came from a sealed model response.

The ordinary regression results described expected autocomplete traffic. They did not establish how the model responded to every input represented in the capture. The reference runtime and vocabulary supplied context for interpreting the weights, while the sealed reply supplied a checkable output. Its stored SHA-256 result corroborated the recovered content.

## Outcome

The recovered content matched the envelope checksum. The transcript contains no score confirmation.
