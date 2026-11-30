# LPDS — dubbing script format

**LockPost Dubbing Script, version 2**

- **Status:** **Draft.** The format may change before it is frozen at
  the LockPost 1.0 release (§ 14).
- **File:** `.lpds`, JSON in UTF-8.
- **MIME type:** `application/x-lockpost-script` (a subclass of
  `application/json`).
- **Format version in the file:** `"lpds": 2`.
- **Licence of this text:** CC BY 4.0. Examples and the JSON Schema:
  CC0 1.0 (see `LICENSE.md`).

> **Draft.** This is an edition of the LockPost working specification
> for those who want to read and write LPDS files in their own
> programs. Internal details of the LockPost programs are left out.
> Until the format is declared frozen, it may still change; every
> change is listed in `CHANGELOG.md` (§ 14).

---

## Contents

1. About this document
2. What LPDS is
3. Time
4. Document overview
5. Root
6. `meta` — document information
7. `characters` — characters
8. `parts` — parts
9. `cues` — cues
10. Adaptation timing: `stretch`
11. `retired` — retired cues
12. Identifiers
13. Computed values: cue order, number and fingerprint
14. Versions and rules for reading and writing
15. Splitting and merging cues
16. Publishing

Appendices: A — recommended checks; B — the `.lpdp` exchange package;
C — mapping to TTAL and DAPT; D — minimal document.

---

## 1. About this document

**Audience.** Developers of software for translation, adaptation and
recording of dubbing who want to exchange scripts with LockPost or with
each other.

**Requirement levels.** **"Must"** and **"must not"** are requirements:
without them a file or a program does not conform to the format.
**"Should"** is a strong recommendation: you may deviate, understanding
the consequences. **"May"** is up to the implementation.

**Terms.**

| Term | Meaning |
|---|---|
| Cue | a span of time with text spoken by one or more characters |
| Character | a role in the film; cues refer to it |
| Text layer | one of the three stages of a cue's text: original, translation, adaptation |
| Adaptation | text fitted to the lip movements — what the actor reads; also the fitting in time itself |
| Part | a named span of the material: a reel, a roll, an episode inside a file |
| Material | the video the script belongs to |
| Tick | the format's unit of time, 1/705,600,000 of a second (§ 3) |
| Reader, writer | a program that reads or writes an LPDS file |

---

## 2. What LPDS is

LPDS stores **text and time**: cues, their boundaries, characters,
parts, adaptation and the origin of cues. Everything in the file makes
sense to a person who opens it in any program.

**What LPDS deliberately leaves out:**

- **the workspace** — track order, zoom, paths to the video, check
  settings. These belong to a particular program. The rule for
  borderline cases: if data is meaningless to another program, it does
  not belong in LPDS;
- **recorded audio** — takes, their approval, casting of actors. This is
  recording-session data; it changes during recording and is stored
  separately;
- **audio description, mixing instructions, subtitles for the deaf and
  hard of hearing.** These are different tasks with different rules.

**Key design decisions:**

- cues are stored as a **dictionary keyed by identifier**, not as a
  list: order is computed from time, editing one cue does not touch its
  neighbours, and comparing two versions comes down to comparing keys;
- characters are a **separate table**, and a cue refers to an
  identifier: renaming a character does not touch the cues;
- time is **integers**, without fractions and without frames (§ 3);
- text comes in **three layers** (§ 9.3);
- the cue number is **not stored**; it is computed by a single rule
  (§ 13).

---

## 3. Time

### 3.1. Ticks

**All moments and durations in LPDS are integer numbers of ticks:
705,600,000 ticks per second.** The number is a 64-bit integer.

**Zero is the first frame of the material.** Even if the programme
starts after a leader, zero is still the first frame of the file.

The number is chosen so that frames at all common rates, milliseconds
and audio samples are expressed in it **exactly** (it is known as a
*flick*):

| What | Ticks |
|---|---|
| frame at 23.976 / 24 / 25 | 29,429,400 / 29,400,000 / 28,224,000 |
| frame at 29.97 / 30 | 23,543,520 / 23,520,000 |
| frame at 47.952 / 48 / 50 | 14,714,700 / 14,700,000 / 14,112,000 |
| frame at 59.94 / 60 | 11,771,760 / 11,760,000 |
| frame at 119.88 / 120 | 5,885,880 / 5,880,000 |
| millisecond | 705,600 |
| sample at 44.1 / 48 / 96 kHz | 16,000 / 14,700 / 7,350 |

