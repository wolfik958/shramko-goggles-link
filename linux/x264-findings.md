# x264 findings: upstream settings give 12 slices and Constrained Baseline

## Summary

- **Confirmed on Linux.** Upstream's `libx264` arguments give **12 slices per picture** and
  **Constrained Baseline** profile at both 60 and 100 fps, despite `-profile:v high`.
- **Fix:** append `threads=1:8x8dct=1` to `-x264-params`. This gives 1 slice and High profile
  with no frames held back.
- **Latency cost at 60 fps** (upstream's x264 default): p50 rises from 2.3 to 5.8 ms on the
  easy pattern, and from 3.2 to 10.9 ms on the noisy one.
- **100 fps is tight** with one thread on noisy video. `threads=2:8x8dct=1` has more headroom
  but is slower per frame.
- **Not tested:** anything in the goggles. This doesn't show that they reject 12 slices or
  Baseline.

No upstream files were changed.

## Setup

- AMD Ryzen 5 7530U (12 logical CPUs), Fedora, kernel 7.3.6
- RPM Fusion ffmpeg 9.0.2, x264 core 165 r3222 (b35605a)
- Arguments come straight from `_encoder_args()` and `encoder_command()` in
  `eyepiece-pc/eyepiece_pc.py`, extracted with Python's `ast` module (nothing from
  `orchestrator/` was imported). 40 Mbit/s, 1 s IDR period.
- Stream checks use `validate_stream.py` from `goggles-sender`, with `--gop` equal to `--fps`.

## 1. Upstream arguments, 120 frames

The test-pattern command from `encoder_command(source='test')`. The `-x264-params` value at
60 fps (100 fps uses `keyint=100:min-keyint=100`):

```
aud=1:keyint=60:min-keyint=60:scenecut=0:ref=1:bframes=0:nal-hrd=cbr:force-cfr=1:repeat-headers=1
```

| | 60 fps | 100 fps |
|---|---|---|
| Access units | 120 | 120 |
| **Slices per picture** | **12** (all 120) | **12** (all 120) |
| **Profile** | **Constrained Baseline** (`profile_idc` 66) | **Constrained Baseline** (66) |
| CABAC / 8x8 transform | off / off | off / off |
| Level, refs, B-frames | 5.1, 1, none | 5.1, 1, none |
| x264's own settings | `threads=12 sliced_threads=1 slices=12` | same |
| `validate_stream.py` | FAIL | FAIL |

The validator failures are:

- more than one slice per access unit
- slices not starting at macroblock 0 (1320 of them)
- 1440 slices for 120 access units
- `profile_idc` 66 instead of 100
- no BT.709 or range signalling (`video_full_range_flag`, `matrix_coefficients`)

The last one is a separate issue: upstream doesn't ask for colour signalling. The
Linux design already adds it.

**Causes:**

- `-tune zerolatency` turns on sliced threads, which here made one slice per thread. The
  count was 12 on this 12-CPU machine; other CPU counts weren't tested.
- `-preset ultrafast` turns off both CABAC and the 8x8 transform. With neither, x264 wrote a
  Baseline stream, and `-profile:v high` didn't raise it.

## 2. Which change fixes it

Each string was appended to upstream's `-x264-params`. Results were the same at 60 and 100 fps.

| Added | Slices | Profile | Note |
|---|---|---|---|
| `slices=1` | 12 | Constrained Baseline | **No effect** |
| `8x8dct=1` | 12 | High | Fixes only the profile |
| `cabac=1` | 12 | Main | Not High |
| `sliced-threads=0` | 1 | Constrained Baseline | Switches to 18 frame threads |
| `threads=1` | 1 | Constrained Baseline | Also turns sliced threads off |
| `sliced-threads=0:threads=2` or `4` | 1 | Constrained Baseline | |
| `sliced-threads=0:threads=1:cabac=1` | 1 | Main | |
| **`threads=1:8x8dct=1`** | **1** | **High** | **Recommended** |
| `sliced-threads=0:threads=2:8x8dct=1` | 1 | High | |

With `threads=1`, adding `sliced-threads=0` is redundant: x264 reports an identical settings
string with or without it. With 2 or more threads, `sliced-threads=0` **is required** for one
slice.

`threads=1:8x8dct=1` and the two-thread version **pass every `validate_stream.py` check** at
both frame rates once BT.709 tags are added (`-colorspace bt709 -color_primaries bt709
-color_trc bt709 -color_range tv`). Without the tags, only the two colour checks fail. These
tags only label the stream. Real RGB capture also needs a matching BT.709 conversion, which
wasn't tested here.

## 3. Encode latency

**Method:** raw NV12 1920x1080 frames (120, looped) were written to ffmpeg's stdin at the
target rate: 600 frames per run, first 60 skipped, two runs per case. Latency is from **the
frame fully written to the first byte of its access unit out**. It includes ffmpeg's own
hand-offs, but not capture, colour conversion, the wait for the next AUD that Annex-B
splitting needs, USB or decoding.

