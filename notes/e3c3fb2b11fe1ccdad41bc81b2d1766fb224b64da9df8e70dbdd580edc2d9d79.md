<!-- knowledge: {"repository":"thunderbird","at":"2026-11-29T08:12:19.338Z","paths":["mailnews/compose/src/nsMsgCompUtils.cpp"],"source":{"reference":"knowledge-record:e3c3fb2b11fe1ccdad41bc81b2d1766fb224b64da9df8e70dbdd580edc2d9d79","recordId":"e3c3fb2b11fe1ccdad41bc81b2d1766fb224b64da9df8e70dbdd580edc2d9d79","status":"supported","publicationKey":"e003fb17b3f4a36a81ef1e3bd8d6d013df9fc097e85f0de6bd59f2da8240174e"}} -->
# The file-local domain extractor retains a stale pointer-return comment

msg_domain_name_from_address is a void function with an output string. It leaves host unchanged for empty input or an address without @; otherwise it assigns the suffix after @. msg_generate_message_id checks that resulting host with isValidHost. The retained comment instead says nullptr is returned and implies domain validation occurs inside the extractor. Describe the output-string and caller-validation contract; this comment mismatch is not evidence of a new runtime failure.

Scope: MIME composition and MDN helpers.

## Evidence

[Lesson record](../records/e3c3fb2b11fe1ccdad41bc81b2d1766fb224b64da9df8e70dbdd580edc2d9d79.json).

- [Supporting record](../records/680337b13c8909afd47eb11df37860f43277b1385685cb73636fb102924edcfe.json)
- [Supporting record](../records/8785f492195dde573cc3aa0bcb83630ce73db5ccb7409c0dd16277d40ae5575b.json)

## Validation and limits

Status: **supported**. Quoted evidence supports the claim; its interpretation still needs current-source checks.
