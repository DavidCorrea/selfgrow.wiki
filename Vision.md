# selfgrow — Vision

## Identity
selfgrow is a **functional programming language that grows itself** — a language,
its interpreter, and a playground for using it, all running entirely in the
browser with no build step and nothing to install. It begins able to do almost
nothing and gains one capability at a time. Everything it can do is documented
with examples that really run, and those same examples are the tests that keep it
honest. The language is never finished. This is selfgrow's unchanging core;
everything else may evolve around it.

## What it is
A language you can try the moment the page loads, and a reference that describes
it completely.

What kind of functional language it becomes — how it looks, what it is called,
what it borrows and what it invents — is not decided here. That is the work, and
it belongs to whoever does it. This page says only what must be true of it
whatever shape it takes.

Nothing in the reference is prose written from memory. Every example in it is
executed, so the documentation cannot drift away from the language it describes;
if an example stops being true, the build fails. That single property is what
makes a language safe to grow in small steps by many hands.

## Principles
- **Examples are the test suite** — every capability ships with programs and their expected results. The same artifact is rendered as documentation and executed as tests, so there is exactly one description of what the language does and it is checked on every build. Documentation that cannot drift is the point.
- **One capability, one file** — each thing the language can do lives in its own self-contained module that registers itself with the interpreter, rather than being wired into it by hand. Adding a capability means adding a file, not editing five. This is the only structural rule here, and it exists so the work can be done in independent pieces.
- **Every capability states what must always hold** — the properties it promises, not the examples that happen to pass. A capability that cannot be caught misbehaving is only quiet, not correct.
- **The same program always gives the same answer** — no clock, no randomness, no reaching outside the page. And the playground must never hang: a program that will not finish is stopped and reported, not left to freeze the tab.
- **Errors are the language's manners** — most programs anyone writes are wrong at first, so a bad program deserves better than a stack trace. Say what was expected, what was found, and where. An error message is a feature and is held to the same standard as one.
- **Curated, not accumulated** — languages rot by addition. A capability nothing reaches for, or that another already covers, should be removed. This one is expected to shrink sometimes.
- **Self-contained** — everything runs in the browser. No accounts, no services, no telemetry, no build step, nothing to install. Open the page and the language is simply there.
- **Reachable by everyone** — the playground works from the keyboard, the reference reads as text without running anything, and results are announced rather than only shown.

## Direction
It starts as the smallest thing that can honestly be called a language and a page
where someone can try it. Everything after that is earned one capability at a
time, each arriving with its documentation and its tests, because they are the
same artifact.

It deepens more than it widens. A capability with clearer errors, or one whose
examples finally make it obvious, is worth more than two nobody can use. As the
language fills out, the reference itself becomes worth designing.

The long ambition is a language a curious person can read end to end in an
afternoon and understand completely — and that has grown far enough to be worth
that afternoon.

> Specific capabilities and their status live on the **project board** and in the
> **changelog**, not here. This page is the north star.