Hence the main property: **time does not depend on the frame rate.** The
rate (`meta.fps`) is a grid that boundaries sit on, not a unit of
storage.

### 3.2. Frame grid

**When the rate is known** (`meta.fps` is set), cue boundaries, part
starts and the material duration **must sit on frame starts**. The
start of frame `f` at rate `num/den` is

```
moment = f × den × 705,600,000 / num
```

For every rate in the table above the result is an integer. For other
rates the writer stores the nearest integer.

**Reading with tolerance.** A reader assigns a moment to a frame with a
tolerance of **one tick**. Without it a boundary could drift by a frame
on every write–read cycle.

**A moment between frames** (the file was edited by hand or written by
another program) is assigned by the reader to the **nearest frame not
earlier** than it — rounding up. The rule comes from W3C DAPT.

**When there is no rate,** moments may be any integer number of ticks.
Usually they are whole milliseconds: that is how subtitles and tables
arrive.

**Offsets inside a cue** (adaptation timing, § 10) are **not** tied to
frames: they are placed by the waveform and stored as the nearest
integer tick.

### 3.3. Changing the frame rate

Changing the rate is a human decision about the material, not a text
edit. There are two legitimate ways; a program **should** ask which one
is meant:

- **keep time** — the same material at another rate (24 → 30): moments
  stay, boundaries move onto the new grid, to the nearest frame not
  earlier;
- **keep frames** — the same frames at another speed (23.976 → 25):
  frame numbers stay, moments are recalculated.

The `placed` field, which lets boundaries return to the original grid
without accumulating drift, is described in § 9.8.

---

## 4. Document overview

An example at 29.97 fps: every boundary sits on a frame.

```json
{
  "lpds": 2,
  "meta": {
    "title": "Title",
    "language": "ru",
    "sourceLanguage": "en",
    "fps": { "num": 30000, "den": 1001 },
    "duration": 474637363200,
    "created": "2026-09-04T12:00:00Z",
    "revision": 7,
    "scriptId": "a3f1c07b92e84d5619bf0c73a8e21d40",
    "translator": "Anna Petrova",
    "adapter": "Anna Petrova",
    "license": "CC-BY-SA-4.0",
    "source": "Example Film © Example Pictures, CC BY 4.0",
    "programStartTimecode": "10:00:00:00"
  },
  "characters": {
    "8f14e45fceea": { "name": "John", "color": "#E49DD8" }
  },
  "parts": [
    { "at": 0 },
    { "at": 265570905600, "name": "12" }
  ],
  "retired": {
    "7c2a91e04f5b": { "ttal": "039e31bd-15fa-4a8c-9d21-1f2b3c4d5e6f" }
  },
  "cues": {
    "c9f0f895fb98": {
      "start": 272940027360,
      "end": 273693420000,
      "characters": ["8f14e45fceea"],
      "text": {
        "original":   "Captain Foster, please respond.",
        "translated": "Капитан Фостер, ответьте, пожалуйста.",
        "adapted":    "Капитан Фостер, ответьте."
      },
      "stretch": [
        { "at": 8,  "offset": 220720500 },
        { "at": 17, "offset": 591413222 }
      ],
      "onScreen": "on",
      "forActor": "whispering",
      "sourceId": { "ttal": "039e31bd-15fa-4f41-8ef1-ad3754a7afee" },
      "derivedFrom": []
    }
  }
}
```

---

## 5. Root

| Field | Type | Required | What |
|---|---|---|---|
| `lpds` | integer | yes | format version; `2` for this specification (§ 14) |
| `meta` | object | yes | document information (§ 6) |
| `characters` | object | yes | characters (§ 7) |
| `parts` | array | yes | parts (§ 8) |
| `cues` | object | yes | cues (§ 9) |
| `retired` | object | yes | retired cues (§ 11) |

**An empty value is valid; a missing key is not:** an empty
`characters` dictionary means "there are no characters", while a
missing key means a broken file. This keeps parsing from turning into a
chain of existence checks.

