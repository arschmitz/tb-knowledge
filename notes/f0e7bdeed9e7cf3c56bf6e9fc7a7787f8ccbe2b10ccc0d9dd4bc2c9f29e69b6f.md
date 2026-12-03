<!-- knowledge: {"repository":"tb-tools","at":"2026-11-24T19:05:14.301Z","paths":[],"source":{"reference":"knowledge-record:f0e7bdeed9e7cf3c56bf6e9fc7a7787f8ccbe2b10ccc0d9dd4bc2c9f29e69b6f","recordId":"f0e7bdeed9e7cf3c56bf6e9fc7a7787f8ccbe2b10ccc0d9dd4bc2c9f29e69b6f","status":"provisional","publicationKey":"b481c51fc65e90094281c475738c51dcdc90b099520428df3b7352b2f0aff727"}} -->
# Commands Implement style evidence and Try repair publication

A repair can have a committed change and matching `Tb-Try-Repair` receipt while its fixup ref still has the old expected hash. `commands/graph/try-repair.mjs` persists `pendingFixupPublication` before committing; retry reuses its receipt/source/expected-old hash, publishes atomically, and clears the receipt only on success. Never overwrite a ref moved by another worker. [Task 2]

Scope: console.

## Evidence

[Lesson record](../records/f0e7bdeed9e7cf3c56bf6e9fc7a7787f8ccbe2b10ccc0d9dd4bc2c9f29e69b6f.json).

- [Supporting record](../records/25f153e465174ebb6894e489602bb006460fbc2ab122e1928fa225f21a1ec8ef.json)

## Validation and limits

Status: **provisional**. Recorded interpretation. Original private evidence is unavailable to other consumers; this summary is not independent verification.