- **easy:** `testsrc2`
- **noisy:** `testsrc2` plus `noise=alls=12:allf=t`, a stress case

AC power, `performance` platform profile before and after. Values are **p50 / p95 in ms**,
averaged over the two runs.

| Added to upstream | Frames held | easy 60 | noisy 60 | easy 100 | noisy 100 |
|---|---|---|---|---|---|
| nothing (12 slices, Baseline) | 0 | 2.3 / 2.9 | 3.2 / 3.8 | 2.3 / 2.8 | 3.0 / 3.6 |
| `threads=1` (Baseline) ¹ | 0 ² | 5.6 / 6.2 | 11.0 / 11.6 | 5.4 / 6.1 | 8.9 / 9.8 |
| **`threads=1:8x8dct=1`** ¹ | 0 ² | **5.8 / 7.0** | **10.9 / 11.7** | **5.4 / 6.1** | **8.9 / 9.9** |
| `threads=2` ³ | 1 | 18.9 / 19.7 | 19.9 / 20.7 | 12.1 / 12.8 | 13.1 / 13.8 |
| `threads=3` ³ | 2 | 35.5 / 36.3 | 36.7 / 37.4 | 22.1 / 22.9 | 23.2 / 23.8 |
| `threads=4` ³ | 3 | 52.2 / 53.0 | 53.3 / 54.2 | 32.1 / 32.8 | 33.2 / 33.8 |
| `sliced-threads=0`, auto threads ³ | 17 | 284.8 / 285.6 | 285.3 / 286.0 | 171.5 / 172.2 | 171.8 / 172.4 |

¹ Timed with `sliced-threads=0` also set, which gives identical x264 settings.
² At noisy 100 fps the harness counts 1, because output arrives at about the time the next
frame is due. That is encode time, not frame-thread buffering.
³ Timed as `sliced-threads=0:threads=N:8x8dct=1` (auto: `sliced-threads=0:8x8dct=1`).

All cases in this table held the target frame rate, at 40.0 Mbit/s.

- **Each extra frame thread holds back one more frame.** From 2 to 4 threads, each step adds
  about 16.7 ms at 60 fps or 10 ms at 100 fps. Never use `sliced-threads=0` without setting
  `threads`.
- **`8x8dct=1` added little or no measurable latency** with one thread. The largest difference
  was easy 60 p95 (+0.8 ms). Picture quality wasn't compared, for this or any other variant.

### Throughput headroom

Unpaced encode speed, one run of 600 frames each, on AC with the `balanced` profile (not the
same profile as the table above). It includes ffmpeg's raw input reading.

| Noisy pattern | 60 fps settings | 100 fps settings |
|---|---|---|
| upstream | 285 fps | 309 fps |
| `threads=1:8x8dct=1` | 91 fps | **109 fps** (only 9% above 100) |
| `threads=2:8x8dct=1` | 161 fps | 185 fps |

On the easy pattern, one thread reached 169–174 fps.

### On battery the one-thread margin can disappear

An earlier full run started with AC reporting **offline**. The power state was only checked
before it started, and AC was online by the next check, so treat this as indicative. In that
run:

- `threads=1:8x8dct=1`, noisy 60: **fell behind in both runs** (p50 193 and 214 ms, p95 about
  312 ms, 59.2–59.5 fps)
- `threads=1` without 8x8, noisy 60: backlog in both runs (p50 158 and 126 ms)
- `threads=1` without 8x8, noisy 100: backlog in one of two runs (97.6 fps)
- `threads=2:8x8dct=1`: kept up in every case (noisy p50 about 21 ms at 60 fps, 13–14 ms at 100)

Three noisy 60 fps reruns on AC with `balanced` didn't reproduce it (p50 10.7–10.8 ms).
The platform profile also changed from `balanced` to `performance` between checks during this
session. I didn't set it. CPU power management is the likely cause of the backlog, but a
controlled battery test hasn't confirmed that.

## 4. Recommendation

For the Linux x264 fallback:

| Case | Append to `-x264-params` | Why |
|---|---|---|
| 60 fps (default for x264) | `threads=1:8x8dct=1` | Lowest latency of the compliant options; enough headroom on AC here |
| 100 fps, slower CPU, or battery | `sliced-threads=0:threads=2:8x8dct=1` | More headroom; holds one frame |

The smallest implementation is to use one thread at 60 fps and not offer x264 at 100 fps by
default. Test a real desktop through the whole capture path first. It adds CPU colour
conversion that these timings leave out, and synthetic patterns don't represent every screen.
[DESIGN.md](DESIGN.md) uses these two strings, chosen by frame rate.

## 5. macOS and Windows

Their `libx264` fallback uses the same arguments, so it **probably** produces several slices
and Baseline too. This was only measured on Linux. The shared `selftest.py` checks neither
slice count nor profile, so a passing self-test doesn't rule it out. To check on those
systems, save a stream and run `validate_stream.py` on it.

This should be reported upstream as a separate issue. Whether the goggles actually fail on
these streams still needs a live test: compare upstream's settings with the fix on real
goggles.
