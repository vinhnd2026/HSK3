# HSK3 Day-09 — Audio (ElevenLabs)

42 clips to generate + 6 reuse references (1 char + 5 review answers), all ElevenLabs (model `eleven_v4`).

## Status (2026-12-10)

- Step 1 (inventory + generation prep) done: `gen-narration.txt` (26 lines),
  `gen-dialogue.json` (16 turns), `manifest.json` (42 clips), this README.
- Audio not yet generated. Balance on the "Alex" account before Day-09:
  **~3,820 credits** (displayed balance; it drifts a few credits between
  readings). Estimated cost below: **~687 credits**, balance after ≈ 3,133.

## Voices

- Narration (chars, words, sentences, grammar, scrambles, reading passage):
  **Evan Zhao** (male) — `audio/day09/*` except `dlg-*-hong.mp3`.
- Dialogue (Bài 8, 16 turns): 小明 = **Evan Zhao**, 小红 = **Yu-Ting** (female).
  On Day-01 the Yu-Ting clips were raised **+7.0 dB with a soft limiter**,
  on Day-02 **+6.7 dB** (measured gap 6.2 dB), on Day-04 **+6.7 dB**
  (measured gap 6.0 dB), on Day-05 **+7.0 dB** (measured gap 7.0 dB),
  on Day-06 **+7.2 dB** (measured gap 7.2 dB), on Day-07 **+7.6 dB**
  (measured gap 7.6 dB), on Day-08 **+7.4 dB** (measured gap 7.4 dB) —
  measure and match the same way here, do not apply any of these numbers
  blindly.

## Files

| Prefix | Kind | Count | Source |
|---|---|---|---|
| `char-##-*.mp3` | single character | 8 new (+ 1 reuse, see below) | narration recording |
| `word-##-*.mp3` | 2-char word | 3 (all new) | narration recording |
| `rev-##-*.mp3` | review answer (Bài 1) | 0 — none new | Day-08 clips, referenced only |
| `sent-##-*.mp3` | example sentence | 5 | narration recording |
| `gram-##-*.mp3` | grammar example (一……就……) | 5 | narration recording |
| `scr-##-*.mp3` | scramble target (Bài 6 only) | 4 | narration recording |
| `read-passage-*.mp3` | reading passage (Bài 7), ONE file | 1 | narration recording |
| `dlg-##-ming.mp3` / `dlg-##-hong.mp3` | dialogue line (Bài 8) | 16 (all new) | dialogue recording |

`manifest.json` is the frozen inventory: every clip's filename, Chinese text,
kind, and speaker. `Day-09.html` will embed the same text→file map as
`DAY09_AUDIO` (mirroring `DAY08_AUDIO` in Day-08.html).

## How the clips are made

