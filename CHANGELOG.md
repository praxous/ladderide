# Changelog

All notable changes to LadderIDE are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.0] — 2026-12-14

"Upload" is now "Download": LadderIDE uses the PLC words. Download puts the program on
the controller (same keys, Ctrl+U and Ctrl+Shift+U); Upload brings values back.

### Added
- Retentive tags: a Retain column in the Tag Browser. A retentive tag keeps its value
  through a power cycle, stored in EEPROM on an Uno, Nano or Mega. Status-bar space
  meter, Board Config ▸ Retain Commit, Edit ▸ Simulate Power Cycle / Clear Retentive Data.
- Light theme: View ▸ Theme (Dark, Light, Follow Windows).
- Drag a placed instruction to move it along its rung, into a branch or to another rung,
  with a live drop preview.
- Click a tag on an instruction to select it; double-click or F2 edits it in place.
  Drag a tag name between instructions.
- File ▸ New Window and Open Project in New Window; copy and paste rungs between windows.
- Long rungs and instruction descriptions wrap.
- Every value is editable offline, including structure members and single bits of a word.
- Save and Open start in `Documents\LadderIDE\Projects`.
- Save while Online offers to upload the controller's values into the project.

### Changed
- Upload is renamed Download in the menus, toolbar, status bar and output.
- A value typed while Online changes the controller only; the project keeps its initial
  values. I/O forces still belong to the project.
- A download starts every tag, retentive ones included, from the project's values.
- Get Online shows every memory tag, whether or not a rung uses it.
- Instructions can be dropped anywhere. A rung that cannot work (no output, a condition
  right of an output, a JSR in a branch) or a tag of the wrong type is painted red and
  reported at build time instead of being refused.

### Fixed
- After Undo, the canvas could show one program while Save and Download used another.
  Opening a project starts a fresh undo history.
- An input held on through a power cycle was read as a fresh press shortly after start-up.
- In Sim, opening a project saved by a Pro install could show its stored sketch.

## [1.4.1] — 2026-10-31

Pro purchase is open at https://praxous.dev/downloads. Install this update before
activating: 1.4.0 cannot activate a key.

### Added
- Pro activation against the Praxous store: Help ▸ License… (or click the Sim badge).
  One key covers up to 3 computers; Help ▸ License ▸ Remove frees one.

### Changed
- The installer, the application and the uninstaller are code-signed by Praxous LLC.

### Fixed
- The 1.4.0 notes listed Get Online under Pro. It is free: Sim connects to any board
  running a LadderIDE program and shows live values on the rungs.

## [1.4.0] — 2026-10-18

First public release. One installer, two modes: Sim (free) without a key, Pro with one.

### Added
- Ladder canvas with named, typed tags: contacts, coils, one-shots, timers, counters,
  compare, math, CPT, SCP, PID, COP/CPS, convert, sequencers, bit shift, FIFO/LIFO,
  motion axes (stepper, servo, DC).
- Reusable MBS logic blocks and UDS struct types, portable as `.mbs` / `.uds` files.
- Offline simulator with force, toggle and trend recording.
- Device and shield catalog: I2C sensors, DAC/PWM outputs, Ethernet, serial buses.
- Get Online: live values on the rungs over serial (free in Sim).
- Pro: Arduino sketch generation, compile and upload with the bundled arduino-cli
  (Uno/Nano/Mega board support included, offline);
  EtherNet/IP and Modbus TCP server + client, Modbus RTU and DF1 masters (MSG).
- Help ▸ Quick Start, DF1 Setup Guide, a teaching series of example projects,
  the licence agreement and third-party notices from Help ▸ About.

### Notes
- Not yet code-signed: Windows SmartScreen may warn on first run (More info ▸ Run anyway).
- Versions 1.1–1.3 were private test builds and were never published.

[Unreleased]: https://github.com/praxous/ladderide/releases
[1.5.0]: https://github.com/praxous/ladderide/releases/tag/v1.5.0
[1.4.1]: https://github.com/praxous/ladderide/releases/tag/v1.4.1
[1.4.0]: https://github.com/praxous/ladderide/releases/tag/v1.4.0
