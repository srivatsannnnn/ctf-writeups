[All events](../../../README.md) · [CryoVault 2026](../README.md) · [Outcomes](../../../OUTCOMES.md)

# Zygote Conspiracy

**Mobile**  ·  Qualifier  ·  **Local check**

Explain why two apparently unrelated Android utilities depended on each other.

**Materials**  ·  `notesync.apk`  ·  `batterybuddy.apk`

## Investigation

Each APK contained a 32,768-byte asset and a native library. User-facing messages referred to the other utility. These clues made the pair of packages the correct unit of analysis.

The two packages were notesync.apk and batterybuddy.apk. Each carried a 32 KiB asset as well as native code. The cross-references in their user-facing text explained why a review confined to either package was incomplete. The recovered DEX provided its own consistency checks, tying the reconstruction back to the paired installation.

## Outcome

The report and the companion chat describe matching internal checksums on the recovered DEX and successful local verification. No platform submission is documented.

**Team October** · battlemaker · Report entry 62 · pp. 424–436

**Tools recorded in the report** · Python · readelf · objdump

**Related investigations**  ·  [Faraday Cage](faraday-cage.md)  ·  [FlaGuard](flaguard.md)  ·  [Mirror Garden](mirror-garden.md)  ·  [Oatmeal](oatmeal.md)
