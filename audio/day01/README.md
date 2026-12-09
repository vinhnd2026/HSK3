# HSK3 Day-01 — Audio (ElevenLabs)

36 clips, all recorded with ElevenLabs (model `eleven_v4`).

## Status (2026-12-09)

- 36 of 36 clips verified (Whisper base + small-model rechecks, pitch-contour
  checks for the tone-sensitive single syllables) and installed; `Day-01.html`
  is rebuilt with the file-based player (see `DAY01_AUDIO` in the page).
- `char-03-fang.mp3` — installed 2026-12-09 with an **Eleven v3** take:
  seven v4 takes of isolated 方 all came out fàng (tone 4, F0 falling
  ~155→98 Hz), including two with a trailing 。, and Day-03's own
  `char-03-fang.mp3` was the same wrong tone. The v3 take is fāng
  (tone 1): F0 flat ~150 Hz the whole syllable, matching the flat-high
  tone-1 control 边 (~134 Hz). Same file also installed as Day-03's
  `char-03-fang.mp3` (replacing its wrong take) and Day-02's
  `char-03-fang.mp3`. Lesson: isolated 方 misreads as fàng on v4 —
  use v3 (or verify F0) for it on later days.
- Yu-Ting dialogue clips were raised **+7.0 dB with a soft limiter**
  (`volume=7.0dB,alimiter=limit=0.95:level=false`) to match Evan Zhao:
  before −22.3 dB mean vs −15.2 dB; after −15.4 dB mean, peaks −0.1…−0.4 dB.
- Generation cost: 355 credits total (narration batch 1: 25, batch 2: 179,
  dialogue: 151), plus ~3 credits for the 方 retakes (v4 + v3 tests).
  Account "Alex" balance after Day-01 + 方 fix: **6,828 credits**.

## Voices

- Narration (chars, words, review answers, sentences, grammar, reading, scrambles):
  **Evan Zhao** (male) — `audio/day01/*` except `dlg-*-hong.mp3`.
- Dialogue (Bài 8, 8 turns): 小明 = **Evan Zhao**, 小红 = **Yu-Ting** (female).
  On Day-03 the Yu-Ting clips were raised +7 dB (soft limiter) so both
  speakers sound equally loud — measure and match the same way here.

## Files

| Prefix | Kind | Count | Source |
|---|---|---|---|
| `char-##-*.mp3` | single character | 5 | narration recording |
| `word-##-*.mp3` | 2-char word | 3 | narration recording |
| `rev-##-*.mp3` | review answer (Bài 1) | 5 | narration recording |
| `sent-##-*.mp3` | example sentence | 5 | narration recording |
| `gram-##-*.mp3` | grammar example | 5 | narration recording |
| `scr-##-*.mp3` | scramble target (Bài 6) | 4 | narration recording |
| `read-passage-*.mp3` | reading passage (Bài 7), ONE file | 1 | narration recording |
| `dlg-##-ming.mp3` / `dlg-##-hong.mp3` | dialogue line (Bài 8) | 8 | dialogue recording |

`manifest.json` is the frozen inventory: every clip's filename, Chinese text,
kind, and speaker. `Day-01.html` will embed the same text→file map as
`DAY01_AUDIO` (mirroring `DAY03_AUDIO` in Day-03.html).

## How the clips are made

1. `gen-narration.txt` — the 28 narration texts, one per line, in order.
   Generate EACH line as its OWN file in ElevenLabs Text-to-Speech
   (Evan Zhao, eleven_v4), one line at a time. Do NOT paste all lines in
   one generation and do NOT slice a long file: the sliced version left
   stray sounds and clipped single syllables on Day-03.
2. `gen-dialogue.json` — the 8 dialogue turns. Paste into ElevenLabs
   Dialogue mode (one speaker card per turn, ming = Evan Zhao,
   hong = Yu-Ting, no voice tags).

## Notes / differences vs Day-03

- Day-01 has 5 new words (北 · 北边 · 北方 · 边 · 城市) → 5 distinct
  characters (北 边 方 城 市) and 3 two-character words (北边 北方 城市).
  The single-character words 北 and 边 use the char clips — no separate
  word files for them (the page map is text→file, so one file serves both).
- `sent` = the 5 example sentences from the word sections, as on Day-03.
  Only 2 of them are Bài 2 listening items (Câu 1 这就是北。,
  Câu 2 北方在北边。); the other 3 still have their own 🔊 buttons.
- Bài 4 has 5 grammar examples (Day-03 had 4); Bài 6 has 4 scramble
  targets (Day-03 had 5).
- The Bài 5 "Nghe cả đoạn" button concatenates the 5 sent sentences; like
  Day-03 it needs NO extra clip — the page splits it and plays the 5 sent
  files in sequence.
- Filename note: 添 (tiān, tone 1) and 甜 (tián, tone 2) share toneless
  pinyin "tian", so their files are `rev-01-tian1.mp3` and
  `rev-03-tian2.mp3`.
- The voice-picker row and "Nghe thử" preview button
  (`previewCommonVoice`, phrase 你好，很高兴认识你。) were REMOVED in
  Day-03's rebuild and need the same treatment here — no clip for that
  phrase.
- Flashcards (20 words from earlier lessons) have no audio on Day-03
  either; no clips for them. Five flash words (添 添麻烦 甜 辛苦 做客)
  coincide with the rev answers and are covered by the rev clips.

## Reuse for later days

A word/sentence already recorded here can be referenced from another day's
page instead of re-recording: copy the file (or point at
`../day01/<file>`) and add the text→file entry to that day's map.
Keep the same naming scheme (`<kind>-##-<slug>.mp3`) and the same manifest
format so every day stays consistent.
