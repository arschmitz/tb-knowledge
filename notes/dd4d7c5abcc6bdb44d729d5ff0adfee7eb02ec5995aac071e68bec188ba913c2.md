<!-- knowledge: {"repository":"thunderbird","at":"2026-11-29T11:06:31.666Z","paths":["mail/components/compose/content/MsgComposeCommands.js"],"source":{"reference":"knowledge-record:dd4d7c5abcc6bdb44d729d5ff0adfee7eb02ec5995aac071e68bec188ba913c2","recordId":"dd4d7c5abcc6bdb44d729d5ff0adfee7eb02ec5995aac071e68bec188ba913c2","status":"supported","publicationKey":"d9f9a4b819f0188782b20639d64187127c5d5d4c15f7931e9bd8d435701f5e6f"}} -->
# Compose migration separates awaited validation from immediate Boolean close checks

GenericSendMessage awaits the newly asynchronous address validator, while the actual close-event/quit consumers and OpenPGP send check still require immediate Boolean decisions and keep synchronous formatting. The Filelink notification wrapper also keeps an immediate Boolean while handling its later promise result separately.

Scope: Compose localization.

## Evidence

[Lesson record](../records/dd4d7c5abcc6bdb44d729d5ff0adfee7eb02ec5995aac071e68bec188ba913c2.json).

- [Supporting record](../records/2533704c74237a9d6a71c0c894f10b45321a882c5223de8bcc7b9d39a86b3a71.json)
- [Supporting record](../records/a7c61bb3cf555cc9a7e47b7d391fcbf5a4ba38a9d1084df830c14e931c9f85ce.json)

## Validation and limits

Status: **supported**. Quoted evidence supports the claim; its interpretation still needs current-source checks.
