# Longitudinal and mobile UX — owner priorities, 2026-12-22

Development only; no release promotion or implementation claim. Preserve v0.47 visual authority and v0.49 functional continuity. Data integrity takes precedence over appearance and convenience.

## Historical analysis
- Every historical graph exposes 30 days, 3 months, 6 months, 1 year, all recorded history, and custom dates. No hidden truncation; show active range and sample count. Missing observations remain unknown; preserve event dates and units.
- Strength history additionally supports session-order comparisons across long gaps, distinct exercise variations, last performance, personal bests, and evidence-bounded next targets. Never save suggested values as performed facts.
- Use existing records and deterministic calculations; no new paid services or personal data in GitHub.

## Visual and mobile priorities
- Refine approved navy/blue design, readable hierarchy, compact trend summaries, accessible touch targets and purposeful mobile layouts. Preserve integrated + Log Exercise rather than introducing a separate Gym Mode.
- On screen lock, sleep, backgrounding, and foreground resume, retain route, selected exercise/variation, graph range, scroll position, active editor and unsaved sets where the browser permits. Do not reset on ordinary visibility changes.
- Distinguish in-memory resume from reload/OS eviction. Use existing authorized temporary recovery policy only; never silently create a local personal database. Durable preferences and records use the active provider. Clearly distinguish recovered unsaved drafts from saved records; never auto-submit on resume.
- Preserve authentication boundaries, provider acknowledgement, duplicate prevention and provenance. On expired sessions, recover authorized workflow context without exposing private data or implying a successful write.

## Acceptance gates
- Test phone lock/unlock, app switching, background/foreground, browser reload, OS eviction where feasible, offline/reconnect, expired authentication and repeated save taps. Verify no duplicate or lost confirmed records, no false Saved state, and no silent draft submission.
- Test all-history ranges with sparse, irregular, single-point, empty and multi-year data; compare source counts and units. Test mobile and desktop rendered layouts against design authority. Owner physical-device and live-provider acceptance remain pending until actually exercised.
