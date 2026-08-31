# Changelog

## 2026-08-31
- Fixed Spring seasonal description to include 'new growth', meeting acceptance criteria
- Time-of-day descriptions now correctly replace contexts on phase transitions and compose cleanly with weather descriptions without duplication.

- Weather-aware garden descriptions now correctly preserve butterfly suffixes when updating weather context, and are idempotent on repeated calls.
