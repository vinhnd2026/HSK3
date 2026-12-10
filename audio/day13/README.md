# HSK3 Day-13 — Audio (ElevenLabs)

36 clips to generate + 7 reuse references (2 in-lesson + 5 review answers), all ElevenLabs (model `eleven_v4`).

## Status (2026-12-10)

- Step 1 (inventory + generation prep) done: `gen-narration.txt` (24 lines),
  `gen-dialogue.json` (12 turns), `manifest.json` (36 clips), this README.
- Audio not yet generated. Balance on the "Alex" account before Day-13:
  **~1,548 credits** (displayed balance; it drifts a few credits between
  readings). Estimated cost below: **~611 credits**, balance after ≈ 937.

### Batch 1 (narration, 14 lines, v4 Evan Zhao, 58 credits) — 13/14 installed

Records: `d13b1-whisper.json`, `d13b1-whisper-small.json`.
Running count: **13/36 new clips** (batch 2 + dialogue still to come).

| File | Verdict |
|---|---|
| char-01-tou 头 T2 | ✅ PASS — dip 113→105.6, rise to 155.1 (+49.5 Hz) |
| char-03-wei 胃 T4 | ✅ PASS — fall 197→121.5; small heard homophone 喂 |
| char-04-kou 口 T3 | ✅ PASS — dip 154→105–115, rise to ~230 (autocorr + spectral agree); base heard 靠 / small "Cole" (isolated-syllable artifacts, F0 decides) |
| char-05-xi 洗 T3 | ✅ PASS — dip 116→102, rise to 143 (+41 Hz) |
| char-07-jian 间 T1 | ✅ PASS (marginal) — loud core flat 140–147 Hz; low-energy tail rise to 158 — flag for Anh's listen (cf. Day-12 温 marginal) |
| char-08-xian 先 T1 | ❌ FAIL — steady rise 151→172 Hz (+21 Hz) at solid energy, tone-2-like; v3 retake needed (温 v3 +30–40 Hz failed; 温 marginal was +13 Hz leveling) |
| word-01-touteng 头疼 | ✅ PASS — small exact; 头 rise 118→186 Hz |
| word-02-weikou 胃口 | ✅ PASS (flagged) — both models heard whole word as "We call"; per-segment: 胃 clean T4 fall 221→102, 口 alone heard as 靠 by base, 口 F0 dip ~107 → rise ~150–165 — flag for Anh's listen |
| word-03-xishoujian 洗手间 | ✅ PASS — 洗 sandhi xí rising (162→134→185), 手 half-third 185→152, 间 flat ~127–132 |
| sent-01…sent-05 | ✅ PASS — base exact; sent-04 哪儿 present: small heard 哪儿, total 0.32 s, F3 1213–1688 Hz (control 在 1627–1834) |

### Batch 2 (narration, 10 lines, v4 Evan Zhao, 298 credits) — 10/10 installed

Records: `d13b2-whisper.json`, `d13b2-whisper-small.json`.
Running count: **23/36 new clips** (先 v3 retake + 12 dialogue turns still to come).

| File | Verdict |
|---|---|
| gram-01…gram-05 | ✅ PASS — base exact |
| scr-01 | ✅ PASS — small exact; base "良" was a homophone artifact (良/量 liáng) |
| scr-02…scr-04 | ✅ PASS — base exact |
| read-passage | ✅ PASS — small exact incl. 量 ×2 (base "两" was a near-homophone artifact); all 8 chunks present, in order, 0–33.66 s. **儿 present** in 一点儿: token 0.28 s, F3 falls 3393→1971→1680→1331 Hz in the tail (cf. Day-12 passage ~3300→1760). 先 in passage flat-ish: 先#1 220→201 Hz, 先#2 223→210 Hz (mild decline, inside the ~20 Hz T1 bound — flag only, no fail) |

## Voices

- Narration (chars, words, sentences, grammar, scrambles, reading passage):
  **Evan Zhao** (male) — `audio/day13/*` except `dlg-*-hong.mp3`.
