# Music used in the demo video

**Track:** Moment of Peace
**By:** MickeysCat
**Source:** https://pixabay.com/music/solo-piano-moment-of-peace-mickeyscat-554494/
**Downloaded:** 4 September 2026

## Licence

Pixabay Content Licence. Read on the day of download at
https://pixabay.com/service/terms/ and quoted here in the wording that matters:

- Grant: "an irrevocable, worldwide, perpetual, non-exclusive and royalty-free right to
  download, use, copy, modify or adapt the Content for commercial or non-commercial
  purposes."
- Attribution: "You do not need to credit Pixabay or the contributor of Content when you
  use it, but it is certainly appreciated." Credited here anyway.
- The one prohibition: "You cannot sell or distribute the Content (either in digital or
  physical form) on a Standalone basis." Their own terms rule this use out of that:
  "using the Content with a combination of images, videos, audio files, other media,
  text, illustrations, background features and editing techniques is not Standalone use,
  so long as the combined effect is to make a 'new' creative work."

Background audio under a screen recording is a combination, not standalone distribution.

## Why not the two sources first suggested

- **YouTube Audio Library.** Its help page covers use in videos **on YouTube** and says
  nothing about hosting the video elsewhere. This video sits on GitHub Pages. A licence
  that is silent on a use is not a licence for it.
- **Apple Loops.** The licence is clear and would allow it: royalty-free use in one's own
  compositions, which may then be distributed. But the loops ship inside GarageBand and
  Logic, so it needs a Mac. This was built on Windows.

## Processing

First cut (video v12): trimmed to 75.6 seconds, 2 second fade in, 4 second fade out from
71.6 seconds. Loudness normalised with a two pass `loudnorm` to I=-18 LUFS, TP=-1.0 dBTP,
LRA=11. Measured after encoding: -18.33 LUFS integrated, -4.65 dBTP true peak.

Current cut (video v20 keeps the audio stream of v19 byte for byte, 97.8 seconds): the original track was downloaded again on 1 October
2026 from the same Pixabay page (file `audio_b51b8d68f8.mp3`, 152.2 seconds) and checked against
the first cut's audio: correlation 0.9998 at zero offset, so it is the same recording, used from
its start. Trimmed to 97.8 seconds, 2 second fade in, 3.5 second fade out from 94.3 seconds.
Loudness normalised with a two pass `loudnorm` to I=-18 LUFS, TP=-1.0 dBTP, LRA=11 (linear).
Measured after encoding: -18.0 LUFS integrated, -3.3 dBTP true peak.
