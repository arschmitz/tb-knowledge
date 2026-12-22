<!-- knowledge: {"repository":"thunderbird","at":"2026-12-22T03:38:28.090Z","paths":[],"source":{"reference":"knowledge-record:9bce67ec28a23375412ab3e6b0bb8f6bc91ebf24e9ad4eebb9a9e4bc8f36e7bf","recordId":"9bce67ec28a23375412ab3e6b0bb8f6bc91ebf24e9ad4eebb9a9e4bc8f36e7bf","status":"provisional","publicationKey":"3a66729b5667366def4c156835d996cccf0a03a0b085cc7da3c1d74e76a47af6"}} -->
# Thunderbird Calendar storage deleted item cache race

`getEventFromRow` / `getTodoFromRow` hydrate asynchronously and can cache a SELECT row after `deleteItemById` has evicted that ID; `CalStorageDatabase.executeAsync` awaits result callbacks, but a callback can overlap deletion. The browser Delete flow calls `loadCalendarEventSource` and `calendar.getItem`, making this a plausible timeout mechanism, not proof of that particular CI failure. [Task 1]

Scope: calendar.

## Evidence

[Lesson record](../records/9bce67ec28a23375412ab3e6b0bb8f6bc91ebf24e9ad4eebb9a9e4bc8f36e7bf.json).

- [Supporting record](../records/d5f9cce8e963b060d2f00667bdfd0e67ef8c8f436288a35daa69db31ccb59ca8.json)

## Validation and limits

Status: **provisional**. Recorded interpretation. Original private evidence is unavailable to other consumers; this summary is not independent verification.
