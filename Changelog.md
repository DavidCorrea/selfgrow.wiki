# Changelog

## 2026-09-25
- Gentle wind-gain swell accent on weather and time-of-day phase transitions, coordinated with transition acknowledgment text.

- Plant stem and leaf materials now carry a subtle emissive colour (intensity 0.10/0.08) ensuring minimum botanical visibility during Night, Overcast, Winter, and transition phases — resolves issue where plants appeared as near-invisible thin lines in dim conditions.

## 2026-09-24
- Each garden cycle constant now lives in exactly one module: season durations in garden.js, day/night in daynight.js, weather in weather.js; all consumers import from the authoritative source.
- State panel plot description now periodically references the garden's accumulated visit history during the session, with a 90-120s interval, 30s camera-interaction cooldown, and a pool of 6 non-repeating phrases.
- Fixed selftest.js assertions and daynight.js comment to reflect raised MIN_AMBIENT_INTENSITY (0.35), directional light max (1.6), and toneMappingExposure (1.5) for guaranteed botanical visibility across all phase/weather combinations.

- Transition acknowledgments no longer leave the acknowledgment blank; they fall back to a calm phrase until the next presence check refills it.

## 2026-09-22
- Garden acknowledgments now reflect session duration at 30s, 60s, 120s, and 180s thresholds, composing with existing stillness/presence/transition acknowledgments.
- Expanded seasonal, time-of-day, and weather context phrase pools from 5 to 10+ variants each to reduce text repetition across variant cycles
- Garden now announces phase transitions (day cycle, weather, seasons) with brief atmospheric phrases in the acknowledgment panel, drawn from varied pools with 10s persistence.
- Scene background is now a vertical canvas gradient — lighter near the horizon, deeper overhead, carrying day/night phase hues and weather sky tints for atmospheric depth.

- Fixed selftest parameter name for ground plane radial segments check (CircleGeometry uses 'segments', not 'radialSegments'). Ground radius, ring, perimeter, scrub, camera bounds, and ground-details spread were already at their target values for the enlarged ground.

