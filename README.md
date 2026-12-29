<p align="center">
  <img src="logo/o3.png" alt="o3-sdk logo" width="360">
</p>

<h1 align="center">o3-sdk</h1>

<p align="center"><b>Write your own instrument for the Polyend Tracker: you bring the sound and the screens, the kit does the rest.</b></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg" alt="License: GPL-3.0-or-later"></a>
  <img src="https://img.shields.io/badge/C%2B%2B-17-00599C.svg" alt="C++17">
  <img src="https://img.shields.io/badge/target-MK66%20Cortex--M4F-lightgrey.svg" alt="Target: MK66 Cortex-M4F">
  <a href="docs/NEW-APP.md"><img src="https://img.shields.io/badge/tutorial-your%20first%20app-e5533d.svg" alt="Tutorial"></a>
  <a href="AGENTS.md"><img src="https://img.shields.io/badge/for%20agents-AGENTS.md-555555.svg" alt="For coding agents"></a>
</p>

<p align="center">
  <a href="https://o3chords.com/o3-sdk/"><b>Page</b></a> ·
  <a href="docs/NEW-APP.md"><b>Tutorial</b></a> ·
  <a href="docs/TOUR.md"><b>Tour in pictures</b></a> ·
  <a href="docs/COOKBOOK.md"><b>Cookbook</b></a> ·
  <a href="#quick-start-10-minutes"><b>Quick start</b></a>
</p>

<p align="center">
  <a href="https://o3chords.com/o3-sdk/#film"><img src="docs/img/video.jpg" alt="The o3-sdk film: from an empty folder to an instrument that plays" width="720"></a>
</p>

<p align="center">From an empty folder to an instrument that plays, in under a minute.</p>

A framework for instruments and grooveboxes on the Tracker hardware. **An app built with it is a whole firmware image**: it owns the screen,
the pads, the buttons, the CPU and the memory. The kit is the library underneath: the machine bring-up, the UI toolkit, the audio engine, the
input conventions, a simulator, the build, the tests, the image, the release gate and the install over USB. A new instrument needs only its own
**engine**: its DSP units, its screens, its controls.

- **You write**: units (a parameter table and `process()`), screens (what 48 pads, 33 buttons, one encoder and an 800×480 display mean), a
  sequencer if there is one, and their tests.
- **You get**: clocks, SDRAM, display, input, LEDs, audio, USB console and USB audio, the engine (slots, inserts, sends, master, transport,
  clocked hooks), the header strip, the soft keys, the controls convention, widgets, a headless simulator, `o3sdk_app()` (one CMake call makes the
  simulator and the `.ptf` image with its checks), the CI scripts, the gate, and `o3console.py` to install and inspect an image over USB.

