# Presentation Media Map

The published deck is a dependency-free HTML presentation. Factual slide content comes only from the painting section of *Understanding China*, Chapter 7, pp.149–156. Videos provide decorative motion; textbook images remain as immediate fallbacks.

## Slide-to-media mapping

| Slide | Topic | Active media | Fallback |
|---|---|---|---|
| 1 | Cover | `media/s11.web.mp4` | `media/s11.jpg` |
| 2 | 丹青 | `media/v-ink.mp4` | `media/s05.webp` |
| 3 | 书画同源 | `media/v-ink-orbit.mp4` | `media/s05.webp` |
| 4 | Scroll forms | `media/v-handscroll.mp4` | `media/s03.webp` |
| 5 | Line and scattered perspective | `media/v-ink-drift.mp4` | `media/s05.webp` |
| 6 | Imagination and blank space | `media/s06.web.mp4` | `media/s06.jpg` |
| 7 | Three themes | Still images: `s06a.jpg`, `s08a.jpg`, `s07.jpg` | — |
| 8 | Landscape masterpieces | `media/v-bluegreen.mp4`; `s06b.jpg` still | `media/s06a.jpg` |
| 9 | Figure painting | `media/s07.web.mp4` | `media/s07.jpg` |
| 10 | Four Noblemen | `v-plum.mp4`, `v-orchid.mp4`, `v-bamboo.mp4`, `v-chrysanthemum.mp4` | `s08a.jpg`–`s08d.jpg` |
| 11 | Conclusion | `media/v-ink-orbit.mp4` | `media/s05.webp` |

## Playback behavior

- Only the active slide's videos receive a `src` and begin downloading.
- Inactive videos pause, rewind to zero, and release their source after 1.25 seconds.
- Slide 10 starts its four vertical clips with a 120 ms stagger.
- A `canplay` handler retries playback after decoding is ready, preventing the initial autoplay race.
- If a video cannot play, its poster or textbook image remains visible.
- Switching slides in either direction stops the previous media and starts the new slide's media.
- Visibility changes stop background playback when the browser tab is hidden.

## Web video formats

- `s06.web.mp4`, `s07.web.mp4`, and `s11.web.mp4` are optimized ten-second loops from the longer source clips.
- Generated `v-*.mp4` clips are the selected motion assets from the supplied **Video Generated** folder.
- Videos are muted, looped, inline, H.264/yuv420p, 1280×720 or 720×1280, and use `+faststart` for web delivery.

## Controls

- Next: Arrow Right/Down, Page Down, Space, Enter, or click on the right 72% of the screen.
- Previous: Arrow Left/Up, Page Up, Backspace, or click on the left 28%.
- Fullscreen: **F** or **F5**.
- Black screen: **B** or **.**.
- Speaker notes: **N**.
- Controls hint: **?**.

The deck also supports touch swipes and direct links such as `index.html#10`.
