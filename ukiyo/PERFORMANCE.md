# Performance testing

Ukiyo now has eight places, four seasons, four times of day, four kinds of weather, visiting creatures, travel at two spots, a garden and a long log. These tests check that all of that stays smooth on modest phones and doesn't build up over a long session.

All tests ran in headless Chromium driven by Playwright. Chrome's CPU throttling stood in for slower devices:
- **4×:** roughly a mid-range phone.
- **6×:** an old, slow phone.

Headless Chromium draws in software, so real devices with a GPU should do at least as well.

## 1. Cost of a frame in every combination

Every place × season × time of day × weather (512 combinations) was run for 120 frames. Each frame was forced to finish drawing before it was timed, so the numbers include pixel work and not just JavaScript.

| | per frame |
| --- | --- |
| Median, all scenes | **0.40 ms** |
| Worst 95th percentile | 1.2 ms |
| Worst single frame | 5.9 ms |
| Budget at 60 fps | 16.7 ms |

- **By place:** the costliest are Misty Lake (0.45 ms) and Firefly Canal (0.43 ms). Mist banks and lantern glow cover large areas of the screen.
- **By time of day:** night is the costliest (0.45 ms) because of stars, the moon and fireflies.
- **No per-frame allocation:** no canvases are created per frame, no pixels are read back, and no audio nodes are created by drawing. At most about 11 gradients are built per frame (mist and night sky), which is cheap at this resolution.
- **Resolution:** the game draws at a fixed 180–560 × 320 pixels and the browser scales it up. A 2560 × 1440 screen at 2× density costs the same as a phone, and holds 60 fps at 4× slowdown.

## 2. Real frame rate at 1× and 6× CPU slowdown

Each place played for 2.5 s in real time; rowing and walking were measured on their own.

| | 1× | 6× |
| --- | --- | --- |
| Every place, plus rowing and walking | 60 fps, no janky frames | 59.6–60 fps; 95% of frames under 4.5 ms of work |
| Garden open | 60 fps | 60 fps |

## 3. Memory over a long session

Five full cycles went through all eight places. Each place had 10 s of simulated play and four trips rowing or walking, and the cycle ended by opening and closing the log and the garden. Memory was read after a forced garbage collection.

| after cycle | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| JS heap | 2.82 MB | 2.82 MB | 2.84 MB | 2.84 MB | 2.92 MB |
| DOM nodes | 1390 | 1390 | 1390 | 1395 | 1395 |
| Live canvases | 81 | 81 | 81 | 81 | 81 |

Memory is flat and nothing accumulates. The cached art (log sprites and sketch icons) adds up to about 0.2 megapixels.

Audio creates about 5 short-lived nodes a second while music plays. The browser frees them as each note ends.

## 4. Load

The whole game is one 237 KB file, 84 KB gzipped.

| | first paint | menu ready |
| --- | --- | --- |
| Desktop | 0.36 s | 0.65 s |
| Mid phone, 4G | 0.23 s | 0.90 s |
| Slow phone, slow 3G | 0.58 s | 2.7 s |

Repeat visits are served by the service worker from cache.

## 5. Stalls (single long tasks)

No long tasks (over 50 ms) happened during play at any slowdown. Before tuning, three moments did stall:

| moment, at 6× | before | after |
| --- | --- | --- |
| Opening the log for the first time | 419 ms | 39–46 ms |
| Opening the garden for the first time | 221 ms | 23 ms |
| First paint while waiting on the font stylesheet (slow 3G) | 972 ms | 584 ms |

Starting to row or walk costs at most 18 ms at 6×, once, as the next stretch of water is drawn.

## 6. The nushi

The lake spirits are the heaviest thing the game draws: their bodies are rasterised live, pixel by pixel, from a chain of up to 44 segments. Each spirit was measured at the moments it is largest on screen (passing under the float, and risen beside the page), on an iPhone 13-sized view, against the empty lake. Frame cost is update plus draw, averaged over 150 frames. Garbage is heap growth over 300 frames with no collection in between.

| | Frame cost at 6× slowdown, before → after | Garbage per 300 frames, before → after |
| --- | --- | --- |
| Empty lake | 0.5 ms | 1.6–3.8 MB |
| Great Carp (page) | 8.4 → 6.6 ms | 52 → 2.8 MB |
| Kappa (a sprite) | 2.2 → 2.3 ms | 1.8 → 2.0 MB |
| Dragon (risen) | 8.4 → 4.8 ms | 56 → 2.9 MB |
| White Serpent (page) | 9.6 → 4.7 ms | 82 → 3.0 MB |
| Catfish (page) | 5.9 → 3.8 ms | 16 → 4.0 MB |

The real frame rate held 60 fps in every case, at 1×, 4× and 6× slowdown. With the dragon passing at 6×, frames over 20 ms fell from 13 in 120 to none.

What was tuned:
- **No allocation per frame.** The distance, shading and pixel buffers, and the image the body is painted into, are kept and reused. Before, they were made afresh every frame.
- **No boxed numbers in the pixel loops.** `Math.hypot` became a plain square root, the bounds loop no longer runs in a closure, and the angle's sine and cosine are worked out once per frame instead of once per pixel. That one change removed almost all of the garbage.
- **Same picture.** The old and new body code were run side by side on identical input for every spirit, phase and fade level: not one pixel differs.

## What was tuned

- **Idle warm-up.** Log sprites, sketch icons and the reverb hall are prepared during idle moments after the menu appears.
  - The work is split into slices of a few milliseconds. On iOS, which lacks `requestIdleCallback`, a timer with a real time budget stands in.
  - The reverb impulse is built in 4096-sample slices.
  - The final reverb step can't be split, so it waits for a moment when no one is fishing.
- **Sketch icons are cached** rather than redrawn on every visit to the log.
- **Reverb impulse:** the decay curve is computed once per 128 samples instead of once per sample.
- **Canal lanterns:** colour strings are computed once instead of 30-odd times a frame.
- **Font:** the font stylesheet no longer blocks the first paint. Text appears at once and switches to the pixel font as it arrives.
- **Background tabs:** audio is suspended when the tab is hidden and resumes on return. Drawing already stops in hidden tabs.

## Re-running the tests

The Playwright scripts are not part of the game. They need the `window.__pp` test hook, which exposes `step`, `render`, `buildBg`, `travel`, `WEATHER` and `WARM` alongside the other hooks.

The method is simple to repeat:
- **Cost per frame:** call `__pp.step(1/60); __pp.render()` and force drawing with a 1-pixel `getImageData`.
- **Throttling:** use `Emulation.setCPUThrottlingRate` over the Chrome DevTools Protocol.
- **Memory:** read `Performance.getMetrics` after `HeapProfiler.collectGarbage`.
