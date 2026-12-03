<!-- knowledge: {"repository":"thunderbird","at":"2026-11-11T22:57:45.083Z","paths":[],"source":{"reference":"knowledge-record:fabf01113fcdb3c29ba0d8a3a43e89ceaea50ffaca6f8f8e05103d934dfad629","recordId":"fabf01113fcdb3c29ba0d8a3a43e89ceaea50ffaca6f8f8e05103d934dfad629","status":"provisional","publicationKey":"df44953f1b8a8201ab1841c2ccbc3cb25682fa8cbf6605eb9a349220ce2648ad"}} -->
# Thunderbird Calendar ResizeObserver loop diagnosis

The Try profile showed the dialog's ResizeObserver callback calling `#update()` and writing `maxHeight` on the observed dialog immediately before the loop error during window shrink. The same failure appeared in 12 macOS and Windows jobs; regular Linux opt/debug runs passed. Final geometry assertions passed despite the uncaught error.

Scope: calendar.

## Evidence

[Lesson record](../records/fabf01113fcdb3c29ba0d8a3a43e89ceaea50ffaca6f8f8e05103d934dfad629.json).

- [Supporting record](../records/af557866464c9433e969645cf0d5f98a551b5a475f25a572e48e896f0cfcc7d9.json)

## Validation and limits

Status: **provisional**. Recorded interpretation. Original private evidence is unavailable to other consumers; this summary is not independent verification.
