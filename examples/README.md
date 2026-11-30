# Examples

All three files are valid against `../schema/lpds-2.schema.json` and
are read by LockPost without a single warning.

## minimal.lpds

The smallest useful document (Appendix D): no frame rate, one
character, one cue from second 1 to second 3. Its label is `001`.

## overview.lpds

The overview from § 4 at 29.97 fps: most fields of the format in one
cue — three text layers, adaptation timing, `onScreen`, `forActor`,
`sourceId`, a part and a retired cue.

## editing.lpds

A working document at 25 fps (one frame is 28,224,000 ticks; every
boundary is a whole number of frames):

| Cue | Label | What it shows |
|---|---|---|
| `0a1b2c3d4e5f` | `001` | the unnamed area before the first named part — no prefix; off-screen voice-over |
| `a1b2c3d4e5f6` | `1-001` | an adaptation timing point; a source identifier; an extension field `acme:reviewed` |
| `b7c8d9e0f1a2` | `1-002` | overlaps the previous cue (another character speaks at once); `forActor` and an internal `note` |
| `c3d4e5f6a7b8` | `1-003` | chorus: two characters, the same text |
| `f0e1d2c3b4a5` | `2-001` | first half of a split cue (`derivedFrom`) |
| `a5b4c3d2e1f0` | `2-002` | second half; the original `d9e8f7a6b5c4` is in `retired` with its source identifier |
| `e2f3a4b5c6d7` | `2-003` | a marked window: no characters and no text yet |
