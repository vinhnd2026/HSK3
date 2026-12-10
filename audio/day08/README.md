# HSK3 Day-08 — Audio (ElevenLabs)

42 clips (all 42 to generate — no reuse copies), all ElevenLabs (model `eleven_v4`).

## Status (2026-12-10)

- Step 1 (inventory + generation prep) done: `gen-narration.txt` (34 lines),
  `gen-dialogue.json` (8 turns), `manifest.json` (42 clips), this README.
- Audio not yet generated. Balance on the "Alex" account before Day-08:
  **~4,263 credits** (displayed balance; it drifts a few credits between
  readings). Estimated cost below: **~410 credits**, balance after ≈ 3,853.

## Voices

- Narration (chars, words, sentences, grammar, scrambles, reading passage):
  **Evan Zhao** (male) — `audio/day08/*` except `dlg-*-hong.mp3`.
- Dialogue (Bài 8, 8 turns): 小明 = **Evan Zhao**, 小红 = **Yu-Ting** (female).
  On Day-01 the Yu-Ting clips were raised **+7.0 dB with a soft limiter**,
  on Day-02 **+6.7 dB** (measured gap 6.2 dB), on Day-04 **+6.7 dB**
  (measured gap 6.0 dB), on Day-05 **+7.0 dB** (measured gap 7.0 dB),
  on Day-06 **+7.2 dB** (measured gap 7.2 dB), on Day-07 **+7.6 dB**
  (measured gap 7.6 dB) — measure and match the same way here, do not
  apply any of these numbers blindly.

## Files

| Prefix | Kind | Count | Source |
|---|---|---|---|
| `char-##-*.mp3` | single character | 10 (all new) | narration recording |
| `word-##-*.mp3` | 2–3-char word | 4 (all new) | narration recording |
| `rev-##-*.mp3` | review answer (Bài 1) | 0 — none new | Day-07 clips, referenced only |
| `sent-##-*.mp3` | example sentence | 5 | narration recording |
| `gram-##-*.mp3` | grammar example (趋向补语) | 10 | narration recording |
| `scr-##-*.mp3` | scramble target (Bài 6 only) | 4 | narration recording |
| `read-passage-*.mp3` | reading passage (Bài 7), ONE file | 1 | narration recording |
| `dlg-##-ming.mp3` / `dlg-##-hong.mp3` | dialogue line (Bài 8) | 8 (all new) | dialogue recording |

`manifest.json` is the frozen inventory: every clip's filename, Chinese text,
kind, and speaker. `Day-08.html` will embed the same text→file map as
`DAY08_AUDIO` (mirroring `DAY07_AUDIO` in Day-07.html).

## How the clips are made

1. `gen-narration.txt` — the 34 narration texts to generate, one per line, in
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
2. `gen-dialogue.json` — the 8 dialogue turns. Paste into ElevenLabs
   Dialogue mode (one speaker card per turn, ming = Evan Zhao,
   hong = Yu-Ting, no voice tags). No turn is a copy — all 8 are new.

## Reuse (copies — do not regenerate)

No reuse copies on Day-08: every clip text was checked against the
day01/day02/day03/day04/day05/day06/day07 manifests and none matches an
already-recorded file — not even a dialogue turn (Day-08's dialogue is all
new, unlike Day-04's turn 1 which copied Day-02's dlg-01-ming).

