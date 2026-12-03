<!-- knowledge: {"repository":"thunderbird","at":"2026-11-30T00:05:08.966Z","paths":["mail/components/calendar/test/browser/browser_calendarEventCreateEditDialog.js","mail/components/calendar/test/browser/browser_calendarEventCategoryRow.js"],"source":{"reference":"knowledge-record:aa82c01ca28e470a2cedfbfbde0a4adc918cd06bd56bfa7a3195fce3aa2fa557","recordId":"aa82c01ca28e470a2cedfbfbde0a4adc918cd06bd56bfa7a3195fce3aa2fa557","status":"provisional","publicationKey":"f7a612ad44b01242dbe8c8d255c4738fc5a475a10cebe588418d1cc78d355b21"}} -->
# Match the category row selector to the template

The D338808 verification record for revision 87e220b00dd3274218778d4fa7528b0f3f557fac reports that both calendar event dialog templates use calendar-dialog-row for categories. The old calendar-dialog-toggleable-row selector would miss that element. The verifier reports changing test_sharedRowAndSubviewScaffolding to use calendar-dialog-row.calendar-event-category-row. Static checks passed, but browser verification remained blocked by a build missing calendarEventCalendarSlice.mjs.

Scope: Calendar event dialog tests.

## Evidence

[Lesson record](../records/aa82c01ca28e470a2cedfbfbde0a4adc918cd06bd56bfa7a3195fce3aa2fa557.json).

- [Supporting record](../records/cbbf6d7e0421ccacdd2a724d32e6cdc60d9a9667511eb52d01eb2ebfb1c5b9a0.json)

## Validation and limits

Status: **provisional**. Recorded interpretation. Original private evidence is unavailable to other consumers; this summary is not independent verification.
