<!-- knowledge: {"repository":"thunderbird","at":"2026-12-14T11:50:19.584Z","paths":["mailnews/db/panorama/src/MessageDatabase.cpp","mailnews/db/panorama/src/PerFolderDatabase.cpp"],"source":{"reference":"knowledge-record:add6f5d34a23b42e06af62c478fd644cb4fbd4c6f788cbfcddd3a3fe8f05f61b","recordId":"add6f5d34a23b42e06af62c478fd644cb4fbd4c6f788cbfcddd3a3fe8f05f61b","status":"supported","publicationKey":"b11771cf0218ecf70e0c264380287ba88a1e897364892603cd9b27aeb92b3e2f"}} -->
# Return SQL iteration failures when listing message keys

In the Panorama key-list helpers, check the first SQL step and every subsequent step. A failure after rows have been appended must reach the caller so it can distinguish a failed scan from a complete list. The offline-folder API forwards the result from the key-list helper.

Scope: Panorama message database.

## Evidence

[Lesson record](../records/add6f5d34a23b42e06af62c478fd644cb4fbd4c6f788cbfcddd3a3fe8f05f61b.json).

- [Supporting record](../records/1ec5ed50cce1d2088adcb50fafa2b056cfb6a6c48b46aca5dc69406b0b733595.json)
- [Supporting record](../records/a76c3622bc6027ac994dba5699011363e376f5139ac3810aa5282f3ed47a9f7c.json)

## Validation and limits

Status: **supported**. Quoted evidence supports the claim; its interpretation still needs current-source checks.