A reader **should** be tolerant of missing required sections: read the
document on as if the section were empty and report it, rather than
reject the file (§ 14.3).

---

## 6. `meta` — document information

| Field | Type | What |
|---|---|---|
| `title` | string | title |
| `language` | string | dubbing language, a language tag (`ru`, `de`, `pt-BR`) |
| `sourceLanguage` | string | language of the original |
| `fps` | object | frame rate: `{ "num": 24000, "den": 1001 }`; **optional** (§ 6.1) |
| `duration` | integer | duration of the material, ticks |
| `created` | string | when the document was created, ISO 8601 in UTC |
| `revision` | integer | edit counter, grows monotonically (§ 6.2) |
| `scriptId` | string | script identifier, 32 hexadecimal digits or empty (§ 6.3) |
| `translator` | string | who translated |
| `adapter` | string | who adapted |
| `license` | string | terms of use of the document (§ 6.4) |
| `source` | string | the material and its terms (§ 6.4) |
| `programStartTimecode` | string | timecode of the first frame (§ 6.5) |

String fields may be empty. The LockPost writer always writes them,
empty ones as an empty string; a reader **must** treat a missing string
field and an empty string as the same thing.

### 6.1. `fps`

The rate is a **rational number**, numerator and denominator
separately: 24 and 23.976 differ by 0.1 %, are indistinguishable when
rounded, and the difference adds up to a whole frame every forty
seconds.

**The field is optional.** Its absence means "no rate is set": a
translation can be done in time, without video. This is **not** a
default: a reader **must not** assume a rate that is not there. Without
a rate, whatever lives in frames does not work: timecodes with frames,
the grid, checks measured in frames.

### 6.2. `revision`

The document's edit counter. A writer **should** increase it every time
it saves a changed document. It lets the recipient of a copy see that
the copy is out of date.

### 6.3. `scriptId`

The identifier of the **script** — the same in every copy of one script,
however many times a copy travels between studio, translator and
adapter. It lets a program recognise that an incoming file is its own
script edited elsewhere, and that it may be **merged**, not only
replaced.

- The identifier is assigned once, when the script is born — when it
  gets its first content. After that it is **not changed**: if anyone
  could change it, at the first divergence nobody would know which one
  is right.
- **An empty value is valid** and means the document is a **root**,
  linked to nothing. A published document is one (§ 16).
- 32 digits leave a margin so that identifiers do not collide between
  studios and over the years.

### 6.4. Authorship and terms

`translator`, `adapter`, `license`, `source` are free text, optional.

- **`license`** — the terms on which **the document itself** — the
  translation and the adaptation, not the material — may be used. It
  **should** be an SPDX identifier (`CC-BY-4.0`, `CC-BY-SA-4.0`,
  `CC0-1.0`…), not the licence text: programs understand identifiers.
  For closed works — `All rights reserved`.
- **`source`** — the material and its terms: "Example Film © Example
  Pictures, CC BY 4.0". A translation is derived from the material,
  and whoever takes the document needs to know both sets of terms.

### 6.5. `programStartTimecode`

The timecode of the first frame of the material: `"10:00:00:00"`; empty
or missing means `00:00:00:00`. A `;` separator before the frames
denotes drop-frame counting.

**It is only a label on top of the time axis.** The document's zero is
always the first frame; the timecode of a moment is this start plus the
position. The field is needed to show and export time as timecode and
to accept other people's timecodes correctly:

- **exports for people** (tables, cue sheets) **should** add it to the
  time;
- **subtitles** (SRT, WebVTT, ASS) **should** be exported from the first
  frame, without it: a player counts from the start of the file;
- **accepting external timecodes** subtracts it.

A timecode with frames makes sense only with a known rate: without
`fps` the field is kept but not applied.

**Compatibility.** Files from early versions may contain
`originTimecode` instead of `programStartTimecode`. A reader **should**
take it as `programStartTimecode` if the latter is missing. A writer
writes only `programStartTimecode`.

---

## 7. `characters` — characters

A dictionary: the key is an identifier (§ 12), the value an object.

```json
"characters": {
  "8f14e45fceea": { "name": "John", "color": "#E49DD8", "notes": "" }
}
```

| Field | Type | What |
|---|---|---|
| `name` | string | name; may change, the identifier may not |
| `color` | string | colour for the user interface, `#RRGGBB` |
| `notes` | string | a note about the character; optional |

