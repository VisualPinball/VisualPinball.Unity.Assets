# Mechanical sound banks

Reusable Fleep mechanical sample banks extracted without audio processing from `Terminator 2 (Williams 1991) g5k 1.25.vpx` by g5k. Original sample filenames are retained for traceability. These assets preserve the source table’s sample variations; table-specific gain and trigger choices belong to the table or mechanism prefab. Credit the original table and sample authors when redistributing; the engine’s code license does not grant additional rights to audio recordings.

The eight flipper banks also match all 41 mechanical flipper samples selected by the 1976 Gottlieb VPX script (release 1.0.4, source table SHA-256 `53e809e74041f45af1238caa7947f1f21af806c6b3f971cc2549b2a0b6cd0ed8`). The four additional upstroke recordings `Flipper_L10`, `Flipper_L11`, `Flipper_R10` and `Flipper_R11` come from that table. They are available in the corresponding Clips folders but are omitted from random playback because the script selects only 01 through 09.

The Fleep banks use random selection and zero cooldown so independent devices and repeated coil pulses remain audible. Flipper attack/reflip gain variation is applied by FlipperSoundComponent. Rolling and physics-impact sample banks are excluded.

Ball Popper Assembly sounds on successful ball release; Kicker, System 7 sounds on every coil pulse, including empty firings. Table authors should choose the trigger that matches the actual mechanism. Coin, Start Button and Nudge banks use VPX’s quadratic pitch variation.

The Plunger Pull and Plunger Release Ball banks are in the HDRP package (`org.visualpinball.engine.unity.hdrp`, `Assets/Sounds/Mechanical`), whose default Plunger prefab uses them.

## Additional VPW samples

The following banks use recordings from local VPW tables. The three impact banks live under `../Collisions`. Sample names refer to the source sound streams. Preserve the original credits and verify permission before distributing recordings.

| Source | Banks and original samples |
| --- | --- |
| Game of Thrones LE (Stern 2015) VPW 1.2 | Rollunder Gate (`Gate_1`, `Gate_2`) |
| Metallica Premium Monsters (Stern 2013) VPW 2.0 | Spinner (`Spinner`), Gear Motor (`Motor`) |
| Goldeneye (Sega 1996) VPW 1.2.1 | Magnet Hold (`fx_magnet`), Magnet Impact (`magnetHit`), Bridge Up and Down (`RampUp`, `RampDown`), Metal Ramp Impact (`MetalRampHit1`, `MetalRampHit2`) |
| Medieval Madness (Williams 1997) VPW v1.0 | VUK Entry and Eject (`VUKEnter`, `VUKOut`), Plastic Impact (`fx_plastichit`) |

Clips retain their original sample rate. Channels are averaged for positional mono playback and rounded to 16-bit PCM. The two bridge samples have excess trailing silence removed and short fades at the boundaries. No gain normalization was applied.
