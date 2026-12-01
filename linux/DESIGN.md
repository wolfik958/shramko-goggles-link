# Linux port: PC-side sender design

Status: plan only, no code yet. Planned against upstream/main `d62aec0`.

## Scope

- **In:** screen capture, H.264 encoding, streaming, and the `linux/` files around them.
- **Out:** goggles-side setup (`orchestrator/`, service mode, deploy). It is an existing API:
  called, never changed, and its internals are not part of this design.
- **Out for now:** a GUI like `Goggles.app`, packaging, and install scripts. CONTRIBUTING
  treats install scripts as maintainer-only, new ones included, so there is no `setup.sh`.

The work is split into two pull requests. PR1 depends only on upstream/main. PR2 waits for
release 1.3.0 (now on `upstream/train-1`) and for answers about goggles firmware.

## What's proven and what isn't

| Path | Status |
|---|---|
| Portal capture + `h264_vaapi`, CQP 22, 100 fps, IDR 3 s, NUT | Tested live on Goggles 3 fw 1300, in `goggles-sender` (not yet inside `eyepiece_pc.py`) |
| `h264_vaapi` -> FLV -> `flvdemux` | Checked on the dev machine (FFmpeg 9.0.2, test pattern, 400 frames): IDRs on the expected period, keyframe flag matches `is_idr`, every IDR `AUD SPS PPS IDR`, High@5.1, no B-frames. Not yet in the goggles; latency not yet measured |
| `libx264` on Linux | Upstream settings give 12 slices and Constrained Baseline; fix verified with a test pattern ([findings](x264-findings.md)). Untested in the goggles |
| Goggles setup with `mac/goggles_link_mac.py` on Linux | `--detect` verified on Linux, fw 1300 |
| `x11grab`, `h264_nvenc` on Linux | Untested; PR2 |
| Linux launcher (USB + deploy) | Not written; PR2 |

## PR1 and PR2

**PR1** (upstream/main only):

- `linux/pipeline.py`: portal + PipeWire capture, `h264_vaapi` with FLV framing, `libx264`
  with the fixed arguments, Annex-B.
- The `eyepiece_pc.py` hooks, each a single call into `pipeline`.
- `selftest.py`: a `--keyframe-seconds` passthrough only, default unchanged (1).
- Tests, `linux/selftest_linux.sh`, `linux/validate_stream.py`.
- `linux/README.md` with the dnf packages and the udev rule, `linux/70-dji-goggles.rules`.
- This design.

Goggles setup in PR1 uses the Mac launcher, which already passes unknown options through to
`eyepiece_pc`:

```
python mac/goggles_link_mac.py --keyframe-seconds 3
```

The full Mac-launcher setup on Linux (enable, deploy, stream) is not tested yet; only
`--detect` has been run so far. wolfik958 tests the full run on fw 1300 with the goggles before
PR1 opens.

PR1 is opened after 1.3.0 merges into main and is rebased onto it first, unless Andrii says
otherwise. Keeping every hook a single call makes that rebase mechanical.

