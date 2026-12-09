# HSK3 Day-02 — Audio (ElevenLabs)

39 clips (33 to generate + 6 copies of already-recorded files), all ElevenLabs (model `eleven_v4`).

## Status (2026-12-09)

- Step 1 (inventory + generation prep) done: `gen-narration.txt` (24 lines),
  `gen-dialogue.json` (9 turns), `manifest.json` (39 clips), this README.
- NOT done yet: no audio generated, `Day-02.html` untouched, nothing committed.
- Generation cost estimate: **~355 credits** (narration ~245 + dialogue ~110;
  see "Credit estimate" below). Account "Alex" balance before Day-02: **6,831**;
  expected balance after: **~6,476**.

## Voices

- Narration (chars, words, sentences, grammar, scrambles, reading passage):
  **Evan Zhao** (male) — `audio/day02/*` except `dlg-*-hong.mp3`.
- Dialogue (Bài 8, 9 turns): 小明 = **Evan Zhao**, 小红 = **Yu-Ting** (female).
  On Day-01/Day-03 the Yu-Ting clips were raised **+7.0 dB with a soft limiter**
  to match Evan Zhao — measure and match the same way here.

## Files

| Prefix | Kind | Count | Source |
|---|---|---|---|
| `char-##-*.mp3` | single character | 10 (9 new + 1 copy) | narration recording |
| `word-##-*.mp3` | 2-char word | 5 (all copies) | copy of Day-03 rev clips |
| `rev-##-*.mp3` | review answer (Bài 1) | 0 — none new | Day-01 clips, referenced only |
| `sent-##-*.mp3` | example sentence | 5 | narration recording |
| `gram-##-*.mp3` | grammar example | 4 | narration recording |
| `scr-##-*.mp3` | scramble target | 5 (4 Bài 6 + 1 Bài 4) | narration recording |
| `read-passage-*.mp3` | reading passage (Bài 7), ONE file | 1 | narration recording |
| `dlg-##-ming.mp3` / `dlg-##-hong.mp3` | dialogue line (Bài 8) | 9 | dialogue recording |

`manifest.json` is the frozen inventory: every clip's filename, Chinese text,
kind, and speaker. Entries with a `"reuse"` field are COPIES of the named
already-recorded file — copy, do not regenerate. `Day-02.html` will embed the
same text→file map as `DAY02_AUDIO` (mirroring `DAY01_AUDIO` in Day-01.html).

## How the clips are made

1. `gen-narration.txt` — the 24 narration texts to generate, one per line, in
   order. Generate EACH line as its OWN file in ElevenLabs Text-to-Speech
   (Evan Zhao, eleven_v4), one line at a time. Do NOT paste all lines in
   one generation and do NOT slice a long file: the sliced version left
   stray sounds and clipped single syllables on Day-03.
2. Copy the 6 reuse files into `audio/day02/` under their day02 names
   (see "Reuse" below).
3. `gen-dialogue.json` — the 9 dialogue turns. Paste into ElevenLabs
   Dialogue mode (one speaker card per turn, ming = Evan Zhao,
   hong = Yu-Ting, no voice tags).

## Reuse (copies — do not regenerate)

| Day-02 file | Copy of | Why |
|---|---|---|
| `char-02-bian.mp3` (边) | `audio/day01/char-02-bian.mp3` | Same char, verified on Day-01 |
| `word-01-dongbian.mp3` (东边) | `audio/day03/rev-01-dongbian.mp3` | Same word, verified on Day-03 |
| `word-02-fangbian.mp3` (方便) | `audio/day03/rev-02-fangbian.mp3` | Same word, verified on Day-03 |
| `word-03-huanjing.mp3` (环境) | `audio/day03/rev-03-huanjing.mp3` | Same word, verified on Day-03 |
| `word-04-jiaotong.mp3` (交通) | `audio/day03/rev-04-jiaotong.mp3` | Same word, verified on Day-03 |
| `word-05-laojia.mp3` (老家) | `audio/day03/rev-05-laojia.mp3` | Same word, verified on Day-03 |

Day-02's Bài 1 review answers (北 北边 北方 边 城市) are Day-01's words and
need NO new files: the page map points them at the `audio/day01/` clips
(`char-01-bei`, `word-01-beibian`, `word-02-beifang`, `char-02-bian`,
`word-03-chengshi`) — same reuse rule as Day-01's README.

**方 is REUSED, not generated fresh.** The correct fāng (tone 1) take was
found on Eleven v3 (F0 flat ~150 Hz) while fixing Day-01's 方 and is
already installed as `audio/day02/char-03-fang.mp3` (same file as
Day-01's and Day-03's `char-03-fang.mp3`). Do NOT generate 方 again —
skip that line in `gen-narration.txt`. (Seven v4 takes of isolated 方
all came out fàng (tone 4); Day-03's old file was the same wrong tone
and has been replaced with this v3 take.)