Day-08's Bài 1 review answers are Day-07's words and need NO new files:
the page map points them at the `audio/day07/` clips (same reuse rule as
Day-07's review pointing at Day-06, Day-06's at Day-05, Day-05's at Day-04,
Day-04's at Day-03):

| Answer | Page map points at |
|---|---|
| 刚 | `audio/day07/char-01-gang.mp3` |
| 介绍 | `audio/day07/word-01-jieshao.mp3` |
| 卡 | `audio/day07/char-04-ka.mp3` |
| 能 | `audio/day07/char-05-neng.mp3` |
| 容易 | `audio/day07/word-02-rongyi.mp3` |

## Notes / differences vs Day-07

- Day-08 has 5 new words (上网 · 手写 · 输入法 · 微信 · 下) → 10 distinct
  characters (上 网 手 写 输 入 法 微 信 下). The single-character word 下
  uses the char clip — no separate word file for it (the page map is
  text→file, so one file serves both), same rule as Day-07's 卡/能,
  Day-06's 得/发, Day-05's 新/站 and Day-04's 山.
- `sent` = the 5 example sentences from the word sections, as on
  Day-01/02/04/05/06/07. Two of them are also Bài 2 listening items
  (Câu 1 我每天上网学习。, Câu 2 这个输入法很好用。); the other 3 still
  have their own 🔊 buttons.
- Bài 4 is the grammar point 趋向补语 (V + directional complement:
  上来/上去/下来/下去/进去/出来/回来/回去/过来/过去/起来) with **10**
  examples (Day-07 had 8 of 会/能/可以/应该/得, Day-06 had 7 of 程度补语,
  Day-05 had 5, Day-04 had 5). gram-09 and gram-10
  (他喜欢上网，昨天上了两次网。 / 他上了网，你可以发短信。) ALSO appear
  in the word-1 section (上网) as the separable-verb (离合动词) examples
  — same text, ONE clip each, no second recording. 上网 is a separable
  verb: 了/过/numbers go BETWEEN 上 and 网 (上了两次网, not *上网了两次).
- **Bài 4 has NO scramble box** (`gram-scr-2` absent) — Day-06/07 had one;
  Day-04/05 had none. All 4 scr targets are Bài 6 (scr-01…04). Total
  scr = 4, not 5.
- The Bài 5 "Nghe cả đoạn" button concatenates the 5 sent sentences; like
  Day-01/02/04/05/06/07 it needs NO extra clip — the page splits it and
  plays the 5 sent files in sequence.
- The dialogue has **8 turns** (Day-06/07 had 8, Day-05 had 16, Day-02/04
  had 9), ming/hong alternating, **ending on 小红** (like Day-05/06/07;
  Day-02/04 ended on 小明). Turns 6 and 8 keep the colloquial particle
  **呀** verbatim: …发微信告诉你名字**呀** and …我们一起学习**呀**
  (like Day-07's 哇/呀 in turns 6/8 and Day-06's 啊/呀 in turns 4/6).
- The read passage (Bài 7) is **5 chunks** (CHUNK_DATA['read'], chunks 0–4,
  55 Chinese characters / 63 incl. punctuation — Day-07's was 8 chunks /
  140 characters). It is still recorded as ONE continuous file — do NOT
  record the 5 chunks separately. Its first chunk is
  我每天上网学习。, hence the file name
  `read-passage-wo-mei-tian-shang-wang-xue-xi.mp3`.
- **Bài 7 has ONE "Nghe đoạn này" section button** (not three like Day-05,
  not two like Day-06/07): `playChunked('read', 0.88, 0, 4)` — the single
  range covers ALL 5 chunks, i.e. the whole passage. At rebuild time, reuse
  Day-05/06/07's range-offset approach: Whisper word-timestamps on the
  finished read-passage file to build DAY08_READ_OFFSETS (one offset per
  chunk, 5 entries), plus a `day08PlayOne` endAt (ontimeupdate stop); here
  endAt is effectively EOF since the only range is (0,4). Record the
  measured offsets here once the file is verified.
- Filename note: the 10 chars share no toneless pinyin
  (shang/wang/shou/xie/shu/ru/fa/wei/xin/xia are all distinct), so no
  tone-number suffix is needed — unlike Day-01's `rev-01-tian1` /
  `rev-03-tian2` and Day-02's `char-02-bian` / `char-04-bian4`. (信 xìn
  shares toneless "xin" with Day-05's 新 and Day-06's 心, but filenames
  live in different day folders — no collision.)
- The voice-picker rows and "Nghe thử" preview button
  (`previewCommonVoice`, phrase 你好，很高兴认识你。) were REMOVED in
  Day-01's rebuild and need the same treatment here — no clip for that
  phrase.
- Flashcards (20 words from earlier lessons) have no audio on
  Day-01/02/04/05/06/07 either; no clips for them. The stroke quiz
  (`speak(ch)`) reuses the char clips — no extra files. The Bài phụ
  pinyin quiz has no audio.
- Minor: the file's own `<title>` / `<h1>` say "Day 8 (Bài 2)" — that is
  the file as written; the rebuild keeps everything else identical, do
  NOT "fix" the title.

## Credit estimate

Calibrated on Day-01's actuals (355 credits total), Day-02's (306),
Day-04's (~313), Day-05's (~670), Day-06's (~532) and Day-07's (~520):
narration cost exactly the count of non-whitespace characters; dialogue
cost ≈ the count of Chinese characters.

- Narration, 34 lines: char 10 + word 9 + sent 46 + gram 68 + scr 92
  + read 63 = **288 credits**.
- Dialogue, 8 new turns: 122 Chinese characters → **~122 credits**.
- **Total ≈ 410 credits.** Balance 4,263 − 410 ≈ **3,853 after Day-08**.
- If any single character needs a v3 retake (see below), add ~1
  credit per retaken line.

## Verification notes (for install time)

- Check every generated file with Whisper against its expected text before
  installing, as on Day-01/Day-02/Day-04/Day-05/Day-06/Day-07.
