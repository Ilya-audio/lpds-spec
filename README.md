# LPDS — LockPost Dubbing Script

**LPDS** is an open file format for dubbing and ADR scripts: cues with
their timing, characters, parts (reels), three layers of text —
original, translation and lip-sync adaptation — and the timing of the
adaptation inside each cue. It is plain JSON in UTF-8, with the
extension `.lpds`.

It is the native script format of **LockPost**, an ADR and dubbing
system, and is published so that other programs can read and write it.

> [!IMPORTANT]
> **Status: Draft.** The format may still change before it is frozen at
> the LockPost 1.0 release. Every change is listed in
> [CHANGELOG.md](CHANGELOG.md). Feedback is very welcome — now is when
> it can still shape the format.

## What's here

- [LPDS-2.md](LPDS-2.md) — the specification, version 2 (English, the
  main text).
- [LPDS-2.ru.md](LPDS-2.ru.md) — the same in Russian.
- [schema/lpds-2.schema.json](schema/lpds-2.schema.json) — JSON Schema
  (2020-12) for the structure of a document.
- [examples/](examples/) — sample documents, from minimal to one with
  parts, overlaps, a chorus and a split cue.
- [CHANGELOG.md](CHANGELOG.md) — changes to the draft.

## In short

- **Time** is integer **ticks**, 705,600,000 per second: frames at every
  common rate, milliseconds and audio samples are all whole numbers.
  The frame rate is a grid, not a unit of storage.
- **Cues** are a dictionary keyed by a stable identifier; their order
  and numbers are computed, not stored.
- **Text** has three layers: `original`, `translated`, `adapted`.
- **Unknown fields are kept** by every reader that writes the file
  back, so extensions survive other programs.

The smallest valid document is in
[examples/minimal.lpds](examples/minimal.lpds).

## Checking a file

Any JSON Schema 2020-12 validator works, for example:

```
pip install check-jsonschema
check-jsonschema --schemafile schema/lpds-2.schema.json your-script.lpds
```

The schema checks structure only. Rules that span several fields — the
frame grid, `end` greater than `start`, identifiers unique across the
document — are in the specification.

## Versions

The version is in the file: `"lpds": 2`. While the specification is a
draft, the format may change without a new number; each change is in
the changelog. After the freeze, an incompatible change means a new
version number, and readers reject versions they do not know.

## Feedback

Open an issue in this repository, or write to
rooftopstudio.yt@gmail.com.

## Licence

The specification text is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); the examples
and the JSON Schema are dedicated to the public domain under
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). You may
implement the format in any software, free or commercial. See
[LICENSE.md](LICENSE.md).

© 2026 Ilya Kuznetsov · Rooftop Studio
