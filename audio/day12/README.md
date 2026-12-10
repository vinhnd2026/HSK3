# HSK3 Day-12 — Audio (ElevenLabs)

36 clips to generate + 6 reuse references (1 in-lesson + 5 review answers), all ElevenLabs (model `eleven_v4`).

## Status (2026-12-10)

- Step 1 (inventory + generation prep) done: `gen-narration.txt` (26 lines),
  `gen-dialogue.json` (10 turns), `manifest.json` (36 clips), this README.
- Audio not yet generated. Balance on the "Alex" account before Day-12:
  **~1,960 credits** (displayed balance; it drifts a few credits between
  readings). Estimated cost below: **~402 credits**, balance after ≈ 1,558.

## Voices

- Narration (chars, words, sentences, grammar, scrambles, reading passage):
  **Evan Zhao** (male) — `audio/day12/*` except `dlg-*-hong.mp3`.
- Dialogue (Bài 8, 10 turns): 小明 = **Evan Zhao**, 小红 = **Yu-Ting** (female).
  On Day-01 the Yu-Ting clips were raised **+7.0 dB with a soft limiter**,
  on Day-02 **+6.7 dB** (measured gap 6.2 dB), on Day-04 **+6.7 dB**
  (measured gap 6.0 dB), on Day-05 **+7.0 dB** (measured gap 7.0 dB),
  on Day-06 **+7.2 dB** (measured gap 7.2 dB), on Day-07 **+7.6 dB**
  (measured gap 7.6 dB), on Day-08 **+7.4 dB** (measured gap 7.4 dB),
  on Day-09 **+7.3 dB** (measured gap 7.3 dB), on Day-10 **+7.4 dB**
  (measured gap 7.4 dB), on Day-11 **+9.1 dB** (measured gap 9.1 dB) —
  measure and match the same way here, do not apply any of these numbers
  blindly.

## Files

| Prefix | Kind | Count | Source |
|---|---|---|---|
| `char-##-*.mp3` | single character | 7 new (+ 1 reuse, see below) | narration recording |
| `word-##-*.mp3` | 2-char word | 3 (all new) | narration recording |
| `rev-##-*.mp3` | review answer (Bài 1) | 0 — none new | Day-11 clips, referenced only |
| `sent-##-*.mp3` | example sentence | 5 (all new) | narration recording |
| `gram-##-*.mp3` | grammar example (结果补语) | 6 | narration recording |
| `scr-##-*.mp3` | scramble target (Bài 6) | 4 | narration recording |
| `read-passage-*.mp3` | reading passage (Bài 7), ONE file | 1 | narration recording |
| `dlg-##-ming.mp3` / `dlg-##-hong.mp3` | dialogue line (Bài 8) | 10 (all new) | dialogue recording |

`manifest.json` is the frozen inventory: every clip's filename, Chinese text,
kind, and speaker. `Day-12.html` will embed the same text→file map as
`DAY12_AUDIO` (mirroring `DAY11_AUDIO` in Day-11.html).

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
2. `gen-dialogue.json` — the 10 dialogue turns. Paste into ElevenLabs
   Dialogue mode (one speaker card per turn, ming = Evan Zhao,
   hong = Yu-Ting, no voice tags). No turn is a copy — all 10 are new.

## Reuse (copies — do not regenerate)

Every Day-12 clip text was checked against the
day01/day02/day03/day04/day05/day06/day07/day08/day09/day10/day11 manifests.
Six texts already exist as verified files — the page map points at them, no new
recording:

