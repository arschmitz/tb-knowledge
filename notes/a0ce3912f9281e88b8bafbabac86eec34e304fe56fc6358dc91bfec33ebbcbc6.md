<!-- knowledge: {"repository":"thunderbird","at":"2026-12-11T05:15:54.103Z","paths":[],"source":{"reference":"knowledge-record:a0ce3912f9281e88b8bafbabac86eec34e304fe56fc6358dc91bfec33ebbcbc6","recordId":"a0ce3912f9281e88b8bafbabac86eec34e304fe56fc6358dc91bfec33ebbcbc6","status":"provisional","publicationKey":"c5d3ce2a0ce2b841071047f6d9454fffab367094e773a0c177a304ef8ba8ccdb"}} -->
# Thunderbird Calendar shared browser-test head and rebase

Add the helper to manifest `support-files` and load it from `head.js` with `Services.scriptloader.loadSubScript(..., this)`; listing it as another head did not load it in the native run. Collect the content axe watcher report with `finish({ assert: false })` before closing the fixture, then assert cached results with `finish()` after cleanup. [Task 1]

Scope: calendar.

## Evidence

[Lesson record](../records/a0ce3912f9281e88b8bafbabac86eec34e304fe56fc6358dc91bfec33ebbcbc6.json).

- [Supporting record](../records/3d2a21e3f0ab33f65cb312c2f2dac37a47a2bbd859914ac25615dc6d67be4e68.json)

## Validation and limits

Status: **provisional**. Recorded interpretation. Original private evidence is unavailable to other consumers; this summary is not independent verification.
