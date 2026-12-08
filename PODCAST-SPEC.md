# Podcast spec (applies to every language, every level)

Source of truth: the English catalog (`natek-catalog`, `podcasts[]`), read directly. There is no
separate document. When this file and the catalog disagree, the catalog wins and this file is wrong.

## Format blocks

Episodes 01-10 are dialogues. Episodes 11-20 are solo.

## Cast and voices

- Two hosts per language: Sara (female) and Omar (male). Guest speakers are minor characters
  (receptionist, agent, doctor, friend...) and always get the voice of their own gender.
- Voice is chosen by the speaker, never by turn order.
- One single-speaker synthesis call per line. No two-speaker synthesis jobs anywhere.
- The host voice pair is fixed per language for the whole course (French: Sara = fr-FR-DeniseNeural,
  Omar = fr-FR-HenriNeural, rate -5%).
- Dialogue episodes: Sara and Omar talk to each other, plus guest characters as the scene needs.

## Solo episodes: one narrator, alternating across the block

- Each solo episode has exactly one narrator for the entire episode. Never two voices in one episode.
- The narrator alternates across the solo block, identically at every level:
  ep11 Sara, ep12 Sara, ep13 Omar, ep14 Sara, ep15 Omar, ep16 Sara, ep17 Omar, ep18 Sara,
  ep19 Omar, ep20 Sara.
- The alternation restarts at every level. ep11 is Sara in every language and every level; it does
  not carry over from the level before.
- The four Omar episodes (13, 15, 17, 19) are written in a masculine first person from the start
  ("je suis alle", "quand j'etais petit", "je me suis marie"), not adapted from a Sara script.
  The six Sara episodes are written in a feminine first person.
- Solo content is a first-person narration with the same teaching shape as the dialogues: parts with
  key sentences repeated by the narrator, a ten-sentence review with "a vous" pauses, homework,
  a tease for the next episode.

## Language of the material

- Audio is entirely in the target language.
- Transcript rows carry the target-language line in `en` and the Arabic translation in `ar`.
- Arabic is Egyptian colloquial, matching the rest of the course.

## Length

- A2 and later: 930-1100 s per episode. English A2 runs 1035-1227 s; the band keeps later levels
  from drifting short.
- Never pad to reach the band. Extend with real practice material: extra listening rounds, a second
  mini-scene, more review repetitions.
- A1 French stands as built (13:38-17:04, 14 of 20 under the English band); that was accepted.

## Files and catalog merge

- One JSON file per level, plain array, no wrapper, no comments, no Drive links.
- Exactly 23 keys per entry: id, kind, level, order, titleEn, titleAr, productionStatus,
  voiceRevision, producerReleaseHold, releaseStatus, holdReasons, durationSeconds, renditions,
  missing, sentences, quiz, quizAvailable, arVtt, mediaNeedsReverify, contentMissing, format,
  transcript, lineAudio.
- ids: `<lang>-<level>-epNN`, restarting per level.
- renditions: exactly three, 720p / 480p / 240p, no 1080p, raw.githubusercontent URLs on the level's
  own repo, `epNN/<quality>.mp4`, with real sha256, byte size and producerVerified true.
- durationSeconds from the 720p file (ffprobe).
- lineAudio: base ending in a slash, ext "mp3", count equal to transcript length, prefix equal to the
  full episode id, ver set.
- transcript: keys n, speaker, en, ar, start, end; n contiguous from 1; no overlap; every line ends
  inside durationSeconds.
- arVtt null, sentences [], quiz [], quizAvailable false, missing ["quizzes"], preview_ready,
  producerReleaseHold false, holdReasons [], productionStatus "ready".
- The level's repo stays public.

## Per-episode checks (both required, every episode)

1. verify: re-fetch every pushed file and compare sha256 and byte size.
2. prefix check: probe the first and last line clip using the exact URL the app composes
   (`base + prefix + "-line" + NNN + "." + ext`), and confirm the old short form (`epNN`) 404s.

## Repo hygiene

- Never put an account email address in a file or repo. Commit as
  `natek <natek@users.noreply.github.com>`.
- No long video renders: cards at 5 fps only.

## Captions and script mixing

- The Arabic caption under each French line is Arabic script only, with one exception: a French
  word being taught may be quoted in Latin inside guillemets («un professeur», «je vais»).
- Numbers in the Arabic caption are Arabic words (رقم تسعة، الحلقة الحداشر), never Latin numerals or
  Latin number words. Latin number words in an Arabic line render as empty boxes.
- The card renderer draws a caption that contains Latin with the Latin-capable bold font and a
  pure-Arabic caption with the Naskh font, so nothing ever falls back to boxes.
- The build prints a warning for any Arabic line that still contains Latin outside guillemets.