- Dialogue (Bài 8, 12 turns): 小明 = **Evan Zhao**, 小红 = **Yu-Ting** (female).
  On Day-01 the Yu-Ting clips were raised **+7.0 dB with a soft limiter**,
  on Day-02 **+6.7 dB** (measured gap 6.2 dB), on Day-04 **+6.7 dB**
  (measured gap 6.0 dB), on Day-05 **+7.0 dB** (measured gap 7.0 dB),
  on Day-06 **+7.2 dB** (measured gap 7.2 dB), on Day-07 **+7.6 dB**
  (measured gap 7.6 dB), on Day-08 **+7.4 dB** (measured gap 7.4 dB),
  on Day-09 **+7.3 dB** (measured gap 7.3 dB), on Day-10 **+7.4 dB**
  (measured gap 7.4 dB), on Day-11 **+9.1 dB** (measured gap 9.1 dB),
  on Day-12 **+8.4 dB** (measured gap 8.4 dB) — measure and match the
  same way here, do not apply any of these numbers blindly.

## Files

| Prefix | Kind | Count | Source |
|---|---|---|---|
| `char-##-*.mp3` | single character | 6 new (+ 2 reuse, see below) | narration recording |
| `word-##-*.mp3` | 2–3-char word | 3 (all new) | narration recording |
| `rev-##-*.mp3` | review answer (Bài 1) | 0 — none new | Day-12 clips, referenced only |
| `sent-##-*.mp3` | example sentence | 5 (all new) | narration recording |
| `gram-##-*.mp3` | grammar example (先……再/然后……) | 5 | narration recording |
| `scr-##-*.mp3` | scramble target (Bài 6) | 4 | narration recording |
| `read-passage-*.mp3` | reading passage (Bài 7), ONE file | 1 | narration recording |
| `dlg-##-ming.mp3` / `dlg-##-hong.mp3` | dialogue line (Bài 8) | 12 (all new) | dialogue recording |

`manifest.json` is the frozen inventory: every clip's filename, Chinese text,
kind, and speaker. `Day-13.html` will embed the same text→file map as
`DAY13_AUDIO` (mirroring `DAY12_AUDIO` in Day-12.html).

## How the clips are made

1. `gen-narration.txt` — the 24 narration texts to generate, one per line, in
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
2. `gen-dialogue.json` — the 12 dialogue turns. Paste into ElevenLabs
   Dialogue mode (one speaker card per turn, ming = Evan Zhao,
   hong = Yu-Ting, no voice tags). No turn is a copy — all 12 are new.

## Reuse (copies — do not regenerate)

Every Day-13 clip text was checked against the
day01/day02/day03/day04/day05/day06/day07/day08/day09/day10/day11/day12
manifests. Seven texts already exist as verified files — the page map points
at them, no new recording:

| Answer / char | Page map points at | Why it matches |
|---|---|---|
| 疼 (char-02) | `audio/day12/char-06-teng.mp3` | Day-12's isolated 疼 téng, verified tone 2 (F0 dip 103→rise 151, +48 Hz), live since Day-12. 疼 is téng tone 2 in both 头疼 and Day-12's 我的头很疼. |
| 手 (char-06) | `audio/day08/char-03-shou.mp3` | Day-08's isolated 手 shǒu, verified tone 3 as a MARGINAL pass (dip ~103, rise to ~116/129 at 30–51% energy, comparable to Day-07's 卡 take 2), live since Day-08. 手 is shǒu tone 3 in both 洗手间 and Day-08's 手写. |
| 量 (Bài 1 rev-1) | `audio/day12/char-01-liang.mp3` | Day-12 char (extraction cut from the read passage) |
| 牛奶 (Bài 1 rev-2) | `audio/day12/word-01-niunai.mp3` | Day-12 word |
| 舒服 (Bài 1 rev-3) | `audio/day12/word-02-shufu.mp3` | Day-12 word |
| 疼 (Bài 1 rev-4) | `audio/day12/char-06-teng.mp3` | Day-12 char (same file as char-02 above) |
| 体温 (Bài 1 rev-5) | `audio/day12/word-03-tiwen.mp3` | Day-12 word |

