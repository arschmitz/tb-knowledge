<!-- knowledge: {"repository":"tb-tools","at":"2026-11-29T00:06:07.418Z","paths":["desktop/backend-smoke.mjs"],"source":{"reference":"knowledge-record:bdea3239ffff97bf3edf11eda5b3b31f2ed17c53ef4eec2eb01e0097db6a2f68","recordId":"bdea3239ffff97bf3edf11eda5b3b31f2ed17c53ef4eec2eb01e0097db6a2f68","status":"provisional","publicationKey":"8d6fbd445809bb7dc7b3d9941935ca73a7af9d4a254eb28b7f19aa43ed26bebf"}} -->
# Use a recognizable checkout for desktop smoke checks

The Commands Stage 0 summary reports that `desktop/backend-smoke.mjs` needs `TB_DESKTOP_TEST=1` and a fixture that the app recognizes as a Thunderbird checkout. The failed fixture lacked `mail/config/version.txt` and `mach`. Check those markers before using startup behavior to diagnose the packaged app. The summary does not establish that adding the markers resolved the packaged smoke stall.

Scope: Commands desktop smoke testing.

## Evidence

[Lesson record](../records/bdea3239ffff97bf3edf11eda5b3b31f2ed17c53ef4eec2eb01e0097db6a2f68.json).

- [Supporting record](../records/61f84e846eb09268006aa8de3d1192b55e524c6ad10066af05fd1cf8a18aa8b9.json)

## Validation and limits

Status: **provisional**. Recorded interpretation. Original private evidence is unavailable to other consumers; this summary is not independent verification.
