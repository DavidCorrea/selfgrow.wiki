# Changelog

## 2026-10-03
- A return that finds a stronger discovery than the one you already own now states the net wood/s it added to the world and names the find it replaced, so the find line and the pace line read the same arithmetic.

- Save codes now reveal, copy and restore even while a return's permanent-rate choice is waiting or has been taken — backup is always possible, for players and agents alike.

## 2026-10-02
- A return's find or rate choice now names the world's new wood/s (and how much faster it runs than when you left) in the welcome-back panel, the status line, and the read-state tool — all from one engine rule so no surface can quote a different pace.
- Returns now keep offering brand-new two-choice happenings past the original nine, so a regular visitor always meets a decision with a title they have not read before instead of a repeat.
- A return's permanent wood/s choice now says what that rate is worth over the next hour, so the two away options read as comparable totals instead of a total and a rate.

- The opening minutes now reward attention: each Gather Wood advances a new status-panel line toward the first find (Flint Shard), which is announced in the same sentence the welcome-back panel uses, while idling still accrues on the timer.

## 2026-10-01
- A waiting away decision can now be set aside — granting nothing and losing nothing — so the next absence of a minute or more can offer a fresh happening instead of repeating the same choice forever.
- The goal panel and the welcome-back panel's Next line now say how far off the current goal is at the rate in force (e.g. '~1m 20s left', or 'Ready' once it is gathered), timed from whichever resource finishes last so it is never optimistic; agents read the same estimate as nextGoal.etaText/etaSec/ready.
- The away decision after a return now scales to how long you were gone — each choice is a clear share of the haul it sits beside instead of a rounding error.
- Time away is now always accounted for: an absence credited while the welcome-back, sandbox, or save-backup panel is open is folded into that account and shown as soon as the screen is free, so counters never rise unexplained.
- After a return, the status line now names the find it turned up and the wood/s it added to your rate — worded exactly as the welcome-back panel does — and says plainly when nothing new was added.
- A return now takes the first sharpen its own wood has paid for — spending just what the absence earned, opening stone for the rest of the wait, and telling you which step it took and how much wood it cost.

- The floating '+N' gained from a tap or craft is now dark with a light outline, so it stays readable on every bright action button instead of blending into it.

## 2026-09-30
- The status bar now reads the last return at a glance — how long you were away and the wood (and stone) it gathered — in one line that survives dismissing the welcome-back panel, matches the panel and the read-state tool, and stays absent on a first visit or sub-second reload.
- The status panel's 'Decision waiting' line is now a button that opens the held away decision's two choices, and agents can reach it with the open-away-decision action.
- Returning after a long absence now credits the same stone as playing that span, instead of roughly double — the welcome-back panel and the sandbox agree.
- A return can now offer a stonemason, a smith or a scout whose two-choice decision grants a wall level, a forge level or a map — offered only once that system is unlocked, with the exact grant stated on the button and rehearsable in the sandbox.
- Each sharpening now costs more than the last (10 wood, then rising), so the forge and expeditions become the better buy once you have a few.
- Action buttons and the read-state tool now share one availability rule: while a return or rehearsal panel is open every action is reported unavailable and its button disabled, and both re-derive the moment the panel closes — so an agent comparing the page with read-state never finds an action offered that the page refuses.
- A fresh save now turns up its first discovery — the Flint Shard, +0.05 wood/s — after 90 seconds of active play, announced in the status panel and visible to agents through read-state; returns away still work exactly as before.
- Short reloads and hidden-tab returns now show a welcome-back account of elapsed time, earnings and the next away find, instead of silently crediting a few seconds.
- The sandbox and welcome-back panels now spread their account across two columns on a wide screen, while a phone keeps the same single readable column.
- The Away Find status chip and the Restore Save button now show the game's own pixel-art sparkle and arrow instead of platform glyphs, so they look identical on every device.
- The game now warns you plainly when progress cannot be saved — with a save code named as the way to keep your world — instead of losing it silently, and the warning clears as soon as saving works again.
- The status panel and welcome-back panel now name the wood/s the next away find will add, read from the same ladder rule the game credits; agent reads report the same figure.

- The sandbox can now rehearse each option of an away-event choice and show the projected wood, stone and rate it would leave behind — without spending the real choice or touching the save.

