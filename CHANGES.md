# Changelog

## 2026-12-19 — Opening text top-to-bottom fade-in at 7s

### Issue
After the opening video, the invitation text popped in abruptly instead of smoothly fading in from top to bottom at the 7-second mark.

### Changes
- **[standalone.css](standalone.css)**
  - Replaced the abrupt keyframe animation (`800ms cubic-bezier(0.22, 1, 0.36, 1)`) on `.opening-copy > *` with a smoother CSS transition (`1000ms cubic-bezier(0.4, 0, 0.2, 1)`) animating `opacity` (`0 → 1`) and `transform` (`translateY(-28px) → translateY(0)`).
  - Adjusted staggered top-to-bottom `transition-delay` values across children (`0ms`, `260ms`, `520ms`, `780ms`, `1040ms`, `1300ms`).
  - Updated `@media (prefers-reduced-motion: reduce)` so `.opening-copy > *` drops the vertical slide but still performs a gentle `600ms ease` opacity fade-in instead of popping in instantly.
- **[index.html](index.html)**
  - Added `revealOpeningText()` with a guard (`openingTextRevealed`) so the reveal runs once.
  - Hooked the reveal to the video's `timeupdate` event (`video.currentTime >= 7`) and `ended` event (if shorter than 7s), while keeping a `7000ms` fallback timer in case video playback is delayed or fails.