1. `gen-narration.txt` — the 26 narration texts to generate, one per line, in
   order. Generate EACH line as its OWN file in ElevenLabs Text-to-Speech
   (Evan Zhao, eleven_v4), one line at a time. Do NOT paste all lines in
   one generation and do NOT slice a long file: the sliced version left
   stray sounds and clipped single syllables on Day-03.
   Exception (Day-05 lesson, Anh's idea "làm cả đoạn rồi cắt ra"): extracting
   a word from an in-context v4 sentence file works when (a) there is a real
   silence gap or energy dip at the cut points, (b) F0 of the cut matches the
   in-context reference, (c) spectrum confirms no neighbouring syllable
   leaked in. Only use it if an isolated word keeps failing after v3 retakes
   + History Gen-2 takes. [pause] tags insert real silences on v3 (one of
   the two tags in the Day-05 test file produced no gap — check each gap).
   Reliable cut method (Day-07 lesson): decode the source to wav with
   ffmpeg, slice in numpy, apply 15 ms fades in numpy, encode to mp3 with
   libmp3lame — ffmpeg `-ss`/`-to` AFTER `-i` silently produced all-zero
   files.
2. `gen-dialogue.json` — the 16 dialogue turns. Paste into ElevenLabs
   Dialogue mode (one speaker card per turn, ming = Evan Zhao,
   hong = Yu-Ting, no voice tags). No turn is a copy — all 16 are new.

## Reuse (copies — do not regenerate)

Every Day-09 clip text was checked against the
day01/day02/day03/day04/day05/day06/day07/day08 manifests. Six texts
already exist as verified files — the page map points at them, no new
recording:

| Answer / char | Page map points at | Why it matches |
|---|---|---|
| 一 (char-03) | `audio/day05/char-05-yi.mp3` | Day-05's isolated 一, verified tone 1 (flat ~131–138 Hz, F0 decisive) — the citation form Day-09 needs. Same reuse rule as Day-04's dialogue turn 1 copying Day-02's dlg-01-ming. |
| 上网 (Bài 1 rev-1) | `audio/day08/word-01-shangwang.mp3` | Day-08 word |
| 手写 (Bài 1 rev-2) | `audio/day08/word-02-shouxie.mp3` | Day-08 word |
| 输入法 (Bài 1 rev-3) | `audio/day08/word-03-shurufa.mp3` | Day-08 word |
| 微信 (Bài 1 rev-4) | `audio/day08/word-04-weixin.mp3` | Day-08 word |
| 下 (Bài 1 rev-5) | `audio/day08/char-10-xia.mp3` | Day-08 char |

Day-09's Bài 1 review answers are Day-08's words and need NO new files:
the page map points them at the `audio/day08/` clips (same reuse rule as
Day-08's review pointing at Day-07, Day-07's at Day-06, Day-06's at Day-05,
Day-05's at Day-04, Day-04's at Day-03).

## Notes / differences vs Day-08

- Day-09 has 5 new words (需要 · 一……就…… · 应该 · 种 · 注册) → 9 distinct
  characters (需 要 一 就 应 该 种 注 册). The single-character word 种
  uses the char clip — no separate word file for it (the page map is
  text→file, so one file serves both), same rule as Day-08's 下, Day-07's
  卡/能, Day-06's 得/发, Day-05's 新/站 and Day-04's 山. The pattern
  一……就…… has NO clip at all: it is not a contiguous word and the page
  has no speak button for it — do NOT invent one at rebuild; the chk-2
  answer is the pattern text with no audio.
- 一 is a REUSE, not a new char clip (see table above) — Day-09 is the
  first day whose new-char set reuses an earlier day's char file. Note 一
  appears with tone sandhi inside sentences (yí before 去/来/上, yì before
  回) — correct in-context pronunciation; only the isolated char clip
  must be the citation tone yī (tone 1), which the reused Day-05 file
  already is.
- `sent` = the 5 example sentences from the word sections, as on
  Day-01/02/04/05/06/07/08. Two of them are also Bài 2 listening items
  (Câu 1 我需要一个新手机。, Câu 2 你应该多休息。); the other 3 still
  have their own 🔊 buttons.
- Bài 4 is the grammar point 一……就…… (vừa… thì đã…; hễ… là…) with **5**
  examples (Day-08 had 10 of 趋向补语, Day-07 had 8 of 会/能/可以/应该/得,
  Day-06 had 7 of 程度补语, Day-05 had 5, Day-04 had 5). All 5 examples
  contain 一 with sandhi (yí/yì) — check the TEXT with Whisper, not the
  isolated tone of 一.
- **Bài 4 has NO scramble box** (`gram-scr-2` absent) — Day-06/07 had one;
  Day-04/05/08/09 have none. All 4 scr targets are Bài 6 (scr-01…04).
  Total scr = 4, not 5.
- scr-02 and scr-03 BOTH start 这种手机很好 — their filenames are
  disambiguated by the second clause
  (`scr-02-...-ta-yi-hui-jia` vs `scr-03-...-ni-ying-gai-mai`), not by a
  -1/-2 suffix. sent-01 and scr-01 share the slug
  `wo-xu-yao-yi-ge-xin-shou-ji` (different kind prefixes, like Day-08's
  sent-01/scr-01 sharing `wo-mei-tian-shang-wang-xue-xi`).
- The Bài 5 "Nghe cả đoạn" button concatenates the 5 sent sentences; like
  Day-01/02/04/05/06/07/08 it needs NO extra clip — the page splits it and
  plays the 5 sent files in sequence.
- The dialogue has **16 turns** (Day-05 also had 16; Day-06/07/08 had 8,
  Day-02/04 had 9), ming/hong alternating, **ending on 小红** (like
  Day-05/06/07/08; Day-02/04 ended on 小明). Turns 4 and 12 keep the
  colloquial particles **呀** / **啊** verbatim: …充值很容易**呀** and
  …你上网也很方便**啊** (like Day-08's 呀 in turns 6/8 and Day-07's 哇/呀
  in turns 6/8).
- The read passage (Bài 7) is **10 chunks** (CHUNK_DATA['read'], chunks 0–9,
  178 Chinese characters / 205 incl. punctuation — the longest passage so
  far; Day-07's was 8 chunks / 140 characters, Day-08's 5 chunks / 63).
  It is still recorded as ONE continuous file — do NOT record the 10 chunks
  separately. Its first chunk is 我今天得去商店，因为我的手机没有钱，我很担心。,
  hence the file name `read-passage-wo-jin-tian-dei-qu-shang-dian.mp3`.
- **Bài 7 has THREE "Nghe đoạn này" section buttons** (like Day-05, not
  one like Day-08, not two like Day-06/07): `playChunked('read', 0.88, 0, 3)`,
  `playChunked('read', 0.88, 4, 7)`, `playChunked('read', 0.88, 8, 9)`.
  At rebuild time, reuse Day-05/06/07/08's range-offset approach: Whisper
  word-timestamps on the finished read-passage file to build
  DAY09_READ_OFFSETS (one offset per chunk, 10 entries), plus a
  `day09PlayOne` endAt (ontimeupdate stop) per range.
- Filename note: the 9 chars share no toneless pinyin
  (xu/yao/yi/jiu/ying/gai/zhong/zhu/ce are all distinct), so no tone-number
  suffix is needed — unlike Day-01's `rev-01-tian1` / `rev-03-tian2` and
  Day-02's `char-02-bian` / `char-04-bian4`. (一 yī shares toneless "yi"
  with Day-05's char-05-yi — that IS the same file being reused, not a
  collision.)
