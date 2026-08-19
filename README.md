# Radio Music Fine Start

Custom firmware for the Music Thing Modular Radio Music / Radio Station hardware, based on Tom Whitwell's original Radio Music firmware.

This build keeps the spirit of Radio Music, but makes the front-panel button useful for finer control of the start point on any sound. The normal Start knob/CV behavior stays intact; holding the button temporarily turns the Start knob into a relative fine trim around the current start position.

## What Changed

- Quick tap the button: advance to the next bank.
- Hold the button: Start knob becomes a relative fine tune for the current start offset.
- Release the button: the fine-tuned offset stays active.
- Reset jack: still works as the reset/retrigger input.
- Start CV: still acts as the main start-position CV.
- `settings.txt`: adds `startFineTuneDivider`.

The current keeper build is:

```text
RadioMusic-FineStartTapBank-v4.hex
SHA256: 4e2a0dbb3cf46142849ab427b3f9b9c4c22d5cb7442cfc943945ac93f2714043
```

## Flashing

Flash this hex with Teensy Loader:

```text
RadioMusic-FineStartTapBank-v4.hex
```

Target hardware:

```text
Teensy 3.1 / Teensy 3.2
Board target: teensy:avr:teensy31
```

Keep a known-good original Radio Music hex nearby before experimenting.

## Panel Behavior

| Control | Behavior |
| --- | --- |
| Reset jack | Retriggers playback from the selected start point |
| Button tap | Advances to the next non-empty bank |
| Button hold | Enables Start fine tune while held |
| Start knob | Normal start offset; fine relative trim while button is held |
| Start CV | Main start-position CV, added to the Start knob/trim |
| Station knob/CV | Selects station/file as in Radio Music |

## Fine Start Workflow

Patch a trigger or gate into Reset if you want externally triggered playback. Patch modulation into Start CV if you want voltage control of the start point.

1. Use the Start knob and/or Start CV to land near the part of the sound you want.
2. Hold the button.
3. Move the Start knob to fine tune around the current Start CV position.
4. Release the button.
5. The fine offset remains active for future reset triggers.

The fine trim is added against the incoming Start CV, so moving the external CV still moves the start point while keeping the tuned offset.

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

Do not put comment lines in `settings.txt` unless comment support is added to the parser. The firmware expects simple `key=value` lines.

## Setting Notes

| Setting | Meaning |
| --- | --- |
| `MUTE` / `crossfade` | Fade during changes to reduce clicks. Smoother, but less immediate. |
| `DECLICK` / `crossfadeTime` | Fade time in milliseconds when fading is enabled. |
| `showMeter` | `1` shows VU meter; `0` shows bank number on the top LEDs. |
| `meterHIDE` | How long bank display remains visible after changing bank, in ms. |
| `chanPotImmediate` | `1` changes station immediately when Station knob moves. |
| `chanCVImmediate` | `1` changes station immediately when Station CV moves. |
| `startPotImmediate` | `1` changes playback position immediately when Start knob moves. |
| `startCVImmediate` | `1` changes playback position immediately when Start CV moves. |
| `looping` | `1` loops files; `0` plays one-shot style after triggers. |
| `anyAudioFiles` | `1` enables WAV/headered audio support in this firmware branch. |
| `pitchMode` | `1` makes Start controls affect pitch/speed instead of start position. |
| `quantizeRootPot` | Pitch-mode only. Quantizes pitch control from the pot. |
| `quantizeRootCV` | Pitch-mode only. Quantizes pitch control from CV. |
| `startCVDivider` | Normal Start control resolution. `1` is finest; higher is coarser. |
| `startFineTuneDivider` | Fine-tune sensitivity while holding the button. Higher is finer/slower. |

Suggested values for `startFineTuneDivider`:

```text
2 = obvious fine movement
4 = quarter sensitivity
8 = very fine trim
16 = extremely fine trim
```

## LED Behavior

With `showMeter=0`, the top four LEDs show the current bank in binary.

```text
0  = off off off off
1  = on  off off off
2  = off on  off off
3  = on  on  off off
...
15 = on  on  on  on
```

The reset LED lights while the button is held for fine tune, and flashes on reset triggers.

## Building From Source

Open the sketch in Arduino IDE with Teensyduino installed:

```text
RadioMusic/RadioMusic.ino
```

Use:

```text
Board: Teensy 3.1 / 3.2
Target: teensy:avr:teensy31
```

The tested build here was compiled with Teensy platform `1.59.0`.

## Known Quirks

- The button is doing two jobs, so fast bank taps can still be a bit fiddly.
- Fine trim persists until reboot/power cycle.
- Start CV and Start knob/trim are summed, then clamped to the valid range. If CV plus offset reaches the end of range, further positive offset will not be audible.
- `settings.txt` comments are not currently supported by this firmware parser.

## Credits

Original Radio Music hardware and firmware by Tom Whitwell / Music Thing Modular.

Original project:

```text
https://github.com/TomWhitwell/RadioMusic
```

This custom build keeps the original license spirit: share changes, credit upstream, and keep the weird little radio alive.