**PR2** (after 1.3.0 and the firmware answers): the Linux launcher, `x11grab`, `h264_nvenc`
on Linux, and anything the open questions below decide. Details in
[What waits for PR2](#what-waits-for-pr2).

## Layout (PR1)

```
linux/
  pipeline.py              the only module eyepiece_pc imports: captures, encoders, commands,
                           splitter, frame-source start/stop
  portal.py                from goggles-sender (loaded lazily, so gi stays off other paths)
  pipewire_source.py       from goggles-sender: capture.py + FrameClock (loaded lazily)
  validate_stream.py       from goggles-sender: slice, profile, refs, VUI, IDR-gap check
  test_vaapi_flv.py        GPU test, skips without VAAPI
  selftest_linux.sh
  70-dji-goggles.rules     udev rule
  README.md
  DESIGN.md
  x264-findings.md
tests/
  test_linux_pipeline.py   no GPU, no gi: command builder, captures, FLV adapter
  test_platform_commands.py  Windows/macOS ffmpeg commands unchanged
```

**One difference from the Mac port:** macOS lives entirely inside `eyepiece_pc.py` because
ffmpeg does its own screen grab there. Linux also needs a portal session, a GStreamer pipeline
and a frame clock. Keeping those in `linux/` gives a smaller shared diff and keeps `gi` imports
away from Windows and macOS.

`pipeline.py` must not import `eyepiece_pc` (run as a script, that module is `__main__` and
would load twice), so shared helpers such as `_encoder_args` are passed in as arguments. It
imports `annexb` and `flvdemux` from `eyepiece-pc/`, which is already on `sys.path`.

## Changes to `eyepiece_pc.py`

Windows and macOS must behave exactly as before. Every hook is one call into `pipeline`, so a
rebase onto 1.3.0's rewritten `session()` only moves lines.

| Place | Hook |
|---|---|
| Imports | `IS_LINUX = sys.platform.startswith('linux')`; on Linux add `../linux` to `sys.path` and `import pipeline` |
| Constants | Add `h264_vaapi` to `ALL_ENCODERS` and `ENCODER_NAMES`, `pipewire` to `ALL_CAPTURES`. On Linux, `ENCODERS, CAPTURES = pipeline.ENCODERS, pipeline.captures()`; otherwise Linux would fall into the Windows lists |
| `encoder_command()` | Early return on Linux: `return pipeline.command(..., codec_args=_encoder_args)`. Linux never reaches the `ddagrab` `else` branch |
| `probe()` | `input=pipeline.probe_input(capture) if IS_LINUX else None` |
| `session()`, before the socket | `pipeline.open_source(capture, args)`. The portal dialog can take minutes; the source stays open across retries and restarts |
| `session()`, ffmpeg start | On Linux, `proc = pipeline.start(cmd, capture)`: Popen with `stdin=PIPE` for pipewire, plus a new frame clock |
| `session()`, splitter | `pipeline.splitter(encoder) if IS_LINUX else AccessUnitSplitter()` |
| `session()`, `finally` | `pipeline.stop(proc)` stops the frame clock and returns its error for `result['err']` |

`annexb.py`, `ep_protocol.py` and `flvdemux.py` don't change. No new CLI flags: Linux-only
settings are environment variables. Outside `eyepiece-pc/` and `linux/`, PR1 adds only the two
files in `tests/` and a README pointer to `linux/README.md`.

Blind detection, restart logic, opentrack forwarding and `--zoom` are reused as they are.

## Capture (PR1: PipeWire only)

```
portal -> pipewiresrc -> 1920x1080 BGRx, latest frame -> CFR frame clock -> ffmpeg stdin
```

- `captures()` returns `['pipewire']` on a Wayland session. On X11 it returns nothing in PR1
  and the startup message says X11 support comes later. `--capture pipewire` still forces it.
- GNOME sends frames only when the screen changes, so the clock repeats the last frame to
  hold a constant frame rate.
- ffmpeg reads `-f rawvideo -pix_fmt bgr0 -i pipe:0`. GStreamer already letterboxes to
  1920x1080, so `--zoom` only needs its crop placed before `hwupload`.
- The portal and GStreamer source stay open across encoder retries and restarts. The frame
  clock is new for each ffmpeg process.
- **Probe:** feed 6 black frames. This tests the encoder without opening the portal. Capture is
  checked when the source opens.
- **Sharing stopped or capture error:** exit with a clear message. Don't reopen the portal,
  because the saved token could silently restart sharing that the user had stopped.
  `portal.py` also needs to watch the session's `Closed` signal, which it doesn't today.
- The restore token moves to `~/.local/state/shramko-goggles-link/`, so the first run asks
  again. `SHRAMKO_PICK_SCREEN=1` ignores it. `--display` doesn't apply here.
- Other Wayland desktops with a ScreenCast portal may work. Only GNOME is tested.

## Encoders

PR1 order: `h264_vaapi`, `libx264`. A failed probe moves to the next one.

### VAAPI (default)

Port the VAAPI part of `goggles-sender/encoder.py`:

- Device setup: `-init_hw_device vaapi=va:$DEV -filter_hw_device va`.
  `SHRAMKO_VAAPI_DEVICE` defaults to `/dev/dri/renderD128`.
- Filter: `hwupload,scale_vaapi` to NV12, BT.709 limited range, with matching VUI colour flags.
- Stream: High@5.1, `-bf 0 -refs 1 -slices 1 -aud 1 -sei 0 -idr_interval 0`, plus the forced
  IDR period.
- Latency: `-async_depth 1`, `-flush_packets 1`, and the low-probe input flags for the pipe.
- Rate: **CQP 22**. `SHRAMKO_QP` overrides it. CQP has no bitrate cap, so **`--mbit` is
  ignored**; the startup log must say so.

CBR, VBR, `probe_rc` and filler stripping aren't ported. The tested CQP setting doesn't need
them.

The tested `goggles` preset maps like this:

| Setting | How |
|---|---|
| 100 fps | Already the shared default for hardware encoders |
| CQP 22 | VAAPI default on Linux |
| IDR every 3 s | `--keyframe-seconds 3`, passed through the Mac launcher in PR1 (README). The shared default stays 1 s |
| Per-frame sending | FLV + `flvdemux` (below). `SHRAMKO_FRAMING=annexb` turns it off |

### Framing: FLV + `flvdemux` (replaces NUT)

Raw Annex-B can only release a frame when the next frame's AUD arrives, so each frame waits one
frame interval. goggles-sender fixed this with NUT (input-to-send p50 26.8 -> 16.5 ms).
Upstream now has `eyepiece-pc/flvdemux.py` for the same purpose, so PR1 uses that and `nut.py`
is not ported.

- `pipeline.command()` ends with `-f flv -flvflags no_duration_filesize` for VAAPI when the
  output is `pipe:1`. The flag stops the muxer trying to rewrite the header on a pipe. Probes
  keep `-f null`.
- `pipeline.splitter('h264_vaapi')` returns a small adapter: `FlvDemuxer.feed()` gives
  `(au, key)` pairs, `AccessUnitSplitter.feed()` gives plain AUs. The adapter drops the key
  and `session()` keeps calling `is_idr(au)`; on the dev machine they always agreed.
- libx264 stays on Annex-B until its FLV output is checked.

Where `flvdemux` differs from what fw 1300 was tested with:

1. **AUD replaced.** `flvdemux` drops VAAPI's own AUD and writes `09 f0` (any slice type). The
   decoder should accept it, but it is not byte-identical to the tested stream. Check live.
2. **SPS/PPS.** If an IDR has no in-band SPS/PPS, `flvdemux` adds them from the FLV header.
   VAAPI sends them in-band, so nothing changes; the GPU test asserts it either way.
3. **Latency** of FLV vs NUT is not yet measured. Measure against goggles-sender before the PR.

The SPS passes through bit for bit (VUI colour tags survive), CQP writes no filler, and the
8 MB tag limit is far above the largest frame seen (70 KB).

### x264

Reuse the shared `_encoder_args()` settings, adding only BT.709 signalling. Annex-B, no VAAPI
device.

**x264 needs a Linux fix** (confirmed, see [x264-findings.md](x264-findings.md)). With the
shared settings it gave 12 slices per picture and Constrained Baseline profile on the dev
machine. `pipeline.command()` appends to `-x264-params`, on Linux only:

| Frame rate | Appended | Frames held |
|---|---|---|
| up to 60 fps | `threads=1:8x8dct=1` | 0 |
| above 60 fps | `sliced-threads=0:threads=2:8x8dct=1` | 1 |

- With two or more threads, `sliced-threads=0` is required for one slice. Always set `threads`
  with it: automatic threading held 17 frames on the dev machine.
- `SHRAMKO_X264_THREADS=2` selects the two-thread string at 60 fps too, for slower CPUs or
  battery use.
- The rule depends only on the frame rate, so it still works after 1.3.0 moves x264 to 50 fps.
- macOS and Windows use the same upstream arguments and may have the same problem. Only Linux
  was measured. Report it separately; don't change their settings.

## Reuse from `goggles-sender`

| Source | PR1 |
|---|---|
| `encoder.py` | VAAPI filter, device setup and CQP arguments move into `pipeline.py`. CBR/VBR, `probe_rc`, VBV maths dropped |
| `portal.py` | Copy to `linux/portal.py`; new token path, add `Closed` handling |
| `capture.py`, `FrameClock` from `sender.py` | Combine into `linux/pipewire_source.py`. Keep the fixed-grid clock and first-frame reset; keep only a skipped-tick counter from the timing code |
| Annex-B splitting | Not copied: upstream `AccessUnitSplitter`, or the FLV adapter |
| `validate_stream.py` | Copy; import `annexb` from `../eyepiece-pc`. Upstream's `macos-native/validate.py` doesn't check slice count or profile |
| `nut.py`, `test_nut.py` | Not ported: replaced by FLV + `flvdemux` |
| `h264vui.py`, `test_h264vui.py` | Not ported: only needed for a GStreamer encoder |
| `sender.py` loop, `run_selftest.py`, `test_receiver.py`, `_ref.py` | Not ported: `eyepiece_pc.py` and the shared `selftest.py` cover them |

Both projects are AGPL-3.0-or-later. Copied files keep a header naming their origin and the
upstream credit.

## Tests and selftest

- **`tests/test_linux_pipeline.py`** (no GPU, no `gi`, runs in CI): `pipeline.command()`
  output (zoom crop before `hwupload`; FLV only for VAAPI on `pipe:1`; x264 thread string
  switches above 60 fps and follows `SHRAMKO_X264_THREADS`), `captures()` by
  `XDG_SESSION_TYPE`, probe input size, and the FLV adapter on hand-built tags.
- **`tests/test_platform_commands.py`**: mocks the platform flags and compares
  `encoder_command()` for every Windows and macOS encoder and capture with output recorded from
  main before the hooks. They must be identical.
- **`linux/test_vaapi_flv.py`** (skips without VAAPI): one encode written through `tee` as
  Annex-B and FLV. Each demuxed slice must be byte-identical to the Annex-B one whatever the
  read size, every IDR must carry SPS/PPS, and keyframes must fall on the period.
- **Slice/profile check** (`validate_stream.py`): exactly one slice per AU starting at MB 0,
  `profile_idc` 100, level 5.1, `max_num_ref_frames` 1, no B slices, BT.709 limited range in
  the VUI, IDR gap equal to `--gop`. It catches the x264 12-slice / Constrained Baseline case.
- **`selftest.py`**: only a `--keyframe-seconds` passthrough, default 1. The shared PASS list
  doesn't change, so Windows and macOS don't start failing over the x264 profile.

`selftest_linux.sh` needs no goggles. It reports PASS, FAIL or SKIP and exits nonzero on any
FAIL:

1. `tests/test_linux_pipeline.py`, then `linux/test_vaapi_flv.py`.
2. `selftest.py --encoder h264_vaapi` (100 fps) and `--encoder libx264` (60 fps), test pattern,
   400 frames. This goes through the real `session()`, FLV path included, into the fake
   receiver.
3. After each run, `validate_stream.py work/selftest.h264 --fps F --gop F`.
4. One VAAPI run with `--keyframe-seconds 3`, validated with `--gop 300`. This catches a wrong
   preset mapping.
5. Real screen with `--capture pipewire`, with the same validation. The portal may show its
   dialog.

SKIP means the encoder or hardware is absent. A missing VAAPI encoder gets the codec-package
hint.

## `README.md` and udev

Same sections as `mac/README.md`: warranty note, tested hardware (only what was really
tested), install, use, first-run screen dialog, environment variables, troubleshooting (USB
permissions, Fedora codecs, black screen, `adb`, frozen image) and licence.

**Install** lists packages; nothing installs them for the user:

| Need | Fedora (dnf) |
|---|---|
| ffmpeg with x264 | RPM Fusion `ffmpeg` (`ffmpeg-free` has no x264) |
| VAAPI H.264 encode | RPM Fusion `mesa-va-drivers-freeworld` (stock Mesa leaves it out) |
| Python, GI | `python3`, `python3-gobject` |
| GStreamer | `gstreamer1`, `gstreamer1-plugins-base`, `pipewire-gstreamer` |
| Portal | `xdg-desktop-portal-gnome` |
| USB, adb | `libusb1`, `python3-pyusb`, `android-tools` |

The README says plainly that RPM Fusion is a third-party repo. The venv is
`python3 -m venv --system-site-packages .venv`, so it uses the distro's `gi`, GStreamer and
pyusb. Debian/Ubuntu names wait until someone checks them on a real install.

**udev:** `linux/70-dji-goggles.rules` (numbered below 73 so `uaccess` takes effect):

```
SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTR{idVendor}=="2ca3", TAG+="uaccess", ENV{ID_MM_DEVICE_IGNORE}="1"
```

It matches the vendor only, because the product ID in service mode may differ from `0020`.
It gives access to the logged-in desktop user, not everyone, and asks ModemManager to leave
the device alone. The README gives the steps: `sudo cp` it to `/etc/udev/rules.d/`,
`sudo udevadm control --reload-rules`, replug. Streaming itself never needs `sudo`.

**Goggles setup:** `python mac/goggles_link_mac.py --detect` first, then
`python mac/goggles_link_mac.py --keyframe-seconds 3`. Only `--detect` has been verified on
Linux (fw 1300). The Linux launcher follows in PR2.

## Build order (PR1)

1. `pipeline.py` with the portal source, VAAPI + FLV, and the `eyepiece_pc.py` hooks.
2. Tests, `validate_stream.py`, `selftest_linux.sh`: test pattern and real screen pass.
3. libx264 with the fixed arguments.
4. README and udev rule.
5. Mohamed tests on real goggles (fw 1300) through the Mac launcher. Compare picture and latency
   with `goggles-sender` (FLV vs NUT).
6. Rebase onto main after 1.3.0 merges, re-place the hooks, re-run everything, open the PR.

Before the PR, `test_platform_commands.py` must pass.

## What waits for PR2

**Depends on 1.3.0** (`upstream/train-1`, not on main yet):

- **`session()` rewrite:** an `encoder_reader` thread that owns the splitter, plus health,
  idle and pause frames, and a new pts clock. The PR1 hooks are re-placed there (the rebase
  happens before PR1 opens, but anything that needs more than moving a line goes to PR2).
- **Frame rates:** only 50 and 100 fps are allowed, and `SOFTWARE_FPS` becomes 50. The x264
  rate and the selftest frame rates follow it.
- **`-fps_mode vfr` for grabbers.** `x11grab` is paced by its grabber like `ddagrab`, so it
  waits for this. The planned X11 design stays: `--display N` with geometry from
  `xrandr --listmonitors`, CPU scale and pad with explicit BT.709 conversion, and no automatic
  fallback between pipewire and x11grab (on Wayland, x11grab only sees XWayland).
- **`strip_filler`** for NVENC CBR. `h264_nvenc` on Linux waits for it, and nobody has NVIDIA
  hardware to test with yet.
- **Launcher-facing API:** `Goggles.open(bus_name, port)`, the `NotGoggles3` refusal and the
  new deploy guard in `deploy_goggles3`. The Linux launcher is written against these, with
  clear messages for each refusal. It keeps the Mac launcher's flow (`--detect`, `--adb`,
  `--no-stream`, `--no-restore`, `--source`, passthrough) plus `--pick-screen`, and passes
  `--keyframe-seconds 3` before the user's options.

**Depends on firmware 1300 vs 1400:**

- **CQP without a bitrate cap** is tested only on fw 1300. Upstream's live proof is on 1400 and
  1600. Whether VAAPI needs a cap (VBR or CBR) there is a PR2 decision.
- **Deploy guard:** 1.3.0 lists only 01.00.1400 as a known build (seen in its docs and diff;
  the guard's internals were not read). Whether enable and deploy work on fw 1300 under 1.3.0
  needs Mohamed's goggles, and the Linux launcher can't be tested end to end until then.

## Open questions

1. **CQP with no bitrate cap:** tested on fw 1300 only (see above).
2. **Blind fallback:** if VAAPI is blind, the next choice (x264) may be missing from a stock
   ffmpeg. It then stops with the shared error. `SHRAMKO_FRAMING=annexb` is the first thing to
   try.
3. **Several GPUs:** one render node, overridden by environment variable. No scanning.
4. **x264 on battery:** does one thread keep up at 60 fps (50 after 1.3.0)? Needs a controlled
   test.
5. **Other Linux ports:** CONTRIBUTING.md asks for one shared sender. Share this design in
   Discussions before building too far.
