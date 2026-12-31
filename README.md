# Amenaughty

Live jungle firmware for the M-VAVE FM-1. It plays a drum break and lets you tear it up from the panel.

## Play

| Control | What it does |
|---|---|
| **PLAY** | Start / stop |
| **White keys** (hold) | Stutters, rolls, stretch and echo |
| **K1 Variation** | Fills, swaps and flips in the pattern |
| **K2 Warp** | Stretches some hits, now and then an octave down |
| **K3 Candy** | Ear candy: bursts of mangled hits in place of the break. Higher is busier and faster |
| **K4 Kick** | A kick on every beat that pumps the rest. Off at zero, harder and more distorted higher up |
| **ALGORITHM** | Choose the break |
| **PRESETS** | Step through your saved presets |
| **SELECT** | Tempo (hold **SEL** for fine steps) |
| **SEL + ALGORITHM** | Pitch the break down |
| **OCT− / OCT+** | Half time / double time |
| **SEQ** | Automatic fills |
| **REC** | Freeze the current pattern |
| **HOME** | Back to the home screen; press again to reset Variation, Warp, Candy and Kick |

## Black keys

Keys are in order from the left.

| Key | What it does |
|---|---|
| **OP1–OP4** | Single hits: kick, snare, kick, snare |
| **OP5** (hold) | Dub echo |
| **OP6** (hold) | Triplet repeat |
| **PIT** (hold) | Mute the break |
| **GLO** (hold) | Mash: a mix of all your breaks |
| **MONO** (hold) | Candy solo |
| **POLY** (hold) | Feedback |
| **Last black key** (hold) | Lo-fi max |

## Presets

Press **SAVE** to open the list. A preset keeps the break and all your settings.

- **New:** choose **+ NEW PRESET** and press SAVE.
- **Replace:** press SAVE twice on a preset.
- **Delete:** press REC twice.
- **Reorder:** turn ALGORITHM.
- **Leave:** press HOME.

**Press stop before switching off**, so changes are written to memory. Removing or replacing a break also removes its presets.

## Effects pages

- **FX:** K1 Saturate, K2 Compress, K3 Kick volume, K4 Transient (sharper hits and a little sub boom).
- **ENV:** four-band EQ.
- **EDIT:** tap for MIDI and Bluetooth connections; hold to see processor use.

## Computer and MIDI

Amenaughty follows MIDI clock from USB, Bluetooth or the TRS input, and sends clock when you press PLAY on it. On your computer it currently appears as **AMENITY**.

USB recording has six channels (44.1 kHz):

| Channels | Sound |
|---|---|
| 1–2 | Full mix |
| 3–4 | Break |
| 5–6 | Candy |

## Breaks

**Amen** and **Think** are built in, and there are four slots for your own.

To add your own, open the [breaks upload page](https://rybakatcha.github.io/Amenaughty/) in Chrome or Edge, with the FM-1 on USB and stopped. Installing a different firmware may erase your breaks, so keep your WAV files.

## Install

1. Open the **Actions** tab of this repository and run **Build and attest firmware**.
2. Download **packages** from the finished run and unzip it.
3. Install the `.fwsc` file with an installer that accepts your own file, such as The Firmware Hub.

## For developers

Clone with `git clone --recursive`. `sh build.sh --host` builds the desktop simulator and `sh tests/run_tests.sh` runs the tests. The sound engine is in `app/jungle/`, the controls and screen in `app/app.c`.

## Credits and licence

Based on **Amenity** by Presethead. Built on [fm1-base](https://github.com/charlesvestal/fm1-base) by Charles Vestal and felucca-bsp, from Felucca by Leo Kuroshita. SEA audio codec by Dani Biró. Not affiliated with M-VAVE.

The code is [GPL-3.0-only](LICENSE.md). `base/` is MPL-2.0 and the SEA codec is MIT.

The built-in breaks are **not** covered by the licence; all rights belong to their owners:

- **Amen, Brother**, The Winstons (1969)
- **Think (About It)**, Lyn Collins (1972)

Details are in [assets/third-party/](assets/third-party/).
