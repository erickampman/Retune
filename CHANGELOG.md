# Changelog

All notable changes to Retune. Versions follow the git tags; the format is
[Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

## [0.9.6] - 2027-01-01

### Changed

- The editor's logo, Help button and Dry switch come from uw-ui, the code the other products' editors
  share. Nothing looks, works or sounds different.

## [0.9.5] - 2026-12-24

### Fixed

- Linux: the VST3 could crash its host when its editor was opened a second time (in REAPER,
  clicking the plugin's name in the FX window does this). The CLAP and the macOS builds were not
  affected.

## [0.9.4] - 2026-12-24

### Added

- The editor's header shows the version; a build off a release's tag adds its commit.

## [0.9.3] - 2026-12-19

No changes; released with the other products at 0.9.3.

## [0.9.2] - 2026-12-08

No changes; released with the other products at 0.9.2.

## [0.9.1] - 2026-11-26

### Changed

- The AUv2 is built with Unlikelyware's fork of clap-wrapper and sends MIDI 2.0 to a host that takes
  it, so in Logic the shift's fraction reaches the synth instead of being rounded to a semitone.

- Help opens the help page in a window of the plugin's own, not in the web browser. Nothing is
  written to the temp folder, and on Linux no web server runs in the host any more.

## [0.9.0] - 2026-11-14

First public preview.

### Added

- MIDI note effect that transposes every note by whole octaves plus steps of 1/N octave, for N from
  5 to 96.
- The fraction kept as a MIDI 2.0 Pitch 7.9 attribute, or in the CLAP note dialect for hosts such as
  Bitwig; MIDI 1.0 rounded to the nearest semitone.
- No stuck notes: each note remembers where it went when the shift changes.
- CLAP plugin for Linux (x86-64) and macOS 26 or later (Apple Silicon).

### Known gaps

- See the README's Known gaps section.
