# HSK3 Day-04 — Audio (ElevenLabs)

37 clips (35 to generate + 2 copies of already-recorded files), all ElevenLabs (model `eleven_v4`).

## Status (2026-12-09)

- Step 1 (inventory + generation prep) done: `gen-narration.txt` (27 lines),
  `gen-dialogue.json` (9 turns), `manifest.json` (37 clips), this README.
- Audio done: 37/37 clips installed and verified (see "Verification status"
  below). `Day-04.html` rebuilt with the file-based player (same pattern
  as Day-02) — see `DAY04_AUDIO` in the page.
- Generation cost: batch 1: 47, batch 2: 143, retakes + dialogue: 122
  credits (plus ~1 for the fresh 野/田野 takes). Account "Alex" balance
  after Day-04: **~6,054 credits** (displayed balance; it drifts a few
  credits between readings).

## Voices

- Narration (chars, words, sentences, grammar, scrambles, reading passage):
  **Evan Zhao** (male) — `audio/day04/*` except `dlg-*-hong.mp3`.
- Dialogue (Bài 8, 9 turns): 小明 = **Evan Zhao**, 小红 = **Yu-Ting** (female).
  On Day-01 the Yu-Ting clips were raised **+7.0 dB with a soft limiter**,
  on Day-02 **+6.7 dB** (measured gap 6.2 dB) — measure and match the same
  way here, do not apply either number blindly.

## Files

| Prefix | Kind | Count | Source |
|---|---|---|---|
| `char-##-*.mp3` | single character | 9 (8 new + 1 copy) | narration recording |
| `word-##-*.mp3` | 2-char word | 4 (all new) | narration recording |
| `rev-##-*.mp3` | review answer (Bài 1) | 0 — none new | Day-03 clips, referenced only |
| `sent-##-*.mp3` | example sentence | 5 | narration recording |
| `gram-##-*.mp3` | grammar example (着) | 5 | narration recording |
| `scr-##-*.mp3` | scramble target (Bài 6) | 4 | narration recording |
| `read-passage-*.mp3` | reading passage (Bài 7), ONE file | 1 | narration recording |
| `dlg-##-ming.mp3` / `dlg-##-hong.mp3` | dialogue line (Bài 8) | 9 (8 new + 1 copy) | dialogue recording |

`manifest.json` is the frozen inventory: every clip's filename, Chinese text,
kind, and speaker. Entries with a `"reuse"` field are COPIES of the named
already-recorded file — copy, do not regenerate. `Day-04.html` will embed the
same text→file map as `DAY04_AUDIO` (mirroring `DAY01_AUDIO` in Day-01.html).

## How the clips are made

1. `gen-narration.txt` — the 27 narration texts to generate, one per line, in
   order. Generate EACH line as its OWN file in ElevenLabs Text-to-Speech
   (Evan Zhao, eleven_v4), one line at a time. Do NOT paste all lines in
   one generation and do NOT slice a long file: the sliced version left
   stray sounds and clipped single syllables on Day-03.
2. Copy the 2 reuse files into `audio/day04/` under their day04 names
   (see "Reuse" below).
3. `gen-dialogue.json` — the 9 dialogue turns. Paste into ElevenLabs
   Dialogue mode (one speaker card per turn, ming = Evan Zhao,
   hong = Yu-Ting, no voice tags). Turn 1 is a copy — do not regenerate it.

## Reuse (copies — do not regenerate)

| Day-04 file | Copy of | Why |
|---|---|---|
| `char-09-bian.mp3` (边) | `audio/day01/char-02-bian.mp3` | Same char, verified tone 1 on Day-01 |
| `dlg-01-ming.mp3` (你的老家在哪儿？) | `audio/day02/dlg-01-ming.mp3` | Same text + same speaker, verified on Day-02 |

