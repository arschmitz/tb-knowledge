<!-- knowledge: {"repository":"thunderbird","at":"2026-12-14T11:18:02.073Z","paths":["mailnews/news/src/NntpNewsGroup.sys.mjs","mailnews/news/src/NntpIncomingServer.sys.mjs"],"source":{"reference":"knowledge-record:1379ffd05fa85fff7e0a4bdfbb842e29a71e2fdee1a85f8deeba00eee5c5643c","recordId":"1379ffd05fa85fff7e0a4bdfbb842e29a71e2fdee1a85f8deeba00eee5c5643c","status":"supported","publicationKey":"e393cedbdc56889fd7fecaec7906f7fec6c66ffdf7a8f8b183bd4a2e281ccd4a"}} -->
# Mark newsrc dirty when marking omitted headers read

Applying the omitted read range updates the folder read set. The news server’s file writer skips the write when its dirty flag is clear. Set the newsrc flag at the same point as the read-set update. A test of the flag checks that write condition, and a separate test would be needed to establish persistence across restart.

Scope: NNTP.

## Evidence

[Lesson record](../records/1379ffd05fa85fff7e0a4bdfbb842e29a71e2fdee1a85f8deeba00eee5c5643c.json).

- [Supporting record](../records/2a730cfab8f56ad4a900188ce57fea2f4c6732a1ffa9acf2d883f43b7c9dc51a.json)
- [Supporting record](../records/9d859102779194996cd98aa1bed108374e87ec96c5c694e9612ca180d7879286.json)

## Validation and limits

Status: **supported**. Quoted evidence supports the claim; its interpretation still needs current-source checks.
