<!-- knowledge: {"repository":"thunderbird","at":"2026-11-04T00:19:24.471Z","paths":["mail/components/calendar/content/calendarEventCreateEditDialogTemplate.inc.xhtml"],"source":{"reference":"knowledge-record:db1e4717aa1b2d0bf1ce94bb441fab350b314beb207b70aa2ecfcbc3162de0eb","recordId":"db1e4717aa1b2d0bf1ce94bb441fab350b314beb207b70aa2ecfcbc3162de0eb","status":"provisional","publicationKey":"bd88e77c9ebc5c4321439cfda7ea2525be608bed8218db7bee43f36d33865923"}} -->
# New dialog containers can break body scrolling

For D338959 at revision bfdcb0a2f47adcc4fbaf79986665846bc158e8f8, the AI review reports that new containers around the body and footer lose the previous constrained flex layout. Tall content reportedly makes the body grow instead of scroll and pushes the footer below the dialog. The existing test_bodyScrollsWhenContentIsTooTall reproduced the failure after the fixture parse error was corrected. When changing these containers, check body scrolling and footer bounds. The proposed sizing repair was not validated, so the evidence supports a reported regression rather than a proven CSS solution.

Scope: Calendar event dialog layout.

## Evidence

[Lesson record](../records/db1e4717aa1b2d0bf1ce94bb441fab350b314beb207b70aa2ecfcbc3162de0eb.json).

- [Supporting record](../records/14f686460b334494522012c2f33463695e4c7e8a9467ef3754f3fe2ac2aba178.json)

## Validation and limits

Status: **provisional**. Recorded interpretation. Original private evidence is unavailable to other consumers; this summary is not independent verification.
