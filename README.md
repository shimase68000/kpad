# KPad

English | [日本語](README.ja.md)

A Windows tool that assigns audio files to the numpad keys 1–9 and plays a sound when you press a key.

Version: Prototype 0.00 (pre-release)

![KPad window](docs/images/kpad.png)

## Overview

- The pads are laid out 3×3 like the numpad (from the top: 7 8 9 / 4 5 6 / 1 2 3)
- The assigned sound plays from the beginning the moment you press the key
- Left-clicking a pad also plays it
- Made to keep the delay between pressing a key and hearing the sound as short as possible, as an ordinary Windows application (no special drivers such as ASIO are used)

## Features

- **Assigning:** Drop an audio file on a pad, or right-click a pad and select "Assign file..."
- **Supported files:** WAV, FLAC, MP3, m4a, MP4, AAC, WMA, AIFF (.aiff / .aif). Mono and stereo
- **Play modes:** Loop, play length, playback speed, stop on key release, volume / pan (set per pad)
- **NumLock:** Choose whether the numpad plays when NumLock is ON or OFF (default: ON)
- **Play even when inactive:** The numpad also plays when KPad is not the active window (default: OFF)
- **Always on top:** Toggled with F12 (default: OFF)
- **Kit:** The assigned audio files and play modes are saved in the kit file (default.kpkit)
- **Single instance:** Only one KPad can run at a time (multiple instances are not allowed)
- **Display language:** Japanese, English. Other languages can be added with language files
  - The default is Japanese. To switch to English, right-click a pad and select Language → English

## Requirements

- Windows 10 / 11 (64-bit)
- .NET 10 Desktop Runtime (x64) is required (for the installation steps, see "Download and start")

## Download and start

1. Install the .NET 10 Desktop Runtime if it is not installed
2. Download the zip file from [Releases](../../releases)
3. Create a folder for KPad and extract the zip file into it (e.g. `C:\Bin\KPad\`). Do not put it in the same folder as other tools
4. Run `KPad.exe`

- The `samples` folder contains sample sounds (a drum kit of 9 sounds, WAV)
- Settings are saved to `settings.json`, and assignments to `default.kpkit`, in the same folder as `KPad.exe`
- To uninstall, delete the extracted folder

### Installing the .NET 10 Desktop Runtime

1. Run `KPad.exe`. If the .NET 10 Desktop Runtime is not installed, the message "You must install .NET Desktop Runtime to run this application." appears
2. Click "Download it now". The Microsoft download page opens in your browser, and the installer starts downloading. If the download does not start, use the manual download link on that page
3. Open the downloaded file (`windowsdesktop-runtime-10.0.x-win-x64.exe`) and click Install (administrator permission is required)
4. When the installation is complete, click Close and run `KPad.exe` again. You do not need to restart Windows

Note: You can also install the .NET 10 Desktop Runtime in advance from the Microsoft page (https://dotnet.microsoft.com/download/dotnet/10.0/runtime/desktop; select the Windows x64 installer).

## Folder contents

| File / folder | Contents |
| --- | --- |
| KPad.exe | Program |
| language\language.en.json | Language file (English) |
| samples\ | Sample sounds (a drum kit of 9 sounds, WAV) |
| settings.json | Settings (created on exit) |
| default.kpkit | Kit (pad assignments and play modes; created on exit) |
| KPad_date_time.log | Log file (when the log window is ON) |
| LICENSE.txt | KPad license |
| THIRD-PARTY-NOTICES.txt | Licenses of the libraries used |

## Usage

1. Drop an audio file on a pad
2. Press numpad 1–9 (with NumLock ON)

## Main keys

| Key | Action |
| --- | --- |
| T1–T9 | Play the assigned sound from the beginning |
| F1 | Stop all |
| F11 | Play with mouse click ON / OFF (default: ON) |
| F12 | Always on top ON / OFF |
| SPACE+left drag | Move the window |
| Right-click | Show the menu |
| Ctrl+0 | Return the window to the default size |
| Alt+0 | Return the window to the default size and center it on the monitor |
| Shift+Esc | Exit |

T1–T9 are the numpad keys 1–9.
For all operations, see the [manual](docs/manual.md).

## Notes

- When "Play even when inactive" is ON, numpad input may not reach other applications
- If sounds played together are too loud, the sound may distort
- There is no limit on the size of the audio files you assign, but the play length of each pad is limited to 3600 seconds
- Wireless devices such as Bluetooth headphones and mice add their own delay
- If you move the kit file (`default.kpkit`) to another PC, the audio files may not be found

## Reporting bugs

Bug reports are accepted on GitHub [Issues](../../issues) or on X (https://x.com/shimase). \
Please include the version shown in About and a log file (`KPad_date_time.log`) recorded with the log window ON. The log contains file paths and device names, so check its contents before posting it.

## Documents

- [Manual](docs/manual.md): all operations
- [Release notes](RELEASES.md)

## License

MIT License ([LICENSE.txt](LICENSE.txt))

The source code is planned to be published with v1.00.

Libraries used:

| Library | Version | License |
| --- | --- | --- |
| [NAudio](https://github.com/naudio/NAudio) | 2.2.1 | MIT License |

The full license texts of the libraries are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

---

<footer>
<p align="center">Copyright (c) 2026 UG.</p>
</footer>
