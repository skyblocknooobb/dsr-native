# itel P55 5G performance testing

The Dimensity 6080 / Mali-G57 MC2 is a low-end GPU. These are starting points,
not measured results. Keep a backup of saves and settings before testing.

## Baseline
- Enable Performance Mode, then try a 60% render scale (restart the game).
- Start with FSR and FXAA off; compare FSR separately at the same scale.
- Try a 30 FPS cap for consistent frame pacing.
- Keep the geometry cache at 96 MB initially; compare 128 MB if traversal
  stutters and memory is available. Do not assume a smaller cache is faster.
- Leave Mali experimental toggles at their defaults initially.
- Keep the texture cache enabled. Avoid changing multiple settings at once.

## Compare
Use the same save, route, camera movement and duration. Record FPS and the
frame-time graph, not just the peak FPS. Test after several minutes as well
as immediately after launch; heat can reduce sustained performance. Compare
FSR on/off and 50%, 60%, 75% render scale separately. Restart when a setting
requires it. Note visual artifacts and crashes as well as performance.

Adaptive output affects the intermediate output image, not the game's fixed
3D render resolution. It requires sharp HUD, FXAA or FSR. It can reduce
post-processing work, but may lower HUD quality. Compare it on/off before
keeping it enabled. The adaptive controller uses precomputed scale factors;
this is a small CPU-side optimization, not a measured GPU speedup.

## Changes in this branch
Performance Mode no longer raises an already lower render scale to 75%.
The adaptive output controller avoids repeated power calculations and resets
its recovery backoff when disabled. These changes have not been tested on
physical hardware or compiled here.
