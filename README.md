# Media for flexw/puppetxr#27

Test captures referenced from the frame capture issue. Not code; never meant for a pull request.

All frames were written by puppetxr's frame capture (`capture start <dir> [every] qoi`) from apps
running headless in the background on macOS (`PUPPETXR_HEADLESS=1`, launched with `open -g -j`).

| File | What it shows |
|---|---|
| `quak-demo-headless-click-qoi.gif` | a small Unity development player: a simulated controller clicks a button, then the head moves |
| `unframed-background-capture-qoi.mp4` | a Unity film app, 8 s around an effect cue, every 2nd frame as QOI |
| `unframed-viewport-1.0-0.9-0.8.png` | the same view with `XRSettings.renderViewportScale` 1.0, 0.9, 0.8 on Metal: the image shifts down by (1 - s) / s |
| `unframed-before-fix-0020-0028.gif` | the app lowering its viewport to 0.8 mid-run: the image jumps down |
| `unframed-after-fix-0020-0028.gif` | the same with the viewport kept at 1.0 off-device: no jump |

The film in the app is Blender Foundation's Singularity (CC BY 4.0).

- `tracked-hand-point-before.png`: `point` on a tracked hand in stock puppetxr: default, `grip 0`, `grip -20` (same app and image point).
- `tracked-hand-point-fix.png`: default `point` before and after `quak/hand-point` (a95db21): the hand points, the ray still hits the button.
