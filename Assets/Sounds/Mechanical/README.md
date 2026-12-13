# Mechanical sound banks

Reusable Fleep mechanical sample banks extracted without audio processing from `Terminator 2 (Williams 1991) g5k 1.25.vpx` by g5k. Original sample filenames are retained for traceability. These assets preserve the source table’s sample variations; table-specific gain and trigger choices belong to the table or mechanism prefab. Credit the original table and sample authors when redistributing; the engine’s code license does not grant additional rights to audio recordings.

The eight flipper banks also match all 41 mechanical flipper samples selected by the 1976 Gottlieb VPX script (release 1.0.4, source table SHA-256 `53e809e74041f45af1238caa7947f1f21af806c6b3f971cc2549b2a0b6cd0ed8`). The four additional upstroke recordings `Flipper_L10`, `Flipper_L11`, `Flipper_R10` and `Flipper_R11` come from that table. They are available in the corresponding Clips folders but are omitted from random playback because the script selects only 01 through 09.

All banks use random selection and zero cooldown so independent devices and repeated coil pulses remain audible. Flipper attack/reflip gain variation is applied by FlipperSoundComponent. Rolling and physics-impact sample banks are excluded.

Ball Popper Assembly sounds on successful ball release; Kicker, System 7 sounds on every coil pulse, including empty firings. Table authors should choose the trigger that matches the actual mechanism. Coin, Start Button and Nudge banks use VPX’s quadratic pitch variation.

The Plunger Pull and Plunger Release Ball banks are in the HDRP package (`org.visualpinball.engine.unity.hdrp`, `Assets/Sounds/Mechanical`), whose default Plunger prefab uses them.
