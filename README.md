# Retune

A MIDI note effect from Unlikelyware that transposes every note by a fixed interval in any
equal division of the octave (EDO): whole octaves plus steps of 1/N octave, for N from 5 to 96.
Put it in front of a synth and a 12-TET keyboard plays in 19-EDO, 31-EDO or 36-EDO steps.

Retune makes no sound of its own. It changes the notes going to the synth after it.

| | |
|---|---|
| Formats | CLAP. VST® 3 and AUv2 (macOS) build from source; ready-built in 0.9.1 |
| Platforms | Linux x86-64, macOS 26 or later on Apple Silicon. No Windows |
| Version | 0.9.2 (preview) |
| License | MIT |

**Downloads:** ready-built plugins are in the
[Unlikelyware downloads](https://github.com/erickampman/unlikelyware). This repo
has the source only.

## What makes it different

- **MIDI 2.0 first.** A shifted note keeps its fraction as a Pitch 7.9 attribute on the Note On,
  so a synth that reads it plays the exact EDO step, not the nearest semitone. A receiver that
  ignores the attribute still gets the nearest key below.
- **The CLAP note dialect too.** Hosts such as Bitwig send plugins CLAP notes, not MIDI 2.0.
  There Retune sends the nearest key plus a tuning expression with the fraction, so a synth that
  honours tuning expressions still hears the EDO step.
- **MIDI 1.0 works, rounded** to the nearest semitone. With 12 divisions every shift is a whole
  semitone, so nothing is lost.
- **No stuck notes.** Each sounding note remembers where it went, so changing the shift while
  notes are held moves only new notes. Note Off, poly pressure and MIDI 2.0 per-note messages
  follow the note they belong to.

## Parameters

| Parameter | Range | Default |
|---|---|---|
| Divisions | 5 … 96: N, the steps per octave | 12 |
| Octaves | −4 … +4 | 0 |
| Steps | −N … +N, in steps of 1/N octave | 0 |
| Dry | Off, On: the original notes too | Off |

The editor is one dial: Divisions as an arc round the outside, Steps the ring inside it and
Octaves the ring inside that. Drag a handle round its ring, or scroll over it; double-click to put
it back. The middle shows the shift in cents, and below it how far MIDI 1.0's rounding is from it.
The **?** in the editor's header opens the full help page ([resources/help.md](resources/help.md))
in your browser.

The shift is `12 × Octaves + 12 × Steps / N` semitones. Lowering Divisions clamps Steps to the
new range. Notes shifted out of MIDI's 0–127 range are dropped. Everything that isn't a note
(CCs, channel pitch bend, program change, SysEx, clock) passes through unchanged.

With Dry on, each note also plays unshifted, so you hear the original and the shifted note
together. A note whose shift rounds to its own key plays once, shifted: a channel can't sound one
key twice.

## Which hosts keep the fraction

| Host | What Retune gets | Microtonal output |
|---|---|---|
| [StageHand](https://github.com/erickampman/StageHand) | MIDI 2.0 | Yes (Pitch 7.9) |
| Bitwig | CLAP notes | Yes, to a synth that honours tuning expressions |
| REAPER (7.79) | MIDI 1.0 | Rounded to semitones |
| Hosts that send MIDI 1.0 only | MIDI 1.0 | Rounded to semitones |
| VST3 and AUv2 builds | MIDI 1.0 | Rounded to semitones |

The Unlikelyware synths ([PlainOldSynth](https://github.com/erickampman/PlainOldSynth),
[StruckSynth](https://github.com/erickampman/StruckSynth) and the rest) play Pitch 7.9 notes.

## Known gaps

- **Dry with a shift under a semitone, over MIDI 2.0 or MIDI 1.0** (StageHand, for one): you hear
  only the shifted note. It goes out on the key below its pitch, which is the original's own key,
  and a channel can't sound one key twice. Hosts that send CLAP notes (Bitwig) play both. Shifts of
  a semitone or more play both everywhere.
- **The VST3 shows as an instrument** (a VST3i in REAPER). VST3 has no category for MIDI effects,
  so the wrapper files it as one. It still works as a note effect: put it in the track's FX chain
  before the synth.
- **The AUv2 does nothing in REAPER.** REAPER doesn't pass on an AU MIDI effect's output; use
  the CLAP or the VST3 there. The AUv2 is for Logic's MIDI FX slot.

## Installing

The download holds `Retune.clap`, `Retune.vst3` and, on macOS, `Retune.component` (AUv2). Put each
one you need in its format's folder (create the folder if it isn't there), then rescan plugins in
your host:

| Format | Linux, for you | Linux, every user | macOS, for you | macOS, every user |
|---|---|---|---|---|
| CLAP | `~/.clap` | `/usr/lib/clap` | `~/Library/Audio/Plug-Ins/CLAP` | `/Library/Audio/Plug-Ins/CLAP` |
| VST3 | `~/.vst3` | `/usr/lib/vst3` | `~/Library/Audio/Plug-Ins/VST3` | `/Library/Audio/Plug-Ins/VST3` |
| AUv2 | — | — | `~/Library/Audio/Plug-Ins/Components` | `/Library/Audio/Plug-Ins/Components` |

The `.vst3` and `.component` are bundles (folders): move each one whole. In Logic, the `.component`
goes in the MIDI FX slot.

On macOS, `~/Library` is hidden in Finder: Go ▸ Go to Folder opens it.

A host that is already running keeps the plugins it loaded: quit and restart it. What each platform
needs, and more on rescanning, is in the downloads repo's [install
notes](https://github.com/erickampman/unlikelyware#installing). To build Retune yourself instead,
see below.

## Building from source

```bash
git clone https://github.com/erickampman/Retune.git
cd Retune
tools/fetch_deps.sh
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

[BUILDING.md](BUILDING.md) has the prerequisites for Linux and macOS, the VST3 and AUv2 options
and where each format installs. [docs/design.md](docs/design.md) explains how it works,
including what clap-wrapper does with a note effect.

## Help and bugs

Questions and bug reports go to [GitHub Issues](https://github.com/erickampman/Retune/issues).

## License

MIT. See [LICENSE](LICENSE).

## Trademarks

VST is a registered trademark of Steinberg Media Technologies GmbH. Audio Units, Logic, Mac and
macOS are trademarks of Apple Inc., registered in the U.S. and other countries. Linux is the
registered trademark of Linus Torvalds in the U.S. and other countries. Other product names are
trademarks of their owners, named here only to say what works with what.
