<!-- buddy:visibility=public -->
# Current Task

## Status (2026-12-01): 1.0.1 release in progress

Version **1.0.1** (`CMakeLists.txt`, README in sync). 1.0.0 was committed (`6d94713`) but never
tagged or published; the latest GitHub release is still v0.15.0. 1.0.1 is the first 1.x release.

### In 1.0.1 since `6d94713`

- `68c2988`: ports are found by any of their Windows names (classic or new-style), via the fork's
  `getPortNames()`. `inc/rtmidi` at `03bb5a6` on `dev-wms` (now `fac7b7a`, below).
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

### RtMidi WinMM `getPortNames()` cache (landed 2026-12-01)

At `03bb5a6` every WinMM port's `getPortNames()` called `MidiLegacyPortDeviceInformation::FindAll()`
(~0.3 s each): with ~30 ports, `-l` over WinMM took 9.4 s and the interactive scan 105 s. Fork
`fac7b7a` caches it per direction, keyed on WinMM's port list (names and device interface paths),
with a 10 s lifetime (1 s if WMS is behind WinMM): `-l` 1.0 s, scan 7.4 s, same output. Reviewed on
the fork; checked with hot-plugs, two 12 Step 1s swapping sockets, and a rename. `inc/rtmidi` and
MIDI_CPP's `examples/rtmidi` (MIDI_CPP `9ffae57`) both pin `fac7b7a`.

Found while testing, fixed upstream later: WinMM `getPortName()` ignores a failed
`midiIn/OutGetDevCaps`, so a device being removed can show a garbage name for a few seconds. It's
on the RtMidi 6.1.1 list and will be merged forward.

### Open

1. Package, sign, tag `v1.0.1`, publish (`RELEASING.md`).
2. Not yet run on Windows 10 or Windows 11 24H2 VMs, or on the 21H2 VM with the final build.

### Later

- Decide whether Linux joins the supported platform list. The full path works.
- `origin/WMS` (`56580a7`) predates the 6.1.0 rebase and is likely obsolete; confirm and delete.
- Drop the bundled `Windows.Devices.Midi2` DLL once the November 2026 Windows update ships the API.
