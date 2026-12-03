<!-- buddy:visibility=public -->
# Current Task

## Status (2026-12-02): v1.0.1 released (Windows and macOS)

**v1.0.1** is the latest GitHub release: the signed Windows zip and the macOS installer, each with
a `.sha256`. 1.0.0 was committed (`6d94713`) but never tagged or published, so the notes cover
everything since 0.15.0.

A first v1.0.1 (tag on `31aa3c9`) was published on 2026-12-01 and withdrawn the same day; the tag
was deleted. The rerelease adds the macOS build fix and 12 Step legacy port matching (`cb725d1`)
and the hub confirmation below.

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
- Any firmware or bootloader update asks before going through a USB hub (`--fw-update`,
  interactive "Update firmware", `--bootloader-install`, `--bl-send --family`). `--fw-update` used
  to warn and carry on. One YES covers the whole run; anything else aborts before sending. Raw
  sends and `--send-bl-erase-reboot-cmd` name no family, so there's nothing to find on USB.
- `cb725d1`: non-Windows builds compile again, and the legacy version query and firmware dump find
  the device through the family JSON instead of a hardcoded "SSCOM"/"12" substring.

### Tested

- Windows 11 25H2 (build 26200), WMS and WinMM: `-l`, `--id-request`, `--list-normalized`,
  interactive scan, on SoftStep 2.0.9 and 12 Step.
- Windows 11 21H2 VM (build 22000), WinMM fallback: interactive scan and a full 12 Step 1.1.0 update
  (238 chunks, every reply OK). That run predates the progress-line and backend-reason fixes.
- SoftStep 1: bootloader install from legacy firmware, then 2.0.9. It enumerates as `1f38:000a`
  with MIDI PID 10 and answers `--id-request` over WMS and WinMM. Windows had a stale disabled
  entry for that USB ID and serial from earlier testing, so its MIDI ports stayed hidden until it
  was re-enabled in Device Manager.
- Hub prompt: with a 12 Step and SoftStep on a USB 2.0 hub, `--fw-update` aborted on "no" and on
  empty input before sending anything.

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

1. Run the released zip on Windows 10 and Windows 11 24H2 VMs (WinMM fallback, port names, one
   update each), and on the 21H2 VM, which only ran an earlier build. The release notes say these
   are untested.
2. Run `--bootloader-install` over WMS with a v93 SoftStep and a v28 12 Step: the legacy port
   search now goes through the family JSON and hasn't been run on Windows since that change.
3. Bump the `sendsysex` pointer in `mk_firmware_tester` (and its own in `SoftStep`) if wanted.

### Later

- The legacy version query and firmware dump match only a port's shown name, not its other
  Windows names (`getPortNames()`), so a renamed legacy unit needs `--app-port`.
- SoftStep firmware reports the same USB serial (`712-AAAAAA`, seen on both SS1 and SS2), so
  Windows treats every unit of a revision as one device: settings are shared, and two plugged in at
  once may collide.

- Decide whether Linux joins the supported platform list. The full path works.
- `origin/WMS` (`56580a7`) predates the 6.1.0 rebase and is likely obsolete; confirm and delete.
- Drop the bundled `Windows.Devices.Midi2` DLL once the November 2026 Windows update ships the API.