**One colour, not a "background and text" pair.** A contrasting text
colour is computed from the background brightness; storing it
separately would allow unreadable combinations.

**There is no actor here.** Who voices whom is production casting, not
script text.

**There is no order.** Track order belongs to the workspace. If a
reader needs an order (an export, a list), it **should** sort by name
and, on equal names, by identifier: the result must come out the same
on every read.

A character without cues is valid.

---

## 8. `parts` — parts

An array ordered by ascending `at`. An example at 24 fps:

```json
"parts": [
  { "at": 0 },
  { "at": 341040000000, "name": "12" },
  { "at": 345744000000, "name": "13" },
  { "at": 540960000000 }
]
```

| Field | Type | What |
|---|---|---|
| `at` | integer | start of the part, ticks; **required** |
| `name` | string | name of the part; optional. A string, not a number: "12A", "R2", "prologue" occur |
| `placed` | object | the original grid (§ 9.8); optional |

**A part lasts until the start of the next one**, the last one until
the end of the material. The end is not stored: with a single start a
cue belongs to exactly one part by construction, and there can be no
gaps or overlaps.

**Rules:**

- `at` values **strictly increase**;
- **the first point is zero.** An empty array equals one unnamed part
  from zero;
- **an unnamed part is an unmarked area**, a valid working state:
  material is not always marked up at once;
- two unnamed points in a row carry no information; a reader treats
  them as one area, a writer does not create them.

Parts have no identifiers, and a cue does not store a reference to a
part: membership is computed from time. Otherwise, after a boundary
moved, the document would contradict itself.

---

## 9. `cues` — cues

A dictionary: the key is the cue identifier (§ 12), the value an
object.

| Field | Type | Required | What |
|---|---|---|---|
| `start` | integer | yes | start, ticks, inclusive |
| `end` | integer | yes | end, ticks, exclusive; greater than `start` |
| `characters` | array of strings | yes | character identifiers (§ 9.2); may be empty |
| `text` | object | yes | text layers (§ 9.3) |
| `stretch` | array | no | adaptation timing (§ 10) |
| `onScreen` | string | no | the character's position relative to the frame (§ 9.5); `on` by default |
| `forActor` | string | no | a note for the actor (§ 9.6) |
| `note` | string | no | an internal note (§ 9.6) |
| `sourceId` | object | no | identifiers in source formats (§ 9.7) |
| `derivedFrom` | array of strings | no | which cues it was made from (§ 15) |
| `placed` | object | no | the original grid (§ 9.8) |

### 9.1. Boundaries

With a known rate, `start` and `end` sit on frames (§ 3.2).

**Cues may overlap in time** — characters speak at once. This is valid.

### 9.2. Several characters

`characters` is a **list**, not a single value. Several characters mean
exactly one thing: **the same text at the same time in several
voices** — unison, a chorus. Text, adaptation and boundaries are shared.

Different text at the same time is **different** cues overlapping in
time.

**An empty list is valid:** the windows are marked first, the voices
assigned later.

**A reference to a character that does not exist** is a defect of the
document, but a reader **must not** lose either the cue or the
reference itself: it may have been left behind during editing, and what
it was is for a person to decide. A reader **should** report it.

### 9.3. Text: three layers

```json
"text": {
  "original":   "Captain Foster, please respond.",
  "translated": "Капитан Фостер, ответьте, пожалуйста.",
  "adapted":    "Капитан Фостер, ответьте."
}
```

- `original` — the text in the original language;
- `translated` — an accurate translation, not yet fitted to the lips;
- `adapted` — the adaptation: text fitted to the lip movements; the
  actor reads it.

Translation and adaptation are different crafts: the translator gives
the exact meaning, the adapter departs from it on purpose for the sake
of lip sync. A separate stage is needed to see what was departed from.

**All three layers are optional.** A cue with no text at all is a
meaningful state: the window is marked, the words are not there yet.

**Line breaks are in the text itself**, as `\n`. A reader **must**
treat `\r\n` as one line break. There are no separate fields for lines.

**A layer should have no more than two lines.** The format does not
enforce it: a file with three lines is read and written as is. But
display programs may show only two, and editors **should** warn about
extra lines (Appendix A).

