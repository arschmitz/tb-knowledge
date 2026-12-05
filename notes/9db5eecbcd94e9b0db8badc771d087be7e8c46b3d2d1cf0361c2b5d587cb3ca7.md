<!-- knowledge: {"repository":"thunderbird","at":"2026-12-05T03:09:28.967Z","paths":["mail/components/calendar/content/calendar-event-date-time-row.html","mail/components/calendar/content/calendar-event-date-time-row.mjs","mail/components/calendar/moz.build"],"source":{"reference":"knowledge-record:9db5eecbcd94e9b0db8badc771d087be7e8c46b3d2d1cf0361c2b5d587cb3ca7","recordId":"9db5eecbcd94e9b0db8badc771d087be7e8c46b3d2d1cf0361c2b5d587cb3ca7","status":"provisional","publicationKey":"2ea1ce00e47d96120a00fa894a94b7b721cab0ea0a5862aaf6fba11a6089ca79"}} -->
# Date and time row template setup

In D347181 at 56ab511ef8ffc48b0cb9a78a77f3ab640da7f365, the Calendar event Date and time row uses a separate HTML template. The build packages the template and its module together under MOZ_SRC_FILES. When the row has no shadow root, its connected callback imports and appends the template in the owning document before calling the base row callback. Keep the template import, packaging, and callback order together when changing this row. The diff shows setup before the draft loads.

Scope: Calendar event Date and time row.

## Evidence

[Lesson record](../records/9db5eecbcd94e9b0db8badc771d087be7e8c46b3d2d1cf0361c2b5d587cb3ca7.json).

- [Supporting record](../records/178f823cccac9601858aa5cc9bd5ef81e9dbf008ce402e2c55941735552c5dfb.json)

## Validation and limits

Status: **provisional**. Quoted evidence supports the claim; its interpretation still needs current-source checks.
