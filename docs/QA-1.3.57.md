# One World Beta 1.3.57 (versionCode 79) - animation update

Testing beta, not a stable release. Same package `com.oneword.forest.beta`, same signing
key as 1.3.56 (certificate SHA-256 02db85e5...c4c744), so it installs over 1.3.56 as a
normal update.

## What changed

- `web/assets/lib/AnimeCharacter.js`: standing (Idle), Walk and Run clips replaced with
  the reviewed source from Smiley's side (`oneworld-animations-final.patch`, applied
  cleanly to commit 3debc45). Animation tables and the Idle/Walk/Run branches only.
  Punch, Slash, Chop, Death, Swim and Float are byte-for-byte unchanged.
- The garment/outfit code, hair, skin and colour code in the same file are untouched;
  the patch never enters that part of the file. `web/index.html` changes only in the
  version string and the CSP hash that string requires; the start screen and the
  loading screens are unchanged.
- `web/assets/licenses/CREDITS.txt`: added the animation attribution and the CMU
  acknowledgment line.

## Sources and terms (checked live on 14 Dec 2026)

- Quaternius Universal Animation Library (standard free version), CC0 1.0:
  https://quaternius.itch.io/universal-animation-library - page states free for
  personal, educational and commercial projects, CC0 license. No credit required.
- CMU Graphics Lab Motion Capture Database, trials 08_01 (walk) and 09_01 (run),
  http://mocap.cs.cmu.edu - free for all uses, may be included in commercially sold
  products, may not be resold directly even in converted form. Acknowledgment text
  added to CREDITS.txt as requested by CMU.
- No mocap or animation asset files ship in the build; only values derived from them.

## Verified here

- Patch applies to current main (3debc45) with no conflict; result matches the file in
  the source package (SHA-256 116e669e...7ba1b03).
- Only `web/assets/lib/AnimeCharacter.js` differs from 1.3.56 source (plus the version
  string, the CSP hash and CREDITS.txt).
- All nine clips build with finite values; durations unchanged (Idle 4.0 s, Walk 1.1 s,
  Run 0.65 s, Punch/Slash/Chop 0.48 s, Death 1.1 s, Swim 1.4 s, Float 2.4 s).
- Rendered on the real anime-boy rig in a browser: character draws, walk and run show
  the new stride, arm swing and lean, leather garments attach and deform with it.
- Game start screen loads with no script or CSP errors.
- APK: package com.oneword.forest.beta, versionCode 79, versionName 1.3.57, minSdk 29,
  targetSdk 36, signed v3 with the 1.3.56 certificate.

## Not verified

- Actual Android phone: performance, touch, audio, how the loops read on a real device
  at the game's own movement speed, and foot contact on real terrain. Browser render
  checks are not a phone test.
- The dress colour match from Karthi's other pack is not in this version. Waiting on
  which pack/colour set he means.