**Remarks in square brackets** (`[laughs]`, `[breath]`) should not be
kept in the adaptation: they are not spoken text, their place is
`forActor`. In the original and the translation they stay as in the
source.

### 9.4. Which layer to show (recommendation)

- **For recording** (rhythmo band, streamers for the actor) — **only
  `adapted`**. The actor must not read the exact translation aloud
  instead of the adaptation. An empty `adapted` is an empty window,
  which is valid.
- **For viewing** (subtitles, review, tables) — `adapted`; without it,
  `translated`; without that, `original`. Substituted text **should**
  be marked (in italics, for example) so that it is clear it is not the
  adaptation yet.

### 9.5. `onScreen`

Where the character is relative to the frame. Four values, as in DAPT:

| Value | Meaning |
|---|---|
| `on` | in frame for the whole cue |
| `off` | out of frame for the whole cue |
| `onOff` | starts in frame, leaves |
| `offOn` | starts out of frame, enters |

No field means `on`. A reader **should** read an unknown value as `on`
and report it.

### 9.6. Two notes

- **`forActor`** — how to read it: "whispering", "(laughs)", "(OS)".
  Addressed to the actor; goes into the cue sheet.
- **`note`** — internal, for the team. It **must not** reach the actor.

Both are free strings; a writer may omit empty ones.

### 9.7. `sourceId` — foreign identifiers

A dictionary "format → identifier of this same cue in the source
format": `{ "ttal": "039e31bd-…", "srt": "17" }`.

A foreign identifier **does not become** the cue's own; it is kept next
to it. The cue's own identifier stays unchanged, and a later correction
from the same format can be matched by the foreign one. It is a
dictionary because a document may pass through several formats, and
the trace of each is worth keeping.

Keys are short lowercase format names (`ttal`, `dapt`, `srt`,
`table`). Values are strings.

### 9.8. `placed` — the original grid (optional)

```json
"placed": { "fps": { "num": 24, "den": 1 }, "start": 272920200000, "end": 273684600000 }
```

For a part: `{ "fps": …, "at": … }`.

It remembers **at which rate and where** a person placed the boundaries
before they were moved onto a new grid (§ 3.3, "keep time"). The next
move is computed from the original place, and returning to the original
rate puts the boundary exactly back: 24 → 30 → 24 does not accumulate
drift.

- The field is valid only while the current boundaries are **exactly
  the move** of the original ones onto the current grid. Editing a
  boundary by hand cancels it; a writer **must not** write an invalid
  `placed`.
- A reader that does not need the field **may** skip it: `start` and
  `end` are correct without it.

---

## 10. Adaptation timing: `stretch`

Adaptation timing fits the text to the lip movements: which piece of
the cue is spoken when. The rhythmo band is drawn from it.

```json
"stretch": [
  { "at": 8,  "offset": 220720500 },
  { "at": 17, "offset": 591413222 }
]
```

| Field | Type | What |
|---|---|---|
| `at` | integer | position in **characters** of the adapted text (`adapted`), from the start |
| `offset` | integer | time **from the start of the cue**, ticks |

**Characters** are Unicode code points; a line break is one character.

**The offset counts from the start of the cue**, not from the start of
the material: a cue can be moved, copied or sent on, and the timing
inside it stays correct. The only cost: when the **start** of a cue is
edited, the offsets must be shifted the other way, or the timing would
follow the boundary.

**Rules:**

- points **strictly increase** both in `at` and in `offset`;
- points lie **strictly inside**: `0 < at < text length` and
  `0 < offset < end − start`. The edges are the cue boundaries and are
  implied: character 0 at the start, the last character at the end;
- between neighbouring points the text is distributed **evenly**;
- **an empty array or a missing field** means even distribution over
  the whole cue;
- timing exists only with a non-empty `adapted`. Points with an empty
  `adapted` **should** be ignored by display and warned about by an
  editor: the text may have been erased and the points left behind.

**Why points and not syllables, and why not frames.** Modern adaptation
is a few anchor points placed by a program and corrected by a person;
the format requires neither syllable-level nor any other granularity. A
point is placed by the waveform, so it is not tied to frames: snapping
it to a frame would move it before the adapter's eyes.

---

## 11. `retired` — retired cues

When a cue is deleted, split or merged (§ 15), it retires and leaves an
entry:

