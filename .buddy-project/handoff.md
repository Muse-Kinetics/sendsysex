<!-- buddy:visibility=public -->
# Handoff

## What This Project Is

SendSysEx is a C++11 CLI tool built with CMake. It has two modes:
1. **Raw send** — send any `.syx` file to a named/numbered MIDI port
2. **Automatic firmware update** — family-aware two-step bootloader update using JSON device/family databases

It also carries the legacy bootloader-trojan install for pre-bootloader SoftStep / 12 Step units
(`--bootloader-install`, `--bl-send`), and an interactive mode when run with no arguments.

## Where things stand (2026-12-02)

**v1.0.1 is the current release** (Windows signed zip and macOS installer). 1.0.0 was committed
but never tagged. Since v0.15.0:

- **Windows MIDI Services in-box API:** WMS builds against Microsoft's `Windows.Devices.Midi2`
  In-box Preview 11 NuGet package and ships its DLL next to the exe until Windows includes the API
  (`cmake/WindowsMidiServices.cmake`, `WindowsMidiServices_ROOT`). WMS needs Windows 11 25H2 or
  later; older Windows uses WinMM.
- **RtMidi:** `inc/rtmidi` is the fork rebased on RtMidi 6.1.0 (`dev-wms`), with `int
  sendMessage()`, `drain()` and `getPortNames()` on top. Ports are matched by any of their Windows
  names.
- **USB hub check** on Windows: any firmware or bootloader update asks before going through a hub.
- **Device database and payloads:** EM Pro family; SoftStep **2.0.9** and 12 Step **1.1.0**
  defaults; per-family `requiresSignedCrc` / `usesLegacyTrailer` flags; `-f` payload override for
  `--fw-update`.
- **Bootloader-install safety and Linux:** the dump gate no longer accepts its own echoed request,
  and the Linux/ALSA install path works end to end (2026-09-06).
- **1.0.1 output cleanup:** RtMidi warnings hidden unless `--midi-warnings`, per-family scan
  progress in interactive mode, an 80-column progress line, and a plain reason when Windows is too
  old for WMS.

The RtMidi WinMM `getPortNames()` cache landed as fork `fac7b7a`. See `current-task.md`.

The four firmware-update reliability mechanisms (all tool + `data/families/*.json`, **no MIDI_CPP
change**) are described in full in `decisions.md`:

- CoreMIDI `drain()` pacing in `chunkedSysExTransfer.h` (no-op on Windows).
- `rebootsToAppOnFinalChunk` — skip the doomed final-chunk bootloader handshake.
- `versionEncoding: "bcd16"` — QuNeo's 2-byte nibble-BCD id-reply decode (1.2.31, was misread "18.0.0").
- `confirmByAppReconnectOnly` — reconnect-based confirmation for EM1 firmware (MalletStation) that
  has no standard identity reply (reports version via OSC-over-SysEx only).

## Branch landscape

- **`main`**: the release line.
- **`origin/WMS`** (`56580a7`): the original WMS/RtMidi + cmake-preset branch, from before the
  in-box API and the 6.1.0 rebase. Probably obsolete; confirm nothing in it is wanted, then delete.
- **`origin/bootloader_ug`**: fully merged into `main`.

**Submodules:**
- `inc/rtmidi` is the Muse-Kinetics RtMidi fork, tracking `dev-wms` (RtMidi 6.1.0 plus `int
  sendMessage()`, `drain()`, `getPortNames()`), pinned at `fac7b7a`.
- `lib/MIDI_CPP` is at `9ffae57`; its nested `examples/rtmidi` is also `fac7b7a`. SendSysEx only
  compiles MIDI_CPP's `src/`, but keep the two rtmidi pins equal.

## Repository Layout

