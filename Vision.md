# selfgrow — Vision

## Identity
selfgrow is a **steampunk roguelike about descending into a machine that was
built to grow itself** — a turn-based expedition into the vast engine beneath
the city, played entirely in the browser with no build step and nothing to
install. Its makers gave it one standing instruction — *grow* — and the means to
carry it out, and then they died, or left, or were forgotten. It has been
following that instruction ever since. The clockwork things down there are not
traps but minds it made to help it: slow, wound-down, still working through
orders a century old, and some of them remember your earlier descents. A descent
takes minutes, ends for good when it ends, and is driven by one resource:
**pressure**, which is at once the only thing that makes your gear work and the
thing most likely to kill you. It begins as a single gallery with a single
automaton in it and grows one part at a time. This is selfgrow's unchanging
core; everything else may evolve around it.

## What it is
A game you can play the moment the page loads, and a machine that explains
itself completely while you do.

The city calls the place the Bellowsdeep and does not go down there. What
selfgrow has been building all this time, what it thinks it is for, and whether
anything is still giving it orders is not decided here. That is the work, and it
belongs to whoever does it. This page says only what must be true of it whatever
shape it takes.

The automata are the reason a descent is worth repeating. A thing that only hits
harder is scenery; a thing that watched what you did last time, drew a
conclusion from it, and is waiting differently now is a reason to go back down.

Nothing about the descent is hidden from the player. Every number that decides
an outcome is one you could have read beforehand. A roguelike earns its losses
by being legible: a death the player can explain afterward is a lesson, and a
death they cannot is a bug wearing a costume.

## Principles
- **Pressure is the whole game** — one resource is both fuel and threat. Spend it and your devices are inert; hoard it and you rupture. Every part added to the game must answer to that dial, because a single tension the player is always steering is what makes a five-minute run worth repeating.
- **A run is short, and losing is normal** — minutes, not months, and there is no reloading: a descent that ends is over, and the next one starts at the top. Permanence is what makes a decision cost something. A run that can be finished is also a run that can be learned from, balanced against, and tested end to end; a campaign that takes weeks can be none of those things.
- **It is never the same machine twice** — which galleries, in what order, holding what, is arranged fresh from the seed of each descent. This is not a shuffle performed for the player's benefit; it is selfgrow doing the only thing it was ever told to do. Knowing *how it behaves* is therefore worth far more than knowing where anything is.
- **The descent hands you your kit** — you do not choose a loadout, you find one, and what you find changes how pressure can be spent. Two descents from the same start should be able to diverge into genuinely different games. Variety that only moves the numbers is not variety.
- **selfgrow remembers** — what carries between runs is the machine's memory of you, not a shop and not an upgrade tree. An automaton that was outwitted still knows how; a mind you bargained with expects the same bargain; a mechanism you damaged is running wrong when you meet it again. Memory belongs to the minds and the mechanism, never to the map — the map is rebuilt every descent. Progress the player can explain as the machine's own behaviour is worth more than progress they bought, and it gives a lost run something to leave behind.
- **An automaton is a mind, not a difficulty number** — each one wants something, pursues it by rules the player can learn, and can be reasoned about, baited and outmanoeuvred. Making a thing harder is not the same as making it interesting, and only one of those survives twenty descents.
- **One part, one file** — every automaton, device, gallery and affliction is a self-contained module that registers itself with the game, rather than being wired in by hand. Adding a thing means adding a file, not editing five. This is the only structural rule here, and it exists so the work can be done in independent pieces by many hands.
- **Every part proves what it promises** — a thing ships with the checks that catch it misbehaving, and those checks run on every build. Not the cases that happen to pass, but the properties it claims: that a device cannot take pressure below zero, that an automaton always eventually acts. A part that cannot be caught misbehaving is only quiet, not correct.
- **The same seed gives the same descent** — the dice are real but seeded. A run is a pure function of three things and nothing else: its seed, what selfgrow remembers at the moment it begins, and the player's choices. Memory is an *input* to a descent, never a hidden roll inside one. Hold those three fixed and the run replays exactly, which is what lets it be shared, argued with, and played to the end by an automated test. Randomness that cannot be reproduced is a bug generator.
- **The machine explains itself** — show the arithmetic. What a strike will cost, what a gauge is about to do, why that automaton went first. Concealing the numbers to preserve mystery is a trade this game does not make; the mystery is what is *down there*, never what the rules are.
- **Drawn in brass and type** — the look is built from type, colour and drawn shapes, not from picture files. Gauges, dials, plating and soot are things CSS and SVG do well, and a game that never waits on an asset can be changed by anyone in one file.
- **Curated, not accumulated** — a roguelike rots by addition. A device nothing reaches for, or an automaton another already covers, should be removed. A machine that only ever grows is the thing this game is about, not the way it should be built.
- **Self-contained** — everything runs in the browser. No accounts, no services, no telemetry, no build step, nothing to install. Open the page and the descent is simply there.
- **Reachable by everyone** — playable from the keyboard alone, readable as text, and every change in state announced rather than only shown. A game whose entire interface is a readout has no excuse.

## Direction
It starts as the smallest thing that can honestly be called a descent: one
gallery, one automaton that wants you gone, one device, a pressure gauge, and a
way to lose. Everything after that is earned one part at a time, each arriving
with the checks that keep it honest.

Arrangement comes before content. A machine that deals out three galleries in a
different order is already a roguelike; twenty hand-placed rooms in a fixed
sequence is a corridor. The generator should exist while it has almost nothing
to arrange, because everything built afterwards is then built to be arranged.

It deepens more than it widens. A second use for pressure is worth more than a
second resource. One automaton whose behaviour the player can learn and outwit
is worth more than three that only hit harder. When a choice stops being
interesting, the answer is usually to remove something, not to add.

The first thing the machine remembers can be very small — that someone came
down, that a particular mind was cornered. What matters is that memory is there
from early on, because a game where selfgrow learns is a different game from one
where it resets, and the difference is easier to grow into than to retrofit.

The long ambition is a descent a curious person can lose twenty times in an
evening and understand a little better each time — and a machine that, by the
twenty-first, has clearly been paying attention.

> Specific parts and their status live on the **project board** and in the
> **changelog**, not here. This page is the north star.
