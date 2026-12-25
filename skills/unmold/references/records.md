# UnMold · Record and Privacy Rules

Maintain Taste DNA records only when the user explicitly authorizes saving them.

## Where to store

1. Use the file or directory explicitly named by the user first.
2. Otherwise, when authorized to save inside a project, default to `<project>/UnMold-notes/<dna-name>.md`.
3. Never write Taste DNA notes into the shared skill package itself, and never commit personal reference folders into a public skill repo.
4. Cross-session reuse depends on the host loading the skill and reading the saved note file; this skill never modifies model weights or global instructions.

## Minimal Taste DNA Card format

Keep every saved card concise so it stays easy to inspect and override:

```markdown
# Taste DNA · <Name>
- Status: active | paused | withdrawn
- Scope: <e.g., product landing pages, pitch decks, motion storyboards>
- Sources: <reference file, URL, or prior piece actually inspected>
- Updated: YYYY-MM-DD

## KEEP · Observable Grammar (max 7)
1. ...

## KILL · Banned Mold Elements (do not clone)
- Topology: ...
- Spatial frame: ...
- Signature props: ...
- Copy cadence: ...

## User Exceptions & Evidence Limits
- Intentional exceptions: <none, or explicit user-approved carryovers>
- Not observed in sources: <e.g., motion timing, mobile breakpoints>
```

## Updating, narrowing, and withdrawing

- **Scope tightening**: If a grammar rule only fits one medium (e.g., darkroom web pages, not quarterly reports), narrow `Scope` rather than deleting the card.
- **Withdrawing**: Mark `Status: withdrawn` with a one-line reason, or delete the card if the user asks. Do not apply paused or withdrawn cards.
- **Replacing a mold list**: When the user builds a new piece under the same Taste DNA, append its newly created signature props to `KILL` (if authorized) so future pieces do not clone the second work either.