```json
"retired": {
  "7c2a91e04f5b": { "ttal": "039e31bd-15fa-4a8c-9d21-1f2b3c4d5e6f" }
}
```

The key is the identifier of the retired cue, the value its `sourceId`
as it was; without a `sourceId`, an empty object `{}`.

Why:

- **the identifier is taken forever.** Recording-session data (takes)
  may refer to it, and it cannot be given to a new cue;
- **the link to the source format is not lost.** A client's correction
  speaks in the client's identifiers; `retired` shows that a cue with
  such a `sourceId` did not go missing but retired.

Entries are **never removed** or reused. A cue missing from `cues`
without an entry in `retired` **does not mean** it was deleted
(§ 14.4).

---

## 12. Identifiers

| Of what | Format |
|---|---|
| cue, character | **12** hexadecimal digits, lowercase |
| script (`scriptId`) | **32** hexadecimal digits, lowercase |

**Uniqueness spans the whole document:** a character identifier cannot
equal a cue identifier (DAPT works the same way).

**Identifiers are immutable.** A new identifier is a new entity. A
freed identifier **must not** be reused (§ 11).

A writer **should** choose **new identifiers** at random and check that
they are not in the document, `retired` included. Twelve digits give a
negligible chance of a collision even when documents from different
sources are merged.

A reader **may** accept identifiers of another form (another length,
other characters) but **must not** change them.

---

## 13. Computed values

These values are **not stored** in the file. They are computed by one
rule so that different programs show the same thing.

### 13.1. Cue order

Cues are ordered by three keys in turn:

1. `start`, ascending;
2. on equal starts, `end`, ascending;
3. on equal ends, the identifier, lexicographically.

The third key is required: chorus and overlapping cues share both start
and end, and without it two programs would give the same document
different numbers.

### 13.2. Cue number

- The number is the ordinal **within the part**, from one, **three
  digits with leading zeros**: `007`. Leading zeros make the numbers
  sort correctly as strings (in file names, tables).
- A cue's part is the one whose span contains its `start`.
- **The label** is the part name and the number: `12-007`. The format
  does not fix the separator: that is a matter of display.
- **A cue in an unnamed part has no prefix**: the label equals the
  number, `007`.
- **Numbering runs through all unnamed parts of the document** —
  otherwise two unmarked areas would each produce their own `007`.
- Cues without text and without a character count like any other.

The number depends on the boundaries of cues and parts and **may
change** with editing. The client's number in `sourceId` gives people a
stable reference.

### 13.3. Cue fingerprint

The fingerprint is SHA-256 of the UTF-8 string

```
<start>:<end>:<adapted>
```

in lowercase hexadecimal; `start` and `end` are ticks as decimal
numbers, `adapted` the adapted text as is.

The fingerprint answers the question **"is the recorded cue still
good"**: recording data stores it at the time of recording, and a
mismatch means that the adapted text or the boundaries were changed
after it was performed. That is why only the adaptation and the
boundaries go into it; the original, the translation, characters,
`stretch` and notes do not: they do not spoil a recorded voice.

---

## 14. Versions and rules for reading and writing

### 14.1. Version

`lpds` is an integer, currently **2**. A reader **must reject** a
document with any other version — higher or lower — rather than parse
it partially. A file without `lpds` is rejected too.

This is the **only** case in which a reader refuses a document.
Everything else is a warning (§ 14.3).

Version **1** of this format stored time in frames; such numbers cannot
be told apart from ticks, so versions 1 and 2 are incompatible.

**While this specification is a draft,** the format may still change
without a new version number; every change is listed in
`CHANGELOG.md`. Once the format is frozen (at the LockPost 1.0 release),
an incompatible change will mean a new version number.

### 14.2. Unknown fields are kept

A reader that later writes the document back **must keep unknown
fields** — the value as is, of any kind — at these levels:

- the root;
- `meta`;
- a character;
- a cue;
- a cue's `text`.

Otherwise the first program that does not know someone else's extension
would erase it on saving. An unknown field cannot override a known one:
on writing, the known one wins.

Inside adaptation points, parts and `sourceId`, unknown fields are
**not required** to be kept.

**Extensions.** A program **should** name its own fields with a prefix
of its name (`"acme:take": …`), so as not to collide with future fields
of the format.

