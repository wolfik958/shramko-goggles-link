# Linux port: PC-side sender design

Status: plan only, no code yet.

## Scope

- **In:** screen capture, H.264 encoding, streaming, and the `linux/` files around them.
- **Out:** goggles-side setup (`orchestrator/`, service mode, deploy). The Linux launcher calls
  it the same way `mac/goggles_link_mac.py` does, and nothing there changes.
- **Out for now:** a GUI like `Goggles.app`, and packaging.

## What's proven and what isn't

| Path | Status |
|---|---|
| Portal capture + `h264_vaapi`, CQP 22, 100 fps, IDR 3 s, NUT | Tested live on Goggles 3 fw 1300, in `goggles-sender` (not yet inside `eyepiece_pc.py`) |
| `x11grab` | Untested |
| `h264_nvenc` on Linux | Untested, and the dev machine has an AMD GPU |
| `libx264` on Linux | Upstream settings give 12 slices and Constrained Baseline; fix verified with a test pattern ([findings](x264-findings.md)). Untested in the goggles |
| Linux launcher (USB + deploy) | Untested; Mohamed tests it on real goggles |

## Layout

```
linux/
  goggles_link_linux.py    launcher
  pipeline.py              Linux capture + encoder commands (the only module eyepiece_pc imports)
  portal.py                from goggles-sender
  pipewire_source.py       from goggles-sender: capture.py + FrameClock
  nut.py                   from goggles-sender
  validate_stream.py       from goggles-sender
  test_nut.py              from goggles-sender
  setup.sh
  70-dji-goggles.rules     udev rule
  selftest_linux.sh
  README.md
  DESIGN.md
```

**One difference from the Mac port:** macOS lives entirely inside `eyepiece_pc.py` because
ffmpeg does its own screen grab there. Linux also needs a portal session, a GStreamer pipeline
and a frame clock. Keeping those in `linux/` gives a smaller shared diff and keeps `gi` imports
away from Windows and macOS.

## Changes to `eyepiece_pc.py`

Windows and macOS must behave exactly as before. `linux/pipeline.py` is imported only when
`IS_LINUX`. It must not import `eyepiece_pc` (run as a script, that module is `__main__` and
would load twice), so shared helpers are passed in as arguments.

| Place | Change |
|---|---|
| Constants | Add `IS_LINUX`. Add `h264_vaapi` to `ALL_ENCODERS` and `ENCODER_NAMES`; add `pipewire`, `x11grab` to `ALL_CAPTURES`. On Linux, take `ENCODERS` and `CAPTURES` from `pipeline` |
| `encoder_command()` | On Linux, return `pipeline.command(..., codec_args=_encoder_args)` at the top. Linux commands need VAAPI options before `-i`, so one early return is cleaner than extra branches |
| `probe()` | Pass `input=pipeline.probe_input(capture)` to `subprocess.run` (`None` except for pipewire) |
| `session()` | Open the frame source before connecting the socket (the portal dialog can take minutes). For pipewire, give ffmpeg `stdin=PIPE` and start the frame clock. Stop it in `finally` and add its error to `result['err']` |
| `session()` splitter | `splitter = pipeline.splitter(encoder) if IS_LINUX else AccessUnitSplitter()` |

`annexb.py`, `ep_protocol.py` and `selftest.py` don't change. No new CLI flags: Linux-only
settings are environment variables. Outside this file, only add a README pointer to
`linux/README.md`.

Blind detection, restart logic, opentrack forwarding and `--zoom` are reused as they are.

## Capture

**Selection:** a Wayland session uses `pipewire` only; an X11 session uses `x11grab` only. There
is no automatic fallback between them. On Wayland, `x11grab` sees only XWayland, so it can
"work" while showing a black screen. `--capture` still forces either one.

### GNOME Wayland (`pipewire`)

