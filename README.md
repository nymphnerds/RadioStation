# Radio Station Fine Start

Custom firmware for the Music Thing Modular Radio Music / Radio Station module, based on Tom Whitwell's original Radio Music firmware.

This version adds a fine start-position mode to the panel button. A quick tap still changes bank. Holding the button lets the Start knob act as a finer relative trim around the current start point.

## Features

- Tap the button to advance to the next non-empty bank.
- Hold the button to enable fine start control.
- Fine start trim is relative and remains active after the button is released.
- Reset input still retriggers playback.
- Start CV remains active and is summed with the Start knob/trim.
- Fine sensitivity can be set from `settings.txt` with `startFineTuneDivider`.

## Firmware

Flash this file with Teensy Loader:

```text
RadioMusic-FineStartTapBank-v4.hex
```

Checksum:

```text
SHA256: 4e2a0dbb3cf46142849ab427b3f9b9c4c22d5cb7442cfc943945ac93f2714043
```

Target hardware:

```text
Teensy 3.1 / Teensy 3.2
Board target: teensy:avr:teensy31
```

## Controls

| Control | Behavior |
| --- | --- |
| Reset jack | Retriggers playback from the selected start point |
| Button tap | Advances to the next non-empty bank |
| Button hold | Enables fine start control while held |
| Start knob | Normal start offset; fine relative trim while the button is held |
| Start CV | Voltage control for start position, summed with the Start knob/trim |
| Station knob/CV | Selects station/file as in the original firmware |

## Start Position

The final start point is calculated from the Start knob, Start CV, and any fine trim that has been set while holding the button.

```text
start position = Start knob + Start CV + fine trim
```

The result is clamped to the valid playback range. If the combined value reaches the start or end of the file, extra movement in that direction will not be audible until the summed value moves back into range.

## Fine Start

1. Set the rough start position with the Start knob and/or Start CV.
2. Hold the button.
3. Move the Start knob to fine tune the start point.
4. Release the button.

The fine trim remains active after release, so Reset triggers continue to use the adjusted start point.

## SD Card Settings

Example `settings.txt`:

```text
MUTE=0
DECLICK=15
crossfade=0
crossfadeTime=50
showMeter=0
meterHIDE=2000
chanPotImmediate=0
chanCVImmediate=0
startPotImmediate=0
startCVImmediate=0
looping=0
anyAudioFiles=1
pitchMode=0
quantizeRootPot=0
quantizeRootCV=0
startCVDivider=1
startFineTuneDivider=8
```

The same config is included as [`settings-example.txt`](settings-example.txt).

Do not add comments to `settings.txt`. This firmware expects simple `key=value` lines.

## Settings Reference

| Setting | Meaning |
| --- | --- |
| `MUTE` | Enables muting/fading behavior during changes. |
| `DECLICK` | Declick fade time in milliseconds. |
| `crossfade` | Enables crossfade behavior. |
| `crossfadeTime` | Crossfade time in milliseconds. |
| `showMeter` | `1` shows VU meter; `0` shows bank number on the top LEDs. |
| `meterHIDE` | How long the bank display remains visible after changing bank, in milliseconds. |
| `chanPotImmediate` | `1` changes station immediately when the Station knob moves. |
| `chanCVImmediate` | `1` changes station immediately when Station CV moves. |
| `startPotImmediate` | `1` changes playback position immediately when the Start knob moves. |
| `startCVImmediate` | `1` changes playback position immediately when Start CV moves. |
| `looping` | `1` loops files; `0` plays from Reset triggers without looping. |
| `anyAudioFiles` | `1` enables support for WAV/headered audio files in this firmware branch. |
| `pitchMode` | `1` makes Start controls affect pitch/speed instead of start position. |
| `quantizeRootPot` | Pitch-mode only. Quantizes pitch control from the pot. |
| `quantizeRootCV` | Pitch-mode only. Quantizes pitch control from CV. |
| `startCVDivider` | Coarse Start control divider. `1` is the normal/full-resolution value; higher values reduce movement. |
| `startFineTuneDivider` | Fine Start sensitivity while holding the button. Higher values make the trim finer/slower. |

Suggested `startFineTuneDivider` values:

```text
2 = light reduction
4 = quarter sensitivity
8 = fine trim
16 = very fine trim
```

## LEDs

With `showMeter=0`, the top four LEDs show the current bank in binary.

```text
0  = off off off off
1  = on  off off off
2  = off on  off off
3  = on  on  off off
...
15 = on  on  on  on
```

The Reset LED lights while the button is held for fine start and flashes on Reset triggers.

## Building

Open the sketch in Arduino IDE with Teensyduino installed:

```text
RadioMusic/RadioMusic.ino
```

Build for:

```text
Board: Teensy 3.1 / 3.2
Target: teensy:avr:teensy31
```

The included hex was compiled with Teensy platform `1.59.0`.

## Notes

- The button handles both bank changes and fine start mode.
- Fine trim persists until reboot or power cycle.
- `settings.txt` comments are not currently supported.

## Credits

Original Radio Music hardware and firmware by Tom Whitwell / Music Thing Modular.

Original project:

```text
https://github.com/TomWhitwell/RadioMusic
```
