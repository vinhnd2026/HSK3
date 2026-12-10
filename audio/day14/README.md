# HSK3 Day-14 — Audio (ElevenLabs)

43 clips to generate + 5 reuse references (Bài 1 review answers), all ElevenLabs (model `eleven_v4`).

## Status (2026-12-10)

- Step 1 (inventory + generation prep) done: `gen-narration.txt` (28 lines),
  `gen-dialogue.json` (15 turns), `manifest.json` (43 clips), this README.
- Audio not yet generated. Balance on the "Alex" account before Day-14:
  **~990 credits** (displayed balance; it drifts a few credits between
  readings). Estimated cost below: **~730 credits**, balance after ≈ 260.
- Progress: batch 1 15/17, batch 2 11/11, dialogue 15/15 — **Day-14 now
  41/43**. Missing only char-04-yi, char-08-tian (v3 retakes in flight).
  Spent so far: 69 + 347 + 314 = 730 credits; balance expected to settle
  to ~260.

## Batch 1 verification (2026-12-10, 15/17 installed — Day-14 now 15/43)

Records: `d14b1-whisper.json`, `d14b1-whisper-small.json`. Batch cost 69
credits; balance expected to settle to ~921. Batch 2 + dialogue still to come.

| File | Verdict |
|---|---|
| char-01-xiu 休 T1 | ✅ PASS — flat 145.7→136.9→141.9 (sag ~9 Hz, inside 20 Hz bound); Whisper "show"/"秀" are isolated-syllable artifacts, F0 decides |
| char-02-xi 息 T1 | ✅ PASS (marginal) — onset 164.7 Hz frame is spurious (harmonic peaks show 146.5 dominant at onset; sustained harmonics 135.7/271/407); real contour ~146→132→143, shallow U ~13 Hz, net flat — flag for Anh's listen |
| char-03-yao 药 T4 | ✅ PASS — rise to ~170, fall to 102.6; small heard 要 (T4 homophone) |
| char-04-yi 医 T1 | ❌ FAIL — monotonic fall 177→103 Hz at solid energy, tone-4-like; v3 retake needed |
| char-05-yuan 院 T4 | ✅ PASS — plateau ~151, fall to 105; small heard 圆 (T2 homophone artifact) |
| char-06-zhi 制 T4 | ✅ PASS — fall ~202→116.5 (230.4 onset frame aside); small heard 致 (T4) |
| char-07-bai 白 T2 | ✅ PASS — dip ~104, rise to ~169, +65 Hz |
| char-08-tian 天 T1 | ❌ FAIL — steady gentle rise 155.8→172.4 Hz (+16.6 from dip, +13.7 from start) at solid energy, no leveling — tone-2-like, closer to failed 先 v4 (+21 Hz) than to 温 marginal (+13 Hz leveling); v3 retake needed |
| word-01-xiuxi 休息 | ✅ PASS — base + small exact |
| word-02-yiyuan 医院 | ✅ PASS — base + small exact |
| word-03-aazhi AA制 | ✅ PASS (flagged) — base "A.J", small "AZ": Whisper unreliable on isolated Latin letters (p 0.38/0.23). Acoustics: two vowel nuclei in 0.07–0.53 s (energy dip at ~0.30, total 0.46 s ≈ 2 syllables) + clear falling 制 122→107 Hz (T4) at 0.62–0.78 s; sent-04 confirms the model reads AA correctly in context (small heard "AA制" exactly). The two A's run together into one long vowel with a rise-fall arch (126→155→127), not two flat ēi's — flag for Anh's listen |
| word-04-baitian 白天 | ✅ PASS — base + small exact |
| sent-01…03, 05 | ✅ PASS — base + small exact |
| sent-04 …AA制… | ✅ PASS — small exact; base "AAG" + 负/付 homophone artifacts |

Missing: char-04-yi, char-08-tian (v3 retakes next) + batch 2 (gram/scr/read-passage) + 15 dialogue turns.

## Batch 2 verification (2026-12-10, 11/11 installed — Day-14 now 26/43)

Records: `d14b2-whisper.json`, `d14b2-whisper-small.json`. Batch cost 347
credits; balance expected to settle to ~574. Dialogue still to come.

