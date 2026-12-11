# Audio credits

All audio in this folder is bundled locally (the game works fully offline) and precached by the
service worker. Replace any file with another permitted recording under the same name to change
a sound — `SoundService` maps file names to effects (see `src/game/SoundService.ts`).

## Sound effects — Kenney (CC0 1.0, no attribution required)

From the official packs at https://kenney.nl/assets (licence: https://creativecommons.org/publicdomain/zero/1.0/),
downloaded 2026-12-11, transcoded Ogg Vorbis → MP3 (96 kbps mono, loudness-normalised):

| File | Original file | Pack |
|---|---|---|
| `click.mp3` | `click_001.ogg` | Interface Sounds |
| `ready.mp3` | `confirmation_001.ogg` | Interface Sounds |
| `tick.mp3` | `tick_001.ogg` | Interface Sounds |
| `gentle.mp3` | `error_001.ogg` | Interface Sounds |
| `setback.mp3` | `minimize_001.ogg` | Interface Sounds |
| `correct.mp3` | `jingles_PIZZI00.ogg` | Music Jingles (Pizzicato) |
| `go.mp3` | `jingles_HIT03.ogg` | Music Jingles (Hit) |
| `win.mp3` | `jingles_NES00.ogg` | Music Jingles (8-Bit) |

Kenney support page (licence summary): https://kenney.nl/support

## Music — "Sunny City" by MintoDog (CC0)

`music.mp3` is `sunny_city_bpm120.mp3` from OpenGameArt.org
(https://opengameart.org/content/sunny-city), CC0, re-encoded to 96 kbps stereo MP3 and
loudness-normalised. The track is loopable as published; the full 80-second loop is shipped.