![A new app on o3-sdk in the simulator: the template's PLAY screen with a chord held, and the 48 pads under it](docs/img/template-play.png)

*What `tools/new_app.py` gives you, running in the simulator: one screen, one unit, the kit's header, knob strip and soft keys, a chord held on
the pads. `docs/TOUR.md` shows the rest of what every app gets.*

Two instruments are made with it, each in its own repository: **[o3-303](https://github.com/trak3r-os/o3-303)**, an acid bass machine, and
**[o3-voc03er](https://github.com/trak3r-os/o3-voc03er)**, a vocoder. Both [run in a web page](https://o3chords.com/o3-303/), so you can hear what the kit gives before you
write a line. `docs/NEW-APP.md` takes you from an empty directory to your own image on the unit.

Unofficial; not affiliated with or endorsed by Polyend. "Tracker" is used only to describe the hardware it runs on.

## The hardware

| | |
|---|---|
| CPU | NXP MK66FX1M0, Cortex-M4F at 180 MHz, single-precision FPU only (`double` is emulated in software: never use it) |
| Memory | 1 MiB flash, 256 KiB SRAM (192 KiB SRAM_U + 64 KiB SRAM_L), 16 MiB SDRAM |
| Display | FT812, 800×480, no frame buffer: a display list of at most 2048 words per frame |
| Audio | SGTL5000 codec, I2S + eDMA, 44.1 kHz, 64-frame blocks (261,224 cycles each); line in and microphone on the codec; USB audio out |
| Controls | 48 pads in 4 rows of 12, one monochrome LED each, no velocity; 33 buttons without LEDs; one encoder without a push |
| Other | SD card (FAT), USB device (console and audio on the same port), DIN MIDI (driver built, not run on a unit), FM receiver (Si4703 driver built, host only; not run on a unit) |

## What is verified on the unit

On 2026-10-25 the test session installed HELLO and o3-303 on a unit **over USB** with `o3console.py` and read them back (`docs/hw/2026-10-25-usb.md`):
both boot and run with no blink code; `version`, `state` (the app's own pairs), `cpu`, `log`, `usb` and `leds` answer; `--shot` returns a clean
800×480 screen; injected `key`, `pad` and `enc` drive the app and the pad LEDs follow; the master was recorded over USB audio (HELLO a pad at 523 Hz,
o3-303 playing, channels 7-8, 1-6 silent); 0 underruns and 0 faults over a 10-minute soak; the render took 19.6 % of a block at idle with HELLO
and at most 39.8 % with o3-303 playing; the way back to track3r-os v1.0.0 took about 45 s.

**Not verified yet**: anything that needs eyes, hands or ears (the screen itself, real presses of pads and buttons, the LEDs by eye, sound on the analogue
outputs), the FT812's per-line fill rate, a provoked crash and its record, the final firmware INSTALL from the Config screen, and everything that
is host only: the MIDI core and drivers, the Power switch, the system Config's pages, the app file API, audio in, the FM radio, recording, USB
stems and the computer's return, the card as a USB disk and the screenshot to the card (M2b round 2 and M2c). The per-capability table is
`docs/FRAMEWORK.md` section 10: each row says verified on the unit, host only or planned.

## Quick start (10 minutes)

You need Linux, CMake 3.24 or newer, a C++17 compiler, Python 3, and for the image the Arm GNU Toolchain 15.3.rel1 (`arm-none-eabi`, from Arm's
downloads page). Install on a unit also needs the unit (running track3r-os v1.0.0 or an o3-sdk image) and a USB cable.

```sh
# 1. clone
git clone https://github.com/trak3r-os/o3-sdk.git
cd o3-sdk

# 2. build for the host and run the tests (about 110 seconds with 4 jobs on a recent machine: 70 s of build, 40 s of tests)
cmake -S . -B build-host
cmake --build build-host -j4
ctest --test-dir build-host --output-on-failure

# 3. run the HELLO app in the simulator: PNG snapshots of the screen and the pads, the audio as a WAV
mkdir -p /tmp/hello
build-host/apps/hello/hello_sim --scenario apps/hello/scenarios/tour.txt --out /tmp/hello

# 4. build the firmware image (HELLO's: build-mk66/apps/hello/hello.ptf) and run its static checks
python3 -I tools/fetch_toolchain.py                                  # optional: downloads the pinned toolchain into .toolchains/
export ARM_GNU_ROOT=<the arm-gnu-toolchain-15.3.rel1 directory that holds bin/>   # or set this instead (an explicit path wins)
cmake -S . -B build-mk66 -DO3SDK_PLATFORM=mk66
cmake --build build-mk66 -j4
ctest --test-dir build-mk66 -L mk66 --output-on-failure

# 5. install it over USB (only with the maintainer's go and a known-good image on the card: docs/NEW-APP.md section 11)
python3 -I tools/o3install.py build-mk66/apps/hello/hello.ptf --yes      # check, put, update, wait for the unit, version; prints the way back
python3 -I platform/mk66/tools/o3console.py version state cpu --shot /tmp/hello-unit.png   # read it back
```

Then **your own instrument**, in its own repository next to this one:

```sh
python3 -I tools/new_app.py ../myapp myapp --name MYAPP --git     # CMake, one app, one screen, one unit, tests, a scenario, agent docs
cd ../myapp && cmake -S . -B build-host && cmake --build build-host -j4 && ctest --test-dir build-host --output-on-failure
```

Every step has a command: `tools/ci.sh host` and `tools/ci.sh mk66` check a tree from a fresh directory (warnings, tests, images, sizes, no
software doubles), `tools/remote_ci.sh` does it on a build machine, `python3 -I tools/gate.py <app> --host-build build-host` is the release gate
(two fresh builds, identical HEX, the image checks, a manifest; skill `fw-gate-check`), and `platform/mk66/tools/o3console.py` installs and
inspects. `docs/NEW-APP.md` explains each one.

## Documentation

| Read | For |
|---|---|
| `docs/NEW-APP.md` | **the tutorial**: a new instrument from zero to an image on the unit (unit, screen, controls, parameters, scenario, test, image, gate, install, the way back) |
| `docs/TOUR.md` | **the pictures**: what every app gets from the kit (the frame, HELP, the system Config, files, recording, MIDI, USB, themes), one simulator picture each; read it first, to see what you will not have to write |
| `docs/COOKBOOK.md` | **short recipes** for common tasks (a unit, a parameter, a screen, HELP, a Config page, a console command, bitmaps, files, MIDI, a take, a scenario, the CPU); read it when you know what you want to add |
| `docs/FRAMEWORK.md` | the reference: layers, units, the engine, apps and the controls convention, the runtime (with diagrams of the layers, the main loop, a frame and the real-time split), the simulator, **the capability map (what is verified, host only, planned)**, using o3-sdk from another repository |
| `AGENTS.md`, `CLAUDE.md` | for coding agents: how to build on the kit, the rules, the install rules and guard hooks, the agents and skills in `.claude/`, how to verify |
| `platform/mk66/README.md`, `platform/mk66/tools/README.md` | the unit side: boot, memory map, the image and its checks, blink codes; the USB tools and static checks |
| `sim/README.md` | the simulator and its scenario language |
| `docs/ci.md` | `tools/ci.sh` and the remote CI |
| `docs/hw/` | what the unit has shown, dated (`2026-10-25-usb.md`: installed and run over USB; `2026-10-25.md`: the card session, prepared) |
| `docs/M2-PLAN.md`, `docs/M2B-PLAN.md`, `docs/M2B2-PLAN.md`, `docs/M2C-PLAN.md` | the plans and decisions of the platform milestones (history); M2C-PLAN ends with the as-built notes |
| `templates/app/` | the starter for a new app (instantiated by `tools/new_app.py`) |
| `../o3-303/docs/DESIGN-303.md` | a complete app design, as an example of what to write before the code |

## Status

| Milestone | What | State |
|---|---|---|
| M1 | The kit (core, hal, eve, ui, dsp, app), the simulator, two example units, the HELLO app | done, host-tested; the libraries cross-build for the Cortex-M4F |
| M2 | The MK66 platform: boot, display, input, LEDs, audio; a bootable `.ptf` image of an app | image built and statically gated; HELLO and o3-303 run on the unit over USB (2026-10-25, `docs/hw/2026-10-25-usb.md`); the eyes-and-hands card session is still pending (`docs/hw/2026-10-25.md`), so not closed |
| M2b | USB console and install over USB, USB audio out, SD card (M2b-R); the system Config screen and the on-screen firmware switcher (F), the MIDI core and service with DIN and USB (MC, K, MD), the Power switch (P) | M2b-R verified on the unit over USB; F verified in part on the unit (2026-10-26, reported: Config opened and worked; the final INSTALL from the screen needs a finger); MC, K, P, MD built and host-tested (MD 5937691); M2b's unit round pending (MIDI, Power and the rest of round 2; `docs/M2B2-PLAN.md`, `docs/FRAMEWORK.md` section 10) |
| M2c | The rest of the SDK: app files, audio in (line, microphone), recording, FM radio, USB stems and the computer's return stream, the card as a USB disk, the Config pages, MIDI learn, screenshots | built and host-tested, every slice reviewed; the unit round pending (`docs/M2C-PLAN.md`) |
| M3 | o3-303 on the kit | released as pre-releases from [its own repository](https://github.com/trak3r-os/o3-303) |
| M4 | A second instrument on the kit: [o3-voc03er](https://github.com/trak3r-os/o3-voc03er), a vocoder | released as pre-releases; the HOOKS sample launcher planned here before was cancelled on 2026-11-01 |
| M5 | A port (Plaits is the obvious candidate) to prove the unit API | planned |
| SDK | The app template and `tools/new_app.py`, the tutorial, agent docs | done on the host: the template is built and tested by `ctest -L template` (host and mk66); not tried by anyone but its author |

## Layout

`kit/` the framework (`core` `hal` `eve` `ui` `dsp` `app` `usb` `formats`) · `units/` the kit's example units (`synth`, `delay`) · `apps/` the kit's example apps
(`hello`, `fillrate`, `crashtest`, a session-only app that provokes faults; a new instrument lives in its own repository) · `platform/` the HAL implementations (`host` for the simulator, `mk66` for the
unit) · `sim/` the simulator · `templates/app/` the starter for a new app · `tests/` host tests · `docs/` · `tools/` (`ci.sh`, `remote_ci.sh`,
`gate.py`, `new_app.py`, `o3install.py`, `fetch_toolchain.py`, `doc_images.py` for the pictures in `docs/img/`, the font, icon and logo converters) · `cmake/` (`o3sdk_app`, `o3sdk_unit`, `o3sdk_test_suite`, `o3sdk_app_test_suite`, the toolchain) · `.claude/` the agent
harness · `third_party/` (see `THIRD_PARTY.md`).

<!-- o3chords: the nine notes -->
## One note of a chord

Every project at [o3chords.com](https://o3chords.com/) is a note, and three notes make a chord. o3-sdk is the B of G major.

| Chord | | | |
|---|---|---|---|
| **C major** | **C** · [o3Chords](https://o3chords.com/)<br>a chord instrument you build | **E** · [rpi-audio](https://o3chords.com/rpi-audio/)<br>a USB audio box on a Raspberry Pi 5 | **G** · [zero-synth](https://o3chords.com/zero-synth/)<br>a synth on a Raspberry Pi Zero |
| **F major** | **F** · [track3r-os](https://o3chords.com/track3r-os/)<br>firmware for the Polyend Tracker | **A** · [o3-303](https://o3chords.com/o3-303/)<br>the Tracker as an acid bass machine | **C** · [o3-voc03er](https://o3chords.com/o3-voc03er/)<br>the Tracker as a vocoder |
| **G major** | **B** · **o3-sdk**<br>the kit to write your own | **D** · [ScratchTJ](https://o3chords.com/scratchtj/)<br>a scratch deck you can print | **G** · [KuboShow](https://o3chords.com/kuboshow/)<br>live visuals and projection mapping |

## Licence and origin

GPL-3.0-or-later (`LICENSE`). An image links the kit statically, so an app built on it is GPL-compatible. The layers `kit/core`, `kit/hal`,
`kit/eve`, `kit/ui`, `kit/usb`, the MK66 drivers, the simulator's display interpreter, the host fakes and the USB tools come from track3r-os, by the
same author, renamed from `o3os` to `o3sdk`; comments that cite `OS-…` or `ADR …` refer to that repository's documents.