```
portal -> pipewiresrc -> 1920x1080 BGRx, latest frame -> CFR frame clock -> ffmpeg stdin
```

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
  again. `SHRAMKO_PICK_SCREEN=1` (launcher: `--pick-screen`) ignores it. `--display` doesn't
  apply here.
- Other Wayland desktops with a ScreenCast portal may work. Only GNOME is tested.

### X11 (`x11grab`)

- `-f x11grab -framerate F -draw_mouse 1 -video_size WxH -i $DISPLAY+X,Y`
- `--display N` picks monitor N, with geometry from `xrandr --listmonitors`. Without this, a
  multi-monitor desktop would be grabbed as one wide image. If `xrandr` is missing, grab the
  whole desktop and say so.
- Scale and pad on the CPU using the same layout as the shared `fit` filter, with explicit
  BT.709 limited-range conversion. For VAAPI, output `bgr0` and then use the same GPU filter
  as the portal path. For NVENC and x264, output `nv12`.

## Encoders

Order: `h264_vaapi`, `h264_nvenc`, `libx264`. A failed probe moves to the next one.

### VAAPI (default)

Port `goggles-sender/encoder.py`:

- Device setup: `-init_hw_device vaapi=va:$DEV -filter_hw_device va`.
  `SHRAMKO_VAAPI_DEVICE` defaults to `/dev/dri/renderD128`.
- Filter: `hwupload,scale_vaapi` to NV12, BT.709 limited range, with matching VUI colour flags.
- Stream: High@5.1, `-bf 0 -refs 1 -slices 1 -aud 1 -sei 0 -idr_interval 0`, plus the forced
  IDR period.
- Latency: `-async_depth 1`, `-flush_packets 1`, and the low-probe input flags for the pipe.
- Rate: **CQP 22**. `SHRAMKO_QP` overrides it. CQP has no bitrate cap, so **`--mbit` is
  ignored**; the startup log must say so.

The tested `goggles` preset maps like this:

| Setting | How |
|---|---|
| 100 fps | Already the shared default for hardware encoders |
| CQP 22 | VAAPI default on Linux |
| IDR every 3 s | Launcher passes `--keyframe-seconds 3` before the user's options, so theirs win. Running `eyepiece_pc.py` directly keeps the shared 1 s |
| NUT framing | VAAPI default. `SHRAMKO_FRAMING=annexb` turns it off |

**NUT** sends each frame as soon as it is complete; raw Annex-B waits for the next frame's AUD.
In local tests it cut input-to-send p50 from 26.8 to 16.5 ms. A small adapter gives
`NutDemuxer` the same `feed(bytes) -> [access units]` interface as `AccessUnitSplitter`.
`pipeline.command()` switches the output to `-f nut -write_index 0` (the probe still uses
`null`). NVENC and x264 stay on Annex-B until their NUT output is checked, including SPS/PPS
on every IDR.

CBR, VBR and filler stripping aren't ported. The tested CQP setting doesn't need them.

### NVENC and x264

Reuse the shared `_encoder_args()` settings, adding only BT.709 signalling. Both use Annex-B.
They need no VAAPI device.

**x264 needs a Linux fix** (confirmed, see [x264-findings.md](x264-findings.md)). With the
shared settings it gave 12 slices per picture and Constrained Baseline profile on the dev
machine. `pipeline.command()` appends to `-x264-params`, on Linux only:

| Frame rate | Appended | Frames held |
|---|---|---|
| up to 60 fps (the x264 default) | `threads=1:8x8dct=1` | 0 |
| above 60 fps | `sliced-threads=0:threads=2:8x8dct=1` | 1 |

- With two or more threads, `sliced-threads=0` is required for one slice. Always set `threads`
  with it: automatic threading held 17 frames on the dev machine.
- `SHRAMKO_X264_THREADS=2` selects the two-thread string at 60 fps too, for slower CPUs or
  battery use. One thread fell behind at 60 fps in an uncontrolled run that started on battery.
- With BT.709 tags, both strings passed `validate_stream.py` on a test pattern. Real capture
  timing, battery behaviour and the goggles are still untested.