## Notes / differences vs Day-01

- Day-02 has 5 new words (东边 · 方便 · 环境 · 交通 · 老家) → 10 distinct
  characters (东 边 方 便 环 境 交 通 老 家). The single-character words use
  the char clips — no separate word files for single chars (the page map is
  text→file, so one file serves both). The 5 two-character words are copies
  of Day-03's rev clips (see above), so Day-02 generates NO word files.
- `sent` = the 5 example sentences from the word sections, as on Day-01.
  Only 2 of them are Bài 2 listening items (Câu 1 学校在公园的东边。,
  Câu 2 这里的环境很好。); the other 3 still have their own 🔊 buttons.
- Bài 4 has 4 grammar examples (Day-01 had 5).
- Bài 6 has 4 scramble targets (same as Day-01) **plus** Bài 4 has its own
  scramble box (`gram-scr-2`, target 我今天很忙现在很累了。) — see below.
- The Bài 5 "Nghe cả đoạn" button concatenates the 5 sent sentences; like
  Day-01 it needs NO extra clip — the page splits it and plays the 5 sent
  files in sequence.
- The dialogue has **9 turns** (Day-01 had 8), ending on 小明.
  Turn 8 keeps the colloquial 哇 verbatim: 我们一起坐地铁去哇。
- Filename note: 边 (biān, tone 1) and 便 (biàn, tone 4) share toneless
  pinyin "bian", so their files are `char-02-bian.mp3` and
  `char-04-bian4.mp3` (same tone-number trick as Day-01's
  `rev-01-tian1` / `rev-03-tian2`).
- The read-passage file is named `read-passage-wo-de-laojia-dongbian.mp3`
  (not `...-wo-de-laojia.mp3`) because Day-03 already has a different
  passage under that name.
- The voice-picker rows and "Nghe thử" preview button
  (`previewCommonVoice`, phrase 你好，很高兴认识你。) were REMOVED in
  Day-01's rebuild and need the same treatment here — no clip for that
  phrase.
- Flashcards (20 words from earlier lessons) have no audio on Day-01
  either; no clips for them. Five flash words (添 添麻烦 甜 辛苦 做客)
  coincide with Day-01's rev clips and 北/北边/北方/边/城市 coincide with
  Day-01's char/word clips, but the flash cards never play audio.

## ⚠️ New section with no Day-01 equivalent — flagged, not guessed

- **Bài 4, second exercise (`gram-scr-2`)**: a scramble box whose target is
  我今天很忙现在很累了。 — Day-01's Bài 4 had no scramble box (its only
  scramble boxes were the 4 in Bài 6). `checkScramble` plays the target on
  success, so this sentence NEEDS a clip. It is recorded as
  `scr-05-wo-jintian-hen-mang-xianzai-hen-lei-le.mp3` (kind `scr`, since it
  is a scramble target, not a grammar example). Note the target is two
  clauses joined without punctuation — recorded verbatim as written.
- Everything else maps 1:1 onto Day-01/Day-03 sections (word sections,
  Bài 2 listening, Bài 3 matching, Bài 4 grammar examples, Bài 5 cloze,
  Bài 6 scrambles, Bài 7 reading, Bài 8 dialogue, Bài phụ pinyin quiz).
  The stroke-quiz completion (`speak(ch)`) reuses the char clips — no
  extra files.

## Credit estimate

Calibrated on Day-01's actuals (355 credits total): narration cost exactly
the count of non-whitespace characters (204 = 204); dialogue cost ≈ the
count of Chinese characters (150 CJK → 151 actual).

- Narration, 24 lines: char 9 + sent 43 + gram 28 + scr 104 + read 61
  = **245 credits**.
- Dialogue, 9 turns: 110 Chinese characters → **~110 credits**.
- **Total ≈ 355 credits.** Balance 6,831 − 355 ≈ **6,476 after Day-02**.
- Copies cost 0. If 方 or any single character needs a retake, add ~1
  credit per retaken line.

## Verification notes (for install time)

- Check every generated file with Whisper against its expected text before
  installing, as on Day-01/Day-03.
- Single characters need a TONE check (Whisper's toneless match cannot
  catch a wrong tone — that is how Day-01's 方 slipped through):
  verify 方 = fāng tone 1 (flat-high F0) and 便 = biàn tone 4 (falling F0).
- Measure Yu-Ting dialogue loudness and raise to match Evan Zhao (+7.0 dB
  with a soft limiter on Day-01/Day-03).

## Reuse for later days

A word/sentence already recorded here can be referenced from another day's
page instead of re-recording: copy the file (or point at
`../day02/<file>`) and add the text→file entry to that day's map.
Keep the same naming scheme (`<kind>-##-<slug>.mp3`) and the same manifest
format so every day stays consistent.
