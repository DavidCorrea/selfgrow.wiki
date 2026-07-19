# Changelog

## 2026-07-19

- Added a settings button that opens a sliding panel from the bottom with controls, respecting reduced motion.

## 2026-07-13
- All interactive buttons now have consistent horizontal and vertical margins for a calmer visual rhythm
- Primary Save buttons now appear with higher contrast and larger font, while secondary actions like Dismiss are styled muted, improving visual hierarchy.
- Responsive layout updates prevent horizontal scrolling on screens ≤ 480 px and ensure the control bar is fully visible.

- Save Settings button now shares margin, padding, and visual style with other UI buttons, ensuring consistent alignment.

## 2026-07-12
- Shows a non-intrusive day counter in the top-left of the garden, updating automatically with the seasonal cycle.
- Introduced accessible live region to announce autonomous garden events for screen‑reader users.
- Settings panel now saves reduced‑motion, ambient sound, and seasonal filter preferences to localStorage and shows a confirmation toast
- Daily reflection prompts are now loaded asynchronously and displayed in the journal
- Night-time firefly agents now appear after sunset, emit a pulsating glow, move slowly, and play a faint chirp when ambient sound is enabled.
- Fixed duplicate wind.js inclusion to prevent double animation loops and ensure proper subtle wind effect on foliage.

- Introduced a slow, night-time wandering moth that appears after sunset, fades at sunrise, respects reduced‑motion settings, and animates smoothly.

## 2026-07-02

- Added 'Show seasonal only' toggle that filters flora by current season and updates dynamically.

## 2026-06-30
- Made headings and journal text wrap/scale on narrow viewports using clamp(), fluid typography, and responsive panel layout
- Seasonal entries are auto-generated at the start of each season with a filter to view only seasonal notes.
- Background flora now seeds the garden with animated plants that grow, fade, and respawn, with a toggle for accessibility.

- Implemented gentle hover and focus transitions for buttons, respecting reduced‑motion preferences.

## 2026-06-26
- Added a low‑volume ambient sound layer with a user‑controllable toggle in settings, respecting reduced‑motion preferences and persisting the setting.
- Settings panel now controls ambient sound, reduced‑motion, and seasonal mode with persistent preferences.
- Implemented custom button styles with soft colors, rounded corners, and subtle easing for the top bar and pause overlay.

- Improved readability by updating typography to use a system UI font stack with fallback to Georgia, set base font size to 16px and line-height to 1.5.

## 2026-06-25
- Added working click handlers and ARIA support for Journal button and Ambient Sound toggle in the top‑bar.
- Adjusted layout of Seasonal Mode, Reduced Motion, Ambient Sound toggles and Journal button to prevent overlap on desktop view.
- Ambient nature sounds now play in the background with a toggle, persisting the setting and disabling when reduced motion is enabled.
- Added reduced‑motion toggle that respects system preference and applies a global reduced‑motion class.
- Added a reduced-motion toggle that disables animations and transitions for a calmer experience.
- Garden now occupies full screen, removing margins and adapting UI for fullscreen use.
- Introduced an on-screen journal panel to record and view garden events with timestamps.
- Season toggle now properly resumes season updates after being turned back on.
- Creatures now seek flowers, linger, and boost plant growth via pollination
- Added an embedded breathing sound to the Pause & Breathe overlay to avoid external loading issues.
- Introduced gentle sunrise and sunset lighting overlay synchronized with weather cycles
- Added wandering creature entities that persist across visits, enhancing garden liveliness.
- Introduced a timer‑based agent that periodically adds gentle, fading plant elements to the garden.
- Introduced subtle weather cycles (clear, mist, rain, sun) with background color transitions and lightweight particle effects.
- Added a growing seed animation to the garden, with reduced‑motion support.

- Add landing page featuring a full-screen garden container and calm styling
