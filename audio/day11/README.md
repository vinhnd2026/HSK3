# HSK3 Day-11 — Audio (ElevenLabs)

41 clips to generate + 7 reuse references (2 in-lesson + 5 review answers), all ElevenLabs (model `eleven_v4`).

## Status (2026-12-10)

- Step 1 (inventory + generation prep) done: `gen-narration.txt` (30 lines),
  `gen-dialogue.json` (11 turns), `manifest.json` (41 clips), this README.
- Audio not yet generated. Balance on the "Alex" account before Day-11:
  **~2,437 credits** (displayed balance; it drifts a few credits between
  readings). Estimated cost below: **~473 credits**, balance after ≈ 1,964.

## Voices

- Narration (chars, words, sentences, grammar, scrambles, reading passage):
  **Evan Zhao** (male) — `audio/day11/*` except `dlg-*-hong.mp3`.
- Dialogue (Bài 8, 11 turns): 小明 = **Evan Zhao**, 小红 = **Yu-Ting** (female).
  On Day-01 the Yu-Ting clips were raised **+7.0 dB with a soft limiter**,
  on Day-02 **+6.7 dB** (measured gap 6.2 dB), on Day-04 **+6.7 dB**
  (measured gap 6.0 dB), on Day-05 **+7.0 dB** (measured gap 7.0 dB),
  on Day-06 **+7.2 dB** (measured gap 7.2 dB), on Day-07 **+7.6 dB**
  (measured gap 7.6 dB), on Day-08 **+7.4 dB** (measured gap 7.4 dB),
  on Day-09 **+7.3 dB** (measured gap 7.3 dB), on Day-10 **+7.4 dB**
  (measured gap 7.4 dB) — measure and match the same way here, do not
  apply any of these numbers blindly.

## Files

