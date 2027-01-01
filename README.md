# FrameTest v0.1.0
A standalone, dependency-light command-line tool that generates **original synthetic technical calibration clips** and independently verifies the actual decoded output before publishing a new local file. No source media, web requests, third-party images, or music. No standards compliance, broadcast/legal gamut, visual quality, or equipment certification is implied.

## Requirements
Python 3.10+ and FFmpeg/FFprobe (tested on Linux with FFmpeg 7.1.6). FFmpeg needs FFV1, rawvideo RGB, PCM s16le and NUT support. The destination needs enough free space and support for same-filesystem hard links (e.g. NTFS/ext4). The source distribution uses the standard Python library only; no pip dependencies at runtime. Windows and Linux CI workflow is included; local Linux tests do not prove Windows/macOS compatibility.

Clone/extract the repository and run from its root:
```
python -m frametest --help
python -m frametest --version
python -m frametest --pattern bars --width 1920 --height 1080 --fps 24 --frames 48 --output bars.nut
python -m frametest --pattern ramp --width 256 --height 128 --fps 25 --frames 25 --output ramp.nut
python -m frametest --pattern marker --width 640 --height 360 --fps 30000/1001 --frames 30 --tone-hz 1000 --sample-rate 48000 --amplitude 0.1 --output marker.nut
```
Optional install: `python -m pip install .`, then use the same arguments with `frametest`. The `.nut` container stores lossless FFV1 RGB video and optional mono signed 16-bit little-endian PCM. This unusual container is chosen for exact rational timestamps; it is useful in FFmpeg-based development/QC but not intended as a universal NLE or playback format. A conversion performed later needs its own verification.

Play with `ffplay bars.nut` where FFplay is installed. Copy or use the sidecar `bars.nut.json` alongside the video. The tool will never overwrite either requested destination. It encodes into a temporary sibling directory, verifies the media, then uses hard links to publish the two files without clobbering. Because two distinct filesystem entries cannot be committed as a single portable atomic operation, a sudden interruption between the links may leave a verified video without a JSON sidecar; inspect the files before re-running. Interruption can also leave a temporary directory. A filesystem that cannot create hard links fails safely rather than falling back to overwriting.

## Mathematical reference patterns
These are original simple test patterns, **not SMPTE/EBU patterns**.
- Bars: eight full-value RGB bars in order white, yellow, cyan, green, magenta, red, blue, black. At x, choose index floor(8*x/width); all rows and frames identical.
- Ramp: every channel equals floor(255*x/(width-1)) across each row. All rows and frames identical.
- Marker: frame index (zero-based) encoded LSB-first in sixteen black/white cells at top, with cell width = min(floor(width/16), max(1,floor(height/4))); remainder of the top row is RGB (32,32,32). A white square with side max(1,floor(min(width,height)/8)) moves over dark gray using x = frame*7 modulo (width-side+1), y = cell width + frame*3 modulo (height-cell width-side+1). It can wrap and is not a flash safety test.
- Optional isolated mono sine tone, sample i = round(32767*amplitude*sin(2*pi*frequency*i/sample_rate)). Starts and ends with the clip, with amplitude limited to <=0.25; no music. Playback level also depends on output device gain; start at low volume. Exact requested duration must correspond to an integer sample count (adjust frame count or sample rate if rejected); there is no silent trimming, resampling or padding. Without --tone-hz output contains no audio.

## Verification
The JSON sidecar records actual file size and SHA-256, dimensions, pattern, reference hash for every RGB frame, one decoded full-video RGB hash, decoded frame count, rational fps/time base/PTS/duration, and optional PCM SHA-256, sample count, rate, and exact duration. A separate FFprobe decode reads every video frame's integer timestamp and duration, comparing exactly with frame index / fps. A separate FFmpeg decode reads every RGB byte and compares per-frame SHA-256 with the expected mathematical pattern. For audio, FFprobe verifies complete continuous PTS/sample counts; a separate PCM decode is checked byte-for-byte by hash against the generated mathematical samples. No generated output is promoted before all checks pass.

## Limits
Resolution 16×16 to 4096×2160, 1–120 rational fps, 1–7200 frames, at most 120 seconds and 2 GB estimated decoded RGB data per request. Sample rate 8000–96000; amplitude (0,0.25]; tone frequency 20 Hz to below Nyquist. Some arbitrary rational rates may not be representable by the installed FFmpeg/format; these fail verification without publication. Full RGB code values only, no display calibration, chromaticity/HDR profiles or timeline-dependent color management. This tool cannot certify a monitor, signal chain, broadcast deliverable, accessibility or hearing safety. Verify dependent systems independently.

## Run tests
```
python -m unittest discover -s tests -v
```
Tests generate actual synthetic clips in disposable temporary directories, covering known pixel values, marker movement, exact timing, decoded PCM samples, no overwrite and argument safety. There are no user media assets.

R@3D PSY3NC3 project. No license is included in this functional-build source package.