| Answer / char | Page map points at | Why it matches |
|---|---|---|
| 服 (char-05) | `audio/day06/char-07-fu.mp3` | Day-06's isolated 服 fú, verified tone 2, live since Day-06. 服 is fú tone 2 in both 服务 and 舒服. |
| 感冒 (Bài 1 rev-1) | `audio/day11/word-01-ganmao.mp3` | Day-11 word |
| 高 (Bài 1 rev-2) | `audio/day11/char-03-gao.mp3` | Day-11 char |
| 看病 (Bài 1 rev-3) | `audio/day11/word-02-kanbing.mp3` | Day-11 word |
| 可能 (Bài 1 rev-4) | `audio/day11/word-03-keneng.mp3` | Day-11 word |
| 拉肚子 (Bài 1 rev-5) | `audio/day11/word-04-laduzi.mp3` | Day-11 word |

Day-12's Bài 1 review answers are Day-11's words and need NO new files:
the page map points them at the `audio/day11/` clips (same reuse rule as
Day-11's review pointing at Day-10, Day-10's at Day-09, Day-09's at Day-08,
Day-08's at Day-07, Day-07's at Day-06, Day-06's at Day-05, Day-05's at
Day-04, Day-04's at Day-03).

## Notes / differences vs Day-11

- Day-12 has 5 new words (量 · 牛奶 · 舒服 · 疼 · 体温） → 8 distinct
  characters (量 牛 奶 舒 服 疼 体 温）. The single-character words 量
  and 疼 use the char clips — no separate word files for them (the page map
  is text→file, so one file serves both), same rule as Day-11's 高,
  Day-10's 第/度, Day-09's 种, Day-08's 下, Day-07's 卡/能, Day-06's
  得/发, Day-05's 新/站 and Day-04's 山.
- 服 is a REUSE, not a new char clip (see table above) — Day-12 is the
  fourth day whose new-char set reuses an earlier day's char file (Day-09
  reused 一 from Day-05, Day-10 reused 发 from Day-06, Day-11 reused 能
  from Day-07). The manifest therefore has NO char-05 file; the page map
  points speak('服') at `audio/day06/char-07-fu.mp3`.
- `sent` = the 5 example sentences from the word sections, as on
  Day-01/02/04/05/06/07/08/09/10/11. Two of them are also Bài 2 listening
  items (Câu 1 妈妈给我量体温。, Câu 2 这张床很舒服。); the other 3
  still have their own 🔊 buttons.
- Bài 4 is the grammar point 结果补语 (V + 完/到/见/住/对/错) with **6**
  examples (gram-01…06). It has NO scramble box this day (Day-06/07/10/11
  had a gram-scr-2 target in Bài 4; Day-04/05/08/09/12 have none) — so
  scr = Bài 6's scr-1…4 only. Total scr = 4.
- The Bài 5 "Nghe cả đoạn" button concatenates the 5 sent sentences; like
  Day-01/02/04/05/06/07/08/09/10/11 it needs NO extra clip — the page splits
  it and plays the 5 sent files in sequence.
- The dialogue has **10 turns** (Day-02/04 had 9, Day-06/07/08 had 8,
  Day-05/09 had 16, Day-10/11 had 11), **starting on 小明 and ending on
  小红** (Day-11 started AND ended on 小明; Day-10 started/ended on 小红).
  Turn 6 keeps the colloquial particle **哇** verbatim and has **一点儿
  (erhua)** — 没有。我喝了一点儿牛奶，现在很舒服哇。 Turn 10 keeps **呀**
  verbatim (like Day-10 turn 11 and Day-11 turn 10's 哇).
- **The read passage (Bài 7) ALSO has an erhua**: chunk 3
  我喝了一杯牛奶，觉得舒服一点儿。 — the first time an erhua sits inside
  the read passage rather than only in a dialogue turn. Check the 儿 in
  chunk 3 at verification time with the same F0/F3 checks (real 点儿
  ~0.25–0.35 s, F3 drops to ~1500–2000 Hz); if the passage keeps dropping
  it, generate standalone 一点儿 and splice (Day-10 method) — the splice
  target would be inside the one continuous read-passage file.
- The read passage (Bài 7) is **5 chunks** (CHUNK_DATA['read'], chunks 0–4,
  58 Chinese characters / 68 incl. punctuation — Day-11's was 74/87,
  Day-10's was 54/64, Day-09's was 10 chunks / 205). It is still recorded
  as ONE continuous file — do NOT record the 5 chunks separately. Its first
  chunk is 我很疼，不能去学校。, hence the file name
  `read-passage-wo-hen-teng-bu-neng-qu-xue-xiao.mp3`.
- **Bài 7 has ONE "Nghe đoạn này" section button** (like Day-10/Day-11/
  Day-08, not three like Day-09/Day-05, not two like Day-06/07):
  `playChunked('read', 0.88, 0, 4)`. At rebuild time, reuse the
  Day-10/Day-11 approach: Whisper word-timestamps on the finished
  read-passage file to build DAY12_READ_OFFSETS (one offset per chunk,
  5 entries), plus a `day12PlayOne` endAt (ontimeupdate stop); for the sole
  range, endAt is effectively EOF.
- Filename note: the 8 chars share no toneless pinyin
  (liang/niu/nai/shu/fu/teng/ti/wen are all distinct), so no tone-number
  suffix is needed — unlike Day-01's `rev-01-tian1` / `rev-03-tian2` and
  Day-02's `char-02-bian` / `char-04-bian4`.
  (服 fú shares toneless "fu" with Day-06's char-07-fu — that IS the same
  file being reused, not a collision.)
- The voice-picker rows and "Nghe thử" preview button
  (`previewCommonVoice`, phrase 你好，很高兴认识你。) were REMOVED in
  Day-01's rebuild and need the same treatment here — no clip for that
  phrase.
- Flashcards (20 words from earlier lessons) have no audio on
  Day-01/02/04/05/06/07/08/09/10/11 either; no clips for them. The stroke
  quiz (`speak(ch)`) reuses the char clips — no extra files. The Bài phụ
  pinyin quiz has no audio.
- Minor: the file's own `<title>` / `<h1>` say "Day 12 (Bài 3)" — that is
  the file as written; the rebuild keeps everything else identical, do
  NOT "fix" the title.

## Credit estimate

Calibrated on Day-01's actuals (355 credits total), Day-02's (306),
Day-04's (~313), Day-05's (~670), Day-06's (~532), Day-07's (~520),
Day-08's (~364), Day-09's (~727), Day-10's (~647) and Day-11's (~475):
narration cost exactly the count of non-whitespace characters (including
punctuation); dialogue cost ≈ the count of non-whitespace characters.

- Narration, 26 lines: char 7 + word 6 + sent 40 + gram 41 + scr 89
  + read 68 = **251 credits**.
- Dialogue, 10 new turns: 151 non-whitespace characters → **~151 credits**.
- **Total ≈ 402 credits.** Balance 1,960 − 402 ≈ **1,558 after Day-12**.
- If any single character needs a v3 retake (see below), add ~1
  credit per retaken line.
- Runway note: at ~350–730 credits per lesson, 1,558 credits after Day-12
  cover roughly 2–3 more lessons (Day-13…Day-14/15). Per Anh's decision
  (2026-12-09 21:15), when credit runs out, WAIT until next month or until
  he creates a new account — do NOT top up / buy Creator.

## Verification notes (for install time)

- Check every generated file with Whisper against its expected text before
  installing, as on Day-01/Day-02/Day-04/Day-05/Day-06/Day-07/Day-08/Day-09/Day-10/Day-11.
- Single characters need a TONE check (Whisper's toneless match cannot
  catch a wrong tone — that is how Day-01's 方 slipped through). Expected
  tones: 量 liáng 2 (rising), 牛 niú 2 (rising), 奶 nǎi 3 (dipping),
  舒 shū 1 (flat-high), 疼 téng 2 (rising), 体 tǐ 3 (dipping),
  温 wēn 1 (flat-high).
  (服 fú 2 is a reuse — already verified on Day-06.) Compare F0 against the
  tone-1 control 边 (~132–137 Hz, flat), the tone-2 control 环 (rising
  107→180 Hz), the tone-3 control 野 (dip-rise 140→102→143 Hz) and the
  tone-4 control 市 (falling 203→103 Hz).
- Known v4 pitfall: isolated single characters can misread their tone on
  Eleven v4 — 方 → fàng, 东 → dòng, 商 → shàng, 野 → tone-4-like,
  新 → xìn, 充 → chuàng, 担 → dàn, 心 → xìn, 卡 → no dip-rise,
  能 → tone 3, 容 → tone 3, 网 → half-third (17 attempts, installed as a
  marginal pass on Day-08), 法 → monotonic fall, 应 → falling, 该 →
  falling, 种 → half-third, 打 → monotonic fall, 高 → tone-4-like fall
  (Day-11, fixed by v3 take 1, marginal decline 132→115 Hz inside the
  Day-06 发 20 Hz bound) — all caught by F0 and fixed with an Eleven
  **v3** take (方/东/商/新/充/担 on the first or second v3 try; 卡 on the
  second v3 try, marginal; 法 on the first v3 try, marginal; 应 on the
  second v3 try; 该 on the first v3 try; 打 on the first v3 try; 高 on
  the first v3 try, marginal) or by extraction (心 from sent-02, 能 from
  the read passage, 容 from word-02, 种 from scr-03).
  **奶 / 体 (both tone 3) are the highest-risk chars here** — v4 has
  failed isolated tone-3 chars' dip-rise repeatedly (卡, 网, 种, 打),
  though Day-11's 感/可/子 all passed on v4 (rises +67/+30/+40 Hz).
  If one fails on v4, retry on v3 (2 fresh takes; if those fail, pull
  the Gen-2 takes from History before generating more). If isolated takes
  keep failing, try the extraction route (see "How the clips are made"
  above). Extraction sources for the tone-3 chars on Day-12: 奶 from
  sent-02 / scr-01 / scr-02 / read chunk 3 / dialogue turn 6 (all as
  牛奶 — the 奶 in 牛奶 is nǎi tone 3, so extraction is viable here,
  unlike Day-11's 子 which is neutral inside 拉肚子）; 体 from sent-01 /
  sent-05 / scr-01 / scr-03 / scr-04 / read chunk 2 / dialogue turn 4
  (all as 体温 — 体 is tǐ tone 3 there too).
  WARNING from the Day-08 网 lesson: every in-context 网 was ALSO
  half-third, so an in-context 奶/体 may be half-third too — check F0 +
  spectrum before installing any cut, and do NOT install a half-third take
  without an explicit decision.
- The two tone-1 chars (舒/温） are the next-highest risk: v4 misread
  tone-1 chars before (新 → xìn, 充 → chuàng, 担 → dàn, 心 → xìn, 应/该 →
  falling, 高 → tone-4-like fall on Day-11), though Day-08's 输/微 passed
  on v4 and Day-09's 需 passed on v4 and Day-10's 针/糕/烧 passed on v4
  and Day-11's 拉 passed on v4. v3 fixed most tone-1 failures.
  Tone-2 chars (量/牛/疼） have been reliable so far — Day-07's 能 (rising
  119.4→164.9 Hz) and Day-11's reuse passed; rises are easy for the model.
- Check the 2-char words with Whisper + F0 the same way, not just the
  single characters (田野 was misread on v4/v3 as 便宜/天涯; 一定
  failed 9 isolated takes before extraction solved it).
- Dialogue turn 6 (我喝了一点儿牛奶…) needs the 儿 check (see "Notes"
  above): Whisper transcripts often render erhua as the base syllable even
  when r-coloring is audible, so the transcript alone is NOT decisive —
  check the 点儿 segment duration (~0.25–0.35 s for a real 点儿 vs 0.14 s
  in Day-10's failed takes) and F3 lowering to ~1500–2000 Hz.
- The read passage chunk 3 (觉得舒服一点儿) needs the SAME 儿 check at
  verification time — first erhua inside a read passage. If the passage
  drops it, the Day-10 splice method applies inside the one continuous
  file (generate standalone 一点儿, splice it in).
- Measure Yu-Ting dialogue loudness and raise to match Evan Zhao (Day-01:
  +7.0 dB; Day-02: +6.7 dB after measuring a 6.2 dB gap; Day-04: +6.7 dB
  after measuring a 6.0 dB gap; Day-05: +7.0 dB after measuring a 7.0 dB
  gap; Day-06: +7.2 dB after measuring a 7.2 dB gap; Day-07: +7.6 dB
  after measuring a 7.6 dB gap; Day-08: +7.4 dB after measuring a 7.4 dB
  gap; Day-09: +7.3 dB after measuring a 7.3 dB gap; Day-10: +7.4 dB
  after measuring a 7.4 dB gap; Day-11: +9.1 dB after measuring a 9.1 dB
  gap) with a soft limiter — measure first, do not apply any of these
  numbers blindly.

## Reuse for later days

A word/sentence already recorded here can be referenced from another day's
page instead of re-recording: copy the file (or point at
`../day12/<file>`) and add the text→file entry to that day's map.
Keep the same naming scheme (`<kind>-##-<slug>.mp3`) and the same manifest
format so every day stays consistent.

## Batch 1 verification (2026-12-10 12:23–12:35, Whisper base + small + F0)

**10/15 PASS, installed, md5-verified. 5 single chars FAILED on tone (v3 retakes needed).**

| File | Verdict |
|---|---|
| char-02-niu 牛 T2 | ✅ PASS — Whisper exact; F0 dip 106→rise 186 (+80 Hz), ends high |
| char-06-teng 疼 T2 | ✅ PASS — small exact 疼 (base 唐 = isolated-syllable guess); F0 dip 103→rise 151 (+48 Hz) |
| word-01-niunai 牛奶 | ✅ PASS — Whisper exact; syl2 奶 spectral rise 139→178 Hz |
| word-02-shufu 舒服 | ✅ PASS — Whisper exact; F0 flat ~167–173 Hz, syl2 neutral flat 167→170 Hz |
| word-03-tiwen 体温 | ✅ PASS — small exact 體溫 (base 提問 ruled out: syl1 falls 114→106 = T3 half-third, not T2 rise); syl2 温 spectral rise 138→150 Hz (+12, levels off 147→150) — mild recovery rise after low T3, high register, within marginal bound |
| sent-01 妈妈给我量体温。 | ✅ PASS — small exact 媽媽給我量體溫 (base 兩體問 = tone-guess artifact) |
| sent-02 早上我喝一杯牛奶。 | ✅ PASS — base exact |
| sent-03 这张床很舒服。 | ✅ PASS — base exact |
| sent-04 我的头很疼。 | ✅ PASS — base exact (頭→头 trad) |
| sent-05 他的体温是三十九度。 | ✅ PASS — small exact (它→他 homophone, 39 = 三十九 digit rendering) |

| File | Verdict |
|---|---|
| char-01-liang 量 T2 | ❌ **FAIL — NOT installed.** Loud core 162–164 then steady fall to 104, ends LOW; brief +15 rise (149→164) at onset only, no sustained rise. Two independent F0 methods agree (autocorr + 25 ms spectral fundamental). Cf. same-batch 牛 dip 106→rise 186 ending high. Needs v3 retake. |
| char-03-nai 奶 T3 | ❌ **FAIL — NOT installed.** Monotonic fall 155→97 Hz, no rise anywhere (spectral 134→120→112 Hz). Tone-4-like. Small heard ない (no tone info). Needs v3 retake. |
| char-04-shu 舒 T1 | ❌ **FAIL — NOT installed.** Steady fall 175→109 Hz (spectral 161→126 Hz); small heard 樹 shù (T4), supporting. Not flat T1. Needs v3 retake. |
| char-07-ti 体 T3 | ❌ **FAIL — NOT installed.** Fall 137→106 Hz, stays low, no rise (spectral 128→108 Hz). Both Whisper models failed to transcribe ("T"). Needs v3 retake. |
| char-08-wen 温 T1 | ❌ **FAIL — NOT installed.** Loud core 140 Hz then fall to 96–99 Hz (−45 Hz, spectral 144→134→112 Hz). Outside the 20 Hz marginal bound (Day-06 发 / Day-11 高). Needs v3 retake. |

Notes: base-model "failures" on sent-01/sent-05 were TRAD-map gaps (體/兩/問 missing from the first map) — fixed map + small model confirm exact. Whisper's isolated-syllable guesses (捏, 唐, T, Win, 舒服 for a single char) carry no tone information; F0 decides for chars. F0 method: 30 ms-frame autocorrelation + 25 ms spectral fundamental-peak track + 50 ms harmonic-spacing check, all three agreeing on the five failures.

**Day-12 status: 10/36 new clips present.** Missing: char-01-liang, char-03-nai, char-04-shu, char-07-ti, char-08-wen (v3 retakes pending), batch 2 (11 clips), dlg-01…dlg-10. Batch 1 used 53 credits; ~1,907 remaining after settling.

## Batch 2 verification (2026-12-10 ~12:40, Whisper base + small recheck): 11/11 PASS, installed, md5-verified

| File | Verdict |
|---|---|
| gram-01…06 | ✅ PASS — exact on base |
| scr-01 | ✅ PASS — small exact (base 涼 liáng = true homophone of 量; 她→他 homophone) |
| scr-02 | ✅ PASS — exact on base |
| scr-03 | ✅ PASS — small exact 量体温 (base 两 liǎng was a tone-guess error) |
| scr-04 | ✅ PASS — small exact (base 見→见 was a TRAD-map gap) |
| read-passage (5 chunks) | ✅ PASS — all 5 chunks in order; small exact except 一点 for 一点儿 (erhua normalization). **儿 PRESENT**: 一点 word 7.96–8.22 s, dur 0.26 s (real 点儿 0.25–0.35 s; failed takes 0.14 s); F3 falls ~3300 → ~1760 Hz in the tail (peaks [1760, 1606, 2169]), matching Day-11's good dlg-06 (1449–1781 Hz). In-context 量 F0 dips 149→106 then rises to 127; small hears 量. |

## v3 char retakes (2026-12-10 ~12:40, Whisper + F0 autocorr + spectral): 2/5 installed

| Char | Verdict |
|---|---|
| char-01-liang 量 T2 | ❌ **FAIL — NOT installed.** t1: arch 137→146→137, no net rise (tail falls to ~105); t2: falling 129→121. Whisper "那呀"/"量" = isolated-syllable guesses, no tone info. Next: Gen-2 takes from History (free), or extract 量 from scr-03/passage (in-context 量 heard as 量 by small; F0 dip 149→106→rise 127 — dip-rise shape, use with care for an isolated T2 clip). |
| char-03-nai 奶 T3 | ❌ **FAIL — NOT installed.** t1: dip 129.5→114.6 (−15 Hz), rise only +12.4 Hz to 127.0 over ~70 ms — half-third-like, below the weakest accepted marginal (Day-08 网 +24–27 Hz); t2: fall to 121.3 with only +3.9 Hz tail. Next: Gen-2 from History, or extract 奶 from word-01-niunai (syl2 spectral rise 139→178 Hz, verified). |
| char-04-shu 舒 T1 | ✅ **PASS — v3 take 2 installed** (deviation: take 1 also passed, marginal −16.4 Hz decline within the 20 Hz bound, but take 2 is a clean flat 121–126 Hz; installed the better take). |
| char-07-ti 体 T3 | ✅ **PASS — v3 take 2 installed.** t1: fall 120→106, no rise. t2: dip 131.4→127.5, then sustained rise +28.5 Hz to 156.0 at solid energy (rms 0.31–0.41) — matches 可 (+30) / 种 (+32). |
| char-08-wen 温 T1 | ❌ **FAIL — NOT installed.** t1: RISING 176.5→196.6 Hz (tone-2-like); t2: RISING 156→189 Hz. v3 renders 温 as rising on both takes; v4 rendered it as falling (−45 Hz). Next: Gen-2 from History, or extract 温 from word-03-tiwen (syl2 +12 Hz rise, levels off, high register — within marginal bound for the word). |

**Day-12 status: 23/36 new clips present** (batch 1: 10, batch 2: 11, retakes: 2). Missing: char-01-liang, char-03-nai, char-08-wen (both v3 takes failed; Gen-2 or extraction next) + dlg-01…dlg-10 (dialogue generating). Batch 2 used ~198 credits + retakes 10 credits; ~1,699 remaining after settling.

**Gen-2 v3 retakes (2026-12-10 12:44, Whisper base + small + F0): 0/3 PASS, nothing installed.**
- 量 Gen-2 (-41): FAIL — base heard 那樣, small 怎么样. Spectral F0 falls ~140→101.6 Hz in the loud region (0.02–0.20 s), only a weak low-energy tail rise (RMS ≤0.05 vs peak 0.46); tone-4-like, no tone-2 rise at solid energy.
- 奶 Gen-2 (-42): FAIL — base heard 那, small "no". F0 dip 129.5→114.6 Hz, rise only +5.7 Hz to 120.4 — half-third-like, well below the weakest accepted marginal 网 (+24–27 Hz).
- 温 Gen-2 (-40): FAIL — base heard "1", small "win". F0 rising 176.5→192.7 Hz — tone-2-like, not flat tone 1.
Records in d12g2-whisper.json / d12g2-whisper-small.json; diagnostic in /tmp/diag_liang_g2.py.

**Day-12 status: 23/36 clips present.** Missing: char-01-liang, char-03-nai, char-08-wen + dlg-01…dlg-10 (dialogue in progress). Gen-2 downloads used 0 credits; balance ~1,634 after settling.
Next for the 3 chars (no action taken): extraction fallbacks — 奶 from word-01-niunai (syl2 rise 139→178 Hz, verified); 温 from word-03-tiwen (syl2 +12 Hz rise, levels off — marginal); 量 from scr-03/passage (F0 dip-rise 149→106→127 — use with care for an isolated T2 clip). Gen-2 takes of each char's SECOND v3 generation are still in History, free to download.

**Gen-2 v3 retakes, 2nd generations (2026-12-10 12:47, Whisper base + small + F0): 0/3 PASS, nothing installed.**
- 量 Gen-2 2nd gen (-47): FAIL — base heard 量, small heard 亮 (liàng, T4). Autocorr F0 129→120.7 in the loud core; spectral check (harmonic-supported) falls steadily ~127→102 Hz through t=0.01–0.16 s, no rise. Tone-4-like.
- 奶 Gen-2 2nd gen (-46): FAIL — base heard "9", small "night". F0 dip 152→121.3 Hz, rise only +0.2 Hz — half-third-like, far below the weakest accepted marginal 网 (+24–27 Hz).
- 温 Gen-2 2nd gen (-45): FAIL — base heard "1", small "WIN!". F0 rises steadily 156.1→184.9 Hz — tone-2-like, not flat tone 1.
Records in d12g2b-whisper.json / d12g2b-whisper-small.json; diagnostics in /tmp/diag_liang_g2b.py, /tmp/spec_liang.py.

**Day-12 status: 23/36 clips present.** Missing: char-01-liang, char-03-nai, char-08-wen + dlg-01…dlg-10 (dialogue in progress). All History takes for these 3 chars are now exhausted (both generations' Gen-1 and Gen-2 takes all failed). Gen-2 downloads used 0 credits; balance ~1,615 after settling.
Next for the 3 chars (no action taken): extraction fallbacks — 奶 from word-01-niunai (syl2 rise 139→178 Hz, verified); 温 from word-03-tiwen (syl2 +12 Hz rise, levels off — marginal); 量 from scr-03/passage (F0 dip-rise 149→106→127 — use with care for an isolated T2 clip).

**Extraction (2026-12-10 ~12:55, 0 credits): 3/3 installed, md5-verified. Day-12 now 26/36.**
All five takes of each char had failed (v4 + 2×v3 Gen-1 + Gen-2). Cuts use ffmpeg decode → numpy slice → 15 ms fades → libmp3lame 128k.
- 量 liáng T2 ← read-passage 3.02–3.28s (0.26s): F0 dip 127→108, sustained rise to 153 (+45 Hz), net +27, RMS peak 0.181; Whisper small hears 量. PASS (scr-03 alt was weaker: net +7). Shallow dip + strong rise = clean T2.
- 奶 nǎi T3 ← read-passage 6.60–6.86s (0.26s), NOT word-01-niunai: niunai's 奶 is fall-dominated (loud core 184→107, only a weak tail rise; both Whisper-boundary and peak-anchored cuts FAIL). Passage token: F0 dip 162→124 (−38, same depth as T3 control 野 140→102), rise to 184 (+60), net +9, RMS peak 0.169 — matches/exceeds 野 (dip −38, rise +41, net +3). PASS. Whisper returns '' on the 0.26s isolated clip (known artifact; F0 decides).
- 温 wēn T1 ← word-03-tiwen 0.38–0.58s (0.20s): F0 141→154 (+13 Hz rise, leveling ~150), RMS peak 0.258. MARGINAL PASS — all in-context 温 tokens rise (+44 to +61 Hz overall); this core cut is the flattest available and the +13 Hz slope is well below the v3 failures (+30–40 Hz, tone-2-like) and within the ~20 Hz marginal band used for 发/高. Flag for Anh's listen; the 0.40–0.55s core (+8 Hz, 0.15s) is the flatter-but-shorter alternative in /tmp/d12cuts/wen_a.mp3.
- Rejected cuts (in /tmp/d12cuts/): nai_a/nai_b (fall-dominated), wen_a (kept as alternative), liang_b (net +7, weaker than liang_a).

## Dialogue verification (2026-12-10 12:55)
- **10/10 PASS, installed, md5-verified. Day-12 audio complete: 36/36 clips.**
- Base: 9/10 exact; dlg-04 "fail" was only the missing 溫→温 map entry — small model exact.
- Voice check (median F0): ming 145–180 Hz, hong 222–244 Hz, correct per turn.
- dlg-06-hong: **儿 PRESENT** — 一点 F3 falls ~3119→1790 Hz in tail (rhotic range), matching Day-11's good 一点儿 (1449–1781 Hz) and Day-12's passage (1760 Hz); word 1.30–1.52 s with rhotic tail to ~1.54. **哇 PRESENT** — LPC F2 rises 852→1576 Hz (control 我 /w/ onset F2 793–875). Whisper normalizes both 儿 and 哇 away — acoustics decide.
- dlg-10-hong: **呀 PRESENT** — F2 falls 2420→1111 Hz (/i/→/a/ glide); Whisper heard 呀 exactly.
- Loudness: ming mean −14.2 dBFS, hong mean −22.6 dBFS (gap 8.4 dB) → hong **+8.4 dB**, alimiter 0.98 → hong mean −15.2 dBFS, residual gap 1.0 dB, peaks ≤0.956, no clipping. All 5 re-encoded hong files re-verified PASS; 儿 F3 tail in installed dlg-06 unchanged ([1903, 1797, 1859] vs [1875, 1790, 1892] pre-balance).
- Balance: dialogue used ~151 credits, ~1,548 remaining after settling. Day-12 total ≈ 53 + 198 + 10 + 0 + 151 = ~412 credits.
