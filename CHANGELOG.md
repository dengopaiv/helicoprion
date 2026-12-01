# Helicoprion: how it grew

Helicoprion is an accessible drum machine for Windows, made to be used with the NVDA screen
reader, by Paleozoic Soundsystem. This is its history: every version, what it brought, and
why the project changed course when it did. The newest version is first.

**1.0 is the first full release.** Before it, Helicoprion went through development versions
numbered from 1.0 to 5.0 beta. They keep those numbers here, marked **dev**, so "dev 1.0"
(2025) and the released 1.0 (2026) are not confused; the released 1.0 was developed as 5.0
beta. Pattern files have numbers of their own (format 3.0 to 5.1), which are unchanged.

## The story so far

| When | Version | What happened |
| --- | --- | --- |
| Nov 2025 | dev 1.0 | A keyboard-driven drum machine: 10 synthesized drums, 4 blocks of 16 steps, built on JUCE and the MDA DrumSynth engine |
| Nov 2025 | dev 2.0–2.2 | The groove: swing, 1–32 steps per block, step divisions, polymetric blocks, ratchets |
| Nov 2025 | dev 3.1 | Stereo: pan per step and per drum, random pan |
| Dec 2025 | dev 4.0 beta | A new sound engine, Tiktaalik (the family's own drum synthesizer), and 20 drums |
| Dec 2025–Jun 2026 | — | Helicoprion becomes part of Paleozoic Soundsystem |
| Nov 2026 | (dev 4.x, not released) | A full review of the JUCE version: direct NVDA speech, a kit browser, safe audio, drift-free timing, a true WAV export |
| Nov 2026 | dev 4.5 beta (not released) | The sample edition: the synthesizer steps aside, eight sample kits and a limiter take over |
| Dec 2026 | **1.0** | **The first full release.** Rewritten on wxWidgets with native Windows controls; the sound proven unchanged |

**From synthesizer to samples.** Helicoprion began as a front end for synthesized drums: MDA
DrumSynth in dev 1.0, then Tiktaalik in dev 4.0. Tiktaalik grew into a large instrument of its own
and needed rebuilding without JUCE, so in dev 4.5 Helicoprion stopped depending on it and plays
sample kits instead, five of them rendered from Tiktaalik's own kits. Tiktaalik's sounds live
on in those kits; patterns made with the synthesizer still open and keep their synth settings.

**From custom controls to native ones.** Up to dev 4.5 the window was drawn by JUCE, and every
control had to be taught to speak to the screen reader; the November 2026 review spent much of
its effort on panels that lost focus, values spoken twice and buttons that didn't say whether
they were on. 1.0 moved to wxWidgets, where menus, dialogs, lists and trees are Windows' own and
NVDA reads them by itself. Only the pattern grid is a custom control.

**Keeping the sound while changing everything else.** Before the JUCE version was retired, a
"port gate" rendered test patterns on every kit with both versions and compared them sample by
sample: 45 of 65 renders identical, the other 20 within −128.9 dBFS (far below hearing). The
sequencer, sample engine, limiter and pattern rules carried over; only the window is new.

**How it is made.** Helicoprion is written with the help of Claude (Anthropic's AI) and tested
by its author with NVDA: each version is used with the screen reader before it is called done,
and what that testing found is listed under the version that fixed it. Automatic tests check
the sequencer, the export and the pattern files, and a self-test drives the whole window
silently, including asking Windows what every control's name is.

---

## 1.0 — 2026-12-01: the first full release

The first released version, and the first on wxWidgets, with native Windows controls
(developed as 5.0 beta). The sequencer, the sound and the files are those of dev 4.5 beta; the
window is new.

### The window
- **Menus with keys** (File, Pattern, Drum, Help); the settings panels became **real dialogs**
  with native focus, `Tab`, `Esc` and titles; the kit and sound browsers are native lists and a
  tree; file dialogs are Windows' own.
- **The pattern grid** is one control: `Up`/`Down` choose the drum, `Left`/`Right` the step,
  `Enter` turns it on or off, `Shift+Enter` edits it, `Ctrl+Enter` sets a ratchet, `Page
  Up`/`Page Down` change the block. It reports itself as "Pattern, block 1 of 4" and edits all
  of a block's steps, up to 32 (the old grid reached only steps 1–16).
- **File keys:** `Ctrl+O` open, `F2` save, `Shift+F2` save as, `F3` save as sound; `F5` plays or
  stops, also inside dialogs; `F1` lists every key. `Ctrl` + step keys stay the ratchets.
- **Previews** in the step, block and drum settings (`F6`): the step alone with its settings as
  they are now, the block alone and once, or the drum's sound. A preview stops the pattern so it
  is heard alone.
- Kits **load in the background**: the window never waits for the disk, and all 20 drums switch
  together when the new kit is ready.
- Settings are remembered between runs, including the last kit, which loads at the next start.
  A changed pattern asks to be saved before closing; a pattern given on the command line opens.

### Pads and steps
- **A pad has a level and a pan, and its steps are relative to them.** A step's velocity is a
  share of the pad's level and its pan is a shift from the pad's pan, so moving the pad moves
  all its steps together.
- **Randomise a pad's steps once:** a velocity variation and a pan spread, for this block or all
  blocks. Each step keeps the value it gets, so the loop sounds the same every time. Random pan
  on every hit stays, for live play.
- Pattern format 5.1 stores each pad's level and pan; older patterns are converted when opened
  and sound as they did.

### Saving sound
- **Save as sound writes exactly one pass**, from the first step to where the pattern starts
  again, so copies placed end to end loop. (It used to add two seconds of tail.)
- 16-bit with dither, 24-bit or 32-bit float; the last format used is remembered.
- **Pads as sounds:** save one pad alone (its settings, `Alt+S`) or every pad to its own file
  (`Shift+F3`). Each file is the whole pattern's length with only that pad, so the files line up
  in an editor. A silent pad is never saved; Helicoprion says why.

### Sounds and credits
- The five Tiktaalik kits are rendered again by Tiktaalik's reviewed engine (band-limited,
  oversampled, envelope and filter fixes): all 100 sounds changed a little, none peaks above
  0 dBFS.
- The manual has a **Credits** section; each kit's `CREDITS.txt` names the source of every
  sound. `THIRD-PARTY-NOTICES.txt` holds the libraries' licences.
- The Plaadid (breaking CDs) and Floppy and Friends kits were removed: they aren't drum sounds.

### Found in NVDA testing
- Dialog controls were read with the wrong names (Ratchet read as "Pan", sliders as their own
  values): Windows names a control after the text just before it, and the labels came after
  their controls. The self-test now asks Windows for every control's name.
- Some `Alt` letters were used twice in one dialog, so the letter moved between two controls.
  The self-test now checks every dialog and menu for that.

### Other changes
- **Licence: PolyForm Noncommercial 1.0.0** (the JUCE versions were GPLv3).
- Speech goes straight to NVDA through its Controller Client, and the status bar shows every
  message.
- A portable zip: no installer, the Microsoft runtime included, nothing downloaded at any time.

## dev 4.5 beta — 2026-11-29: the JUCE sample edition (not released)

Helicoprion without the Tiktaalik synthesizer, playing sample kits. The last JUCE version; it
was archived and never released, and 1.0 took its place.

- **Sample kits:** a folder per kit with a `kit.json` (which sound plays on which drum) and a
  `CREDITS.txt`. Eight kits: Tiktaalik TR Machines, Vintage Boxes, Acoustic Latin, Dark Electro
  and Engines (rendered from Tiktaalik); DrumSynth Machine (DrumSynth 2.0 sounds rendered by
  Darkside, used with his permission); Analog Hundred and Rock Room (free sample packs).
- **A safety limiter** at the end of the mix, live and in export (ceiling −1 dBFS, transparent
  below it). Samples have no limiter of their own: four drums on one step reached +7.5 dBFS.
- **A sound browser** (`Shift+L`): every kit's sound for the chosen drum plays as you move,
  `Enter` puts it on the drum. The kit browser plays a kit's drums before you load it.
- A drum without a sample is silent; loading a kit sets all 20 drums.
- Patterns made with the synthesizer still open: their synthesized drums play the current kit,
  and their synth presets are kept and saved back unchanged for when Tiktaalik returns.
- Removed for now: the Tiktaalik synthesizer and its presets.

## The 2026 review of the JUCE version (not released)

In November 2026 the JUCE version was reviewed from end to end before going further. This work
is part of dev 4.5 beta.

### Added
- **Direct NVDA speech** through the NVDA Controller Client; the program checks for it at
  startup and never downloads it.
- **Kit browser** (`L`) and **preset browser** (`Shift+L`): hear each drum as you move, load
  with `Enter`.
- Polymetric step counts per drum (the mode existed, but nothing could set them).
- Pattern format 5.0: per-step pan, per-drum pan, and each drum's sample file, reloaded with the
  pattern.
- Sliders answer `Home`/`End` and `Page Up`/`Page Down`; pan reads "Left 30", "Centre".
- Automatic tests of timing, divisions, polymetric blocks, ratchets, export and pattern files.

### Fixed
- **Speech:** status messages often went unspoken; values were spoken twice; step buttons
  didn't say whether they were on; startup announced default values over the welcome.
- **Panels:** focus now moves in and back out, `Tab` stays inside, only one panel is open at a
  time, and keys no longer change the pattern behind an open panel.
- **Crashes** on Stop with swung or ratcheted hits pending, on loading a sample while it played,
  and on bad values in a pattern file.
- **Timing:** the tempo drifted; division changes waited for a BPM change; the per-block division
  was never used; polymetric drums went silent instead of looping; the playhead ran a step ahead.
- **Samples:** two hits in one audio block played only the last; tails were cut; samples played
  out of tune when their rate differed from the sound card's.
- **WAV export** rendered 128 steps at 1/16 whatever the pattern (a 16-step pattern gave about
  14 seconds of silence), ignored blocks, step counts and divisions, was silent for synthesized
  drums, and deleted the old file before writing the new one.
- Loading a pattern kept leftovers of the previous one and could turn every block off.
- The audio thread no longer allocates memory or shares the pattern with the window unsafely.

### Changed
- Tiktaalik became a library Helicoprion builds from, instead of a diverged copy of its code,
  and its engine was brought up to date (limiter, faithful DrumSynth overtones and noise bands,
  envelope curves the right way round).
- DrumSynth `.ds` presets no longer load directly; Tiktaalik converts them.

## 2025-12 to 2026-06: Paleozoic Soundsystem

With dev 4.0 beta Helicoprion took the company name Paleozoic Soundsystem, and in June 2026 it was
rebranded and its read-me rewritten. It became part of the Paleozoic Soundsystem family of accessible music programs, named
after animals of the Paleozoic era. *Helicoprion* is an early Permian eugeneodont, a relative of
today's ratfish, with a spiral tooth whorl in its lower jaw.

## dev 4.0 beta — 2025-12-09: Tiktaalik and 20 drums

- **The Tiktaalik synthesis engine** replaced MDA DrumSynth: 20 synthesis modules per voice
  (tone, noise, filter, distortion, Karplus-Strong, wavetable, modal resonator, formant,
  granular and more).
- **20 drums** (from 10): Kick, Snare, Clap, Closed and Open HH, three toms, Crash, Ride,
  Rimshot, Cowbell, three congas, Maracas, Guiro, Triangle, Tambourine, Gong. `Ctrl` + number
  chooses drums 11–20.
- 32 voices, so overlapping hits no longer cut each other off; sample-accurate triggering.
- Per-drum presets, saved inside patterns (pattern format 4.0).
- A Clear Settings panel (`Shift+Delete`).

## dev 3.1 — 2025-11-29: stereo

There is no dev 3.0; dev 3.1 followed dev 2.2 on the same day.

- **Pan** per step, per drum and for the whole pattern, with random pan per hit and Randomise
  Pan for a block or all blocks.
- Sliders take an exact value: press `Enter` and type it.
- `Ctrl` + step key turns a step's ratchet on or off.

## dev 2.2 — 2025-11-29: ratchets

- **Ratchets:** a step plays 2, 3, 4, 6 or 8 times, with a shape (none, decay, crescendo,
  triangle, random).
- Ratchet defaults for the pattern and for each block.

## dev 2.1 — 2025-11-26: samples on every drum

- Samples on all 10 drums (from 6); stereo samples become mono at the right loudness, and mono
  samples play on both speakers.
- One Play/Stop button; one remembered folder for every file dialog; saving asks before
  replacing a file.

## dev 2.0 — 2025-11-26: the groove engine

- **Swing:** each step can be pushed toward the next.
- **1–32 steps per block** (from a fixed 16) and **step divisions** from 1/4 to 1/32, with
  triplets.
- Pattern settings (`Shift+-`) and block settings (`-`); copy a block.
- **Polymetric mode:** each drum loops its own number of steps.
- A new default kit; pattern format 3.0.

## dev 1.0 — 2025-11-25: the first drum machine

- 10 drums synthesized by the MDA DrumSynth engine, with 15 TR-808 presets.
- 64 steps in 4 blocks of 16; volume and timing per step.
- Your own samples (WAV, MP3, OGG, AIFF).
- Patterns saved as `.shark` files; WAV export; BPM 20–300.
- Every function on the keyboard, for screen reader users. Built on JUCE.