| File | Verdict |
|---|---|
| gram-01, 02, 04, 05 | ✅ PASS — base exact |
| gram-03 他工作得完。 | ✅ PASS — small exact; base "他工作的玩" was homophone artifacts (的/得, 玩/完) |
| scr-01, 02, 03, 05 | ✅ PASS — base exact (homophones 涼/量, 再/在 folded) |
| scr-04 | ✅ PASS — small exact; base "FAIL" was only the missing 藥→药 map entry |
| read-passage (46.4 s) | ✅ PASS — small exact incl. 量 ×2 (base "两" near-homophone artifact); all 10 chunks present, in order. 先 in passage flat ~195–200 Hz (F0 201.9→195.1 over 12.52–12.61 s, ~7 Hz range) — clean tone 1, no flag |

Missing: char-04-yi, char-08-tian (v3 retakes next) + 15 dialogue turns.

## v3 retakes 医/天 (2026-12-10, 1/2 installed — Day-14 now 27/43 + dialogue pending)

Records: `d14retake-whisper.json` (base + small). Retakes cost 4 credits; balance expected to settle to ~256. Dialogue verification running separately.

| File | Verdict |
|---|---|
| char-08-tian 天 T1 | ✅ PASS (v3 take 1) — F0 flat 150.0→142.7 Hz (~7 Hz range); small heard 天 exactly. Take 2 also marginal (147.2→131, ~16 Hz decline inside the 20 Hz bound) but take 1 is flatter. Installed, md5-verified |
| char-04-yi 医 T1 | ❌ FAIL (both v3 takes) — take 1: steady rise 147.4→169.7 Hz (+22 Hz) at solid energy, tone-2-like (harmonics confirm 165 Hz dominant); take 2: effectively EMPTY (max RMS 0.127, no voiced frames, Whisper base '' / small hallucinated '字幕by索兰娅') — a blank generation. Nothing installed |

