<!-- knowledge: {"repository":"thunderbird","at":"2026-12-03T02:28:06.705Z","paths":["mail/base/content/viewSource.js","mail/test/browser/folder-display/browser_viewSource.js"],"source":{"reference":"knowledge-record:0e02cee250330fbadae8b0cf1516c69b0b7af58dccd5c0d2feeb485fcc624b7f","recordId":"0e02cee250330fbadae8b0cf1516c69b0b7af58dccd5c0d2feeb485fcc624b7f","status":"supported","publicationKey":"5ce44c9259d819cd6782bfa6062badee9da036a16043e952b07d5d0f84435df5"}} -->
# The view-source wrap command derives its next state from the stored preference

The command negates view_source.wrap_long_lines, updates its checked attribute, then stores that value. Startup reads the same preference. The regression task opens an initially wrapped window, checks computed pre-wrap, invokes the command, checks the preference and command state, then waits for computed pre. Its three direct assertions have expected-behavior messages. This is source and unexecuted test coverage; it does not establish the separate menu-state issue or the engine actor's runtime behavior.

Scope: Message display wrapping.

## Evidence

[Lesson record](../records/0e02cee250330fbadae8b0cf1516c69b0b7af58dccd5c0d2feeb485fcc624b7f.json).

- [Supporting record](../records/bea8647a86e2c805f0ce2b9fa58ac9a967df095c9fd37a456ae864ea40efc426.json)
- [Supporting record](../records/e98005a649c7e4d69425b91bb3e948dbf8abb6b8e7267cfa547af5167b4814ca.json)

## Validation and limits

Status: **supported**. Quoted evidence supports the claim; its interpretation still needs current-source checks.
