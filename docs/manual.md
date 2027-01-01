# KPad manual

English | [日本語](manual.ja.md)

Applies to: KPad Prototype 0.00

For download and start, see the [README](../README.md).

## Contents

- [Requirements](#requirements)
- [How keys are written in this document](#how-keys-are-written-in-this-document)
- [How settings are written in this document](#how-settings-are-written-in-this-document)
- [Starting](#starting)
- [Assigning files to pads](#assigning-files-to-pads)
- [Pad display](#pad-display)
- [Playing](#playing)
- [Keys](#keys)
- [Mouse](#mouse)
- [Play modes](#play-modes)
- [Play length](#play-length)
- [Volume / pan](#volume--pan)
- [Playback speed](#playback-speed)
- [Settings dialogs](#settings-dialogs)
- [NumLock and the frame indicator](#numlock-and-the-frame-indicator)
- [Play even when inactive](#play-even-when-inactive)
- [Window](#window)
- [Output settings](#output-settings)
- [Log window](#log-window)
- [Right-click menu](#right-click-menu)
- [Display language](#display-language)
- [Settings file and kit file](#settings-file-and-kit-file)
- [Notes](#notes)

## Requirements

- Windows 10 / 11 (64-bit)
- .NET 10 Desktop Runtime
- Audio files: WAV, FLAC, MP3, m4a, MP4, AAC, WMA, AIFF (.aiff / .aif)
  - Mono and stereo. Mono files are played as stereo. Files with 3 or more channels cannot be assigned (the reason for the error is shown on the pad).
  - For MP4, the audio track is played.
  - The sample rate for playback is converted to match the playback device.

## How keys are written in this document

- T1–T9 are the numpad keys 1–9, and T0 is numpad 0.
- Keys pressed together are joined with + (e.g. Ctrl+0).
- Where either the numpad or the number keys on the top row can be used, the key is written as 0–9.

## How settings are written in this document

- Settings for the whole of KPad are written as Setting "…" (e.g. Setting "Always on top").
- Settings for each pad (play mode settings) are written as Pad setting "…" (e.g. Pad setting "Loop playback").

## Starting

Running `KPad.exe` opens the pad window. The pads are laid out 3×3 like the numpad (from the top: 7 8 9 / 4 5 6 / 1 2 3), and each pad shows its key number and the name of the assigned file.

- Only one KPad can run at a time. If you try to start another one, the window of the KPad that is already running comes to the front (it is restored if minimized).
- The files that were assigned when KPad last exited are loaded again at startup. A pad whose file cannot be found turns red.

## Assigning files to pads

| Operation | Description |
| --- | --- |
| Drop | Drop an audio file on a pad (one file only; multiple files at once are not accepted) |
| Menu "Assign file..." | Right-click on the pad to assign to, then select a file to assign |
| Menu "Unassign" | Remove the assignment from the pad |

- When a file is assigned, the whole file is loaded into memory. Changing the file afterwards does not change the sound. To use the changed file, assign it again.
- Assigning a file again stops the playback of that pad.
- Unassigning a pad keeps its play mode, volume, pan and playback speed.
- The included `samples` folder contains sample sounds (a drum kit of 9 sounds).

## Pad display

| Color / text | State |
| --- | --- |
| Gray "(unassigned)" | Nothing assigned |
| Gray "(loading)" | Loading |
| Blue | Assigned |
| Orange | Playing |
| Red (reason in parentheses) | Could not be loaded. If the file is missing, "File not found" |

- A pad that could not be loaded keeps its assignment (the file location). It is loaded again at the next start.
- A pad whose play mode, volume, pan or playback speed has been changed shows its settings under the file name (e.g. [Loop, 1000 ms, Stop on release, 80%, L30, ×1.5]).

## Playing

- Pressing T1–T9 plays the pad's sound from the beginning. When Setting "Play with mouse click" is ON (default), left-clicking a pad also plays it.
- Playing a pad that is already playing stops it and plays it again from the beginning.
- Sounds of different pads play on top of each other.
- Holding a key down plays the sound only once (key repeat does not play it). To play it again, release the key and press it again, or turn on Pad setting "Loop playback".
- Releasing the key does not stop the playback. Turn on Pad setting "Stop on key release" to stop it on release.
- The numpad plays only when NumLock is in the state chosen in Setting "Play with numpad" (default: when NumLock is ON).
- Normally the numpad plays only while the KPad window is active. To play while you use other applications, turn on Setting "Play even when inactive".
- Pressing T1–T9 while holding Ctrl or Shift does not play anything.

## Keys

| Key | Action |
| --- | --- |
| T1–T9 | Play the sound of the matching pad from the beginning |
| F1 | Stop all (stop all sounds that are playing) |
| F11 | Play with mouse click ON / OFF |
| F12 | Always on top ON / OFF |
| SPACE | While held down, left-clicking a pad does not play it, and left-dragging a pad moves the window |
| Ctrl+0 | Return the window to the default size |
| Alt+0 | Return the window to the default size and move it to the center of the monitor it is on |
| Shift+Esc | Exit |

- F1, F11 and F12 work while KPad is active.
- The ON / OFF states of F11 and F12 are saved and kept at the next start. The defaults are F11 (Play with mouse click) ON and F12 (Always on top) OFF.

## Mouse

| Operation | When Setting "Play with mouse click" is ON (default) | When Setting "Play with mouse click" is OFF |
| --- | --- | --- |
| Left-click a pad | Play the pad's sound (it plays the moment you press the button) | Nothing |
| Left-drag a pad | Nothing | Move the window |
| SPACE+left-drag a pad | Move the window | Move the window |
| Right-click a pad | Show the menu | Show the menu |

- Playing with the mouse works the same as playing with a key. A pad with "Stop on key release" stops when you release the mouse button.
- The right-click menu appears when you right-click on a pad. It does not appear outside the pads (the margin at the edge of the window).
- Assigning by dropping a file works whether Play with mouse click is ON or OFF.

## Play modes

Set for each pad, from the menu shown when you right-click the pad. The settings are saved in the kit file (`default.kpkit`).

| Setting | Default | Description |
| --- | --- | --- |
| Loop playback | OFF | When ON, the sound returns to the beginning at the end of the play length and keeps playing |
| Play length | 0 | How long to play. 0 means the original data length (see "Play length") |
| Stop on key release | OFF | When ON, the sound stops when you release the key |
| Volume / pan | 100% / C | See "Volume / pan" |
| Playback speed | ×1 | See "Playback speed" |

- The SPACE key plays a TEST with the settings you are entering.
- A pad with Pad setting "Loop playback" ON and Pad setting "Stop on key release" OFF keeps playing. To stop it, press F1 or select Menu "Stop all".
- A pad with Pad setting "Stop on key release" ON also stops, as if the key were released, when KPad becomes inactive while the key is held down, when Setting "Play with numpad" is changed, and when Setting "Play even when inactive" is switched.

## Play length

Pad setting "Play length (…)..." opens the dialog. The value in parentheses is the current play length.

- When the play length is longer than the audio data, the time after the data counts as silence. Example: with 600 ms of data and a play length of 1000 ms, the sound plays for 600 ms followed by 400 ms of silence. The pad is shown as playing (orange) during those 400 ms too. With Loop playback ON, the 1000 ms repeats.
- When the play length is shorter than the audio data, the sound stops partway (with Loop playback ON, it returns to the beginning partway). A click noise may be heard at the cut.

### Units

| Unit | Description |
| --- | --- |
| ms / s | Time |
| src smp | Number of samples (frames) in the original file. Points to the same position in the waveform even if the playback device changes |
| out smp | Number of samples (frames) at the sample rate of the playback device. The same value means a different time depending on the playback device's sample rate |

- Below the input box, the value converted to the other units is shown. Exact values are marked "=", and rounded values "≈". When the play length is 0, the length of the audio data is shown (src smp for MP3 is an estimate). If the file has not been loaded, the original sample rate is unknown, so "—" is shown.
- Below that, the sample rates of the output (playback device) and the original waveform are shown.
- Changing the unit converts the value so that the length stays the same (ms and smp are rounded to integers, s to 3 decimal places).
- The time actually played is limited to 3600 seconds. The values you can enter are also limited to the length that plays for 3600 seconds.

### Basis (before conversion / after conversion)

Choose in the dialog's "Playback speed: ○before conversion ○after conversion" which length the play length means. The default is before conversion.

| Basis | Meaning of the play length | Example (2× speed, play length 1000 ms) |
| --- | --- | --- |
| Before conversion | Length on the original data (speed ×1). The time actually played is "play length ÷ speed" | Plays for 500 ms |
| After conversion | Length actually played | Plays for 1000 ms |

- src smp and out smp are also counted on the chosen basis.
- Switching the basis converts the value so that the length actually played stays the same.
- A pad set to after conversion is shown like "1000 ms (after conversion)".
- At speed ×1, both choices give the same result.

## Volume / pan

Pad setting "Volume / pan (…)..." opens the dialog. The values in parentheses are the current volume and pan.

| Setting | Range | Default | Description |
| --- | --- | --- | --- |
| Volume | 0–100% | 100 | Factor applied to the amplitude (50% halves the amplitude) |
| Pan | L100–C–R100 | C | At 0 (C), both sides keep the volume. Panning to R lowers only L, and panning to L lowers only R. At L100 / R100, one side is silent |

- Pan is shown as L30, C, R30 and so on (C is the center).

## Playback speed

Pad setting "Playback speed (…)..." opens the dialog. The value in parentheses is the current playback speed. The pitch changes with the speed (2× speed is one octave higher).

| Unit | Range | Default | Description |
| --- | --- | --- | --- |
| Ratio | 0.125–8× | 1 | Speed factor (3 decimal places) |
| Semitones / cents | Semitones -36 to +36, cents -100 to +100 | 0 | +12 semitones is 2×, -12 semitones is 1/2×. Semitones and cents together up to ±36 semitones |

- Choose the unit with "Unit ○Ratio ○Semitones / cents". Below the input box, the value converted to the other unit is shown. Changing the unit converts the value so that the speed stays the same.
- When OK changes the speed, the pad's file is loaded again (the pad's sound stops, and the pad shows "(loading)" for a moment).

## Settings dialogs

Operations common to the play length, volume / pan and playback speed dialogs.

- Values typed into the input box are reflected in the converted display and the sound before you confirm them. Values out of range are used clamped to the range.
- Clicking [TEST (SPACE)] or pressing SPACE plays the pad from the beginning with the settings you are entering. Releasing it counts as releasing the key, so a pad with "Stop on key release" stops.
- For the playback speed TEST, the data for the entered speed is made before it plays, so a long sound takes time to start.
- OK (Enter) confirms the settings, and Cancel (Esc) returns to the state before the dialog was opened. Closing the dialog stops the sound played by TEST.

## NumLock and the frame indicator

- Setting "Play with numpad" chooses whether the numpad plays when NumLock is ON or when it is OFF (default: when ON). In the other state, pressing the numpad does not play anything.
- While the numpad plays, a frame (the frame indicator) is shown inside the window. While it does not play, the frame disappears.
- The color of the frame can be selected with Setting "Frame indicator color" (default: #4F00FF).

## Play even when inactive

When Setting "Play even when inactive" is ON, the numpad plays even while you use other applications. The default is OFF.

| NumLock state | When you press the numpad |
| --- | --- |
| The state chosen in Setting "Play with numpad" | KPad plays the sound. The key is not passed to other applications |
| The other state | KPad does not play. The key is passed to other applications as usual |

- When the numpad is pressed while holding Ctrl, Shift or Alt, KPad does not play, and the key is passed to other applications as usual.
- While ON, clicking a pad does not make KPad active. To make KPad active, click its title bar.
- The ON / OFF setting is saved and kept at the next start.
- This feature uses a keyboard hook (a Windows mechanism that receives key input on the side). If it cannot be started, a message is shown, and KPad works as when the setting is OFF (it plays only while active).

## Window

- Drag the edge of the window to change its size.
- When Setting "Start with the last position and size" is ON (default), KPad opens at the position and size it had when it last exited. If that position is not on any monitor (for example, when a monitor has been removed), KPad opens at the default position and size.
- Setting "Always on top" (F12) keeps the window in front of other windows.

## Output settings

Setting "Output settings (…)..." opens the dialog. The values in parentheses are the current output method and the playback device following.

| Item | Description |
| --- | --- |
| Follow playback device | Auto: when the Windows default playback device changes, the output is reopened automatically (default). Manual: it is not reopened |
| Output method | How the sound is output (table below) |
| latency(ms) | Requested delay (1–1000). Smaller values may shorten the time from pressing a key to hearing the sound, but values that are too small make the sound break up |
| Reconnect | Reopen the output right away with the selected output method and latency |
| OK | If the output method or latency was changed, reopen the output and close the dialog |
| Cancel | Close without using the changes. If the output was reopened with [Reconnect], return to the settings at the time the dialog was opened |

| Output method | Description |
| --- | --- |
| WASAPI shared / low latency (IAudioClient3) | Default. Plays together with other applications. How short the delay can be depends on the audio driver |
| WASAPI shared / event | Plays together with other applications |
| WASAPI shared / polling | Same as above, with a different way of passing data |
| WaveOutEvent | Older output method |
| WASAPI exclusive / event | While open, other applications cannot play sound on the same device |
| WASAPI exclusive / polling | Same as above, with a different way of passing data |

- The default latency is 1. With WASAPI shared / low latency, this means the shortest period the driver accepts.
- If WASAPI shared / low latency cannot be opened, the output is reopened with WASAPI shared / event.
- If you switch the default playback device while Follow playback device is Manual, click [Reconnect].
- To use exclusive mode, turn on "Allow applications to take exclusive control of this device" for that device in the Windows sound settings.
- If the output cannot be opened, a message is shown.
- The settings are saved and kept at the next start.

## Log window

A window that shows the output state and the log. Use it when something is wrong, such as when no sound is heard.

- Turn it ON / OFF with Setting "Log window" (default: OFF). Closing the log window with × also turns it OFF.
- While ON, the log is written to `KPad_date_time.log` in the same folder as `KPad.exe`. While OFF, nothing is logged.
- Up to the 10 newest log files are kept, and older ones are deleted. The number to keep can be changed with `MaxLogFiles` in `settings.json`.
- [Save log...] saves the log shown to a file. [Clear] clears the log shown (the log file is not affected).
- When reporting a bug, turn on the log window, repeat the operation that caused the problem, and attach the log file (see "Reporting bugs" in the README).

## Right-click menu

Appears when you right-click on a pad. The first 7 items are settings of the pad you right-clicked.

| Item | Shortcut | Description | Default |
| --- | --- | --- | --- |
| Assign file... | — | Select a file to assign | — |
| Unassign | — | Remove the assignment | — |
| Loop playback | — | See "Play modes" | OFF |
| Play length (…)... | — | See "Play length" | 0 |
| Stop on key release | — | See "Play modes" | OFF |
| Playback speed (…)... | — | See "Playback speed" | ×1 |
| Volume / pan (…)... | — | See "Volume / pan" | 100% / C |
| Stop all | F1 | Stop all sounds that are playing | — |
| Always on top | F12 | Always on top | OFF |
| Play with mouse click | F11 | See "Mouse" | ON |
| Play with numpad → When NumLock is ON / When NumLock is OFF | — | See "NumLock and the frame indicator" | When NumLock is ON |
| Play even when inactive | — | See "Play even when inactive" | OFF |
| Frame indicator color (#…)... | — | Color of the frame. The value in parentheses is the current color | #4F00FF |
| Output settings (…)... | — | See "Output settings" | — |
| Start with the last position and size | — | See "Window" | ON |
| Log window | — | See "Log window" | OFF |
| Language | — | Display language | Japanese |
| About | — | Version, copyright notice, and the location of KPad.exe (click to open the folder) | — |
| Exit KPad | Shift+Esc | Exit | — |

## Display language

Choose the display language with Setting "Language".

- The default is Japanese. To switch to English, right-click a pad and select Language → English.
- Language files are placed in the `language` folder in the same place as `KPad.exe`, named language.<language code>.json. A file for English is included.
- Placing a language file in the `language` folder adds that language. `language\language.en.json` is made so that an AI can create a language file from it. Give this file to an AI and ask it to translate it into the language you want to add.
- Items that have no translation in the language file are shown in Japanese.

### How to make a language file (example using an AI)

1. Give `language.en.json` to an AI with an instruction like this:\
   "Using the English language file (language.en.json) as a reference, create a language file for [language]."
2. Copy the created language file (language.xx.json) to the `language` folder.
3. Check that the added language appears in Setting "Language", and select it.

## Settings file and kit file

| File | Contents |
| --- | --- |
| settings.json | Settings |
| default.kpkit | Kit (the files assigned to the pads, and the settings of each pad) |

- Both are created in the same folder as `KPad.exe`. They are read at startup and saved on exit.
- If a file does not exist, KPad starts in the default state and creates the file on exit.
- If a file cannot be read, a message is shown and KPad starts in the default state. That file is not overwritten on exit.
- Changes made directly to the files while KPad is running are not used, and are overwritten on exit. Edit the files after exiting KPad.
- The kit records the locations (full paths) of the assigned files. If you move the kit to another PC or move the audio files, the files may not be found.

## Notes

- If the total of sounds played together is too loud, the sound may distort. Volume is not adjusted automatically.
- Assigned files are kept in memory in decoded form. At 48 kHz stereo, this is about 23 MB per minute.
- Wireless devices such as Bluetooth headphones and mice add their own delay.
- "Play even when inactive" uses a keyboard hook. Some security software may show a warning or block it. While the setting is OFF, no keyboard hook is used.
- Create a folder for KPad and put it there (e.g. `C:\Bin\KPad\`). If you put it in the same folder as other tools, files such as the settings file may be overwritten and the settings may be broken.

---

<footer>
<p align="center">Copyright (c) 2026 UG.</p>
</footer>
