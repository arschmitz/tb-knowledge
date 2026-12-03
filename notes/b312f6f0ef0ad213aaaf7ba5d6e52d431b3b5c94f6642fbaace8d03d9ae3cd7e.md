<!-- knowledge: {"repository":"thunderbird","at":"2026-11-06T18:43:19.572Z","paths":[],"source":{"reference":"knowledge-record:b312f6f0ef0ad213aaaf7ba5d6e52d431b3b5c94f6642fbaace8d03d9ae3cd7e","recordId":"b312f6f0ef0ad213aaaf7ba5d6e52d431b3b5c94f6642fbaace8d03d9ae3cd7e","status":"provisional","publicationKey":"ef6541ecb6c3af9a107d5e1e93f5a79fe08d8761213fafbee3e1b2e4df8de047"}} -->
# Thunderbird Calendar category-row direct Redux observer prototype

Rows bind exactly one session key with `bindEventSession`; rebinding to a different key throws. `dispatchSessionAction` injects the bound key and ignores actions before binding. The category row registers `categoryViewModel` through `forSession`, handles updates in `handleStateChange`, and caches its latest value for rendering/event handling. [Task 1]

Scope: calendar.

## Evidence

[Lesson record](../records/b312f6f0ef0ad213aaaf7ba5d6e52d431b3b5c94f6642fbaace8d03d9ae3cd7e.json).

- [Supporting record](../records/6ab4597600a092331b5f8c9abd057de3bfd3a33692ef2c3e1cdc37d3d7c8158d.json)

## Validation and limits

Status: **provisional**. Recorded interpretation. Original private evidence is unavailable to other consumers; this summary is not independent verification.