- macOS and Windows use the same upstream arguments and may have the same problem. Only Linux
  was measured. Report it separately; don't change their settings in this PR.

## Reuse from `goggles-sender`

| Source | Action |
|---|---|
| `portal.py` | Copy; new token path, add `Closed` handling |
| `capture.py`, `FrameClock` from `sender.py` | Combine into `pipewire_source.py`. Keep the fixed-grid clock and first-frame reset; keep only a skipped-tick counter from the timing code |
| `encoder.py` | Move the VAAPI filter and CQP arguments into `pipeline.py` |
| `nut.py` | Copy unchanged |
| `test_nut.py` | Copy; adapt imports and encoder calls |
| `validate_stream.py` | Copy; import `annexb` from `../eyepiece-pc`. Add an option to relax a check only if a goggle-tested stream justifies it |

Not brought over: `sender.py`'s protocol and socket loop (`eyepiece_pc.py` has one),
`--send-on-capture` (not part of the tested preset), latency statistics, `h264vui.py` (only
for a GStreamer encoder), `test_receiver.py`, `run_selftest.py` (the shared `selftest.py`
replaces both), and `_ref.py`.

Both projects are AGPL-3.0-or-later. Copied files keep a header naming their origin and the
upstream credit.

## Launcher: `goggles_link_linux.py`

Same structure and options as the Mac launcher (`--detect`, `--adb`, `--no-stream`,
`--no-restore`, `--source`, passthrough to `eyepiece_pc`), plus `--pick-screen`.
`wait_for_goggles`, `reach_service_mode`, `already_deployed` and `restore_goggles` keep the
Mac's behaviour. Setup calls, in order:

**`--detect`:** `goggles_usb.Goggles.open()` (retried on `NotConnected` and `UsbBusy`, 120 s
limit) → read `g.iface_summary` → `g.detect()` → exit.

**Normal run:**

1. `deploy.Adb(deploy.find_adb(args.adb))`
2. `already_deployed(adb)`: `adb.online()`, then `adb.shell('cat /proc/net/tcp 2>/dev/null')`
   and look for `0100007F:A5B4`
3. If already deployed: `adb.forward(deploy.EP_PORT)`
4. Otherwise:
   1. `goggles_usb.Goggles.open()`, with the same retries; read `g.driver`
   2. If `g.adb_mode or adb.online()`, skip to `deploy.deploy`
   3. `g.detect()`, reading `model` and `firmware`
   4. `g.enable(log=say)`; stop if it returns false
   5. Poll `adb.online()` once a second, up to 60 times
   6. `deploy.deploy(adb, log=say)`
5. Stop here if `--no-stream`
6. Turn SIGTERM into `KeyboardInterrupt`, then call
   `eyepiece_pc.main(['--source', source, '--headtrack', '--keyframe-seconds', '3', *rest])`
7. In `finally`, unless `--no-restore`: `adb.shell('touch /data/local/tmp/fb_stop')`

The functions are copied, not shared with `mac/`, to keep the Mac files untouched. Moving them
to a common module can be a later PR. Messages change from Mac wording to Linux hints.

## `setup.sh` and udev

The script detects `dnf` or `apt`, installs dependencies, installs the udev rule, creates
`.venv`, and then reports which encoders pass a one-frame test.

| Need | Fedora | Debian / Ubuntu |
|---|---|---|
| ffmpeg | `ffmpeg-free` (keep an existing `ffmpeg`) | `ffmpeg` |
| Python, GI | `python3`, `python3-gobject` | `python3`, `python3-venv`, `python3-gi`, `gir1.2-gstreamer-1.0` |
| GStreamer | `gstreamer1`, `gstreamer1-plugins-base` | `gstreamer1.0-plugins-base` |
| PipeWire plugin | `pipewire-gstreamer` | `gstreamer1.0-pipewire` |
| Portal | `xdg-desktop-portal-gnome` | same name |
| USB, adb | `libusb1`, `python3-pyusb`, `android-tools` | `libusb-1.0-0`, `python3-usb`, `adb` |
| VAAPI driver | see below | `mesa-va-drivers` (AMD), `intel-media-va-driver` (Intel) |
| X11 monitors | `xrandr` | `x11-xserver-utils` |