**医 next steps (recommendation):** in-context 医 tokens all rise — word-02-yiyuan 医 [0.00–0.22] rises 150.8→164.0 (+13 Hz) then levels ~162–164 (flattest available, same band as Day-12's 温 marginal, but NO energy dip at the 医|院 boundary — energy rises into 院, so a cut needs care); sent-03 医 rises +27 Hz (147→174); gram-05 医 rises +33 Hz (125→158). So: (1) download the free Gen-2 takes of the v3 generations from History first; (2) if those fail, extract from word-02-yiyuan as a marginal, flagged for Anh's listen.

## Dialogue verification (2026-12-10, 15/15 installed — Day-14 now 41/43)

Records: `d14dlg-whisper.json`, `d14dlg-whisper-small.json`, `d14dlg-reverify.json`.
Dialogue cost 314 credits; balance expected to settle to ~260. Dialogue starts
AND ends on 小明 (last day to do both: Day-11). No erhua anywhere this day.

| Turn | Verdict |
|---|---|
| dlg-01, 03, 05, 07, 09 (ming) | ✅ PASS — base exact, except dlg-03 needed F0 evidence (below) |
| dlg-11-ming | ✅ PASS — base exact |
| dlg-13-ming | ✅ PASS — small exact; **啊 present**: F2 ~1400–1470 Hz open /a/ over final 0.4 s |
| dlg-15-ming | ✅ PASS — base exact |
| dlg-02, 04, 12, 14 (hong) | ✅ PASS — base exact |
| dlg-06-hong | ✅ PASS — base/small "FAIL" was only the missing 會→会 TRAD map entry; heard text identical to expected once mapped |
| dlg-08-hong | ✅ PASS — small exact (base dropped 药, heard 要 — perfect homophone yào) |
| dlg-10-hong | ✅ PASS — small exact; **呀 present**: F2 glide 2530→~1200 Hz over final 0.4 s (/i/→/a/), cf. Day-12's 2420→1111 Hz |

dlg-03 note: base heard 娘/毒, small heard 两 for 量 — all near-homophone
confusions of 量 liáng. F0 in the 量 slot (3.81–3.89 s, after the preceding
我 T3 dip to ~104 Hz) rises cleanly 106→137 Hz (+31 Hz) at solid energy —
tone 2, so 量 is confirmed, not 两 (T3 dip).

Voice check (median F0): ming 144–176 Hz, hong 242–270 Hz, correct per turn.

Loudness: ming mean −16.79 dBFS, hong mean −22.73 dBFS (gap 5.94 dB) → hong
**+5.9 dB**, alimiter 0.98 → hong mean −17.13 dBFS, residual gap 0.34 dB,
peaks ≤0.957, no clipping. All 7 re-encoded hong files re-verified PASS
(dlg-06 needed small: base heard 良 for 量 — perfect homophone liáng;
small heard 量 exactly).

Missing: char-04-yi, char-08-tian (v3 retakes in flight).

## Gen-2 v3 takes 医 (2026-12-10, 1/1 installed — Day-14 now 43/43, audio complete)

Records: `d14yi-g2-whisper.json` (base + small). Gen-2 downloads used 0
credits; balance ~256 after settling. Day-14 total ≈ 734 credits
(69 + 347 + 314 + 4 + 0).

| File | Verdict |
|---|---|
| char-04-yi 医 T1 | ✅ PASS (**marginal**, Gen-2 of v3 take 2) — F0: onset 139.4 Hz, brief dip to 128.0, then a sustained flat plateau ~131–133 Hz for ~0.17 s at solid energy, tail fading to 123.9; net decline ~15 Hz, inside the 20 Hz marginal bound (cf. Day-13 先 136→126.3, Day-11 高 132→115). Harmonics confirm 131.3 Hz dominant (264.2/396.5). No sustained rise (not tone 2), no dip-rise (not tone 3), no large fall (not tone 4). Whisper base '绝对' / small 'D' are isolated-syllable artifacts; F0 decides. Installed, md5-verified. **Flag for Anh's listen** (like the other Day-14 marginals 息 and AA制). Gen-2 of v3 take 1: ❌ FAIL — steady rise 147.4→169.7 Hz (+22 Hz), tone-2-like, identical to its Gen-1 take. Nothing installed from it |

All 43 manifest clips present; no History takes remain for 医 (v4 + 2×v3
Gen-1 + 2×v3 Gen-2 all tried). Page rebuild is next.

## Voices

- Narration (chars, words, sentences, grammar, scrambles, reading passage):
  **Evan Zhao** (male) — `audio/day14/*` except `dlg-*-hong.mp3`.
- Dialogue (Bài 8, 15 turns): 小明 = **Evan Zhao**, 小红 = **Yu-Ting** (female).
  On Day-01 the Yu-Ting clips were raised **+7.0 dB with a soft limiter**,
  on Day-02 **+6.7 dB** (measured gap 6.2 dB), on Day-04 **+6.7 dB**
  (measured gap 6.0 dB), on Day-05 **+7.0 dB** (measured gap 7.0 dB),
  on Day-06 **+7.2 dB** (measured gap 7.2 dB), on Day-07 **+7.6 dB**
  (measured gap 7.6 dB), on Day-08 **+7.4 dB** (measured gap 7.4 dB),
  on Day-09 **+7.3 dB** (measured gap 7.3 dB), on Day-10 **+7.4 dB**
  (measured gap 7.4 dB), on Day-11 **+9.1 dB** (measured gap 9.1 dB),
  on Day-12 **+8.4 dB** (measured gap 8.4 dB), on Day-13 **+5.9 dB**
  (measured gap 5.9 dB) — measure and match the same way here, do not
  apply any of these numbers blindly.

## Files

| Prefix | Kind | Count | Source |
|---|---|---|---|
| `char-##-*.mp3` | single character | 8 (all new) | narration recording |
| `word-##-*.mp3` | 2–3-char word | 4 (all new) | narration recording |
| `rev-##-*.mp3` | review answer (Bài 1) | 0 — none new | Day-13 clips, referenced only |
| `sent-##-*.mp3` | example sentence | 5 (all new) | narration recording |
| `gram-##-*.mp3` | grammar example (可能补语 V + 得/不 + 完/到/见/懂) | 5 | narration recording |
| `scr-##-*.mp3` | scramble target (scr-01 = gram-scr-2 in Bài 4; scr-02..05 = Bài 6 scr-1..4) | 5 | narration recording |
| `read-passage-*.mp3` | reading passage (Bài 7), ONE file | 1 | narration recording |
| `dlg-##-ming.mp3` / `dlg-##-hong.mp3` | dialogue line (Bài 8) | 15 (all new) | dialogue recording |

`manifest.json` is the frozen inventory: every clip's filename, Chinese text,
kind, and speaker. `Day-14.html` will embed the same text→file map as
`DAY14_AUDIO` (mirroring `DAY13_AUDIO` in Day-13.html).

## How the clips are made

1. `gen-narration.txt` — the 28 narration texts to generate, one per line, in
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
2. `gen-dialogue.json` — the 15 dialogue turns. Paste into ElevenLabs
   Dialogue mode (one speaker card per turn, ming = Evan Zhao,
   hong = Yu-Ting, no voice tags). No turn is a copy — all 15 are new.

## Reuse (copies — do not regenerate)

Every Day-14 clip text was checked against the
day01/day02/day03/day04/day05/day06/day07/day08/day09/day10/day11/day12/day13
manifests. No new char or word already exists as a verified file — all 8
chars and all 4 words are NEW (Day-01's rev-01-tian1 / rev-03-tian2 are
添/甜, homophones of 天, not the same character). Five texts already exist
as verified files — the page map points at them, no new recording:

| Answer | Page map points at | Why it matches |
|---|---|---|
| 头 (Bài 1 rev-1) | `audio/day13/char-01-tou.mp3` | Day-13 char, verified tone 2 (F0 dip 113→105.6, rise to 155.1, +49.5 Hz) |
| 头疼 (Bài 1 rev-2) | `audio/day13/word-01-touteng.mp3` | Day-13 word |
| 胃口 (Bài 1 rev-3) | `audio/day13/word-02-weikou.mp3` | Day-13 word (flagged for Anh's listen on Day-13: both Whisper models heard it as "We call", though per-segment F0 is clean) |
| 洗手间 (Bài 1 rev-4) | `audio/day13/word-03-xishoujian.mp3` | Day-13 word |
| 先 (Bài 1 rev-5) | `audio/day13/char-08-xian.mp3` | Day-13 char (v3 retake, F0 136.0→126.3 Hz, ~10 Hz decline, inside the 20 Hz marginal bound) |

Day-14's Bài 1 review answers are Day-13's words and need NO new files:
the page map points them at the `audio/day13/` clips (same reuse rule as
Day-13's review pointing at Day-12, Day-12's at Day-11, Day-11's at Day-10,
Day-10's at Day-09, Day-09's at Day-08, Day-08's at Day-07, Day-07's at
Day-06, Day-06's at Day-05, Day-05's at Day-04, Day-04's at Day-03).

## Notes / differences vs Day-13

- Day-14 has 5 new words (休息 · 药 · 医院 · AA制 · 白天） → 8 distinct
  characters (休 息 药 医 院 制 白 天）. The single-character word 药
  uses the char clip — no separate word file for it (the page map is
  text→file, so one file serves both), same rule as Day-13's 头/先,
  Day-12's 量/疼, Day-11's 高, Day-10's 第/度, Day-09's 种, Day-08's 下,
  Day-07's 卡/能, Day-06's 得/发, Day-05's 新/站 and Day-04's 山.
- `sent` = the 5 example sentences from the word sections, as on
  Day-01/02/04/05/06/07/08/09/10/11/12/13. Two of them are also Bài 2
  listening items (Câu 1 累了就休息一下。, Câu 2 他生病了，去医院看病。);
  the other 3 still have their own 🔊 buttons.
- Bài 4 is the grammar point 可能补语 (V + 得/不 + 完/到/见/懂) with **5**
  examples (gram-01…05). It HAS a scramble box this day (Day-06/07/10/11
  had one too; Day-04/05/08/09/12/13 had none) — scr-01 is the gram-scr-2
  target (他今天去不到学校在家休息。), scr-02…05 are Bài 6's scr-1…4.
  Total scr = 5 (Day-13 had 4).
- The Bài 5 "Nghe cả đoạn" button concatenates the 5 sent sentences; like
  Day-01/02/04/05/06/07/08/09/10/11/12/13 it needs NO extra clip — the page
  splits it and plays the 5 sent files in sequence.
- **Splitter bug (Day-13 lesson):** the audio block's "Nghe cả đoạn"
  splitter in the Day-12 template used `/[^。]+。/g` — it splits only on 。.
  Day-13's Bài 5 concatenation contains the question 请问，洗手间在哪儿？,
  so the old regex would have merged sent-04 + sent-05 into one
  unresolvable chunk and silently skipped both. Day-13's audio block was
  fixed to `/[^。？！]+[。？！]/g`. Day-14's 5 sent sentences ALL end with
  。 (no ? or !), so the bug would not bite here — but the rebuild must
  still carry the fixed regex forward (do NOT copy the Day-12 template's
  old regex back in).
- The dialogue has **15 turns** — the most yet (Day-02/04 had 9,
  Day-06/07/08 had 8, Day-05/09 had 16, Day-10/11 had 11, Day-12 had 10,
  Day-13 had 12), **starting on 小明 AND ending on 小明** (Day-11 was the
  last day to do both; Day-12/13 started on 小明 and ended on 小红;
  Day-10 started/ended on 小红). Turn 10 keeps the colloquial particle
  **呀** verbatim and turn 13 keeps **啊** verbatim (like Day-10 turn 11,
  Day-12 turn 10, Day-13 turn 11).
- **NO erhua anywhere this day** — no 儿 in the narration, the read
  passage, or the dialogue. The first day with zero erhua (Day-10 had
  早点儿, Day-11 一点儿, Day-12 一点儿 ×2, Day-13 哪儿 + 一点儿). No
  F3/duration 儿 check is needed at verification time — but still verify
  the texts, since a missing 儿 would be a different word.
- The read passage (Bài 7) is **10 chunks** (CHUNK_DATA['read'], chunks
  0–9, 179 Chinese characters / 210 incl. punctuation — Day-13's was
  8 chunks / 137/161, Day-12's was 58/68, Day-11's was 74/87, Day-10's
  was 54/64, Day-09's was 10 chunks / 205). It is still recorded as ONE
  continuous file — do NOT record the 10 chunks separately. Its first
  chunk is 我今天感冒了，头疼，也发烧了，我想去医院看病。, hence the
  file name
  `read-passage-wo-jin-tian-gan-mao-le-tou-teng-ye-fa-shao-le-wo-xiang-qu-yi-yuan-kan-bing.mp3`.
  Chunk 7 (医生说我应该吃药，早上吃一次，晚上吃一次，我拉肚子了，不能吃蛋糕。)
  is 29 Hanzi — the longest single chunk yet (Day-13's longest was ~23).
- **Bài 7 has THREE "Nghe đoạn này" section buttons** (the first
  three-button day since Day-09/Day-05):
  `playChunked('read', 0.88, 0, 3)`, `playChunked('read', 0.88, 4, 7)` and
  `playChunked('read', 0.88, 8, 9)`. At rebuild time, reuse the
  Day-10/Day-11/Day-12/Day-13 approach: Whisper word-timestamps on the
  finished read-passage file to build DAY14_READ_OFFSETS (one offset per
  chunk, 10 entries), plus a `day14PlayOne` endAt (ontimeupdate stop) for
  ALL THREE ranges.
- Filename note: the 8 chars share no toneless pinyin
  (xiu/xi/yao/yi/yuan/zhi/bai/tian are all distinct), so no tone-number
  suffix is needed — unlike Day-01's `rev-01-tian1` / `rev-03-tian2` and
  Day-02's `char-02-bian` / `char-04-bian4`.
- The voice-picker rows and "Nghe thử" preview button
  (`previewCommonVoice`, phrase 你好，很高兴认识你。) were REMOVED in
  Day-01's rebuild and need the same treatment here — no clip for that
  phrase.
- Flashcards (20 words from earlier lessons) have no audio on
  Day-01/02/04/05/06/07/08/09/10/11/12/13 either; no clips for them. The
  stroke quiz (`speak(ch)`) reuses the char clips — no extra files. The Bài phụ
  pinyin quiz has no audio.
- Minor: the file's own `<title>` / `<h1>` say "Day 14 (Bài 3–4)" — that is
  the file as written; the rebuild keeps everything else identical, do
  NOT "fix" the title.
- Turn 6 of the dialogue has 量 with the ruby liàng (verb, "to measure
  once") in the HTML — different from turn 3's noun 量 liáng. The turn is
  generated as one whole sentence, so there is no clip issue; do not
  "correct" it to liáng at verification time.
- Turn 9 of the dialogue (我没有胃口，不想吃蛋糕，只想喝牛奶。) is the
  same sentence as read-passage chunk 6 — that is fine, it is a different
  clip kind (dlg vs read chunk), not a copy of an earlier dialogue turn.
  All 15 turns were checked against the day01–day13 manifests (dlg and
  non-dlg alike): no whole-turn duplicates.

## Credit estimate

Calibrated on Day-01's actuals (355 credits total), Day-02's (306),
Day-04's (~313), Day-05's (~670), Day-06's (~532), Day-07's (~520),
Day-08's (~364), Day-09's (~727), Day-10's (~647), Day-11's (~475),
Day-12's (~412) and Day-13's (~613): narration cost exactly the count of
non-whitespace characters (including punctuation); dialogue cost ≈ the
count of non-whitespace characters.

- Narration, 28 lines: char 8 + word 9 + sent 52 + gram 33 + scr 104
  + read 210 = **416 credits**.
- Dialogue, 15 new turns: 314 non-whitespace characters → **~314 credits**.
- **Total ≈ 730 credits.** Balance 990 − 730 ≈ **260 after Day-14**.
- If any single character needs a v3 retake (see below), add ~1
  credit per retaken line.
- Runway note: at ~350–730 credits per lesson, 260 credits after Day-14
  cover only part of Day-15 — Day-14 is very likely the LAST full lesson
  the "Alex" balance covers. Per Anh's decision (2026-12-09 21:15), when
  credit runs out, WAIT until next month or until he creates a new account
  — do NOT top up / buy Creator.

## Verification notes (for install time)

- Check every generated file with Whisper against its expected text before
  installing, as on Day-01/Day-02/Day-04/Day-05/Day-06/Day-07/Day-08/Day-09/Day-10/Day-11/Day-12/Day-13.
- Single characters need a TONE check (Whisper's toneless match cannot
  catch a wrong tone — that is how Day-01's 方 slipped through). Expected
  tones: 休 xiū 1 (flat-high), 息 xī 1 (flat-high), 药 yào 4 (falling),
  医 yī 1 (flat-high), 院 yuàn 4 (falling), 制 zhì 4 (falling),
  白 bái 2 (rising), 天 tiān 1 (flat-high). Compare F0 against the tone-1
  control 边 (~132–137 Hz, flat), the tone-2 control 环 (rising 107→180 Hz),
  the tone-3 control 野 (dip-rise 140→102→143 Hz) and the tone-4 control 市
  (falling 203→103 Hz).
- Known v4 pitfall: isolated single characters can misread their tone on
  Eleven v4 — 方 → fàng, 东 → dòng, 商 → shàng, 野 → tone-4-like,
  新 → xìn, 充 → chuàng, 担 → dàn, 心 → xìn, 卡 → no dip-rise,
  能 → tone 3, 容 → tone 3, 网 → half-third (17 attempts, installed as a
  marginal pass on Day-08), 法 → monotonic fall, 应 → falling, 该 →
  falling, 种 → half-third, 打 → monotonic fall, 高 → tone-4-like fall
  (Day-11, fixed by v3 take 1, marginal decline 132→115 Hz inside the
  Day-06 发 20 Hz bound), 量 → falling (Day-12, 5 takes failed, extracted
  from the read passage), 奶 → half-third (Day-12, 5 takes failed,
  extracted from the read passage), 温 → v4 falling −45 Hz / v3 rising
  tone-2-like (Day-12, 5 takes failed, extracted from word-03-tiwen,
  marginal), 先 → rising tone-2-like (Day-13, fixed by v3 take 1,
  136.0→126.3 Hz, ~10 Hz decline, inside the 20 Hz bound) — all caught by
  F0 and fixed with an Eleven **v3** take (方/东/商/新/充/担 on the first
  or second v3 try; 卡 on the second v3 try, marginal; 法 on the first v3
  try, marginal; 应 on the second v3 try; 该 on the first v3 try; 打 on
  the first v3 try; 高 on the first v3 try, marginal; 舒/体 on Day-12,
  v3 take 2; 先 on Day-13, v3 take 1) or by extraction (心 from sent-02,
  能 from the read passage, 容 from word-02, 种 from scr-03, 量/奶 from
  the read passage, 温 from word-03-tiwen).
  **There is NO tone-3 char this day** — the first day without one.
  The highest-risk chars are the FOUR tone-1 chars (休/息/医/天): v4
  misread tone-1 chars before (新 → xìn, 充 → chuàng, 担 → dàn, 心 → xìn,
  应/该 → falling, 高 → tone-4-like fall on Day-11, 温 → falling on v4 /
  rising on v3 on Day-12, 先 → rising on v4 on Day-13), though Day-08's
  输/微 passed on v4 and Day-09's 需 passed on v4 and Day-10's 针/糕/烧
  passed on v4 and Day-11's 拉 passed on v4 and Day-13's 间 passed as a
  marginal on v4. v3 fixed most tone-1 failures. Extraction sources for
  the tone-1 chars: 休 from sent-01 / scr-01…05 / read chunks 4, 5 /
  dialogue turns 1, 7, 8 (all as 休息, 休 xiū tone 1 — viable); 息 from
  the same 休息 tokens (息 xī tone 1 — viable, though in the word it is
  the second syllable); 医 from sent-03 / gram-05 / scr-02 / read chunks
  0, 2, 4 / dialogue turns 4, 5, 6, 7 (all as 医院/医生, 医 yī tone 1 —
  viable); 天 from sent-05 / scr-02…04 / read chunk 9 / dialogue turns 1,
  14, 15 (all as 白天/今天/明天, 天 tiān tone 1 — viable, though note
  今天/明天's 天 is neutral-ish in fast speech — prefer 白天 tokens).
  WARNING from the Day-08 网 lesson: every in-context 网 was ALSO
  half-third, so an in-context token may be wrong too — check F0 +
  spectrum before installing any cut, and do NOT install a wrong-tone
  take without an explicit decision.
- The tone-2 char 白 has been reliable so far — Day-12's 牛 (dip 106→
  rise 186, +80 Hz) and 疼 (dip 103→rise 151, +48 Hz) passed on v4, and
  Day-07's 能 rose 119.4→164.9 Hz and Day-13's 头 passed on v4 (dip
  113→105.6, rise to 155.1, +49.5 Hz) — but Day-12's 量 was read as
  falling on v4 and needed extraction after 5 failed takes, so check F0
  anyway. Extraction sources for 白: sent-05 / scr-02…04 (all as 白天,
  白 bái tone 2 — viable).
- The tone-4 chars 药/院/制 have been reliable so far — falls are easy
  for the model. Extraction sources: 药 from sent-02 / scr-02 / scr-04 /
  read chunk 7 / dialogue turns 8, 10 (all as 吃药/这个药, 药 yào tone 4
  — viable); 院 from sent-03 / gram-05 / scr-02 / read chunks 0, 2, 4 /
  dialogue turns 4, 6, 7 (all as 医院, 院 yuàn tone 4 — viable); 制
  from sent-04 / word-03 (AA制 only — 制 zhì tone 4, final position —
  viable, but check how the model reads the "AA" in the same clip).
- Check the 2–3-char words with Whisper + F0 the same way, not just the
  single characters (田野 was misread on v4/v3 as 便宜/天涯; 一定
  failed 9 isolated takes before extraction solved it).
- **AA制 (word-03-aazhi and sent-04)**: the word contains Latin letters
  "AA". Check at verification time how the model reads them — it may say
  "A A", "double A", or something else. If the word clip reads the AA
  wrong, the sent-04 clip is the fallback evidence (same AA token in
  context); if both are wrong, flag it rather than installing a wrong
  reading — Anh can decide whether "AA" spoken as letters is acceptable.
- Dialogue turn 10 (呀) and turn 13 (啊) need the particle check (like
  Day-10/11/12/13): Whisper normalizes 哇→啊, so check acoustics — 哇
  via LPC F2 rising from the /w/ glide onset (Day-12's dlg-06: 852→1576
  Hz; Day-13's dlg-02: 852→1318 Hz); 呀 via the /i/→/a/ F2 glide
  (Day-12's dlg-10: 2420→1111 Hz).
- Measure Yu-Ting dialogue loudness and raise to match Evan Zhao (Day-01:
  +7.0 dB; Day-02: +6.7 dB after measuring a 6.2 dB gap; Day-04: +6.7 dB
  after measuring a 6.0 dB gap; Day-05: +7.0 dB after measuring a 7.0 dB
  gap; Day-06: +7.2 dB after measuring a 7.2 dB gap; Day-07: +7.6 dB
  after measuring a 7.6 dB gap; Day-08: +7.4 dB after measuring a 7.4 dB
  gap; Day-09: +7.3 dB after measuring a 7.3 dB gap; Day-10: +7.4 dB
  after measuring a 7.4 dB gap; Day-11: +9.1 dB after measuring a 9.1 dB
  gap; Day-12: +8.4 dB after measuring an 8.4 dB gap; Day-13: +5.9 dB
  after measuring a 5.9 dB gap) with a soft limiter — measure first, do
  not apply any of these numbers blindly.

## Reuse for later days

A word/sentence already recorded here can be referenced from another day's
page instead of re-recording: copy the file (or point at
`../day14/<file>`) and add the text→file entry to that day's map.
Keep the same naming scheme (`<kind>-##-<slug>.mp3`) and the same manifest
format so every day stays consistent.