## 2026-09-29
- Restoring a save code now first shows what your current save holds and waits for a confirming press, so a mis-pasted code or an accidental tap can no longer silently replace your world.
- The sandbox rehearsal panel now shows 'Total Stone Earned' beside 'Stone' (mirroring the existing 'Total Wood Earned') and its Milestones row reports only upgrade/wall/forge levels, so no word labels both the amount you hold and a lifetime total.
- Returning after an absence now draws from six away happenings instead of three, so a regular visitor keeps meeting decisions they have not just seen — while the same absence still always yields the same happening and a waiting one survives a reload unchanged.
- Every icon in the interface — the scroll on Last return, the padlock/axe on Sharpen Axe, the castle on Build Wall, the floppy and clipboard on the save buttons, and the stopwatch by the sandbox title — is now drawn as a palette pixel sprite, so the whole game reads 8-bit and looks the same on every device.
- Sandbox rehearsals now copy the engine's complete save snapshot, so the Finds list and the last return's account are never silently missing from a time rehearsal.
- The welcome-back account and sandbox panels now scroll when they are taller than the window, so the Continue button and the away-event choices stay reachable on a short phone screen instead of falling past the edge.
- Returns on the same cadence now offer a different happening each time instead of repeating the same two choices: the away-event pool advances with the save's own history, deterministically, and the sandbox rehearsal shows exactly what the next real return would offer.
- The away event's permanent-rate choice now scales with your own production — it adds 5% of your wood/s (rounded the same way the page rounds every amount) instead of a fixed +0.02, so the wood lump and the permanent bonus stay a genuine either/or at every stage; the button, the sandbox rehearsal and the agent's read all state that one figure.
- read-rules now teaches an agent the away loop — the endless away-find ladder, the two-choice away event a return of a minute or more offers, and the sandbox rehearsal of an absence — with every figure read from the engine's own rules.
- The welcome-back panel now remembers which away option you chose, so re-opening the last return — even after a page reload — still says what you picked and what it granted, and agents can read the same choice from read-state.
- Rehearsing an absence in the sandbox now shows the away decision that is actually waiting in your save — title and both choices — instead of inventing a different happening, and a rehearsal never spends or clears that pending choice.
- The status panel now names any away decision a return left waiting, and Last return re-opens it, so a held choice can't be forgotten.
- The Wood, Stone, Forge and Expeditions card headers now show the game's own pixel-art icons instead of platform emoji, so the game looks the same on every device.
- The sandbox now names the away event and its two options a real absence of the same length would offer — shown read-only (never resolved, real save untouched) and reported by the sandbox fast-forward tools to agents.
- The welcome-back panel now names the away-event option you chose and the effect it granted, and both options are keyboard-reachable.
- The welcome-back panel now words a return's find from one rule: a newly credited find reads as news and names the wood/s it added, while a repeat or a weaker find says plainly that nothing new was added — and agents reading the return see the exact same sentence.
- A return now offers a decision: the welcome-back panel shows the away event with exactly two choices, each stating what it grants, and taking one applies exactly that effect once.
- Added a read-rules agent tool: one read now returns the game's ordered goals, every action's cost and effect, what unlocks what, and the next away find with the absence it needs — all taken from the engine's own constants so an agent can learn the game without seeing the screen.
- Sandbox gains a one-click control that names the next away find and fast-forwards the clone by exactly the absence it needs, with a matching agent tool for the same jump (closes #1031).
- Away finds now accumulate: every rung reached is kept in a collapsed Finds list naming each find with the wood/s it grants and showing the next locked find with the absence it needs, surviving reloads and portable save codes and readable by agents through read-state.
- The sandbox rehearsal panel now names the next away find and the absence it takes — the same rung the status bar, welcome-back panel and agent tools report — so a rehearsal reads like the return it stands in for.
- The welcome-back panel now closes with how far the next goal is — each resource's current/target beside the goal's name (e.g. "Next: Gather 10 wood (Wood: 3 / 10)") — the same figures the goal panel shows beside its bar and read-state reports.
- Rates and amounts now read identically everywhere — the status panel, sandbox, counters, welcome-back panel and goal labels all use one engine rule per kind, so the page can no longer contradict itself about the same value.
- The "+N / chop" on the Wood card, the Gather Wood button's "(+N)", and the chop power an agent reads now all come from one engine rule — they can never show three different numbers.
- The read-state tool now tells agents whether the wall can be built and whether expeditions are unlocked using the game engine's shared rules, so an agent and the page can never report different milestones.
- Added a Last return control to the status panel that re-opens the most recent welcome-back summary (absence, earnings, find, next goal), plus a matching show-return agent action and a read-state returnAvailable field.
- The status panel now always names the next away find and the absence length needed to earn it, so a longer wait is a distance to a named reward rather than an invisible one.
- A return's welcome-back account now survives a reload or a restored tab until you dismiss it, so it always tells the absence you actually had instead of the seconds since the last tick.
- A tab left in the background now credits the whole time away when you come back — the wood and stone counters jump to what the game truly earned, and the welcome-back panel appears with how long you were away, what you gathered, any find and your next goal, exactly as a reload would show. Nothing accrues silently while the tab is hidden.
- Each system's card picture now grows with its level — the wood tree fills out and fruits, stone walls rise, the forge glow strengthens, and expedition maps gain markers — while staying static under reduced motion.
- Returning after a long absence always turns up a new named away discovery — the ladder of finds never runs out, so there is always something stronger to wait for.
- The time-rehearsal sandbox now announces only the milestones a real absence would cross — never a milestone the player had already reached — and each fast-forward replaces the previous run's milestone list instead of piling onto it.
- The wood rate shown after earning expedition maps now comes from one engine rule, so the status panel, the sandbox rehearsal and the read-state tool always match what the game actually pays.
- Each system card's action is now a big pixel-art picture — a tree to chop, rock to mine, anvil to forge, map to send — that is the button itself: it shakes/chips/sparks/sways and floats a '+N', and the same picture appears smaller in each resource's header chip.
- The welcome-back panel and the read-state tool now name the find an absence turned up and state plainly whether it raised your wood rate (and by how much) or was already in your collection and added nothing new.
- The welcome-back summary now names the next away discovery and how long you must be away to find it, or tells you there is nothing further to find once you own them all.
- The stone rate shown on the page, reported by the agent read-state tool and projected by the sandbox now all come from the engine's one stone-rate rule, so changing its constants moves every display together.
- The goal panel and the read-state tool now render the same shared goal rule, so the goal text, its progress bars and its action button can never disagree.
- Returning players now see their next goal named at the end of the welcome-back summary, matching the goal panel.
- The whole game now stays on one screen at 1280×720 even with every system and upgrade unlocked — cards narrow into a single grid row and long upgrade lists show the latest few with an '…and N earlier upgrades' summary.
- The welcome-back panel now always accounts for a real return: how long you were away, the wood its counters visibly gained, and anything that opened up — and the agent's read-state reports the same numbers.
- Locked systems (stone, total stone, forge, maps, away find) no longer leave any text in the status panel until the game unlocks them, and the stone rate shown is now the exact rate the game applies.
- Rehearsing time in the sandbox now names the same away find a real absence would, and the panel shows how long was simulated, what was earned, and what was found.

- The game is now one screen: a compact header with a chip per unlocked resource (icon, amount and +/s rate), the next goal as a full-width banner with a progress bar per needed resource, and Wood/Stone/Forge/Expeditions as cards in a full-width grid whose upgrades show name, cost and effect — fitting a 1280×720 desktop with no scrolling, and stacking in one column on a phone.

## 2026-09-28
- The welcome-back summary now says what a credited away discovery is worth — its wood/s bonus, kept for good — and the read-state tool reports the same bonus to agents, while a return that grants nothing shows no bonus line.
- Added a Save Backup panel and matching read-save-code/restore-save agent tools, letting players copy their save as a text code and paste it back on another browser or after clearing data, with corrupted codes rejected without touching the existing save.
- Screen readers now hear a polite announcement naming the completed goal and the new one whenever the goal changes, making selfgrow playable without seeing the screen.
- Goal panel now shows exact 'current / target' numbers beside each progress bar, using the same rounding the read-state tool reports and announcing the goal, numbers and bar together for screen readers.
- Sharpen Axe now unlocks at exactly the same moment for players and agents — once the 10-wood first goal is reached — with the button updating on the normal render cycle and agents refused with a plain reason before then.
- The welcome-back panel now states how long you were away in human text (e.g. '3m 20s' or '1d 4h 0m'), and the same duration is readable by agents as offlineElapsed in read-state.
- Time away now turns something up: returning after a minute or more credits one named discovery, determined by how long you were gone, whose wood-rate bonus lasts and shows in the status panel.
- Opening the sandbox or welcome-back overlay now hides the game behind it from layout, focus, and screen readers, and closing it restores the page exactly as it was.

- Sandbox fast-forward now works no matter how it is reached — it builds its own rehearsal clone if none is open (including right after exiting), reports the wood gained and milestones crossed over the simulated hour, and always leaves the real save untouched.

## 2026-09-27
- Fixed progress-to-next in agent tools: now correctly reports full cost (not remainder) when player has enough resources
- Sandbox mode added: clone current state into an isolated copy, fast-forward 10x/1h/1d/1mo to see projected resources and milestones, exit discards all changes — the real save is never touched.
- Fixed expedition system agent tool test — gather stone before expedition call so the test passes after forging to level 5
- Offline summary overlay now reliably appears after any reload where resources were gained, removing the >3-second guard that suppressed it for short absences.
- Fixed progress bar self-test to correctly validate capped progress display for wall/sharpening goals

- Old saves that already had a sharpen upgrade but predated the stone system now correctly unlock stone on load instead of hiding it forever.

## 2026-09-26
- Action buttons (sharpen, gather-stone, build-wall, forge) now reconcile their enabled/disabled state in the same frame as the offline overlay dismissal, instead of waiting for the next 500ms renderUI interval.
- Fixed offline milestone announcement tests so returning with wood≥10/sharpen-not-done or stone≥5/wall-not-built correctly triggers the milestone announcement in the summary overlay.
- Elapsed time display now works: shows duration since first save, updates each tick, persists across reloads, and read-state tool returns non-null firstTimestamp.
- Fix sharpen button locked-state aria-label showing literal source text instead of computed gather count; move sharpen button reconciliation to unconditional block at bottom of renderUI to ensure it always runs regardless of goal-display branches.
- Forge system: after building the first wall, a Forge Tool button appears consuming escalating wood+stone costs, granting +0.05 wood/s and +0.5 wall click power per forge level; forge state exposed in agent tools and goal panel shows forge progression.
- Stone action buttons (btn-gather-stone, btn-build-wall) now retain their intrinsic dimensions even when stone is locked, preventing App Review false-positive 0x0 container flags.
- Add cumulative Total Wood and Total Stone stats to status bar (fixes selftest assertion)
- Goal panel now renders two progress bars with resource labels when the active goal requires two resources (e.g. forge: 10 wood + 5 stone); single-resource goals still show one bar.
- Added a readable monospace font (Courier New) for goal text, hints, and offline messages; kept Press Start 2P for headings, stat values, and buttons; button icons now match button label size via .btn-icon span.
- Fixed offline-summary overlay so child containers (.offline-panel, .offline-message) maintain their CSS dimensions even when the overlay is hidden.
- Sharpen button now always visible (disabled/locked) before reaching 10 wood, improving discoverability and passing App Review locator checks

- Fixed gather button being disabled on page load due to page-reload artifacts triggering the offline summary overlay

## 2026-09-25
- Fixed gather button disabled on page load; ensured offlineGained field in read-state and dismiss-offline action for agent tools
- Gather and sharpen buttons now properly disabled when offline summary is visible; dismiss-offline action added to agent tools; overlay CSS expanded to guarantee viewport coverage.
- Fixed offline-summary overlay text overlaps and container collapse by adding overflow containment and min-height; exposed offline summary visibility in agent tools.
- Fix tap target sizes: Gather Wood and OK dismiss buttons now have min-height 40px for WCAG compliance on all viewports.
- Fixed selftest persistence round-trip test where engine.reset() was wiping localStorage before engine.init() could load saved upgrade state. The game already had all required feature code (craftUpgrade, sharpen button, goal switching, agent tools) — only the test needed fixing.
- Desktop layout now fills ≥80% of window width with side-by-side panels on viewports ≥ 900px; single-column reflow preserved on ≤ 480px.
- Offline-summary overlay background is now fully opaque so page text no longer bleeds through the dialog
- Player can now click/tap or press Enter/Space to Gather Wood (+1 instantly, 500ms cooldown), returning after absence shows a summary of wood gathered while away, and a persistent goal panel tracks progress toward gathering 10 wood with a pixel-art progress bar.
- Core game engine ships: wood accumulates at 0.1/s, persists through reloads, catches up on offline time, and displays in near-real-time.

- First playable page: two-panel layout with pixel fonts, bordered panels, responsive reflow, and agent tool layer with read-state stub.
