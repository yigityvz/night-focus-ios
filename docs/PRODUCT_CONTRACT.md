# Shared Product Contract — Night Focus

**Revision:** 0.2 (2026-11-27) — same content belongs in BOTH `night-focus-ios` and `night-focus-android`. Changes require mirrored issue/PR references, never silent drift.

## Core user story

A person sets a nightly schedule, e.g. 00:00–08:00, to reduce distracting phone use before sleep. The app works locally/offline and offers two levels of user-chosen limits.

### Strict Mode

- Attempt broad restrictions on nonessential apps, only within official platform capabilities and granted permissions.
- Preserve calls/emergency functions, alarms, accessibility and device-owner control.
- Voluntary early exit should require meaningful reflection without trapping the user; provisional idea: goal reminder + ~60-second delay + explicit confirmation; normal early exit may end the current achievement streak. Exact UX and implementation need validation.
- Never impose monetary penalties or barriers to emergencies; permission changes and unverified data must not be counted as intentional failure.

### Flexible Mode

- User selects distracting applications/categories, allowed hours, and repeat days.
- Accessible, low-friction interruption/exit and transparent on/off status.

### Common MVP

Schedule, repeat days, permissions explanation/recovery, selection or exceptions (when technically possible), current restriction status, safe exit and simple local history. Local-first, no compulsory login, no backend initially. Never make unsupported claims about full-device blocking or sleep outcomes.

## UI/UX governance

Design is shared in product language but native in implementation: SwiftUI vs Compose. Codex produced an initial UI/UX design according to user's report; **do not assume it is correct until artifacts are reviewed**. Review 10 core screens, empty/denied/active/unverified states, contrast, iOS system picker/shield limits, Android policy restrictions and TR/EN copy.

## Platform risk gates

- iOS: Screen Time APIs, entitlement and extension behavior; physical-device confirmation before a strict mode promise.
- Android: UsageStatsManager does not itself block; any Accessibility-based approach requires defensible use and Play policy compliance; cannot promise unstoppable lock or exact background timing.

## Cross-repo change checklist

1. Create issue here and a linked issue in sibling repo `yigityvz/night-focus-android` after both exist.
2. Update this contract with revision date and link the decision/ADR.
3. Review native platform differences before UI or API changes.
4. Update both `PROJECT_STATE.md` files only for work actually completed in each repository.
