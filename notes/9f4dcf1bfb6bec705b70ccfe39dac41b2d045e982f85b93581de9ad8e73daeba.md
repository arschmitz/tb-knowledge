<!-- knowledge: {"repository":"thunderbird","at":"2026-11-29T04:10:09.954Z","paths":["mail/test/browser/account/browser_serverSettings.js","mailnews/base/src/OAuth2Module.sys.mjs","mailnews/base/prefs/content/am-server-advanced.xhtml"],"source":{"reference":"knowledge-record:9f4dcf1bfb6bec705b70ccfe39dac41b2d045e982f85b93581de9ad8e73daeba","recordId":"9f4dcf1bfb6bec705b70ccfe39dac41b2d045e982f85b93581de9ad8e73daeba","status":"supported","publicationKey":"e95e80692016202c7a75c8d90b824cdf0cd307fae14e24b982951cbbc3a9bd9c"}} -->
# Custom OAuth settings tests check saved provider fields in incoming and SMTP preferences

The account dialog masks the custom client secret with a password input. The checked test asserts that edited clientSecret and issuerIdentifier values reach both incoming and SMTP string preferences. The selected local OAuth details merge accepts a custom string only if the value is present and nonempty. The test checks persisted settings, not OAuth authentication or how a password manager handles the input.

Scope: Account settings custom OAuth2.

## Evidence

[Lesson record](../records/9f4dcf1bfb6bec705b70ccfe39dac41b2d045e982f85b93581de9ad8e73daeba.json).

- [Supporting record](../records/56fa3b47a29a91ae214de18ade91d6f3beecd491c99bda8b488d9cc3537e1034.json)
- [Supporting record](../records/84bed16d6c0b7e309ed5db06b377e91334e5390c8de00e76b04eca9528b4a2e2.json)
- [Supporting record](../records/cc939a4949f7de919b6cda568b34e291cceabd8930f3c5f76a5873a60d2e5198.json)

## Validation and limits

Status: **supported**. Quoted evidence supports the claim; its interpretation still needs current-source checks.