Day-13's Bài 1 review answers are Day-12's words and need NO new files:
the page map points them at the `audio/day12/` clips (same reuse rule as
Day-12's review pointing at Day-11, Day-11's at Day-10, Day-10's at Day-09,
Day-09's at Day-08, Day-08's at Day-07, Day-07's at Day-06, Day-06's at
Day-05, Day-05's at Day-04, Day-04's at Day-03).

## Notes / differences vs Day-12

- Day-13 has 5 new words (头 · 头疼 · 胃口 · 洗手间 · 先） → 8 distinct
  characters (头 疼 胃 口 洗 手 间 先）. The single-character words 头
  and 先 use the char clips — no separate word files for them (the page map
  is text→file, so one file serves both), same rule as Day-12's 量/疼,
  Day-11's 高, Day-10's 第/度, Day-09's 种, Day-08's 下, Day-07's 卡/能,
  Day-06's 得/发, Day-05's 新/站 and Day-04's 山.
- 疼 and 手 are REUSEs, not new char clips (see table above) — Day-13 is
  the first day whose new-char set reuses TWO earlier days' char files
  (Day-09 reused 一 from Day-05, Day-10 reused 发 from Day-06, Day-11
  reused 能 from Day-07, Day-12 reused 服 from Day-06). The manifest
  therefore has NO char-02 or char-06 file; the page map points
  speak('疼') at `audio/day12/char-06-teng.mp3` and speak('手') at
  `audio/day08/char-03-shou.mp3`.
- `sent` = the 5 example sentences from the word sections, as on
  Day-01/02/04/05/06/07/08/09/10/11/12. Two of them are also Bài 2
  listening items (Câu 1 我的头不疼了。, Câu 2 他生病了，没有胃口。);
  the other 3 still have their own 🔊 buttons.
- Bài 4 is the grammar point 先……再/然后…… (sequence: do action 1
  first, then action 2) with **5** examples (gram-01…05). It has NO
  scramble box this day (Day-06/07/10/11 had a gram-scr-2 target in Bài 4;
  Day-04/05/08/09/12/13 have none) — so scr = Bài 6's scr-1…4 only.
  Total scr = 4.
- The Bài 5 "Nghe cả đoạn" button concatenates the 5 sent sentences; like
  Day-01/02/04/05/06/07/08/09/10/11/12 it needs NO extra clip — the page
  splits it and plays the 5 sent files in sequence.
- The dialogue has **12 turns** (Day-02/04 had 9, Day-06/07/08 had 8,
  Day-05/09 had 16, Day-10/11 had 11, Day-12 had 10), **starting on 小明
  and ending on 小红** (Day-12 started on 小明 and ended on 小红; Day-11
  started AND ended on 小明; Day-10 started/ended on 小红). Turn 2 keeps
  the colloquial particle **哇** verbatim and turn 11 keeps **啊**
  verbatim (like Day-10 turn 11 and Day-12 turn 10's 呀/哇). There is NO
  erhua in the dialogue this day — the 一点儿 sits in the read passage
  instead (see below).
- **The read passage (Bài 7) has an erhua**: chunk 3
  我喝了牛奶，觉得舒服一点儿，头不疼了。 — the second time an erhua
  sits inside the read passage (Day-12's chunk 3 was the first, and it
  PASSED on the first take: 一点 0.26 s, F3 ~3300→1760 Hz). Check the 儿
  in chunk 3 at verification time with the same F0/F3 checks (real 点儿
  ~0.25–0.35 s, F3 drops to ~1500–2000 Hz); if the passage drops it,
  generate standalone 一点儿 and splice (Day-10 method) — the splice
  target would be inside the one continuous read-passage file.
- **sent-04 also has an erhua**: 请问，洗手间在哪儿？ — check the 哪儿
  with the same F0/F3 checks at verification time.
- The read passage (Bài 7) is **8 chunks** (CHUNK_DATA['read'], chunks 0–7,
  137 Chinese characters / 161 incl. punctuation — Day-12's was 58/68,
  Day-11's was 74/87, Day-10's was 54/64, Day-09's was 10 chunks / 205).
  It is still recorded as ONE continuous file — do NOT record the 8 chunks
  separately. Its first chunk is 我今天感冒了，头疼，也发烧了。, hence
  the file name
  `read-passage-wo-jin-tian-gan-mao-le-tou-teng-ye-fa-shao-le.mp3`.
- **Bài 7 has TWO "Nghe đoạn này" section buttons** (like Day-06/07, not
  one like Day-08/10/11/12, not three like Day-09/Day-05):
  `playChunked('read', 0.88, 0, 3)` and `playChunked('read', 0.88, 4, 7)`.
  At rebuild time, reuse the Day-10/Day-11/Day-12 approach: Whisper
  word-timestamps on the finished read-passage file to build
  DAY13_READ_OFFSETS (one offset per chunk, 8 entries), plus a
  `day13PlayOne` endAt (ontimeupdate stop) for BOTH ranges.
- Filename note: the 8 chars share no toneless pinyin
  (tou/teng/wei/kou/xi/shou/jian/xian are all distinct), so no tone-number
  suffix is needed — unlike Day-01's `rev-01-tian1` / `rev-03-tian2` and
  Day-02's `char-02-bian` / `char-04-bian4`.
  (疼 téng shares toneless "teng" with Day-12's char-06-teng and 手 shǒu
  shares toneless "shou" with Day-08's char-03-shou — those ARE the same
  files being reused, not collisions.)
- The voice-picker rows and "Nghe thử" preview button
  (`previewCommonVoice`, phrase 你好，很高兴认识你。) were REMOVED in
  Day-01's rebuild and need the same treatment here — no clip for that
  phrase.
- Flashcards (20 words from earlier lessons) have no audio on
  Day-01/02/04/05/06/07/08/09/10/11/12 either; no clips for them. The stroke
  quiz (`speak(ch)`) reuses the char clips — no extra files. The Bài phụ
  pinyin quiz has no audio.
- Minor: the file's own `<title>` / `<h1>` say "Day 13 (Bài 3)" — that is
  the file as written; the rebuild keeps everything else identical, do
  NOT "fix" the title.
- Turn 4 of the dialogue has 量 with the ruby liàng (verb, "to measure
  once") in the HTML — different from Day-12's noun 量 liáng. The turn is
  generated as one whole sentence, so there is no clip issue; do not
  "correct" it to liáng at verification time.

## Credit estimate

Calibrated on Day-01's actuals (355 credits total), Day-02's (306),
Day-04's (~313), Day-05's (~670), Day-06's (~532), Day-07's (~520),
Day-08's (~364), Day-09's (~727), Day-10's (~647), Day-11's (~475) and
Day-12's (~412): narration cost exactly the count of non-whitespace
characters (including punctuation); dialogue cost ≈ the count of
non-whitespace characters.

- Narration, 24 lines: char 6 + word 7 + sent 45 + gram 55 + scr 82
  + read 161 = **356 credits**.
- Dialogue, 12 new turns: 255 non-whitespace characters → **~255 credits**.
- **Total ≈ 611 credits.** Balance 1,548 − 611 ≈ **937 after Day-13**.
- If any single character needs a v3 retake (see below), add ~1
  credit per retaken line.
- Runway note: at ~350–730 credits per lesson, 937 credits after Day-13
  cover roughly 1–2 more lessons (Day-14, maybe Day-15). Per Anh's decision
  (2026-12-09 21:15), when credit runs out, WAIT until next month or until
  he creates a new account — do NOT top up / buy Creator.

## Verification notes (for install time)

- Check every generated file with Whisper against its expected text before
  installing, as on Day-01/Day-02/Day-04/Day-05/Day-06/Day-07/Day-08/Day-09/Day-10/Day-11/Day-12.
- Single characters need a TONE check (Whisper's toneless match cannot
  catch a wrong tone — that is how Day-01's 方 slipped through). Expected
  tones: 头 tóu 2 (rising), 胃 wèi 4 (falling), 口 kǒu 3 (dipping),
  洗 xǐ 3 (dipping), 间 jiān 1 (flat-high), 先 xiān 1 (flat-high).
  (疼 téng 2 and 手 shǒu 3 are reuses — already verified: 疼 on Day-12,
  F0 dip 103→rise 151 (+48 Hz); 手 on Day-08, marginal pass, dip ~103,
  rise to ~116/129.) Compare F0 against the tone-1 control 边 (~132–137 Hz,
  flat), the tone-2 control 环 (rising 107→180 Hz), the tone-3 control 野
  (dip-rise 140→102→143 Hz) and the tone-4 control 市 (falling 203→103 Hz).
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
  marginal) — all caught by F0 and fixed with an Eleven **v3** take
  (方/东/商/新/充/担 on the first or second v3 try; 卡 on the second v3
  try, marginal; 法 on the first v3 try, marginal; 应 on the second v3
  try; 该 on the first v3 try; 打 on the first v3 try; 高 on the first
  v3 try, marginal; 舒/体 on Day-12, v3 take 2) or by extraction (心 from
  sent-02, 能 from the read passage, 容 from word-02, 种 from scr-03,
  量/奶 from the read passage, 温 from word-03-tiwen).
  **口 / 洗 (both tone 3) are the highest-risk chars here** — v4 has
  failed isolated tone-3 chars' dip-rise repeatedly (卡, 网, 种, 打, 奶),
  though Day-11's 感/可/子 all passed on v4 (rises +67/+30/+40 Hz).
  If one fails on v4, retry on v3 (2 fresh takes; if those fail, pull
  the Gen-2 takes from History before generating more). If isolated takes
  keep failing, try the extraction route (see "How the clips are made"
  above). Extraction sources for the tone-3 chars on Day-13: 口 from
  sent-03 / scr-02 / scr-03 / dialogue turns 2, 6 (all as 没有胃口 — 口
  is final, full tone 3, so extraction is viable here); 洗 from sent-04 /
  word-03 / scr-01 / scr-03 / scr-04 / read chunk 1 / dialogue turns 6,
  7, 8 (all as 洗手间) — **WARNING: 洗 in 洗手间 undergoes tone sandhi
  (xǐ → xí before shǒu tone 3), so a 洗 cut from 洗手间 is tone-2-like
  and does NOT give the citation xǐ tone 3 — prefer v3 retakes for 洗,
  same caution as Day-11's 子 which is neutral inside 拉肚子.**
  WARNING from the Day-08 网 lesson: every in-context 网 was ALSO
  half-third, so an in-context 口 may be half-third too — check F0 +
  spectrum before installing any cut, and do NOT install a half-third take
  without an explicit decision.
- The two tone-1 chars (间/先） are the next-highest risk: v4 misread
  tone-1 chars before (新 → xìn, 充 → chuàng, 担 → dàn, 心 → xìn, 应/该 →
  falling, 高 → tone-4-like fall on Day-11, 温 → falling on v4 / rising
  on v3 on Day-12), though Day-08's 输/微 passed on v4 and Day-09's 需
  passed on v4 and Day-10's 针/糕/烧 passed on v4 and Day-11's 拉 passed
  on v4. v3 fixed most tone-1 failures. Extraction sources: 间 from
  sent-04 / word-03 (final in 洗手间, tone 1 — viable); 先 from sent-05 /
  gram-01…05 / scr-03 / scr-04 (medial, tone 1 — viable).
- The tone-2 char 头 has been reliable so far — Day-12's 牛 (dip 106→
  rise 186, +80 Hz) and 疼 (dip 103→rise 151, +48 Hz) passed on v4, and
  Day-07's 能 rose 119.4→164.9 Hz — but Day-12's 量 was read as falling
  on v4 and needed extraction after 5 failed takes, so check F0 anyway.
  Extraction sources for 头: sent-01 / sent-02 / scr-01 / read chunks 0,
  3, 5 / dialogue turns 2, 3, 9, 10 (all as 头疼, 头 tóu tone 2 — viable).
- The tone-4 char 胃 has been reliable so far — falls are easy for the
  model. Extraction sources: sent-03 / scr-02 / scr-03 / dialogue turns
  2, 6 (all as 没有胃口, 胃 wèi tone 4 — viable).
- Check the 2–3-char words with Whisper + F0 the same way, not just the
  single characters (田野 was misread on v4/v3 as 便宜/天涯; 一定
  failed 9 isolated takes before extraction solved it).
- sent-04 (请问，洗手间在哪儿？) and read-passage chunk 3 (觉得舒服一点儿)
  need the 儿 check at verification time: Whisper transcripts often render
  erhua as the base syllable even when r-coloring is audible, so the
  transcript alone is NOT decisive — check the segment duration (~0.25–
  0.35 s for a real 儿 vs 0.14 s in Day-10's failed takes) and F3 lowering
  to ~1500–2000 Hz. Day-12's passage 一点儿 passed on the first take
  (0.26 s, F3 ~3300→1760 Hz) and Day-11's dialogue 一点儿 passed too
  (F3 tail 1449–1781 Hz), but Day-10's 早点儿 took 5 failed full takes +
  a standalone-clip splice.
- Dialogue turn 2 (哇) and turn 11 (啊) need the particle check (like
  Day-11/12): Whisper normalizes 哇→啊, so check acoustics — 哇 via LPC
  F2 rising from the /w/ glide onset (Day-12's dlg-06: 852→1576 Hz);
  呀 via the /i/→/a/ F2 glide (Day-12's dlg-10: 2420→1111 Hz).
- Measure Yu-Ting dialogue loudness and raise to match Evan Zhao (Day-01:
  +7.0 dB; Day-02: +6.7 dB after measuring a 6.2 dB gap; Day-04: +6.7 dB
  after measuring a 6.0 dB gap; Day-05: +7.0 dB after measuring a 7.0 dB
  gap; Day-06: +7.2 dB after measuring a 7.2 dB gap; Day-07: +7.6 dB
  after measuring a 7.6 dB gap; Day-08: +7.4 dB after measuring a 7.4 dB
  gap; Day-09: +7.3 dB after measuring a 7.3 dB gap; Day-10: +7.4 dB
  after measuring a 7.4 dB gap; Day-11: +9.1 dB after measuring a 9.1 dB
  gap; Day-12: +8.4 dB after measuring an 8.4 dB gap) with a soft limiter
  — measure first, do not apply any of these numbers blindly.

## Reuse for later days

A word/sentence already recorded here can be referenced from another day's
page instead of re-recording: copy the file (or point at
`../day13/<file>`) and add the text→file entry to that day's map.
Keep the same naming scheme (`<kind>-##-<slug>.mp3`) and the same manifest
format so every day stays consistent.

### 先 v3 retake + dialogue (12 turns, v4, 257 credits) — 13/13 installed

Records: `d13dlg-whisper.json`, `d13dlg-whisper-small.json`.
Running count: **36/36 new clips — Day-13 audio complete.**

| File | Verdict |
|---|---|
| char-08-xian 先 T1 | ✅ PASS (v3 take 1; take 2 byte-identical, same md5) — F0 136.0→126.3 Hz, ~10 Hz decline, inside the 20 Hz marginal bound (v4 had failed: steady rise 151→172 Hz, tone-2-like) |
| dlg-01, 03, 05, 07, 09, 11 (ming) | ✅ PASS — base exact, except dlg-11 needed small (base "FAIL" was only the missing 幫→帮 map entry; small heard 啊 exactly) |
| dlg-04, 06, 08, 10, 12 (hong) | ✅ PASS — base exact (homophones 涼/量, 再/在 folded) |
| dlg-02-hong | ✅ PASS — small exact (base dropped the final 哇); **哇 present**: LPC F2 dips to 852 Hz (/w/ glide) then rises to 1318 Hz (/a/ vowel), cf. Day-12's 852→1576 Hz; last 0.15 s formants F1 891 / F2 1253 (open /a/) |

Voice check (median F0): ming 145–187 Hz, hong 225–262 Hz, correct per turn.
Loudness: ming mean −16.9 dBFS, hong mean −22.7 dBFS (gap 5.9 dB — smaller than Day-12's 8.4) → hong **+5.9 dB**, alimiter 0.98 → hong mean −17.2 dBFS, residual gap 0.3 dB, peaks ≤0.958, no clipping. All 6 re-encoded hong files re-verified PASS (dlg-08 needed small: base misheard weak 和 as 看; small heard 你和我 exactly).