```
src/          — C++ sources (SendSysEx.cpp is the entry point)
inc/          — Headers; inc/rtmidi is a git submodule (Muse-Kinetics RtMidi fork)
lib/MIDI_CPP  — git submodule; SysEx framing/CRC + device metadata (sources compiled into the binary)
lib/json      — git submodule; nlohmann/json (header-only)
lib/syxMfg    — git submodule; manufacturer-ID lookup
data/         — Device database (kmi_device_database.json), per-family JSONs, schema
syx/          — Firmware payload .syx files, organized by family
scripts/      — helper scripts (e.g. fix-alsa-plugin-dir.sh)
build/        — CMake build output (gitignored)
dist/         — Release zips and checksums (gitignored)
```

## What's Working

- CMake builds on macOS, Windows, and Linux.
- **Windows backends:** WinMM and WMS, with a runtime probe and fallback. `--midi-backend` or
  `KMI_MIDI_BACKEND=winmm` forces one.
- **Firmware update** for: 12 Step, BopPad, EM Pro, K-Board, KBP4, MalletStation, MimicHub, QuNeo,
  QuNexus, SoftStep, SoundStation.
- **Legacy bootloader-trojan install** for SoftStep and 12 Step (`--bl-send`,
  `--bootloader-install <family>`). Hardware-validated on macOS and Windows (SoftStep v93, 12 Step
  v28). SoftStep is also validated end-to-end on Linux/ALSA (2026-09-06). On Windows,
  `--bl-send` requires WMS.
- **Release packaging:** `package-release.ps1` (Windows) and `package-release-macos.sh` (macOS `.pkg`).

## Key Files to Know

- `src/SendSysEx.cpp` — argument parsing, mode dispatch, raw send, legacy bootloader-install flow
- `src/kmiDevice.cpp` / `inc/kmiDevice.h` — port discovery and state, identity handling,
  `runAutomaticUpdate()` (the `--fw-update` state machine)
- `inc/chunkedSysExTransfer.h` — chunked send, per-chunk identity-reply handshake, whole-transfer retry
- `src/bootloaderUpgrade.cpp` / `inc/bootloaderUpgrade.h` — legacy trojan image decode
- `inc/bootloaderSend.h` — legacy sector-wise send (one SysEx message, timed spans)
- `src/deviceDatabase.cpp` — loads `data/kmi_device_database.json` + family JSONs; per-backend
  port-name normalization
- `src/midiBackend.cpp`: Windows WMS/WinMM backend selection and the reason shown in the banner
- `src/usbTopology.cpp`: finds where a device is plugged in (Windows); `confirmUsbHub()` in
  `SendSysEx.cpp` asks before an update through a hub
- `cmake/WindowsMidiServices.cmake`: finds and bundles the `Windows.Devices.Midi2` package
- `data/families/*.json` — per-family discovery, identity, transport timing and wire conventions
- `inc/rtmidi` — submodule; **do not replace** with upstream RtMidi
- `CMakeLists.txt` — version is the single source of truth

## What needs to happen next

See `current-task.md`. In short:
1. Run v1.0.1 on the Windows 10 and 11 24H2 VMs, and a legacy bootloader install over WMS.
2. Decide on Linux support.
3. Retire `origin/WMS`.

### Release mechanics (when there is a next release)
- Bump `project(SendSysEx VERSION X.Y.Z)` in `CMakeLists.txt` — the single source of truth — and sync
  the `Version` line + "Last updated" date in `README.md`.
- Package + sign on Windows with `package-release.ps1` (SafeNet token is office-only, see
  `blockers.md`); macOS via `package-release-macos.sh`. Then tag `vX.Y.Z` and `gh release create`
  (see `commands.md`).

### Standing items
- No automated tests — all validation is manual smoke-test on hardware.

## How to Start

```sh
git submodule update --init --recursive
cmake -B build
cmake --build build
./build/SendSysEx -l          # list ports
./build/SendSysEx --help
```

On Windows use CMake 3.24 or later (the copy bundled with VS 2022 works if the one on PATH is
older). Building with WMS needs `WindowsMidiServices_ROOT` pointing at the unpacked
`Windows.Devices.Midi2` NuGet package; see README.md.

## Release Process

See `RELEASING.md` (Windows and macOS). Windows signing requires the SafeNet code-signing token
(office-only).
