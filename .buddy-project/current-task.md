# Current Task

## Status (2026-11-25): 1.0.1 on `main`, release pending

Version **1.0.1** (`CMakeLists.txt`, README in sync). 1.0.0 was committed (`6d94713`) but never
tagged or published; the latest GitHub release is still v0.15.0. 1.0.1 is the first 1.x release.

### In 1.0.1 since `6d94713`

- `68c2988`: ports are found by any of their Windows names (classic or new-style), via the fork's
  `getPortNames()`. `inc/rtmidi` at `03bb5a6` on `dev-wms`.
- RtMidi warnings are hidden by default; `--midi-warnings` shows them. They're about the system's
  ports (e.g. a WMS device whose groups have no MIDI 1.0 port), not the transfer.
- Interactive mode starts when the only arguments are the global options (`--midi-backend`,
  `--timestamp`, `--midi-warnings`). Before, `--midi-backend winmm` alone failed with
  "No SysEx file specified".
- The interactive scan prints one line per family as it goes, with the port, state and time, then
  the total. It used to sit on "Scanning connected MIDI devices ..." with no output.
- The "Port translations" table no longer prints on every connect; `--list-normalized` shows it.
- The transfer progress line fits in 80 columns. At ~130 it wrapped in a 120-column console, and
  `\r` can't redraw a wrapped line, so every update became a new line.
- On Windows older than 11 25H2 the backend line says the OS doesn't include WMS, instead of RtMidi's
  "service is not running and could not be started" (the bundled DLL loads, so RtMidi blames the
  service).

### Tested

- Windows 11 25H2 (build 26200), WMS and WinMM: `-l`, `--id-request`, `--list-normalized`,
  interactive scan, on SoftStep 2.0.9 and 12 Step.
- Windows 11 21H2 VM (build 22000), WinMM fallback: interactive scan and a full 12 Step 1.1.0 update
  (238 chunks, every reply OK). That run predates the progress-line and backend-reason fixes.

### Open before the 1.0.1 release

1. **RtMidi WinMM `getPortNames()` speed-up, under review on the fork.** In `03bb5a6` every WinMM
   port's `getPortNames()` calls `MidiLegacyPortDeviceInformation::FindAll()` (~0.3 s each). With
   ~30 ports, `-l` over WinMM takes 9.4 s and the interactive scan 105 s. The local fix caches one
   `FindAll()` per direction, keyed on each WinMM port's device-interface path, with a 3 s
   lifetime: `-l` 1.0 s, scan 7.4 s, WMS unchanged, identical output. It's uncommitted in
   `inc/rtmidi`; the release should pin the reviewed fork commit. Still to check: hot-plug, a
   rename in Windows MIDI Settings, and swapping two identical units.
2. Rerun on the 21H2 VM with the current build, then Windows 10 and Windows 11 24H2 VMs (WinMM
   fallback, port names, one update each).
3. Package, sign, tag `v1.0.1`, publish (`RELEASING.md`). Bump the nested rtmidi copy in
   `lib/MIDI_CPP` to the same fork commit.

### Later

- Decide whether Linux joins the supported platform list. The full path works.
- `origin/WMS` (`56580a7`) predates the 6.1.0 rebase and is likely obsolete; confirm and delete.
- Drop the bundled `Windows.Devices.Midi2` DLL once the November 2026 Windows update ships the API.