- Single characters need a TONE check (Whisper's toneless match cannot
  catch a wrong tone — that is how Day-01's 方 slipped through). Expected
  tones: 上 shàng 4 (falling), 网 wǎng 3 (dipping), 手 shǒu 3 (dipping),
  写 xiě 3 (dipping), 输 shū 1 (flat-high), 入 rù 4 (falling),
  法 fǎ 3 (dipping), 微 wēi 1 (flat-high), 信 xìn 4 (falling),
  下 xià 4 (falling). Compare F0 against the tone-1 control 边 (~132–137 Hz,
  flat), the tone-2 control 环 (rising 107→180 Hz), the tone-3 control 野
  (dip-rise 140→102→143 Hz) and the tone-4 control 市 (falling 203→103 Hz).
- Known v4 pitfall: isolated single characters can misread their tone on
  Eleven v4 — 方 → fàng, 东 → dòng, 商 → shàng, 野 → tone-4-like,
  新 → xìn, 充 → chuàng, 担 → dàn, 心 → xìn, 卡 → no dip-rise,
  能 → tone 3, 容 → tone 3 — all caught by F0 and fixed with an Eleven
  **v3** take (方/东/商/新/充/担 on the first or second v3 try; 卡 on the
  second v3 try, marginal) or by extraction (心 from sent-02, 能 from the
  read passage, 容 from word-02). **输 (tone 1) and 微 (tone 1) are the
  highest-risk chars here** — v4 has misread every tone-1 char tried so
  far except 发 (marginal pass) and 刚 (marginal pass). The four tone-3
  chars (网/手/写/法) are also risky: 卡 failed on v4 as a half-third with
  no dip-rise, and 野 took 9 attempts in total across v4, v3 and History
  Gen-2 takes. If any Day-08 char misreads on v4, retry it on v3 (2 fresh
  takes; if those fail, pull the Gen-2 takes from History before
  generating more). If isolated takes keep failing, try the extraction
  route (see "How the clips are made" above). Good extraction sources on
  Day-08: 上 in sent-01 / gram-09/10 (上了网) / read-passage chunk 1;
  网 in sent-01 / gram-09/10; 手 and 写 in sent-02 and dialogue turns
  3–5; 输/入/法 in sent-03 and dialogue turns 3–4; 微 and 信 in sent-04
  and dialogue turn 6; 下 in sent-05 and dialogue turns 6–8 (下课/下星期).
- Check the 3-char word 输入法 with Whisper + F0 the same way, not just
  the single characters (田野 was misread on v4/v3 as 便宜/天涯; 一定
  failed 9 isolated takes before extraction solved it).
- Measure Yu-Ting dialogue loudness and raise to match Evan Zhao (Day-01:
  +7.0 dB; Day-02: +6.7 dB after measuring a 6.2 dB gap; Day-04: +6.7 dB
  after measuring a 6.0 dB gap; Day-05: +7.0 dB after measuring a 7.0 dB
  gap; Day-06: +7.2 dB after measuring a 7.2 dB gap; Day-07: +7.6 dB
  after measuring a 7.6 dB gap) with a soft limiter — measure first, do
  not apply any of these numbers blindly.

## Reuse for later days

A word/sentence already recorded here can be referenced from another day's
page instead of re-recording: copy the file (or point at
`../day08/<file>`) and add the text→file entry to that day's map.
Keep the same naming scheme (`<kind>-##-<slug>.mp3`) and the same manifest
format so every day stays consistent.

## Verification status — narration batch 1 (2026-12-10, 08:48 +07)

17/19 passed and installed (md5-verified against the downloads); 2 failed
on tone, need v3 retakes (the established fix). Whisper base + small-model
recheck; F0 checked at 3 frame/threshold settings (20 ms/0.30, 25 ms/0.35,
35 ms/0.50) against controls 边 T1 flat ~133 Hz, 市 T4 falling 203→103 Hz,
野 T3 dip-rise 140→102→143 Hz, 发 T1 decline 150→130, 刚 T1 flat 157→142.

**Single characters** (Whisper tone guesses on isolated syllables are
unreliable — F0 is decisive):

| File | Expected | Heard | F0 shape | Verdict |
|---|---|---|---|---|
| char-01-shang 上 | shàng (4) | 上 | Falls 189→115 | ✅ PASS |
| char-02-wang 网 | wǎng (3) | 王 (tone guess) | Loud vowel falls 176→93 monotonic; "rise" only in 7–14% energy tail frames (t=0.29–0.40, F0 ~150–188 at rms 0.07–0.14) — no dip-rise in the vowel, same failure as Day-07 卡 | ❌ **FAIL — not installed** |
| char-03-shou 手 | shǒu (3) | 手 | Dip to ~103, rise to ~116 (35 ms core) / 129 (25 ms) in the tail at 30–51% energy, consistent across 3 settings | ✅ **PASS (marginal)** — comparable to accepted Day-07 卡 take 2 (rise 12 Hz) |
| char-04-xie 写 | xiě (3) | 寫 | Dip 133→98, then sustained rise 98→101→105→120 over 4 frames at 40–52% energy | ✅ **PASS (marginal)** — stronger than accepted Day-07 卡 take 2 |
| char-05-shu 输 | shū (1) | 输 | Flat 143–145 core, ends 151 | ✅ PASS |
| char-06-ru 入 | rù (4) | 入 | Clean fall 158→112 at 35 ms/0.50 core (onset rise 140→160 at low thresholds is a voicing-onset artifact) | ✅ PASS |
| char-07-fa 法 | fǎ (3) | 罚 (tone guess) | Monotonic fall 181→99 in the loud vowel, no rise at any setting — same failure as Day-07 卡 | ❌ **FAIL — not installed** |
| char-08-wei 微 | wēi (1) | 喂 (tone guess) | Flat ~140–145 core, gentle final lowering to 120 — like 发/刚 | ✅ **PASS (marginal)** |
| char-09-xin 信 | xìn (4) | 秀 (tone-4 homophone) | Falls 216→117 | ✅ PASS — F0 decisive |
| char-10-xia 下 | xià (4) | 下 | Falls 211→114 | ✅ PASS |

**Words and sentences** (all PASS): word-01 上网 exact; word-02 手写 —
base heard 熟悉, small heard 手写 exactly; word-03 输入法 exact
(base heard traditional 輸入法); word-04 微信 exact; sent-01…sent-05 —
sent-01/02 confirmed by small (base heard 熟写 in sent-02 and traditional
學習 in sent-01; the first base-only run also showed false "mismatches"
because my normalization map lacked 習→习 — transcripts themselves were
correct); sent-03/04/05 exact on base.

Installed (17): char-01, char-03, char-04, char-05, char-06, char-08,
char-09, char-10, word-01…04, sent-01…05. Re-verified char-04-xie and
char-05-shu from their installed paths — F0 identical to the downloads.

Missing (2 — need v3 retakes): `audio/day08/char-02-wang.mp3` (网 read as
half-third/low fall, no dip-rise), `audio/day08/char-07-fa.mp3` (法 read
as monotonic fall, no dip-rise). Extraction fallbacks if v3 also fails:
网 from sent-01 (我每天上网学习) or gram-09/10; 法 from sent-03
(这个输入法很好用) or dialogue turns 3–4.

Balance context: batch 1 used 65 credits; 4,198 remaining after it.
Day-08.html was not edited, nothing committed or pushed.

## Batch 2 verification (gram/scr/read-passage, 15/15 PASS, 2026-12-10)
Whisper base (faster-whisper, numpy-array input) + small-model recheck; traditional→simplified normalized. Records: d08b2-whisper.json (base), d08b2-whisper-small.json (rechecks).

| File | Expected | Base heard | Verdict |
|---|---|---|---|
| gram-01 他站起来。 | 他站起来 | 他站起來 (traditional) | ✅ PASS |
| gram-02 他回来学校。 | 他回来学校 | exact | ✅ PASS |
| gram-03 他进去学习。 | 他进去学习 | 他進去學習 (traditional) | ✅ PASS |
| gram-04 他出来工作。 | 他出来工作 | exact | ✅ PASS |
| gram-05 他下去工作。 | 他下去工作 | exact | ✅ PASS |
| gram-06 他过来。 | 他过来 | exact | ✅ PASS |
| gram-07 他回去。 | 他回去 | exact | ✅ PASS |
| gram-08 老师过来。 | 老师过来 | exact | ✅ PASS |
| gram-09 他喜欢上网，昨天上了两次网。 | — | exact (ASCII comma only) | ✅ PASS |
| gram-10 他上了网，你可以发短信。 | — | 他上了網,你可以發短信 (traditional) | ✅ PASS |
| scr-01 我每天上网学习，也用微信和朋友说，输入法很好用。 | — | exact (traditional chars) | ✅ PASS |
| scr-02 我喜欢手写，也喜欢上网，输入法很好用，我每天用微信。 | — | exact (traditional chars) | ✅ PASS |
| scr-03 他上了网，用微信和朋友说，没有手写东西。 | — | base: 沒有熟悉東西 (手写→熟悉) | ✅ PASS — small heard 沒有手寫東西 exactly; base's 熟悉 is the same Whisper confusion as word-02/sent-02 in batch 1 (手写 vs 熟悉/熟写). My first small-run match=False was a norm-map gap (東→东 missing), not an audio error. |
| scr-04 朋友回来了，他从学校回来，我们一起上网学习。 | — | exact (traditional chars) | ✅ PASS |
| read-passage (5 sentences, 63 chars) | whole paragraph | base: 熟写 for 手写 in sentence 2 | ✅ PASS — small exact, all 5 sentences in order, 手写 confirmed. Passage file 233,857 B, ~13 s. |

Installed (15, md5-verified against downloads): gram-01…gram-10, scr-01…scr-04, read-passage-wo-mei-tian-shang-wang-xue-xi.mp3. Note: batch 2 downloads split across two session folders — sess-2772158910 (gram-01…scr-03) and sess-4181199428 (scr-04, read-passage).

Overall Day-08 status: **32/42 clips present**. Missing (10): `char-02-wang`, `char-07-fa` (v3 retakes in progress in the browser) and `dlg-01…dlg-08` (dialogue in progress). Those are outside this task's scope and were not touched.

Balance context: batch 2 used 160 credits; **4,038 remaining** after it. Day-08.html was not edited, nothing committed or pushed.

## v3 char retakes + dialogue (2026-12-10) — 41/42 clips present, only 网 blocked

### 法 fǎ (tone 3) — v3 take 1 PASS (marginal), installed as char-07-fa.mp3
- v3 take 1: F0 core (35 ms, 3 frame sizes consistent) dips 115.4→109.6 Hz at 0.17 s, then rises monotonically 109.6→115.4 Hz inside the loud vowel (RMS ≥0.8 max) and to 123.3 Hz in the tail — a real U-shape, clearly different from the failed v4 take (monotonic fall 181→99, no rise). Dip is shallow (~6 Hz) vs accepted 手 (dip to ~103, rise to ~116) / 写 (dip 133→98, rise to 120) / Day-07 卡 take 2 (dip 14, rise 12.5), but the rise is sustained over 8 frames and consistent at 25/35/50 ms — accepted as marginal, same standard as 手/写/卡. Whisper small heard 发 (tone guess unreliable on isolated syllables). Re-verified from the installed path (F0 identical to download).
- v3 take 2 FAIL: monotonic fall 181→106, only a single low-energy tail frame blip to 113.9 — same failure as v4. Not installed.

### 网 wǎng (tone 3) — BLOCKED: all 4 isolated takes + all extraction sources fail
- v4 take 1: loud vowel falls 176→93, no dip-rise. v4 take 2: (batch 1 report) same pattern.
- v3 take 1: F0 (35 ms, 3 sizes) falls 135.8→102.0 monotonic, no rise in the loud core; 25 ms shows octave-error frames (338 Hz) mid-vowel. Harmonic-spacing check: dip to 105 Hz at [0.20-0.26], rise only to 116–119 Hz at RMS 0.04–0.09 (tail, ~11–25% of max) — far weaker than accepted marginals (写 rise at 40–52% energy). Whisper base + small heard 哇.
- v3 take 2: F0 falls 143.1→102.7 then flat ~103–104, no rise at any setting. Harmonic check confirms: fall to 103, flat, tiny tail rise to 109 at RMS 0.065. Whisper heard 王/往. FAIL.
- Extraction candidates (all Evan Zhao, all verified files) — every one realizes 网 as a half-third low fall (21), no dip-rise:
  - gram-10 网 [0.50-0.78] (before comma pause): F0 falls 113→102.5; tail frames are octave-error noise.
  - gram-09 网2 [2.52-2.74] (sentence-final): F0 falls 195→105 monotonic.
  - word-01 网 [0.28-0.54] (word-final): F0 falls 154→102.7.
  - gram-09 网1 [0.68-1.02]: F0 falls 181→109.8.
  - read-passage 网1 [0.70-0.84]: F0 falls 191→98.8 monotonic.
  - (sent-01 网 before 学： same half-third pattern as gram-09 网1.)
  - Conclusion: the model produces 网 as half-third in EVERY context (isolated v4/v3 + all in-context). No source has a clean full dip-rise to cut. Per the task rule, nothing wrong was installed — `audio/day08/char-02-wang.mp3` is still missing. Options for the parent: more fresh v3 takes (野 took 9 attempts), a History Gen-2 of a v3 take, or accept a half-third take (wang_t1 v3 or the gram-10 extraction) as the connected-speech form — but that would break the project's dip-rise standard for char clips, so it needs an explicit decision, not a silent install.

### Dialogue — 8/8 verified and installed
All turns confirmed by Whisper base and small (traditional→simplified normalized; base's traditional chars are map gaps). Voice check by median F0: ming 153–193 Hz (Evan Zhao, male), hong 262–309 Hz (Yu-Ting, female) — correct voice per turn.
- dlg-01-ming 你今天怎么学习汉语？ — base + small exact ✅
- dlg-02-hong 我上网学习。我用电脑看老师的课，很方便。 — small exact ✅ (base's "mismatch" only traditional chars)
- dlg-03-ming 你学习的时候，用手写还是输入法？ — base + small exact ✅
- dlg-04-hong 我用输入法，很快。可是学习新课的时候，我用手写。 — base + small exact ✅
- dlg-05-ming 我用手写太慢了。你用的输入法叫什么？我也想用。 — base + small exact ✅
- dlg-06-hong 好，我下课以后发微信告诉你名字呀。 — base + small exact, 呀 present ✅
- dlg-07-ming 太好了！下星期我们一起上网学习吧。 — base + small exact ✅
- dlg-08-hong 好！下星期见，我们一起学习呀。 — base + small exact, 呀 present ✅

### Dialogue loudness balance
- Before: ming mean **−15.5 dBFS**, hong mean **−22.9 dBFS**, gap 7.4 dB.
- Hong raised **+7.4 dB** with soft limiter (ffmpeg volume + alimiter limit=0.98), re-encoded 128k.
- After: hong mean **−16.2 dBFS**, peaks 0.93/0.94/0.95/0.96 — **no clipping, residual gap 0.7 dB**.
- Re-encoded hong files re-verified with Whisper base: all 4 texts intact (dlg-02 confirmed with small; one recheck "FAIL" was only my norm map lacking 網→网).

## Overall Day-08 status: 41/42 clips present
Missing (1): `audio/day08/char-02-wang.mp3` — see blocked note above. Day-08.html was not edited, nothing committed or pushed.

Balance context: v3 retakes + dialogue used 129 credits; **3,846 remaining** on the "Alex" account. (Note: the balance display settled from 4,038 after batch 2 to 3,975 before this job — display drift, not extra generation.)

## 网 (char-02) — STILL BLOCKED, 2026-12-10 09:17
Three more takes verified, all FAIL (total 7 isolated failures):
- Fresh v3 take 1: F0 falls 119→103, then a ~5 Hz rise (103→108) in the final frame only — not a dip-rise. Whisper heard 哇. (Same weak-tail pattern as earlier v3 take 1.)
- Fresh v3 take 2: MALFORMED file — two bursts (0.00–0.17 s and 0.78–0.91 s); first burst falls 121→112; second burst is trailing noise/partial syllable (spectrum peaks 105–125 Hz, the 162.5 Hz final-frame F0 is an autocorrelation artifact). Whisper heard nothing. Not usable as a clip regardless of tone.
- Gen-2 of earlier v3 take 1: monotonic fall 122→96, no rise at any of 3 frame sizes. Whisper heard 哇/王.
Every in-context 网 is also half-third low fall (21) — no correct form to extract (unlike 心, whose sent-02 form was correct). The model produces 网 as half-third in every context tried (isolated v4/v3 + 5 in-context tokens, 0 dip-rises).
Recommendation for the parent: try generating 网 first in a two-syllable word with a NON-tone-3 second syllable (e.g. 网上 wǎng shàng T3+T4, 网球 wǎng qiú T3+T2, 网站 wǎng zhàn T3+T4) — tone 3 keeps its full dip-rise before a non-T3 syllable in careful speech — then extract 网 from the front of that file (verify F0 + spectrum, reliable cut method: decode to wav, slice in numpy, 15 ms fades, encode libmp3lame). Fallback: more fresh v3 takes (野 took 9 attempts) or accept the best half-third take (earlier v3 take 1 or gram-10 extraction) — but that breaks the project's dip-rise standard for char clips and needs an explicit decision. Do NOT install a half-third take without that decision.
Day-08 status: 41/42 clips; only char-02-wang.mp3 missing. Balance: 3,830 credits.

## 网 word-initial test (网上/网球/网站) — FAIL, 2026-12-10 09:21
Idea: 网 at the start of a two-syllable word with a non-T3 second syllable might keep its full dip-rise. All three generated on v4 (Evan Zhao), Whisper small confirmed the words exact, F0 measured at 25/35/50 ms frames on the 网 syllable only (boundary by RMS dip between syllables). All three FAIL — the model renders 网 as half-third (21) word-initially too:
- 网上 (boundary ~0.26 s): 网 loud core (35 ms) falls 171→98 monotonic; "rise" 99→112 at 0.24–0.26 s is at rms 0.06 (~17% of max) — tail/transition into 上, not a dip-rise in the vowel. (上 itself correct tone 4: 186→104.) FAIL.
- 网球 (boundary ~0.30 s): 网 loud core falls 181→105, then a shallow 105→108 plateau (0.19–0.26 s, rms 0.10–0.14, ~30% of max) before falling again to 98 — a ~3 Hz wobble, not a sustained rise; accepted marginals rose 12–22 Hz at 30–52% energy (写 98→120, 手 dip→116/129, 卡 take 2 +12 Hz). (球 correct tone 2: 108→196, confirming the tracker.) FAIL.
- 网站 (boundary ~0.33 s): 网 loud core (35 ms) falls 162→99 monotonic; tail rise 96.5→110.7 at rms 0.05–0.07 (~15–20% of max) — same weak-tail pattern as earlier v3 take 1. (站 correct tone 4: 156→91.) FAIL.
Total for 网 now: **10 failures** — 7 isolated (v4 + v3) + 3 word-initial (v4), plus 5 in-context tokens all half-third. The hypothesis is disproved: in this model, 网 is half-third in every position tried (isolated, word-initial, word-final, sentence-final, before comma), exactly as standard connected-speech phonology predicts for T3 before a non-T3 syllable — the "careful reading keeps full dip-rise" hope did not materialize. Nothing installed; no cut was attempted (no dip-rise exists to cut).
Recommendation for the parent: (1) 2–4 more fresh v3 takes of isolated 网 — cheap (~1 credit per take in the last job) and 野 needed 9 attempts before succeeding, so stochastic success is still plausible; (2) if those fail, decide explicitly whether to accept the best half-third take (earlier v3 take 1, or the clean gram-10 extraction) — it breaks the project's dip-rise standard for char clips, so it needs an explicit decision, not a silent install. Do NOT rebuild Day-08 as 42/42 until 网 is resolved.
Day-08 status: 41/42 clips; only char-02-wang.mp3 missing. Balance: 3,824 credits (this test used 6).

## 网 — 4 more fresh v3 takes (2026-12-10 09:26) — STILL BLOCKED, take 4 is the closest yet

Method note: this round used a fresh autocorrelation F0 script (25/35/50 ms frames, 10 ms hop, per-frame RMS reported absolute; F0 times relative to the trimmed voiced region). Calibration against installed files with the same script: 野 T3 dip 133→102.6 then rise to 145.5 (strong); 法 (accepted marginal) dip 115→110 then rise to 126 at rms 0.09–0.28 (27–85% of max frame rms); 写 (accepted marginal) dip 133→98 then rise only to ~105 at rms ~0.13 under this script (the prior coordinator measured its rise to 120 at 40–52% energy — this script is more conservative on rises, so a large rise under this script means more, not less). Whisper tone guesses on isolated syllables are unreliable — F0 is decisive (accepted 法 was heard by Whisper as 发).

- **Take 1** (28 KB, 0.68 s): loud vowel falls 113.5→107.4 monotonic; one tail frame 115.9 @ rms 0.061 (~17% of max). Whisper base+small: '' (empty). ❌ FAIL.
- **Take 2** (29 KB, 0.76 s): loud vowel falls 121.2→111.1 monotonic; a +0.8 Hz blip at rms 0.044. Whisper: 'Bong'/'棒'. ❌ FAIL.
- **Take 3** (36 KB, 1.23 s): loud vowel falls 132→103 (with 347–355 Hz harmonic-confusion frames at the /w/ onset — same artifact as in 市/手 onsets, ignore); small rise +6.4 Hz (103.2→109.6) at rms 0.058–0.07 (16–20% energy), then falls back to 101.3 — not sustained. Structural defect: a second burst at ~1.13–1.15 s (144 Hz @ rms 0.21–0.30), a trailing fragment like the earlier malformed fresh v3 take 2. Whisper: 'Wow'/'哇'. ❌ FAIL.
- **Take 4** (34 KB, 1.07 s): loud vowel falls 158.4→101.9 (35 ms) / 140.4→101.3 (50 ms), then rises **119.4→128.0** (35 ms, rms 0.088→0.067) / **115.9→125.0→128.0→127.0** (50 ms, rms 0.095→0.045) — a **+24–27 Hz rise, consistent at 2 frame sizes, spanning 3–4 frames**. Spectrum cross-check (absolute times, voiced offset 0.216 s): dip region plateau ~104 Hz, rise-tail plateau **~124 Hz** — the rise is REAL voicing, confirmed by two independent methods. Contrast the rejected old v3 take 1: its F0 "rise" (105→116–119) is contradicted by spectrum — its tail plateau is ~104 Hz, lower than its core ~113 Hz, i.e. that rise was an autocorrelation artifact. Whisper: '哇'/'哇' (same tone-guess failure as accepted 法, heard as 发 — not decisive). ⚠️ **BORDERLINE, NOT installed.**
  - Why borderline, not a pass: the rise is brief (~30–40 ms, ~19% of the 0.26 s vowel) and quiet (rms 0.045–0.095 = **13–27% of max frame rms**), vs accepted marginals 法 (rise sustained ~80 ms at 27–85% energy), 写 (rise at 40–52%), 手/卡 (30–52%). It does not meet the stated marginal standard ("sustained rise at solid energy"). But it is the best 网 in **14 attempts** (11 isolated + 3 word-initial), the first with a spectrally-confirmed real rise, and its rise magnitude (+24–27 Hz) exceeds 法's accepted rise (+16 Hz F0). The rise sits in the /ŋ/ nasal coda, where tone-3 rises naturally occur late and quieter — phonetically plausible, not a glitch. No trailing burst; the file's extra length is trailing near-silence only.
  - Recommendation for the parent: **install take 4 as a marginal pass** (clearly better than any half-third candidate — the gram-10 cut has no rise at all — and the model's 网 is half-third in every other context tried). If the parent prefers to hold the standard strictly, the cheap untried options are: (a) 2 fresh v3 takes of "网。" (period = citation form before a pause, not tried yet), (b) 1 History Gen-2 of take 4, (c) a few more plain v3 takes (野 took 9; 网 is now at 11 isolated attempts). If those fail too, install take 4 rather than accepting a half-third. Do NOT install a half-third take (old v3 take 1 or gram-10 cut) without an explicit decision — it teaches the wrong contour for a char clip.
  - Total for 网 now: **14 failures** — 11 isolated (3 v4 + 8 v3) + 3 word-initial (v4), plus 5 in-context tokens all half-third. Day-08 status: 41/42 clips; only char-02-wang.mp3 missing. Balance: ~3,823 credits (this job used ~1 credit; display may settle a credit or two lower).

## 网 — RESOLVED (marginal pass), 2026-12-10 09:32 — Day-08 complete, 42/42

Final round: 3 new files checked (Whisper base + F0 autocorrelation 25/35/50 ms + narrow-window spectrum check, calibrated against installed 野 dip 133→102.6→145.5 and 法 marginal dip 115→110→126).

- **网。 take 1** (0.29 s, 21,534 B): TRUNCATED — silence until 0.20 s, only ~60 ms of voicing at the end; F0 flat ~163–171 Hz in that burst, no dip, no rise. Whisper heard nothing. ❌ FAIL.
- **网。 take 2** (0.21 s, 20,280 B): DIGITAL SILENCE — max amplitude 0.0001, overall RMS 0.0001. No audio at all. ❌ FAIL.
- **"Gen-2 of take 4"**: NOT a new take — md5-identical (d5473628…) to v3 take 4 itself (same 34,073 B, same 1.071 s, same envelope). The browser re-downloaded take 4 from History. No new variation was evaluated.

Per the parent's decision rule, **v3 take 4 installed as char-02-wang.mp3 (marginal pass)** — md5-verified against the download, F0 re-verified from the installed path (identical). Independent re-measurement this round reproduces the prior round's evidence:
- F0 (25 ms): falls 158.4→100.9 (0.40 s), then rises 110.8→119.2→127.1→128.1 over 0.41–0.44 s (+27 Hz, 3–4 frames); same at 35 ms (100.9→128.0). Whisper heard 哇 (same tone-guess failure as accepted 法, heard as 发 — not decisive; F0 is decisive).
- Spectrum (narrow windows, this round): dip [0.35–0.39 s] fundamental 105 Hz + 2nd harmonic 211 Hz; rise-late [0.43–0.45 s] fundamental **125 Hz** + 2nd harmonic 250 Hz — clean harmonic series at both ends, so the rise is real voicing, not an autocorrelation artifact. Dip 105 Hz → rise 125 Hz = +20 Hz by spectrum, consistent with the F0 tracker's +27 Hz.
- Caveat (state it plainly): the rise is brief (~30–40 ms, ~19% of the vowel) and quiet (rms 13–27% of max), smaller in duration/energy than the accepted marginals 法/写/手/卡 — but it sits in the /ŋ/ nasal coda, where a tone-3 rise naturally comes late and quieter, and its magnitude (+24–27 Hz) exceeds 法's accepted rise (+16 Hz). It is the best 网 in **17 attempts** (14 isolated + 3 word-initial) and the only one with a spectrally-confirmed real rise. No half-third take was installed (old v3 take 1 / gram-10 cut would teach the wrong contour for a char clip).
- Total for 网: 17 failed attempts before this install (11 isolated v4+v3, 3 word-initial v4, 2 网。 v3, 1 Gen-2 that was actually take 4 re-downloaded) + 5 in-context tokens all half-third.

Day-08 status: **42/42 clips present** (manifest confirmed, zero missing). Day-08.html not edited, nothing committed or pushed — page rebuild next.
Balance context: this job used 2 credits; **3,820 remaining** on the "Alex" account. Day-08 total spend: batch 1 65 + batch 2 160 + v3 retakes/dialogue 129 + 网 retries 1 + word-initial test 6 + 4 fresh v3 takes ~1 + 网。/Gen-2 2 ≈ 364 credits (balance 4,263 → 3,820, with display drift in between).