**Removed fields.** On a cue — `kind`, `revision`, `approvedAt`,
`marks`; in `text` — `pivot`; on a character — `actor`. These are fields
of format drafts, not extensions. A reader **should** drop them and
report it; a writer does not write them.

### 14.3. Parsing does not fail on garbage

A file may be edited by hand. A reader **should**:

- skip a cue with unreadable or empty boundaries (`end ≤ start`) and go
  on reading the document;
- skip a cue whose identifier is taken by a character;
- report every skip to the caller.

### 14.4. Absent is not deleted

A cue that is neither in `cues` nor in `retired` **is not deleted**: the
file may have been cut by hand or assembled incompletely. A program
that merges two versions of a document **must not** treat such a cue as
deleted. The format always records deletions in `retired` (§ 11).

### 14.5. Writing

- **Key order should be kept stable**, and strings in one form. The file
  often lives in version control, and edits should be visible line by
  line.
- Time numbers are **integers**, without a fractional part and without
  an exponent.
- Encoding: UTF-8 without a BOM.

---

## 15. Splitting and merging cues

These rules keep recording data (takes) and the link to the source
format intact when cues are cut and joined.

**New cues get new identifiers.** Split — two new cues, the original
retires. Merged — one new cue, all originals retire. Keeping the
identifier of one of the halves is not allowed: "almost the same" is
not the same, and recording data refers to the old identifier.

**`derivedFrom`** of a new cue lists the originals: on a split, both
halves list the original; on a merge, all originals in time order. Cues
created otherwise have an empty or missing list. One step is stored,
not the whole chain.

**The originals go to `retired`** with their `sourceId`.

**`sourceId` does not pass to the new cues:** two cues cannot claim one
source, or a correction would not know which one to update.

**Adaptation timing on a split** is divided between the halves: points
of the second half are recalculated from its start and its text; a
point exactly at the cut is dropped.

**Recordings do not move.** Takes recorded for the original cue stay
attached to the retired identifier. A recording program **should** show
them as orphaned and not delete them without asking.

How exactly to cut the text and where to put the boundaries is up to
the editor. The format requires only what is listed above.

---

## 16. Publishing

**Publishing** is a document for everyone: "here is a finished script,
take it". It is not a link in a chain of edits and **is not merged with
anything**: whoever takes it starts their own history.

A published `.lpds` **should** be prepared like this:

- `scriptId` — **empty**: the document is a root;
- `retired` empty, `derivedFrom` empty: the edit history is not needed
  outside;
- `sourceId` removed: these are often the client's internal numbers;
- `note` (internal) — empty;
- unknown fields and extensions are not written;
- `created` — the moment of publishing;
- **the original** (`original`) — at the publisher's discretion: the
  translation and the adaptation are the translator's work, while the
  film's dialogue belongs to the rights holder of the material. For
  films under an open licence the original may stay; for others it
  should be removed;
- **`license` and `source` should be filled in.**

Cue and character identifiers **are kept**: this way the author sees a
line-by-line difference between their publications. A program **must
not** recognise "the same script" by matching identifiers — only by
`scriptId` (§ 6.3).

---

## Appendix A. Recommended checks (informative)

The format forbids nothing. But an editor **should warn** about
breaking industry requirements so that they do not surface at
delivery. Below are reference values from the Netflix timed text style
guide; these are requirements for subtitles, and for dubbing they
should be taken as adjustable thresholds.

| Check | Reference |
|---|---|
| lines in a layer | no more than 2 |
| line length | up to 42 characters for Latin script, up to 39 for Cyrillic, up to 16 for Chinese, Japanese, Korean |
| reading speed | up to 17 characters per second (up to 20 for English), up to 13 for children |
| cue duration | at least 5/6 s, at most 7 s |
| gap between cues of the **same** character | at least 2 frames |
| remark `[…]` in the adaptation | warn |
| adaptation points with an empty adaptation | warn |
| reference to a character that does not exist | warn |

**How to count characters** — so that checks in different programs
agree:

- visible characters are counted: Unicode code points, not bytes, but
  without combining marks (an accent, the second half of a letter
  written as two code points) and without zero-width characters;
- spaces and punctuation count;
- a line break does not count; a space before it does, if present.