Debian names and the test-source plugins still need checking on a real install.

- **Fedora codecs:** stock Mesa leaves out H.264 VAAPI encoding. The dev machine uses RPM
  Fusion's `mesa-va-drivers-freeworld`. x264 also needs an ffmpeg build that includes it, such
  as RPM Fusion's `ffmpeg` (`ffmpeg-free` didn't have it).
  The script **doesn't enable third-party repos or swap packages**. If the test encode fails,
  it prints the instructions.
- **venv:** `python3 -m venv --system-site-packages .venv`, so it can use the distro's `gi`,
  GStreamer and pyusb.
- **udev** (`70-dji-goggles.rules`, installed with `sudo`; numbered below 73 so `uaccess`
  takes effect):

  ```
  SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTR{idVendor}=="2ca3", TAG+="uaccess", ENV{ID_MM_DEVICE_IGNORE}="1"
  ```

  It matches the vendor only, because the product ID in service mode may differ from `0020`.
  It gives access to the logged-in desktop user, not everyone, and asks ModemManager to leave
  the device alone. Reload the rules, then replug. Whether this is enough for both libusb and
  adb needs the goggles. The launcher should never need `sudo`.

## `selftest_linux.sh`

No goggles needed. It reports PASS, FAIL or SKIP and exits nonzero on any FAIL.

1. `test_nut.py` (needs VAAPI).
2. Shared `selftest.py` for each available encoder: test pattern, 400 frames, 100 fps for
   hardware encoders and 60 for x264.
3. After each run, `validate_stream.py work/selftest.h264 --fps F --gop F`. `selftest.py` uses
   a 1 s IDR period and doesn't check refs, slices or AUDs itself. With NUT, the saved file is
   still Annex-B access units.
4. Real screen using the session's capture method, with the same validation. The portal may
   show its dialog.

SKIP means the encoder or hardware is absent. A missing VAAPI encoder gets the codec-package
hint.

`selftest.py` uses 1 s IDRs, so also record one 3 s IDR stream and validate it with `--gop 300`.
This catches a wrong preset mapping.

## `README.md`

Same sections as `mac/README.md`: warranty note, tested hardware (only what was really
tested), install, use, first-run screen dialog, environment variables, troubleshooting (USB
permissions, Fedora codecs, black screen, `adb`, frozen image) and licence.

## Build order

1. `pipeline.py`, portal source, NUT, and the `eyepiece_pc.py` hooks for pipewire + VAAPI.
2. `selftest_linux.sh` and the validator: test pattern and real screen pass.
3. `x11grab`, then NVENC and x264, each marked untested until someone runs it.
4. Launcher, `setup.sh`, udev rule, README.
5. Mohamed tests on real goggles. Compare picture and latency with `goggles-sender`.

Before the PR, check that the Windows and macOS ffmpeg commands are identical before and after.
Mock the platform flags and compare `encoder_command()` output for each encoder and capture.

## Open questions

1. **CQP with no bitrate cap:** tested on fw 1300 only. On fw 1600, a busy picture is unproven.
2. **Blind fallback:** if VAAPI is blind, the next choice may be unavailable (no NVIDIA, no
   x264). It then stops with the shared error. `SHRAMKO_FRAMING=annexb` is the first thing to try.
3. **Several GPUs:** v1 uses one render node, overridden by environment variable. It doesn't
   scan them all.
4. **x264 on battery:** does one thread keep up at 60 fps? This needs a controlled test.
5. **Other Linux ports:** CONTRIBUTING.md asks for one shared sender. Share this design in
   Discussions before building too far.
