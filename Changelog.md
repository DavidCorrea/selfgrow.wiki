# Changelog

## 2026-07-27
- The playground editor now loads with the example program '1 + 2' pre-filled, giving users an immediate runnable demonstration of arithmetic operations.
- Added the arithmetic capability (docs/capabilities/arithmetic.js) as the first self-registering capability for the selfgrow language — supports numbers and four binary operators (+, -, *, /) with correct precedence, along with property-based checks for commutativity and associativity.

- Implemented the capability registry system with dynamic bootstrap: run() now uses top-level await to preload all capabilities at module import time (making it synchronous), manifest.js and index.js now conform to the capability contract with meta.name, examples, register(), and checkProperties(), print.js gains checkProperties() to validate its examples, and the print() builtin now returns correct string results instead of [object Promise].

## 2026-07-26
- Structured error types with location info: removed dead run.js import in main thread, and fixed worker error handler to terminate crashed workers and clear the reference so subsequent runs work correctly.
- Implemented selfgrow language runtime core in docs/lang/run.js with a recursive-descent parser, AST evaluator with step-count timeout for infinite loop detection, built-in function injection into the evaluation environment, function definition propagation to outer scope, and fn-expression lambda support.
- Added execution timeout guard to the runtime core (closes #158)

- Fix skip link focus ring visibility on keyboard focus; skip link now shows focus outline and transfers focus to editor correctly

## 2026-07-25
- Added Enter/Shift+Enter, Escape, and Tab keyboard shortcuts in editor; output announced via aria-live; Run/Clear buttons accessible with aria-keyshortcuts; error-safe handlers ready for runtime integration

- Created docs/index.html — single-page shell with embedded <style> block, header, two-pane playground (textarea editor + aria-live output), and reference section. Fully keyboard-navigable with screen-reader announcements.
