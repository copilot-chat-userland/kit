# Context Window control

Every provider extension offers the same Context Window control in the Copilot
Chat model picker. The tiers come from `context-size.ts` and the trimming from
`history-trim.ts`. Each extension's models page lists only what it adds on top.

## Tiers

The options are Auto (the default), fixed 64K, 128K, and 200K tiers that fit
below the model's registered input limit, and Maximum. Auto and Maximum keep the
extension's default behavior. Models without a fitting tier keep their picker
unchanged.

A specific tier acts as a local upper limit. The selection is stored per model
by VS Code and never exceeds the model's registered input limit.

## Trimming

When the converted request exceeds the selected tier, the oldest conversation
turns are trimmed before the request is built. The first turn, the current turn,
and tool-call/result adjacency are always preserved.

## Context indicator

Auto uses the model's registered input budget. The context indicator shows that
input budget plus the response reserve; a numeric context tier replaces only
the input budget. Auto is stored as `"auto"`, because VS Code interprets numeric
zero as a zero-token input window. If an existing chat still shows only the
output limit after upgrading, select Auto again in its Context Window control
to replace a saved zero selection.

## Picker placement

Context Window uses the dedicated tokens group so it remains visible beside
reasoning controls. VS Code renders only one enum property per group.
