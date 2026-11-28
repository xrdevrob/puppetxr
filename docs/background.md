# Running in the background and in CI

Automated runs that leave the desktop alone: no window in front, nothing taking focus, and still a
video of each run. The pieces are headless mode, the control server and frame capture.

## Runtime

| Setting | Effect |
|---|---|
| `PUPPETXR_HEADLESS=1` (`headless`) | no mirror window; composites offscreen only (`docs/compositor.md`) |
| `PUPPETXR_CONTROL=1` | the control server, for a driver script or agent (`docs/control-cli.md`) |
| `PUPPETXR_FIXED_STEP=1` (`clock.mode`) | one display period per frame instead of the OS clock: runs as fast as the app renders, reproducible (`docs/determinism.md`) |
| `PUPPETXR_CAPTURE_DIR`, `_EVERY`, `_FORMAT` | frame capture from the first frame; or `puppetxrctl capture start <dir> [every] [png\|qoi]` / `capture stop` for part of a run (`docs/control-cli.md`, Frame capture) |

- Capture writes the composited frame, the image a screenshot shows, so a video matches what
  the simulated headset displayed. A full queue makes the frame wait; no frame is dropped, so a
  capture never changes what the simulator computes, only how fast it runs.
- Prefer `qoi` for every-frame capture and PNG for single frames people open directly. ffmpeg reads
  both: `ffmpeg -framerate 72 -pattern_type glob -i 'dir/frame_*.qoi' -pix_fmt yuv420p run.mp4`
  (divide the frame rate by `every`).
- `status` reports `capturing`, `captured_frames`, `capture_written`, `capture_failed` and
  `capture_format`; after `capture stop` it keeps the last capture's counts until the next starts.
- Capture only what a run needs (`capture start` around the steps of interest, or `every` above 1)
  to save CPU, disk and battery; a failed test can be replayed later from its recording to get
  its video (`docs/recording-format.md`).

Measured on an M-series Mac, release build, Quest 3 eye resolution, capturing every frame of a
Unity development player that renders a passthrough room and a Gaussian splat scene (GPU-bound,
72 Hz target, head still). Timings vary between runs by tens of percent.

| Capture | Frames per second | Process CPU | MB per frame |
|---|---|---|---|
| none | 52.7 | 31 % | |
| `qoi` | 50.5 | 134 % | 3.2 |
| `png` | 9.9 | 404 % | 4.3 |

## The app

- **macOS: keep it out of the way.** A player started from a shell can still be activated by the
  window server. `open -g -j -n --env PUPPETXR_HEADLESS=1 --env PUPPETXR_CONTROL=1 --env
  XR_RUNTIME_JSON=<puppetxr.json> <App>.app --args ...` launches it hidden and without focus.
  `LSUIElement` set to true in the app's `Info.plist` (re-sign it after: `codesign --force --deep
  -s - <App>.app`) also keeps it out of the Dock and the app switcher.
- **Apps that pause without focus.** Many apps pause playback or input when they lose focus. A
  background run needs the app to keep running unfocused: in Unity, Player Settings > Run In
  Background, plus a development-only switch for any of the app's own focus checks.
- **Unity `-batchmode` does not render.** A player started with `-batchmode` runs and answers
  the control server, but every captured frame is black. Use it for runs that only check state and
  logs; use a normal development player with `PUPPETXR_HEADLESS=1` for video.
- **Unity OpenXR 1.18 on macOS** packages the loader as `PlugIns/libopenxr_loader.dylib` and loads
  `openxr_loader` at runtime ("Failed to load openxr runtime loader"). A copy at
  `PlugIns/openxr_loader.dylib` fixes it.
- **Unity on Metal with `XRSettings.renderViewportScale` below 1.** Unity draws the reduced
  viewport at the bottom of the eye image but submits an `imageRect` offset of (0, 0).
  `XR_KHR_metal_enable` makes the top-left corner the origin, and puppetxr follows it, so the
  app's image shows shifted down by (1 - scale) / scale of the view height (25 % at 0.8) with a
  stale band above. Quest (Vulkan) is not affected. Keep the scale at 1 when not on the device.

## CI

- One app per simulator; several can run side by side, each with its own control server
  (`puppetxrctl list`, `--target <pid>`).
- Start the app, wait for its control server (`puppetxrctl --target <pid> status`), drive and
  check it, stop it. Keep the captured frames only for failed runs, or keep the recording and
  replay it into frames when someone asks for the video.
