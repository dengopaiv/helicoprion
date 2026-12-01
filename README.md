# Helicoprion

An accessible drum machine from Paleozoic Soundsystem: 20 drums, four blocks of 1–32 steps,
sample kits, and every function on the keyboard, made to be used with the NVDA screen reader.

This repository holds the **releases** of Helicoprion: the program to download, its manual,
keys and licence. Development happens elsewhere.

## Download

**[Releases](https://github.com/dengopaiv/helicoprion/releases)**: the newest is
Helicoprion 5.0 beta; download the zip under its Assets.

- Windows 10 or 11, 64-bit
- Portable: unzip the folder anywhere and run `Helicoprion.exe`. Nothing is installed, no
  administrator rights are needed, and nothing goes online.
- NVDA speaks through its Controller Client, which is in the zip. The status bar shows every
  message too.

## Getting started

1. Run `Helicoprion.exe`. It says it is ready and which kit it loaded; the focus is on the
   pattern grid.
2. Press `Q` to turn on step 1 of the Kick, `T` and `A` for steps 5 and 9, and `Space` to
   play. `Space` again stops.
3. Press `2` to choose the Snare and play it, then `T` and `G` for steps 5 and 13.
4. `L` opens the kits: move through a kit's drums to hear them, `Enter` loads it.

`F1` lists every key. The full manual is [MANUAL.html](MANUAL.html) (also beside the program
in the zip), and the keys are in [KEYBINDINGS.md](KEYBINDINGS.md). How Helicoprion grew from
1.0 to now, and why: [CHANGELOG.md](CHANGELOG.md).

## What it does

- **20 drums playing samples**, from **eight kits** or one sound at a time (any WAV, AIFF,
  FLAC, OGG or MP3 file). Hits overlap, are sample-accurate and panned per hit; Closed HH
  chokes Open HH.
- **Sequencer:** four blocks of 1–32 steps. Each pad has a level and a pan; each step has a
  velocity, a pan shift, swing and **ratchets** (2–8 hits with a shape). Divisions 1/4–1/32
  with triplets, per block; **polymetric** blocks.
- **Patterns** (`.shark`) keep everything, including each pad's sample. Patterns of the older
  Helicoprion versions open.
- **Save as sound:** exactly one pass of the pattern, so copies loop; WAV at 44.1 kHz, 16-bit
  with dither, 24-bit or 32-bit float. One pad alone, or every pad to its own file, lined up
  with each other.
- **A safety limiter** at the end of the mix (ceiling −1 dBFS).

## Accessibility

Native Windows controls: menus with keys, real dialogs, and lists and trees that NVDA reads by
itself. The pattern grid reports itself as "Pattern, block 1 of 4" with the step under the
cursor as its value. Every function has a key.

## Kits

Tiktaalik TR Machines, Tiktaalik Vintage Boxes, Tiktaalik Acoustic Latin, Tiktaalik Dark
Electro and Tiktaalik Engines (rendered from the Tiktaalik synthesizer); DrumSynth Machine
(DrumSynth 2.0 sounds rendered by Darkside); Analog Hundred and Rock Room (free sample packs).
You can make your own: the manual says how.

## Licence

Helicoprion is under the [PolyForm Noncommercial License 1.0.0](LICENSE.md): free for any
noncommercial use. The sounds have their own licences and credits, in each kit's
`CREDITS.txt` in the zip; **Rock Room is CC BY-NC 4.0**. The libraries Helicoprion uses are
listed with their licences in `THIRD-PARTY-NOTICES.txt` in the zip, and the manual's Credits
name the people, libraries and published methods behind it.