- The voice-picker rows and "Nghe thử" preview button
  (`previewCommonVoice`, phrase 你好，很高兴认识你。) were REMOVED in
  Day-01's rebuild and need the same treatment here — no clip for that
  phrase.
- Flashcards (20 words from earlier lessons) have no audio on
  Day-01/02/04/05/06/07/08 either; no clips for them. The stroke quiz
  (`speak(ch)`) reuses the char clips — no extra files. The Bài phụ
  pinyin quiz has no audio.
- Minor: the file's own `<title>` / `<h1>` say "Day 9 (Bài 2)" — that is
  the file as written; the rebuild keeps everything else identical, do
  NOT "fix" the title.

## Credit estimate

Calibrated on Day-01's actuals (355 credits total), Day-02's (306),
Day-04's (~313), Day-05's (~670), Day-06's (~532), Day-07's (~520) and
Day-08's (~364): narration cost exactly the count of non-whitespace
characters; dialogue cost ≈ the count of Chinese characters.

- Narration, 26 lines: char 8 + word 6 + sent 41 + gram 45 + scr 95
  + read 205 = **400 credits**.
- Dialogue, 16 new turns: 287 Chinese characters → **~287 credits**.
- **Total ≈ 687 credits.** Balance 3,820 − 687 ≈ **3,133 after Day-09**.
- If any single character needs a v3 retake (see below), add ~1
  credit per retaken line.
- Runway note: at ~400–700 credits per lesson, 3,133 credits after Day-09
  cover roughly 5 more lessons (Day-10…Day-14). Per Anh's decision
  (2026-12-09 21:15), when credit runs out, WAIT until next month or until
  he creates a new account — do NOT top up / buy Creator.

## Verification notes (for install time)

- Check every generated file with Whisper against its expected text before
  installing, as on Day-01/Day-02/Day-04/Day-05/Day-06/Day-07/Day-08.
