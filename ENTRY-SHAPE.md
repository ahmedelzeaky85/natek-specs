# Catalog entry shape (one JSON file per level)

One file per level, named `<lang>-<level>-podcasts.json` (example: `fr-a2-podcasts.json`).
Contents: a plain JSON array of episode objects. No wrapper object, no comments, no Drive links.

Every entry has exactly these 23 keys, in this order:

| key | type | value |
| --- | --- | --- |
| id | string | `<lang>-<level>-epNN`, e.g. `fr-a2-ep01`. Numbering restarts at ep01 on every level. |
| kind | string | `"podcast"` |
| level | string | `"A1"`, `"A2"`, `"B1"`, `"B2"`, `"C1"`, `"C2"` |
| order | number | 1-20, matches the NN in id |
| titleEn | string | English title, matching the English course's title for the same order |
| titleAr | string | Arabic title (Egyptian colloquial), not a literal translation of the English |
| productionStatus | string | `"ready"` when the episode is finished and pushed |
| voiceRevision | string | the voice set used, e.g. `"fr-denise-henri-1"`; bump when any line is re-voiced |
| producerReleaseHold | boolean | `false` unless the producer is holding the episode |
| releaseStatus | string | `"preview_ready"` |
| holdReasons | array | `[]` |
| durationSeconds | number | duration of the 720p file, read with ffprobe, 2 decimals |
| renditions | array | exactly three objects, 720p then 480p then 240p (see below) |
| missing | array | `["quizzes"]` until quizzes exist |
| sentences | array | `[]` |
| quiz | array | `[]` |
| quizAvailable | boolean | `false` |
| arVtt | null | `null` |
| mediaNeedsReverify | boolean | `false` |
| contentMissing | boolean | `false` |
| format | string | `"dialogue"` for ep01-10, `"solo"` for ep11-20 |
| transcript | array | one object per spoken line (see below) |
| lineAudio | object | per-line clip location (see below) |

## renditions

```json
{"quality": "720p", "url": "https://raw.githubusercontent.com/<owner>/<repo>/main/ep01/720.mp4",
 "bytes": 13743725, "sha256": "<real sha256 of the file>", "producerVerified": true}
```

- Exactly three qualities: 720p, 480p, 240p. No 1080p.
- `url` is a raw.githubusercontent URL on that level's own repo, path `epNN/<quality>.mp4`.
- `bytes` and `sha256` are the real values of the pushed file; `producerVerified` is `true` only
  after the pushed file was re-fetched and hash-checked.

## transcript

```json
{"n": 1, "speaker": "Sara", "en": "<target-language line>", "ar": "<Arabic translation>",
 "start": 0.0, "end": 4.32}
```

- `n` starts at 1 and is contiguous, no gaps.
- `speaker` is the speaker name used for that line's voice.
- `en` holds the target-language line (the course language), not English.
- `ar` holds the Arabic translation. Numbers in `ar` are Arabic words, not Latin numerals.
- `start` and `end` are seconds; no overlap between lines; every `end` is inside `durationSeconds`.

## lineAudio

```json
{"base": "https://raw.githubusercontent.com/<owner>/<repo>/main/ep01/lines/",
 "ext": "mp3", "count": 212, "prefix": "fr-a2-ep01", "ver": 1}
```

- `base` ends with a slash.
- `count` equals the length of `transcript`.
- `prefix` is the full episode id, so the app builds `<base><prefix>-lineNNN.mp3`. A short prefix
  like `ep01` produces a 404 and must never be used.
- `ver` increments when the clips are re-voiced.

## Per-episode checks before an entry goes into a level file

1. Every pushed file re-fetched and sha256 + byte size matched.
2. First and last clip probed using the exact URL the app composes, plus a probe confirming the old
   short-prefix form 404s.