## 2026-09-21
- Cumulative visits now leave a subtle permanent warm baseline in ground colour: ~3% at 25 visits, ~5% at 50, ~8% at 100 (issue #789).
- Returning-visitor greeting now detects beetle emergence in Spring and retreat in Winter, notices newly scattered ground seeds, and mentions fresh green sprouts when seeds appear in Spring.
- Visit acknowledgments now have three new deeper tiers: 25 visits (many seasons), 50 visits (visible presence), and 100 visits (deep familiarity — the garden knows you). All existing milestone texts remain unchanged.
- Butterfly briefly lifts when passing near active ground beetle during warm Clear daytime conditions, settling back over 2s with cooldown.
- Beetle crawl speed gradually reduces after 40s of camera stillness and occasionally pauses after 80s, then resets when camera moves
- Third plant flowers now warm progressively toward deep amber-orange with cumulative visits, shifting at milestones 5, 10, 25, 50 visits

- Added 'Visit' section to state panel showing cumulative visit count ('First visit' for new visitors, 'Visit #N' for returning visitors)

## 2026-09-20
- Beetle now emerges gradually over the first 20% of Spring and retreats over the last 20% of Autumn, plus a small dark burrow opening appears on the ground during Winter.
- Dawn mist now leaves transient moisture beads on leaves and a subtle wet sheen on the beetle's carapace during early Morning, fading with the mist.

- The ground beetle now pauses briefly at the nearest fallen petal after a light drizzle ends, reorients toward it, and resumes crawling — silenced under reduced motion or while the camera is moving.

## 2026-09-19
- During Light Drizzle, blooming flowers release 1–2 tiny petals that drift down with a gentle flutter, rest on the soil, and fade away after rain ends
- Ground ripple wave angles now slowly rotate with the seasons: eastward in Spring, southward in Summer, westward in Autumn, north-westward in Winter — affecting ground displacement, seed drift, and butterfly drift as a subtle seasonal cue.
- Added a tiny ground beetle that emerges near plant stems during warm Spring/Summer daytime, crawls slowly when the camera is still, and fades out during rain, night, or winter.
- Ambient wind audio now carries a subtle warm resonance for returning visitors, with gain tiered by visit count
- Return-visitor butterfly greeting now scales with familiarity: ≥5 visits gets closer start and longer duration, ≥15 visits adds a hover pause before outward drift
- Fixed selftest verification of return-visitor butterfly centre-cross feature; creature state is now correctly accessed from gardenState.creature.
- Butterfly now starts near the garden centre and drifts outward on return visits — a subtle flutter greeting when visitCount >= 2 (issue #752).
- Plant stems now show a subtle permanent darkening tint (3–10% toward deeper brown) as visitCount increases, applied each tick after the seasonal colour lerp.
- Firefly dot count now scales with cumulative visits: +1 dot per plant every 5 visits (capped at +3, max 9 per plant), making the night garden feel progressively more alive for frequent visitors.
- Returning-visitor ground warmth pulse now correctly initializes to 0, fixing selftest failure on first visits
- Butterfly now occasionally acknowledges the third plant's warm amber blossoms when pausing at its pollinated bloom.
- Fixed dawn mist opacity check under prefers-reduced-motion — getTargetOpacity now correctly returns 0 when reducedMotion is set on the state object
- A tiny dried brown calyx ring now appears at each plant's stem tip when its flower finishes fading, remaining through the dormant phase as a quiet trace of past bloom cycles, then removed when budding begins.
- Seeds from the third plant now germinate into subtly warmer green sprouts, deepening the distinct character of each plant lineage.
- Leaves near plant3 now show a warmer amber tint (0xdd8840) during autumn, adding subtle visual variety that reflects the third plant's character
- Seed descriptions now correctly read 'near the low plant' for seeds from the third plant (plant3) instead of incorrectly falling through to 'central'.

- After butterfly pollination, nearby fireflies drift subtly toward the flower over ~60s, with competing biases from multiple flowers and state panel descriptions during Night.

## 2026-09-18
- Plant3 now flowers with warm amber blossoms (6 petals at 85% scale) clearly distinct from plant1's lavender and plant2's pale pink flowers
- Third plant flower state is now persisted across visits and acknowledged in the returning visitor greeting with 'the low plant's flowers have bloomed/faded' phrasing.

- Bloom phase now shows visibly larger petals (1.3x scale) and brighter/saturated colour vs bud/opening/fading phases — returning visitors can immediately see flowers that have bloomed.

## 2026-09-17
- Fixed selftest crash in glow-trail particle verification by correcting state object access path.
- Persistence now imports cycle duration from garden.js instead of maintaining a separate literal, preventing silent desync when SEASON_DURATION_MS changes.
- Garden edge ring subtly warms toward gold as cumulative visits grow (milestones at 5, 10, 25, 50, 100 visits)
- Fixed firefly greeting selftest ordering so the initial state check passes correctly.
- Widened seasonal ground colour palette so each season reads distinctly: winter=cool taupe, spring=warm umber, summer=golden tan, autumn=rusty terracotta.

- Plant stems thickened to (0.020, 0.055) and leaf sizes increased by 60% for immediate botanical presence at default camera distance.

## 2026-09-16
- Dormant bare stems that survived winter now mature into a third low-growing plant when spring arrives — shorter with broad spreading leaves and distinct green hues, fully integrated with the butterfly, fireflies, seasonal colours, and DOM descriptions.
- Lightened ground plane colours across all seasons so plants stand out against the soil — spring 0x6a4a38, summer 0x7a5a40, autumn 0x8a6a4a, winter 0x5a3a2a.
- Tone mapping switched to Reinhard at exposure 1.2 for visible shadow detail at night/overcast; plant growth scale no longer drops below 0.35 on first frame.
- Widened weather phase sky colour separation: Overcast is now visibly greyer/dimmer and Light Drizzle is now visibly cool/blue-tinted, making all three phases unmistakably distinct
- Firefly glow peak intensity scales with cumulative return visit count, reaching 0.25 cap at 100+ visits

- Butterfly flies closer to the garden centre after repeated return visits — a quiet acknowledgment of familiarity, additive with the within-session stillness settle.

## 2026-09-15
- Each return visit now adds a small permanent bloom bonus (0.025, capped at 0.5) so flowers open a little more readily over repeated visits — the garden remembers your accumulated attention.
- Returning visitor acknowledgment now celebrates cumulative visit milestones (3rd, 5th, 10th visit) with warmer text.
- Butterfly orbit radius shrinks up to 40% toward garden center after 20-60s of camera stillness, lerping back over 5s when camera moves. State panel notifies when butterfly settles.

- Cumulative visit count now tracked and persisted — returning visitors are counted across sessions.

## 2026-09-14

- Fireflies drift outward when butterfly lands on a nearby flower at Night — subtle scatter effect with eased 2s outward / 4s return, disabled under prefers-reduced-motion

## 2026-09-12
- N/A — config table export/dedup already complete; no file changes required.
- When the butterfly returns to a previously visited flower, the garden acknowledgment text now calmly references the return visit, with a 4-phrase pool and 30-second cooldown.
- Firefly drift bends slightly toward blooming flowers during Night phase, adding to the ecosystem feel.

- Butterfly pause duration extended from 3-5s to 5-8s when visiting a pollinated flower, making pollination behaviorally visible beyond the visual trace

## 2026-09-11
- State panel growing-description now reports 'A passing butterfly brushes a leaf, setting it trembling.' when the butterfly brushes a leaf during idle flight, with 1.5s removal delay after tremble ends and disabled under prefers-reduced-motion.

- During Night, when nearby fireflies synchronise their pulses, a sentence describing the sync appears in the growing description before the butterfly suffix, with a 3-second debounce on removal and suppression under prefers-reduced-motion.

## 2026-09-10
- Scattered 20-30 small stones and 10-15 subtle moss patches across the ground circle; fixed firefly pulse sync convergence by using two-pass simultaneous updates with self-excluded group averaging
- Context phrase pools expanded: each season (spring/summer/autumn/winter), time-of-day (morning/midday/evening/night) and weather (clear/overcast/drizzle) phase now has 5 distinct variants, extending repeat-free window from ~90s to ~150s.
- Plants now appear visibly botanical from first load — initial minimum scale raised from 0.15 to 0.35, and stem base radius increased from 0.028 to 0.036 (issue #661).
- Removed the GridHelper wireframe and added an organic perimeter ring of grass tufts and moss hummocks around the garden plot, creating a natural garden-bed boundary.
- Night phase keeps a minimum ambient brightness and a rich midnight sky so plants remain visible botanical silhouettes (closes #663).

- Gaze-driven visitation bloom: keeping the camera on a blooming plant for 15+ seconds gently opens its petals up to 25% more, easing back when you look away — the garden grows a little because you visited.

## 2026-09-09
- Added gentle weather-veiled distance fog whose colour tracks the sky tint and whose density eases with the weather phase — imperceptible on Clear, softening the horizon under Overcast, veiling the mid-ground in Light Drizzle (closes #654).
- Butterfly orbit speed briefly reduces by ~15% when passing near synchronized firefly clusters during Night, deepening the butterfly↔firefly interaction with a subtle lingering effect.
- Firefly glow subtly intensifies near germinated sprouts during Night phase in Spring, with a smooth distance-based decay that is disabled under prefers-reduced-motion.

- Added nocturnal cricket chirp audio layer that activates during Night phase and scales chirp frequency/density with firefly visible count — dense summer fireflies produce richer cricket sound, autumn produces thinner sound, winter is silent; respects prefers-reduced-motion.

## 2026-09-08
- Firefly pulse rhythms now subtly synchronize among nearby fireflies within 0.15 units, with slight organic imperfection (±0.15 rad residual), diverging back to independence when separated beyond 0.25 units
- Sprouts develop a second visible leaf pair after surviving through summer, with leaf generation count persisted across seasonal cycles and visits.
- Butterfly now brushes past plant leaves during flight, causing a brief subtle leaf tremble that respects prefers-reduced-motion.
- Butterfly flies lower during Overcast weather, easing to ~40% reduced altitude over 3s with matching GROWING description.
- Butterfly flight path drifts toward germinated sprouts in spring; garden description notes the butterfly's curiosity.

- GROWING section now appears before Plot in the state panel, and mobile panel height increased to 48% of viewport height, ensuring the garden's growth narrative is always visible without scrolling.

## 2026-09-07
- Ground seeds now germinate into tiny visible green sprouts during spring, visible through summer, fading in autumn — completing the seed-to-seedling lifecycle

- Seeds from pollinated flowers now drop to the ground near the parent plant, persist through autumn/winter with slight darkening in winter, vanish after spring's first 30%, and respond to ground ripple drift while respecting prefers-reduced-motion.

## 2026-09-06
- Fixed firefly seasonal ramp: Winter now correctly shows 0 fireflies instead of 6, resolves falsy-zero bug in getRampVisibleCount state accessor
- Fallen leaves decomposing over winter now darken the soil beneath them, with the nearest plant displaying a subtly richer green colour during early spring as a seasonal after-effect.
- After Light Drizzle ends, tiny specular droplets linger on leaf tips and stem tops, fading from view over ~35 seconds to create a gradual drying transition
- Fixed a bug where the garden description would incorrectly show 'fading' text while the central plant's flower was still in its bloom phase due to a missing break statement.
- Firefly plant surface glow now properly testable — fixed settleGlow scope issue in selftest.
- Skip-to-garden-state link now triggers a 1-second border highlight on the state panel header for visible focus confirmation on desktop, and scrolls the panel fully into view on mobile.
- Garden description now dynamically acknowledges butterfly near firefly glow zones during Night phase with proximity-aware variant sentences, cycling every 30 seconds. No interaction text appears when butterfly is far from fireflies or during daytime.
- Leaf bends under butterfly weight with smooth 0.5s ease-in/out during rest, recovers on ascent, respects prefers-reduced-motion.
- Firefly dot wind drift now correctly zero when swayMul=0, scales with multiplier, and respects reduced motion via state.reducedMotion.

- Butterfly now stays visible during Night with orbit gently biased toward firefly glow clusters and speed reduced by ~20% within glow zones

## 2026-09-05
- Garden description now rotates through 2–3 variant phrasings per time/weather/season context when state holds steady for 30+ seconds, making the garden feel less scripted.
- Firefly glow pulses now decay correctly even when butterfly hovers nearby — each firefly flashes once per pass, then fades over 1.5–2s
- Acknowledgment section now shows a welcome or returning-visitor greeting on page load, plus a quiet presence-acknowledging phrase every 30-60 seconds during idle sessions.

- Raised minimum scene brightness: night sky lightened to 0x141e3a, ambient floor 0.25, hemi floor 0.18, fill floor 0.15 so plants stay clearly visible even during Night/Overcast/Drizzle.

## 2026-09-04
- Shared prefers-reduced-motion detection extracted into motion.js — six modules now import from one source instead of creating their own MediaQueryList listeners.
- Butterfly briefly speeds up (1.2× for 2s) when you move the camera, with a 10s cooldown, respecting prefers-reduced-motion
- Butterfly occasionally lands on a leaf to rest between flights, adding moments of stillness to the garden
- Returning visitor greeting now references specific changes: new plant growth, season shifts, flower blooms and fades detected since last visit.
- Ground-darkening and leaf-wetness self-tests now assert real runtime values from the weather cycle and materials, instead of checking hardcoded constants against themselves.
- Weather cycle now adjusts phase durations per season: Winter is overcast ≥60% of the time, Summer is clear ≥50%, and Spring has at least 1.5× more Light Drizzle than Summer.

- Flowers now respond to weather: petals partially close and tilt down during Light Drizzle, reopen during Clear, with smooth 5s transitions and weather-aware descriptions.

## 2026-09-03

- Plants now lean subtly toward the sun during daytime, relaxing back to upright at night — a slow botanical motion of ±8° max tilt with ~30s relaxation.

## 2026-09-02
- Garden now softly acknowledges your presence: after a quiet pause, a calm sentence appears when you next move the camera — once per minute at most, gently, without fanfare.
- Plant now visible from first frame (minimum scale 0.15, stem width ≥0.004 units) and reaches full size in 18s — reaches 0.5 scale within 3s, eliminating the initial 'visual void'
- Garden scene remains clearly visible at all time+weather combinations — Night+Overcast illumination raised from ~0.14 to ~0.32 while preserving Midday+Clear appearance unchanged.
- Shadows very gently creep across the ground during daytime — a barely-perceptible sinusoidal drift of the sunlight position (±0.3 units, ~60s period) that gives a sense of time passing even between main cycle transitions.

- Fireflies now emerge upward from leaf height at dusk and return at dawn, with smooth ease-in-out animation.

## 2026-09-01
- Ground darkens subtly during Light Drizzle, recovering smoothly over ~30s after drizzle ends, composing correctly with seasonal colour and winter legacy.
- Butterfly flight path is now subtly nudged by the same wind that ruffles the ground, drifting up to ±0.05 units from its orbit in proportion to local displacement, with zero nudge during pauses and when reduced-motion is active.
- Ambient audio now responds to seasons: spring brings a lighter breeze (filter ~300Hz), summer a warmer wind (~450Hz), autumn a rustling wind with boosted rain, winter a hushed near-stillness (~60Hz). Season composes on top of time-of-day and weather, mirroring description composition.
- Fixed: Firefly seasonal variation selftest now correctly tests at full Summer glow during weather checks

- Butterfly activity now responds to seasonal cycle: wider/faster in Spring/Summer, slower in Autumn, semi-dormant in Winter, with smooth exponential lerp between seasons.

## 2026-08-31
- Firefly glow now responds to weather — dimmer during Overcast (60%) and Light Drizzle (40%) nights, with smooth transitions on weather change.
- Skip-to-garden-state link now scrolls the state panel into view on mobile; visible focus outline on both desktop and mobile
- Returning visitors now see a time-aware greeting acknowledging their absence — short absences note the garden quietly continued, long absences show how many seasons passed.
- Fixed Spring seasonal description to include 'new growth', meeting acceptance criteria
- Time-of-day descriptions now correctly replace contexts on phase transitions and compose cleanly with weather descriptions without duplication.

- Weather-aware garden descriptions now correctly preserve butterfly suffixes when updating weather context, and are idempotent on repeated calls.