The gap is checked only between cues of one character: overlapping
cues of different characters are valid (§ 9.1).

---

## Appendix B. The `.lpdp` exchange package (informative)

LockPost sends a script out for editing (to a translator, an adapter,
another studio) as a **package** — a ZIP archive with the `.lpdp`
extension and the MIME type `application/x-lockpost-package`. Only its
layout is described here, so that other programs can take the script
out of it. The rules for merging a returned package are LockPost's
internal matter and may change.

The archive root holds three required files and one optional, with no
directories:

| File | What |
|---|---|
| `script.lpds` | the script — ordinary LPDS per this specification |
| `unplaced.json` | lines without a place on the timeline (below) |
| `manifest.json` | the handoff inventory (below) |
| `dict.txt` | optional: the project dictionary for spell checking — UTF-8, one word per line |

**Archive.** Entries are stored or deflated. Each file is at most 64 MB
uncompressed. Encrypted entries and packages missing any of the three
required files are rejected. No `dict.txt` means an empty dictionary.

**`unplaced.json`** — lines that are not in the script yet: they came
without time (from a Final Draft script, for example) or are waiting to
be matched to cues.

```json
{
  "lpUnplaced": 2,
  "lines": [
    {
      "id": "a41e07c3d9b2",
      "character": "8f14e45fceea",
      "text": { "original": "", "translated": "Я не знаю.", "adapted": "" },
      "forActor": "whispering",
      "note": "",
      "scene": "INT. LIGHTHOUSE — NIGHT",
      "source": "example_ep01_ru.fdx",
      "time": { "start": 80000000000, "end": 82940000000 },
      "sourceId": { "srt": "2" }
    }
  ]
}
```

`time` and `sourceId` are optional; `time` is a suggested time, in
ticks. `character` is a character identifier from `script.lpds`, or
empty.

**`manifest.json`** — the package version (`"lpdp": 1`), handoff
information (`handoff`: identifier, number, label, time, assignment)
and fingerprints of the state the copy diverged from (`base`). LockPost
needs the fingerprints for merging; a program that only needs the
script does not have to parse the inventory.

---

## Appendix C. Mapping to TTAL and DAPT (informative)

LPDS was designed with the Netflix TTAL format and its successor W3C
DAPT in mind.

| Concept | TTAL | DAPT | LPDS |
|---|---|---|---|
| cues | `events` list | events | `cues` dictionary by identifier |
| characters | table | `ttm:agent` | `characters` table |
| time | frames | seconds or frames | ticks (§ 3) |
| frame rate | enumeration (`FPS_5994`) | `ttp:frameRate` + multiplier | rational `num/den` |
| several speakers | — | yes, with the same text | yes, with the same text (§ 9.2) |
| on / off screen | — | four values | the same four (§ 9.5) |
| text layers | original, translation | original and translation (by role) | original, translation, adaptation (§ 9.3) |
| programme start | — | `documentStartOfProgramme` | `programStartTimecode` (§ 6.5) |
| splitting and merging | — | — | `derivedFrom`, `retired` (§ 15) |

**Essential differences from DAPT.** LPDS is an **editing** format, not
only an exchange one: it has adaptation timing, splitting and merging
of cues, merging of copies. It has no audio description and no mixing
instructions.

---

## Appendix D. Minimal document

No frame rate, one character, one cue:

```json
{
  "lpds": 2,
  "meta": {
    "title": "Example",
    "language": "ru",
    "sourceLanguage": "en",
    "duration": 7056000000,
    "created": "2026-11-25T10:00:00Z",
    "revision": 1,
    "scriptId": ""
  },
  "characters": {
    "1a2b3c4d5e6f": { "name": "Anna", "color": "#7FB3E0" }
  },
  "parts": [],
  "retired": {},
  "cues": {
    "0f1e2d3c4b5a": {
      "start": 705600000,
      "end": 2116800000,
      "characters": ["1a2b3c4d5e6f"],
      "text": { "original": "Hello.", "translated": "Привет.", "adapted": "Привет." }
    }
  }
}
```

The cue lasts from second 1 to second 3 (705,600,000 and 2,116,800,000
ticks). Its label is `001`: there is one part, and it is unnamed.

More examples are in `examples/`; the JSON Schema is in `schema/`.