- Single characters need a TONE check (Whisper's toneless match cannot
  catch a wrong tone — that is how Day-01's 方 slipped through). Expected
  tones: 需 xū 1 (flat-high), 要 yào 4 (falling), 就 jiù 4 (falling),
  应 yīng 1 (flat-high), 该 gāi 1 (flat-high), 种 zhǒng 3 (dipping),
  注 zhù 4 (falling), 册 cè 4 (falling). (一 yī 1 is a reuse — already
  verified on Day-05, flat ~131–138 Hz.) Compare F0 against the tone-1
  control 边 (~132–137 Hz, flat), the tone-2 control 环 (rising 107→180 Hz),
  the tone-3 control 野 (dip-rise 140→102→143 Hz) and the tone-4 control 市
  (falling 203→103 Hz).
- Known v4 pitfall: isolated single characters can misread their tone on
  Eleven v4 — 方 → fàng, 东 → dòng, 商 → shàng, 野 → tone-4-like,
  新 → xìn, 充 → chuàng, 担 → dàn, 心 → xìn, 卡 → no dip-rise,
  能 → tone 3, 容 → tone 3, 网 → half-third (17 attempts, installed as a
  marginal pass on Day-08) — all caught by F0 and fixed with an Eleven
  **v3** take (方/东/商/新/充/担 on the first or second v3 try; 卡 on the
  second v3 try, marginal; 法 on the first v3 try, marginal) or by
  extraction (心 from sent-02, 能 from the read passage, 容 from word-02).
  **种 (tone 3) is the highest-risk char here** — the only tone-3 char on
  Day-09, and v4 has failed every tone-3 isolated char's dip-rise at least
  once (卡, 网). If it fails on v4, retry on v3 (2 fresh takes; if those
  fail, pull the Gen-2 takes from History before generating more). If
  isolated takes keep failing, try the extraction route (see "How the clips
  are made" above). Extraction sources for 种 on Day-09: sent-04
  (这种茶很好喝), scr-02/03 (这种手机很好), dialogue turns 8/9/10
  (这种卡…), read-passage chunks 4/5 (介绍一种输入法 / 这种输入法很容易).
  WARNING from the Day-08 网 lesson: every in-context 网 was ALSO
  half-third, so an in-context 种 may be half-third too — check F0 + spectrum
  before installing any cut, and do NOT install a half-third take without
  an explicit decision.
- The three tone-1 chars (需/应/该) are the next-highest risk: v4 misread
  tone-1 chars before (新 → xìn, 充 → chuàng, 担 → dàn, 心 → xìn), though
  Day-08's 输/微 passed on v4. v3 fixed most tone-1 failures. Tone-4
  chars (要/就/注/册) have been reliable so far — falls are easy for the
  model.
- Check the 2-char words with Whisper + F0 the same way, not just the
  single characters (田野 was misread on v4/v3 as 便宜/天涯; 一定
  failed 9 isolated takes before extraction solved it).
- Measure Yu-Ting dialogue loudness and raise to match Evan Zhao (Day-01:
  +7.0 dB; Day-02: +6.7 dB after measuring a 6.2 dB gap; Day-04: +6.7 dB
  after measuring a 6.0 dB gap; Day-05: +7.0 dB after measuring a 7.0 dB
  gap; Day-06: +7.2 dB after measuring a 7.2 dB gap; Day-07: +7.6 dB
  after measuring a 7.6 dB gap; Day-08: +7.4 dB after measuring a 7.4 dB
  gap) with a soft limiter — measure first, do not apply any of these
  numbers blindly.

## Reuse for later days

A word/sentence already recorded here can be referenced from another day's
page instead of re-recording: copy the file (or point at
`../day09/<file>`) and add the text→file entry to that day's map.
Keep the same naming scheme (`<kind>-##-<slug>.mp3`) and the same manifest
format so every day stays consistent.

## Verification — narration batch 1 (2026-12-10 09:51, 16 files)

Whisper base + small recheck; single chars also F0-checked (autocorrelation,
25/35/50 ms frames) against controls 边 T1 flat ~132–137, 市 T4 fall
203→103, 野 T3 dip-rise 140→102→143, 法 T3 marginal (dip 115→110, rise
to 126), 网 T3 marginal (dip ~101, rise +24–27 Hz, spectrum-confirmed).
Whisper records: `d09b1-whisper.json` (base), `d09b1-whisper-small.json`.

**PASSED and installed (13/16), md5-verified against downloads:**

| File | Expected | Heard (base / small) | F0 |
|---|---|---|---|
| char-01-xu 需 | xū (1) | 认识 / 虚 (xū, homophone) | Flat 132–137 core — tone 1 ✓ |
| char-02-yao 要 | yào (4) | 要 / — | Falls 151→103 ✓ |
| char-04-jiu 就 | jiù (4) | 就 / — | Falls 147→104 ✓ |
| char-08-zhu 注 | zhù (4) | 出了 / 祝 (zhù, homophone) | Falls 189→105 ✓ |
| char-09-ce 册 | cè (4) | 這 / 测 (cè, homophone) | Falls 211→114 ✓ |
| word-01-xuyao 需要 | — | 需要 exact | — |
| word-02-yinggai 应该 | — | 應該 → 应该 exact | — |
| word-03-zhuce 注册 | — | 注册 exact | — |
| sent-01 | 我需要一个新手机。 | exact | — |
| sent-02 | 他一回家就睡觉了。 | exact | — |
| sent-03 | 你应该多休息。 | base: 你应该**不**休息; small: exact | Base's 不 was a Whisper error — small confirms 多 ✓ |
| sent-04 | 这种茶很好喝。 | exact | — |
| sent-05 | 请先注册一个账号。 | exact | — |

**FAILED on tone — NOT installed (3/16), need v3 retakes:**

- **char-05-ying 应 (yīng, tone 1):** isolated F0 flat ~154 for ~40 ms,
  then falls steadily 153→99 (55 Hz total; 18 Hz fall inside the loud
  vowel, rms ≥ 0.30). Reads as falling, tone-4-like. Base heard 硬 yìng
  (tone 4); small heard 音 yīn (tone 1) — Whisper split, F0 decisive.
  Decisive cross-check: 应 inside word-02 应该 is FLAT 133–137 for the
  whole syllable (same voice, same lesson) — so the isolated falling
  version is a misread, not the voice's tone-1 habit.
- **char-06-gai 该 (gāi, tone 1):** isolated F0 steady decline 138→103
  (35 Hz), no flat core — same shape as tone-4 要 (151→103). Both Whisper
  models heard 开/Kai (tone 1), but F0 is decisive and the cross-check
  settles it: 该 inside word-02 应该 is FLAT 125–129 for the whole
  syllable — the isolated fall is a misread.
- **char-07-zhong 种 (zhǒng, tone 3):** isolated F0 monotonic fall
  208→106 at all 3 frame sizes, no dip-rise — half-third, same failure
  as 网 (Day-08). Base heard 中 zhōng (tone 1); small heard 重 zhòng
  (tone 4). Extraction fallback from sent-04 is DEAD: 种 inside sent-04
  这种茶很好喝 also falls 211→110 monotonic, no dip-rise (same as 网:
  every in-context token half-third). Remaining fallbacks: scr-02/03,
  dialogue turns 8/9/10, read-passage chunks 4/5 — check F0 before
  cutting any of them; v3 retakes first (2 fresh takes, then History
  Gen-2).

**Day-09 status: 13/42 clips present** (batch 1 installed 13; char-05,
char-07 missing; char-03 一 is a reuse from Day-05, already present).
Batch 2 (gram/scr/read-passage) and dialogue (16 turns) still to come.
Batch 1 used 46 credits; balance 3,774 after it.

**Batch 2 verification (2026-12-10 10:05, Whisper base + small recheck): 10/10 PASS, installed, md5-verified.**
gram-01…gram-05 exact. scr-01, scr-03 exact. scr-02: base heard 它 (tā homophone), small heard 他 exactly. scr-04: base "mismatch" was only the norm map lacking 興→兴; small exact. read-passage: all 10 chunks in order; only 在 vs 再 (identical zài, Whisper homophone). Batch 2 used 345 credits; balance 3,420 after it.

**Day-09 status: 23/42 clips present** (batch 1: 13, batch 2: 10; char-03 一 reuses Day-05). Missing: char-05-ying, char-06-gai, char-07-zhong (v3 retakes in progress) + dlg-01…dlg-16 (dialogue in progress).

**Final verification (2026-12-10 10:30, Whisper base + small + F0, 25/35/50 ms): 42/42 present.**
- char-05-ying 应: v3 take 2 PASS (flat 128→138, no fall; v3 t1 also flat 120→130 but lower). v4 had read it falling 153→99.
- char-06-gai 该: v3 take 1 PASS (flat plateau 140–142 Hz ~200 ms after onset decay; v3 t2 steady decline 123→112, FAIL). v4 had read it falling 138→103.
- char-07-zhong 种: v3 t1/t2 both FAIL (monotonic fall, no dip-rise). CUT from scr-03 [0.205–0.355 s] PASS: F0 dips 182→166 then rises to 198 (+32 Hz, sustained, solid energy); spectrum dip 176 Hz → rise 191 Hz confirms real voicing. NOTE: source is a sandhi context (种 before 手 T3 → T2), but the isolated cut's contour is fall-then-rise = the tone-3 shape; the sandhi origin is inaudible in isolation. No half-third take installed. sent-04 种 was already confirmed half-third (211→110, dead fallback).
- Dialogue 16/16 PASS (base + small rechecks; base map gaps fixed: 剛/務/兒/擔/歡/輸/請/幫/網). dlg-12: base heard 駐車, small heard 注册 exact. dlg-14: base hears 熟寫 (known Whisper confusion, same as word-02/sent-02), small heard 手写 exact. dlg-15: both models hear 在 for 再 — perfect homophones (zài), generation input is ground truth, accepted as in read-passage. dlg-16: base heard 迷/聖往, small heard 你一上网 exact. Voice check: ming medF0 142–183 Hz, hong 255–304 Hz, correct per turn. Particles 呀 (turn 4) and 啊 (turn 12) confirmed.
- Loudness: ming mean −15.6 dBFS, hong mean −22.9 dBFS (gap 7.3 dB) → hong +7.3 dB with alimiter 0.98 → hong mean −16.1 dBFS, gap 0.4 dB, peaks 0.93–0.97, no clipping. Re-encoded hong re-verified (base + small): all 8 intact.
- This job used ~336 credits; ~3,084 remaining. Day-09 total ≈ 727 credits (46 + 345 + 336).