| Prefix | Kind | Count | Source |
|---|---|---|---|
| `char-##-*.mp3` | single character | 9 new (+ 1 reuse, see below) | narration recording |
| `word-##-*.mp3` | 2–3-char word | 4 (all new) | narration recording |
| `rev-##-*.mp3` | review answer (Bài 1) | 0 — none new | Day-10 clips, referenced only |
| `sent-##-*.mp3` | example sentence | 4 new (+ 1 reuse, see below) | narration recording |
| `gram-##-*.mp3` | grammar example (要……了 + 离合动词） | 7 | narration recording |
| `scr-##-*.mp3` | scramble target (gram-scr-2 + Bài 6) | 5 | narration recording |
| `read-passage-*.mp3` | reading passage (Bài 7), ONE file | 1 | narration recording |
| `dlg-##-ming.mp3` / `dlg-##-hong.mp3` | dialogue line (Bài 8) | 11 (all new) | dialogue recording |

`manifest.json` is the frozen inventory: every clip's filename, Chinese text,
kind, and speaker. `Day-11.html` will embed the same text→file map as
`DAY11_AUDIO` (mirroring `DAY10_AUDIO` in Day-10.html).

## How the clips are made

1. `gen-narration.txt` — the 30 narration texts to generate, one per line, in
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
2. `gen-dialogue.json` — the 11 dialogue turns. Paste into ElevenLabs
   Dialogue mode (one speaker card per turn, ming = Evan Zhao,
   hong = Yu-Ting, no voice tags). No turn is a copy — all 11 are new.

## Reuse (copies — do not regenerate)

Every Day-11 clip text was checked against the
day01/day02/day03/day04/day05/day06/day07/day08/day09/day10 manifests. Seven
texts already exist as verified files — the page map points at them, no new
recording:

| Answer / char / sent | Page map points at | Why it matches |
|---|---|---|
| 能 (char-07) | `audio/day07/char-05-neng.mp3` | Day-07's isolated 能 néng, verified tone 2 — extracted from the Day-07 read passage, F0 rises 119.4→164.9 Hz with only a ~6 Hz shallow dip, clean tone-2 rise (Day-07 README). |
| 这座山很高。 (sent-02) | `audio/day04/sent-01-zhe-zuo-shan-hen-gao.mp3` | Day-04's example sentence, identical text, verified and live since Day-04. |
| 打针 (Bài 1 rev-1) | `audio/day10/word-01-dazhen.mp3` | Day-10 word |
| 蛋糕 (Bài 1 rev-2) | `audio/day10/word-02-dangao.mp3` | Day-10 word |
| 第 (Bài 1 rev-3) | `audio/day10/char-05-di.mp3` | Day-10 char |
| 度 (Bài 1 rev-4) | `audio/day10/char-06-du.mp3` | Day-10 char |
| 发烧 (Bài 1 rev-5) | `audio/day10/word-03-fashao.mp3` | Day-10 word |

Day-11's Bài 1 review answers are Day-10's words and need NO new files:
the page map points them at the `audio/day10/` clips (same reuse rule as
Day-10's review pointing at Day-09, Day-09's at Day-08, Day-08's at Day-07,
Day-07's at Day-06, Day-06's at Day-05, Day-05's at Day-04, Day-04's at
Day-03).

## Notes / differences vs Day-10

- Day-11 has 5 new words (感冒 · 高 · 看病 · 可能 · 拉肚子） → 10 distinct
  characters (感 冒 高 看 病 可 能 拉 肚 子）. The single-character word 高
  uses the char clip — no separate word file for it (the page map is
  text→file, so one file serves both), same rule as Day-10's 第/度, Day-09's
  种, Day-08's 下, Day-07's 卡/能, Day-06's 得/发, Day-05's 新/站 and
  Day-04's 山.
- 能 is a REUSE, not a new char clip (see table above) — Day-11 is the
  third day whose new-char set reuses an earlier day's char file (Day-09
  reused 一 from Day-05, Day-10 reused 发 from Day-06). The manifest
  therefore has NO char-07 file; the page map points speak('能') at
  `audio/day07/char-05-neng.mp3`.
- 这座山很高。 is a REUSE too (Day-04 sent-01) — the first time an example
  sentence reuses an earlier day's sent file (previous reuse cases were
  chars and review words only). The manifest therefore has NO sent-02 file;
  the page map points at `audio/day04/sent-01-zhe-zuo-shan-hen-gao.mp3`.
- 子 is zǐ tone 3 as an isolated citation — inside 拉肚子/肚子 it is
  neutral zi. The char clip is the citation tone; the word clip carries
  the connected pronunciation (same split as any other char/word pair).
- `sent` = the 5 example sentences from the word sections, as on
  Day-01/02/04/05/06/07/08/09/10. Two of them are also Bài 2 listening
  items (Câu 1 天气冷了，我感冒了。, Câu 2 我头疼，去医院看病。); the
  other 3 still have their own 🔊 buttons.
- Bài 4 is the grammar point 要……了 (sắp… rồi) with **5** examples
  (gram-01…05). It ALSO carries a 离合动词 (separable-verb) box with **2**
  more examples (gram-06/07: 他去医院看了病… / 他看了病…), shown as
  gram-ex in the 看病 word section AND repeated in the Bài 4 box —
  classified as gram clips by the Day-06 precedent (its gram-06/07 担
  sentences were shown in Bài 4 AND repeated in the 担心 word section).
  Total gram = 7.
- **Bài 4 HAS a scramble box again** (`gram-scr-2`, data-target
  他明天就要去学校了。) — Day-06/07/10 had one; Day-04/05/08/09 had none.
  By the Day-06/07/10 convention, the gram-scr-2 target is scr-01 in the
  manifest, and Bài 6's scr-1…4 are scr-02…05. Total scr = 5.
  Note scr-01 differs from gram-03 only in the verb: 去学校 vs 去看病 —
  generate both as written; they are different sentences.
- scr-04's data-target in the HTML literally contains spaces after the
  commas: "他看了病， 可能感冒了， 今天没有去学校。" — the word bank
  even has " " space tokens. The manifest records the text verbatim
  (with spaces); generate the sentence as written, and at Whisper
  verification strip spaces before comparing (spaces do not change the
  pronunciation). Same as Day-10's scr-02.
- The Bài 5 "Nghe cả đoạn" button concatenates the 5 sent sentences; like
  Day-01/02/04/05/06/07/08/09/10 it needs NO extra clip — the page splits
  it and plays the 5 sent files in sequence. Note sent-02 is a Day-04
  reuse, so the concatenation plays a Day-04 file for sentence 2 — the
  page map handles that.
- The dialogue has **11 turns** (Day-02/04 had 9, Day-06/07/08 had 8,
  Day-05/09 had 16, Day-10 had 11), **starting AND ending on 小明**
  (ming/hong alternating; Day-10 started/ended on 小红, Day-05/06/07/08/09
  started on 小明 and ended on 小红 — Day-11 is the first to start AND
  end on 小明）. Turns 6 and 10 keep the colloquial particle **哇**
  verbatim: …只想睡觉**哇** and …你真好**哇** (like Day-10's 啊/呀 in
  turns 8/11 and Day-09's 呀/啊 in turns 4/12).
- **Turn 6 has 一点儿 (erhua)** — 有一点儿发烧. Day-10's 早点儿 took
  5 failed full takes (4 v4 + 1 v3, 点 0.14–0.16 s, F3 2700–4500 Hz, no
  lowering) before a standalone 早点儿 clip (点儿 ~0.24 s, F3 falls
  3200→1894 Hz) was spliced into the v4 original. Check the 儿 in
  一点儿 with F0/F3 at install time (real 点儿 ~0.25–0.35 s, F3 drops
  to ~1500–2000 Hz); if the full turn keeps dropping it, generate
  standalone 一点儿 and splice (Day-10 method). Do NOT install a
  turn that says 一点 for 一点儿 — the lesson text has the 儿.
- The read passage (Bài 7) is **5 chunks** (CHUNK_DATA['read'], chunks 0–4,
  74 Chinese characters / 87 incl. punctuation — Day-10's was 54/64,
  Day-09's was 10 chunks / 205). It is still recorded as ONE continuous
  file — do NOT record the 5 chunks separately. Its first chunk is
  我感冒了，还拉肚子，不能去学校。, hence the file name
  `read-passage-wo-gan-mao-le-hai-la-du-zi-bu-neng-qu-xue-xiao.mp3`.
  Note chunk 2 (我去看病，医生说我感冒了。) is a new sentence, not
  sent-03 (我头疼，去医院看病。); chunk 4 (明天我可能还不能去学校…)
  differs from sent-04 (明天可能下雨。).
- **Bài 7 has ONE "Nghe đoạn này" section button** (like Day-10/Day-08,
  not three like Day-09/Day-05, not two like Day-06/07):
  `playChunked('read', 0.88, 0, 4)`. At rebuild time, reuse the
  Day-10 approach: Whisper word-timestamps on the finished read-passage
  file to build DAY11_READ_OFFSETS (one offset per chunk, 5 entries),
  plus a `day11PlayOne` endAt (ontimeupdate stop); for the sole range,
  endAt is effectively EOF.
- Filename note: the 10 chars share no toneless pinyin
  (gan/mao/gao/kan/bing/ke/neng/la/du/zi are all distinct), so no
  tone-number suffix is needed — unlike Day-01's `rev-01-tian1` /
  `rev-03-tian2` and Day-02's `char-02-bian` / `char-04-bian4`.
  (能 néng shares toneless "neng" with Day-07's char-05-neng — that IS
  the same file being reused, not a collision.)
- The voice-picker rows and "Nghe thử" preview button
  (`previewCommonVoice`, phrase 你好，很高兴认识你。) were REMOVED in
  Day-01's rebuild and need the same treatment here — no clip for that
  phrase.
- Flashcards (20 words from earlier lessons) have no audio on
  Day-01/02/04/05/06/07/08/09/10 either; no clips for them. The stroke
  quiz (`speak(ch)`) reuses the char clips — no extra files. The Bài phụ
  pinyin quiz has no audio.
- Minor: the file's own `<title>` / `<h1>` say "Day 11 (Bài 3)" — that is
  the file as written; the rebuild keeps everything else identical, do
  NOT "fix" the title.

## Credit estimate

Calibrated on Day-01's actuals (355 credits total), Day-02's (306),
Day-04's (~313), Day-05's (~670), Day-06's (~532), Day-07's (~520),
Day-08's (~364), Day-09's (~727) and Day-10's (~647): narration cost
exactly the count of non-whitespace characters; dialogue cost ≈ the count
of Chinese characters.

- Narration, 30 lines: char 9 + word 9 + sent 38 + gram 71 + scr 87
  + read 87 = **301 credits**.
- Dialogue, 11 new turns: 172 Chinese characters → **~172 credits**.
- **Total ≈ 473 credits.** Balance 2,437 − 473 ≈ **1,964 after Day-11**.
- If any single character needs a v3 retake (see below), add ~1
  credit per retaken line.
- Runway note: at ~350–730 credits per lesson, 1,964 credits after Day-11
  cover roughly 3–4 more lessons (Day-12…Day-14/15). Per Anh's decision
  (2026-12-09 21:15), when credit runs out, WAIT until next month or until
  he creates a new account — do NOT top up / buy Creator.

## Verification notes (for install time)

- Check every generated file with Whisper against its expected text before
  installing, as on Day-01/Day-02/Day-04/Day-05/Day-06/Day-07/Day-08/Day-09/Day-10.
- Single characters need a TONE check (Whisper's toneless match cannot
  catch a wrong tone — that is how Day-01's 方 slipped through). Expected
  tones: 感 gǎn 3 (dipping), 冒 mào 4 (falling), 高 gāo 1 (flat-high),
  看 kàn 4 (falling), 病 bìng 4 (falling), 可 kě 3 (dipping),
  拉 lā 1 (flat-high), 肚 dù 4 (falling), 子 zǐ 3 (dipping).
  (能 néng 2 is a reuse — already verified on Day-07, clean tone-2 rise
  119.4→164.9 Hz.) Compare F0 against the tone-1 control 边 (~132–137 Hz,
  flat), the tone-2 control 环 (rising 107→180 Hz), the tone-3 control 野
  (dip-rise 140→102→143 Hz) and the tone-4 control 市 (falling 203→103 Hz).
- Known v4 pitfall: isolated single characters can misread their tone on
  Eleven v4 — 方 → fàng, 东 → dòng, 商 → shàng, 野 → tone-4-like,
  新 → xìn, 充 → chuàng, 担 → dàn, 心 → xìn, 卡 → no dip-rise,
  能 → tone 3, 容 → tone 3, 网 → half-third (17 attempts, installed as a
  marginal pass on Day-08), 法 → monotonic fall, 应 → falling, 该 →
  falling, 种 → half-third, 打 → monotonic fall — all caught by F0 and
  fixed with an Eleven **v3** take (方/东/商/新/充/担 on the first or
  second v3 try; 卡 on the second v3 try, marginal; 法 on the first v3
  try, marginal; 应 on the second v3 try; 该 on the first v3 try; 打 on
  the first v3 try) or by extraction (心 from sent-02, 能 from the read
  passage, 容 from word-02, 种 from scr-03).
  **感 / 可 / 子 (all tone 3) are the highest-risk chars here** — v4 has
  failed every isolated tone-3 char's dip-rise at least once (卡, 网, 种,
  打). If one fails on v4, retry on v3 (2 fresh takes; if those fail, pull
  the Gen-2 takes from History before generating more). If isolated takes
  keep failing, try the extraction route (see "How the clips are made"
  above). Extraction sources for the tone-3 chars on Day-11: 感 from
  sent-01 / scr-02 / scr-04 / read chunk 2, 3, 5 / dialogue turns 2, 6;
  可 from sent-04 / scr-02 / scr-03 / scr-05 / read chunk 4 / dialogue
  turn 8; 子 from word-04 / sent-05 / scr-02 / read chunk 1 (all as
  neutral-tone 肚子/拉肚子 — a neutral 子 cut does NOT give the citation
  zǐ tone 3, so extraction is a poor fallback for 子; prefer v3 retakes).
  WARNING from the Day-08 网 lesson: every in-context 网 was ALSO
  half-third, so an in-context 感/可 may be half-third too — check F0 +
  spectrum before installing any cut, and do NOT install a half-third take
  without an explicit decision.
- The two tone-1 chars (高/拉） are the next-highest risk: v4 misread
  tone-1 chars before (新 → xìn, 充 → chuàng, 担 → dàn, 心 → xìn, 应/该 →
  falling), though Day-08's 输/微 passed on v4 and Day-09's 需 passed on
  v4 and Day-10's 针/糕/烧 passed on v4. v3 fixed most tone-1 failures.
  Tone-4 chars (冒/看/病/肚） have been reliable so far — falls are easy
  for the model.
- Check the 2–3-char words with Whisper + F0 the same way, not just the
  single characters (田野 was misread on v4/v3 as 便宜/天涯; 一定
  failed 9 isolated takes before extraction solved it).
- Dialogue turn 6 (有一点儿发烧…) needs the 儿 check (see "Notes" above):
  Whisper transcripts often render erhua as the base syllable even when
  r-coloring is audible, so the transcript alone is NOT decisive — check
  the 点儿 segment duration (~0.25–0.35 s for a real 点儿 vs 0.14 s in
  Day-10's failed takes) and F3 lowering to ~1500–2000 Hz.
- Measure Yu-Ting dialogue loudness and raise to match Evan Zhao (Day-01:
  +7.0 dB; Day-02: +6.7 dB after measuring a 6.2 dB gap; Day-04: +6.7 dB
  after measuring a 6.0 dB gap; Day-05: +7.0 dB after measuring a 7.0 dB
  gap; Day-06: +7.2 dB after measuring a 7.2 dB gap; Day-07: +7.6 dB
  after measuring a 7.6 dB gap; Day-08: +7.4 dB after measuring a 7.4 dB
  gap; Day-09: +7.3 dB after measuring a 7.3 dB gap; Day-10: +7.4 dB
  after measuring a 7.4 dB gap) with a soft limiter — measure first, do
  not apply any of these numbers blindly.

## Reuse for later days

A word/sentence already recorded here can be referenced from another day's
page instead of re-recording: copy the file (or point at
`../day11/<file>`) and add the text→file entry to that day's map.
Keep the same naming scheme (`<kind>-##-<slug>.mp3`) and the same manifest
format so every day stays consistent.

**Batch 1 verification (2026-12-10 ~11:40, Whisper base + small + F0): 16/17 PASS, installed, md5-verified.**
- Chars (F0 decisive; Whisper isolated-syllable guesses unreliable — base heard "gun"/"GO!"/"TOOL", small heard "Maw"/并/字 as homophones): 感 T3 PASS dip 153→100 Hz then sustained rise to 167 (+67 Hz); 冒 T4 PASS fall 147→110; 看 T4 PASS fall 190→106; 病 T4 PASS fall 216→104 (small heard 并 = bìng homophone); 可 T3 PASS dip 173→98 then rise to 128 (+30 Hz, moderate energy); 拉 T1 PASS flat 136–141; 肚 T4 PASS fall 193→104; 子 T3 PASS dip 176→96 then rise to 136 (+40 Hz).
- Words all exact on base: 感冒, 看病, 可能, 拉肚子.
- Sents: sent-01/03 exact on small (base "mismatches" only TRAD-map gaps 氣/頭）; sent-04/05 exact on base.
- **FAIL — 高 gāo (T1) NOT installed:** full F0 track falls steadily 149→103 Hz across the whole vowel at 85–100% energy — a tone-4-like fall, no flat core (cf. 烧/糕 flat 140–146; 发 marginal decline was only 150→130). Needs v3 retake.

**Day-11 status: 16/41 new clips present.** Missing: char-03-gao (v3 retake pending), batch 2 (13 clips), dlg-01…dlg-11.

**char-03-gao v3 retakes (2026-12-10 11:43, Whisper base + F0): take 1 PASS (marginal), installed, md5-verified.**
v4 take failed as tone-4-like fall 149→103 Hz (46 Hz). v3 take 1: F0 132→115 Hz steady decline (17 Hz, 13%) across the loud core, no plateau, no end rise — inside the accepted marginal bound set by Day-06's 发 (monotone decline 150→130 Hz, 20 Hz, installed as marginal and reused Day-10). v3 take 2 FAIL: 136→112 Hz (24 Hz, 18%), outside the bound. Clean tone-1 passes for comparison: Day-10 烧/糕 flat 140–146 Hz; Day-11 拉 flat 136–141 Hz sampled. Whisper heard "GO" on both takes — isolated-syllable guess artifact (like "Maw"/"TOOL" on batch-1 chars), not a tone signal. Retakes used 2 credits; balance ~2,335 after settling.

**Day-11 status: 17/41 new clips present** (batch 1: 16 + char-03-gao v3 take 1). Missing: batch 2 (13 clips; 5 gram files downloaded, unverified — do not touch until verified) + dlg-01…dlg-11.

**Batch 2 verification (2026-12-10 11:52, Whisper base + small recheck): 13/13 PASS, installed, md5-verified.**
gram-02/03/04/05/07, scr-01/02/03/04 exact on base. gram-01/06, scr-05: base "mismatches" were only TRAD-map gaps (馬/現) — small exact. Read passage: base heard 敢冒 (3x) for 感冒 and 再加 for 在家 — perfect-homophone artifacts (敢/感 gǎn, 加/家 jiā; generation text is ground truth); small heard 感冒 and 在家 exactly. Small-model FAIL was only two more map gaps (師/訴) — fixed in recheck, all 5 chunks present in order. Batch 2 used ~245 credits (42 lines 1–5 + 203 resumed part); balance ~2,132 after settling.

**Day-11 status: 30/41 new clips present** (batch 1: 17 incl. v3-marginal 高, batch 2: 13). Missing: dlg-01…dlg-11 (dialogue next).

## Dialogue verification (2026-12-10, Whisper base + small, F0/F3 acoustics)

**11/11 dialogue turns PASS, installed, md5-verified. Day-11 audio complete: 41/41.**

| Turn | Verdict |
|---|---|
| dlg-01, 03, 05, 07, 09, 11 (ming) | ✅ PASS — base exact (dlg-05/09/11 needed small or map fix: 擔→担, 係→系) |
| dlg-02, 04, 08 (hong) | ✅ PASS — small exact; base "mismatches" were homophones (敢冒/感冒, 一生/医生) |
| dlg-06-hong | ✅ PASS — 儿 PRESENT (unlike Day-10's 早点儿): 一点 tail F3 drops to 1449–1781 Hz (rhotic range), vs failed takes 2700–4500 Hz with no lowering; matches Day-10's good splice (1894 Hz). 哇 PRESENT: LPC F2 rises 826→1149 Hz from glide onset (control 我 /w/ onset F2 736–750); Whisper base+small both normalize 哇→啊 and 儿 away — known normalization, acoustics decide. |
| dlg-10-hong | ✅ PASS — 哇 PRESENT: LPC F2 rises 862→1483 Hz from glide onset (control 好 /a/ vowel F2 starts ~1080–1350, no low onset); both Whisper models hear 啊 — same normalization as dlg-06. |

Voice check (median F0): ming 141–183 Hz, hong 219–272 Hz, correct per turn.
Loudness: ming mean −13.5 dBFS, hong mean −22.6 dBFS (gap 9.1 dB — larger than Day-10's 7.4) → hong **+9.1 dB**, alimiter 0.98 → hong mean −14.2 dBFS, residual gap 0.7 dB, peaks ≤0.967, no clipping. All 5 re-encoded hong files re-verified; 儿 F3 tail in installed dlg-06 unchanged ([1787, 1615, 1447] vs [1781, 1620, 1449] pre-balance).

Balance: dialogue used 172 credits, ~1,960 remaining after settling. Day-11 total ≈ 56 + 245 + 2 + 172 = ~475 credits.