Day-04's Bài 1 review answers are Day-03's words and need NO new files:
the page map points them at the `audio/day03/` clips (same reuse rule as
Day-02's review pointing at Day-01):

| Answer | Page map points at |
|---|---|
| 离 | `audio/day03/char-01-li.mp3` |
| 南 | `audio/day03/char-02-nan.mp3` |
| 南方 | `audio/day03/word-01-nanfang.mp3` |
| 农村 | `audio/day03/word-02-nongcun.mp3` |
| 热闹 | `audio/day03/word-03-renao.mp3` |

## Notes / differences vs Day-02

- Day-04 has 5 new words (山 · 商店 · 生活 · 田野 · 西边) → 9 distinct
  characters (山 商 店 生 活 田 野 西 边). The single-character word 山
  uses the char clip — no separate word file for it (the page map is
  text→file, so one file serves both). Unlike Day-02, whose 5 words were
  all copies of Day-03 rev clips, Day-04's 4 two-character words are all
  NEW recordings.
- `sent` = the 5 example sentences from the word sections, as on Day-01/02.
  Two of them are also Bài 2 listening items (Câu 1 这座山很高。,
  Câu 2 我喜欢这里的生活。); the other 3 still have their own 🔊 buttons.
- Bài 4 is the grammar point 着 (Day-02 was 了) with **5** examples
  (Day-02 had 4).
- Bài 6 has 4 scramble targets (same as Day-01). Unlike Day-02, Day-04
  has NO second scramble box in Bài 4 — the string `gram-scr` does not
  occur anywhere in Day-04.html, so there is no `scr-05`.
- The Bài 5 "Nghe cả đoạn" button concatenates the 5 sent sentences; like
  Day-01/02 it needs NO extra clip — the page splits it and plays the 5
  sent files in sequence.
- The dialogue has **9 turns** (same as Day-02), ending on 小明. Turn 1
  reuses Day-02's dlg-01-ming (same text). Turns 4 and 6 keep the
  colloquial particles verbatim: 风景非常好**哇** and …在老家的生活**呀**
  (like Day-02's 去哇 in turn 8).
- The read-passage file is named
  `read-passage-shangdian-zai-xuexiao-de-xibian.mp3` (Day-03 already has
  `read-passage-wo-de-laojia.mp3`, Day-02 `read-passage-wo-de-laojia-dongbian.mp3`).
  Its first chunk (商店在学校的西边。) has the same text as sent-05, but
  the passage is still recorded as ONE continuous file — do NOT reuse the
  sent clip for it.
- Filename note: the 9 chars share no toneless pinyin
  (shan/shang/dian/sheng/huo/tian/ye/xi/bian are all distinct), so no
  tone-number suffix is needed — unlike Day-01's `rev-01-tian1` /
  `rev-03-tian2` and Day-02's `char-02-bian` / `char-04-bian4`.
- The voice-picker rows and "Nghe thử" preview button
  (`previewCommonVoice`, phrase 你好，很高兴认识你。) were REMOVED in
  Day-01's rebuild and need the same treatment here — no clip for that
  phrase.
- Flashcards (20 words from earlier lessons) have no audio on Day-01/02
  either; no clips for them. The stroke quiz (`speak(ch)`) reuses the
  char clips — no extra files.

## Credit estimate

Calibrated on Day-01's actuals (355 credits total) and Day-02's (306):
narration cost exactly the count of non-whitespace characters; dialogue
cost ≈ the count of Chinese characters.

- Narration, 27 lines: char 8 + word 8 + sent 40 + gram 41 + scr 93
  + read 67 = **257 credits**.
- Dialogue, 8 new turns (turn 1 is a copy): 135 Chinese characters
  → **~135 credits**.
- **Total ≈ 392 credits.** Balance 6,461 − 392 ≈ **6,069 after Day-04**.
- Copies cost 0. If any single character needs a v3 retake (see below),
  add ~1 credit per retaken line.

## Verification notes (for install time)

- Check every generated file with Whisper against its expected text before
  installing, as on Day-01/Day-02.
- Single characters need a TONE check (Whisper's toneless match cannot
  catch a wrong tone — that is how Day-01's 方 slipped through). Expected
  tones: 山 shān 1 (flat-high), 商 shāng 1, 店 diàn 4 (falling),
  生 shēng 1, 活 huó 2 (rising), 田 tián 2 (rising), 野 yě 3 (dipping),
  西 xī 1 (flat-high). Compare F0 against the tone-1 control 边
  (~132–137 Hz, flat) and the tone-4 control 市 (falling 203→103 Hz).
- Known v4 pitfall: isolated single characters can misread their tone on
  Eleven v4 — 方 → fàng and 东 → dòng, both caught by F0 and both fixed
  with an Eleven **v3** take (flat F0, correct tone 1). If any Day-04
  char misreads on v4, retry it on v3 (the Day-02 东 fix used v3 take 2).
- Measure Yu-Ting dialogue loudness and raise to match Evan Zhao (Day-01:
  +7.0 dB; Day-02: +6.7 dB after measuring a 6.2 dB gap) with a soft
  limiter — measure first, do not apply either number blindly.

## Reuse for later days

A word/sentence already recorded here can be referenced from another day's
page instead of re-recording: copy the file (or point at
`../day04/<file>`) and add the text→file entry to that day's map.
Keep the same naming scheme (`<kind>-##-<slug>.mp3`) and the same manifest
format so every day stays consistent.

## Verification status (2026-12-09, final)

- **37/37 clips installed and verified; `Day-04.html` rebuilt with the
  file-based player (same pattern as Day-02) and live.**
- `char-02-shang.mp3`: v4 read shàng (tone 4); v3 take 2 installed —
  F0 flat 134–147 Hz (tone 1), re-verified from the installed path.
  v3 take 1 was shǎng (tone 3, shallow dip-rise) and was NOT used.
- `char-07-ye.mp3`: installed from a fresh v3 take — F0 dip-rise
  140→102→143 Hz (tone 3), re-verified from the installed path.
  (Earlier takes all failed: v4 fell 168→99 Hz; v3 take 1 had two
  syllables, take 2 was silent; both History Gen-2 takes failed too.)
- `word-03-tianye.mp3`: installed and F0-verified from the installed
  path — tián rises (143→148 Hz) then yě dips and rises (148→106→138 Hz).
  (Earlier takes all failed: v4 heard as 便宜; v3 takes heard as
  天涯/哎呀/剩下 with a steady fall and no tián rise.)
- Dialogue dlg-01…09 installed; Whisper base + small verified all texts
  (dlg-04's final particle heard as 啊 by both models vs written 哇 —
  same light-particle normalization as Day-02's dlg-08, accepted).
  dlg-01 is the reuse copy of Day-02's `dlg-01-ming.mp3`. Yu-Ting's
  hong clips raised **+6.7 dB** with soft limiter (gap was 6.0 dB:
  ming −10.0, hong −16.0 p95); after: ming −9.9, hong −10.1,
  residual gap 0.2 dB, peaks 0.84–0.96, no clipping.
- Rebuild notes: every `audio/day04/*.mp3` literal in the page exists in
  `manifest.json`; all 37 manifest files referenced; zero
  `speechSynthesis` in the page; read passage is Day-04's own
  `read-passage-shangdian-zai-xuexiao-de-xibian.mp3`; mute key
  `hsk3-day04-muted`; local Playwright 51/51 checks pass (desktop 1280,
  mobile 360/320); the only page error is the pre-existing sandbox
  `HanziWriter is not defined` (jsdelivr unreachable locally — the
  pristine original shows the same error).
