# KPad release notes

English | [日本語](RELEASES.ja.md)

**Updated:** 2026-12-29\
**Author:** UG.

## Prototype 0.00 (pre-release) — 2026-12-29

First public version.

While KPad is a Prototype, the formats of the settings file and the kit file may change.

### Main features

- Assign audio files to numpad keys 1–9 and play them from the beginning the moment a key is pressed. Left-clicking a pad also plays it
- Made to keep the delay between pressing a key and hearing the sound as short as possible (the default output is WASAPI shared / low latency)
- Play modes per pad: loop playback, play length, playback speed, stop on key release, volume / pan
- TEST (SPACE) in the settings dialogs lets you hear the settings you are entering right away
- Play even when inactive (the numpad plays while you use other applications)
- Automatically follows changes to the default playback device (when automatic mode is enabled)
- Sample sounds (a drum kit of 9 sounds) included
- Display language: Japanese, English. Other languages can be added with language files

For all features, see the [README](README.md) and the [manual](docs/manual.md).

### Requirements

- Windows 10 / 11 (64-bit)
- .NET 10 Desktop Runtime

### Limitations

- Only mono and stereo audio files can be assigned to pads. Audio files with 3 or more channels cannot be assigned
- The time actually played is limited to 3600 seconds per pad
- MIDI is not supported

---

<footer>
<p align="center">Copyright (c) 2026 UG.</p>
</footer>
