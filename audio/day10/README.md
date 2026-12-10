# HSK3 Day-10 — Audio (ElevenLabs)

41 clips to generate + 5 reuse references (1 char + 4 review answers), all ElevenLabs (model `eleven_v4`).

## Status (2026-12-10)

- Step 1 (inventory + generation prep) done: `gen-narration.txt` (30 lines),
  `gen-dialogue.json` (11 turns), `manifest.json` (41 clips), this README.
- Audio not yet generated. Balance on the "Alex" account before Day-10:
  **~3,084 credits** (displayed balance; it drifts a few credits between
  readings). Estimated cost below: **~546 credits**, balance after ≈ 2,538.

## Voices

- Narration (chars, words, sentences, grammar, scrambles, reading passage):
  **Evan Zhao** (male) — `audio/day10/*` except `dlg-*-hong.mp3`.
- Dialogue (Bài 8, 11 turns): 小明 = **Evan Zhao**, 小红 = **Yu-Ting** (female).
  On Day-01 the Yu-Ting clips were raised **+7.0 dB with a soft limiter**,
  on Day-02 **+6.7 dB** (measured gap 6.2 dB), on Day-04 **+6.7 dB**
  (measured gap 6.0 dB), on Day-05 **+7.0 dB** (measured gap 7.0 dB),
  on Day-06 **+7.2 dB** (measured gap 7.2 dB), on Day-07 **+7.6 dB**
  (measured gap 7.6 dB), on Day-08 **+7.4 dB** (measured gap 7.4 dB),
  on Day-09 **+7.3 dB** (measured gap 7.3 dB) — measure and match the
  same way here, do not apply any of these numbers blindly.

## Files

| Prefix | Kind | Count | Source |
|---|---|---|---|
| `char-##-*.mp3` | single character | 7 new (+ 1 reuse, see below) | narration recording |
| `word-##-*.mp3` | 2-char word | 3 (all new) | narration recording |
| `rev-##-*.mp3` | review answer (Bài 1) | 0 — none new | Day-09 clips, referenced only |
| `sent-##-*.mp3` | example sentence | 5 | narration recording |
| `gram-##-*.mp3` | grammar example (正在/在 + 离合动词） | 9 | narration recording |
| `scr-##-*.mp3` | scramble target (gram-scr-2 + Bài 6) | 5 | narration recording |
| `read-passage-*.mp3` | reading passage (Bài 7), ONE file | 1 | narration recording |
| `dlg-##-ming.mp3` / `dlg-##-hong.mp3` | dialogue line (Bài 8) | 11 (all new) | dialogue recording |

`manifest.json` is the frozen inventory: every clip's filename, Chinese text,
kind, and speaker. `Day-10.html` will embed the same text→file map as
`DAY10_AUDIO` (mirroring `DAY09_AUDIO` in Day-09.html).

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

Every Day-10 clip text was checked against the
day01/day02/day03/day04/day05/day06/day07/day08/day09 manifests. Five texts
already exist as verified files — the page map points at them, no new
recording:

| Answer / char | Page map points at | Why it matches |
|---|---|---|
| 发 (char-07) | `audio/day06/char-06-fa.mp3` | Day-06's isolated 发, verified tone 1 — BUT a **marginal pass**: loud-core F0 monotone decline 150→145→138→133→130 Hz, no end rise (Day-06 README). Accepted on Day-06 as the citation form. Reused per the reuse rule (same text, same voice); flag if a fresh take sounds clearly better at generation time. |
| 需要 (Bài 1 rev-1) | `audio/day09/word-01-xuyao.mp3` | Day-09 word |
| 应该 (Bài 1 rev-3) | `audio/day09/word-02-yinggai.mp3` | Day-09 word |
| 种 (Bài 1 rev-4) | `audio/day09/char-07-zhong.mp3` | Day-09 char (itself a cut from scr-03, F0 dip 182→166, rise to 198, spectrum-confirmed) |
| 注册 (Bài 1 rev-5) | `audio/day09/word-03-zhuce.mp3` | Day-09 word |

Day-10's Bài 1 review answers are Day-09's words and need NO new files:
the page map points them at the `audio/day09/` clips (same reuse rule as
Day-09's review pointing at Day-08, Day-08's at Day-07, Day-07's at Day-06,
Day-06's at Day-05, Day-05's at Day-04, Day-04's at Day-03).
一……就…… (Bài 1 rev-2) has NO clip: it is a pattern, not a contiguous
word — same as Day-09.

## Notes / differences vs Day-09

- Day-10 has 5 new words (打针 · 蛋糕 · 第 · 度 · 发烧） → 8 distinct
  characters (打 针 蛋 糕 第 度 发 烧）. The single-character words 第/度
  use the char clips — no separate word files for them (the page map is
  text→file, so one file serves both), same rule as Day-09's 种, Day-08's
  下, Day-07's 卡/能, Day-06's 得/发, Day-05's 新/站 and Day-04's 山.
- 发 is a REUSE, not a new char clip (see table above) — Day-10 is the
  second day whose new-char set reuses an earlier day's char file (Day-09
  reused 一 from Day-05). The manifest therefore has NO char-07 file;
  the page map points speak('发') at `audio/day06/char-06-fa.mp3`.
- `sent` = the 5 example sentences from the word sections, as on
  Day-01/02/04/05/06/07/08/09. Two of them are also Bài 2 listening items
  (Câu 1 孩子生病了，医生给他打针。, Câu 2 我是第一个到教室的。); the
  other 3 still have their own 🔊 buttons.
- Bài 4 is the grammar point 正在 / 在 (đang diễn ra) with **5** examples
  (gram-01…05). It ALSO carries a 离合动词 (separable-verb) box with **4**
  more examples (gram-06…09: 他去医院打了针… / 他打了一针… /
  他发了烧… / 孩子发了高烧…), shown as gram-ex in the 打针/发烧 word
  sections AND repeated in the Bài 4 box — classified as gram clips by
  the Day-06 precedent (its gram-06/07 担 sentences were shown in Bài 4
  AND repeated in the 担心 word section). Total gram = 9, the joint-highest
  with Day-08's 10.
- **Bài 4 HAS a scramble box again** (`gram-scr-2`, data-target
  老师在学校工作。) — Day-06/07 had one; Day-04/05/08/09 had none.
  By the Day-06/07 convention, the gram-scr-2 target is scr-01 in the
  manifest, and Bài 6's scr-1…4 are scr-02…05. Total scr = 5.
- scr-02's data-target in the HTML literally contains spaces after the
  commas: "孩子发了烧， 医生给他打了针， 今天没有去学校。" — the word
  bank even has " " space tokens. The manifest records the text verbatim
  (with spaces); generate the sentence as written, and at Whisper
  verification strip spaces before comparing (spaces do not change the
  pronunciation).
- The Bài 5 "Nghe cả đoạn" button concatenates the 5 sent sentences; like
  Day-01/02/04/05/06/07/08/09 it needs NO extra clip — the page splits it
  and plays the 5 sent files in sequence.
- The dialogue has **11 turns** (Day-02/04 had 9, Day-06/07/08 had 8,
  Day-05/09 had 16), **starting on 小红 and ending on 小红**
  (hong/ming alternating; Day-05/06/07/08/09 also ended on 小红, but all
  of them started on 小明 — Day-10 is the first to START on 小红）.
  Turns 8 and 11 keep the colloquial particles **啊** / **呀** verbatim:
  …我很喜欢**啊** and …谢谢你来看我**呀** (like Day-09's 呀/啊 in turns
  4/12 and Day-08's 呀 in turns 6/8).
- The read passage (Bài 7) is **5 chunks** (CHUNK_DATA['read'], chunks 0–4,
  54 Chinese characters / 64 incl. punctuation — the shortest passage
  since Day-08's 63; Day-09's was 10 chunks / 205). It is still recorded
  as ONE continuous file — do NOT record the 5 chunks separately. Its
  first chunk is 孩子发烧了，医生给他打针。, hence the file name
  `read-passage-hai-zi-fa-shao-le-yi-sheng-gei-ta-da-zhen.mp3`. Note chunk 1
  (孩子**发烧**了…) differs from sent-01 (孩子**生病**了…); chunk 2
  (他发烧了，不能去学校。) is identical to sent-05 — that is fine, the
  passage is one file either way.
- **Bài 7 has ONE "Nghe đoạn này" section button** (like Day-08, not
  three like Day-09/Day-05, not two like Day-06/07):
  `playChunked('read', 0.88, 0, 4)`. At rebuild time, reuse the
  Day-08 approach: Whisper word-timestamps on the finished read-passage
  file to build DAY10_READ_OFFSETS (one offset per chunk, 5 entries),
  plus a `day10PlayOne` endAt (ontimeupdate stop); for the sole range,
  endAt is effectively EOF.
- Filename note: the 8 chars share no toneless pinyin
  (da/zhen/dan/gao/di/du/fa/shao are all distinct), so no tone-number
  suffix is needed — unlike Day-01's `rev-01-tian1` / `rev-03-tian2` and
  Day-02's `char-02-bian` / `char-04-bian4`. (发 fā shares toneless "fa"
  with Day-06's char-06-fa — that IS the same file being reused, not a
  collision.)
- The voice-picker rows and "Nghe thử" preview button
  (`previewCommonVoice`, phrase 你好，很高兴认识你。) were REMOVED in
  Day-01's rebuild and need the same treatment here — no clip for that
  phrase.
- Flashcards (20 words from earlier lessons) have no audio on
  Day-01/02/04/05/06/07/08/09 either; no clips for them. The stroke quiz
  (`speak(ch)`) reuses the char clips — no extra files. The Bài phụ
  pinyin quiz has no audio.
- Minor: the file's own `<title>` / `<h1>` say "Day 10 (Bài 3)" — that is
  the file as written; the rebuild keeps everything else identical, do
  NOT "fix" the title.

## Credit estimate

Calibrated on Day-01's actuals (355 credits total), Day-02's (306),
Day-04's (~313), Day-05's (~670), Day-06's (~532), Day-07's (~520),
Day-08's (~364) and Day-09's (~727): narration cost exactly the count of
non-whitespace characters; dialogue cost ≈ the count of Chinese characters.

- Narration, 30 lines: char 7 + word 6 + sent 56 + gram 83 + scr 110
  + read 64 = **326 credits**.
- Dialogue, 11 new turns: 220 Chinese characters → **~220 credits**.
- **Total ≈ 546 credits.** Balance 3,084 − 546 ≈ **2,538 after Day-10**.
- If any single character needs a v3 retake (see below), add ~1
  credit per retaken line.
- Runway note: at ~350–730 credits per lesson, 2,538 credits after Day-10
  cover roughly 4–5 more lessons (Day-11…Day-14/15). Per Anh's decision
  (2026-12-09 21:15), when credit runs out, WAIT until next month or until
  he creates a new account — do NOT top up / buy Creator.

## Verification notes (for install time)

- Check every generated file with Whisper against its expected text before
  installing, as on Day-01/Day-02/Day-04/Day-05/Day-06/Day-07/Day-08/Day-09.
- Single characters need a TONE check (Whisper's toneless match cannot
  catch a wrong tone — that is how Day-01's 方 slipped through). Expected
  tones: 打 dǎ 3 (dipping), 针 zhēn 1 (flat-high), 蛋 dàn 4 (falling),
  糕 gāo 1 (flat-high), 第 dì 4 (falling), 度 dù 4 (falling),
  烧 shāo 1 (flat-high). (发 fā 1 is a reuse — already verified on Day-06,
  marginal pass, monotone decline 150→130 Hz.) Compare F0 against the
  tone-1 control 边 (~132–137 Hz, flat), the tone-2 control 环 (rising
  107→180 Hz), the tone-3 control 野 (dip-rise 140→102→143 Hz) and the
  tone-4 control 市 (falling 203→103 Hz).
- Known v4 pitfall: isolated single characters can misread their tone on
  Eleven v4 — 方 → fàng, 东 → dòng, 商 → shàng, 野 → tone-4-like,
  新 → xìn, 充 → chuàng, 担 → dàn, 心 → xìn, 卡 → no dip-rise,
  能 → tone 3, 容 → tone 3, 网 → half-third (17 attempts, installed as a
  marginal pass on Day-08), 法 → monotonic fall, 应 → falling, 该 →
  falling, 种 → half-third — all caught by F0 and fixed with an Eleven
  **v3** take (方/东/商/新/充/担 on the first or second v3 try; 卡 on the
  second v3 try, marginal; 法 on the first v3 try, marginal; 应 on the
  second v3 try; 该 on the first v3 try) or by extraction (心 from
  sent-02, 能 from the read passage, 容 from word-02, 种 from scr-03).
  **打 (tone 3) is the highest-risk char here** — the only tone-3 char on
  Day-10, and v4 has failed every tone-3 isolated char's dip-rise at least
  once (卡, 网, 种). If it fails on v4, retry on v3 (2 fresh takes; if those
  fail, pull the Gen-2 takes from History before generating more). If
  isolated takes keep failing, try the extraction route (see "How the clips
  are made" above). Extraction sources for 打 on Day-10: sent-01
  (…给他打针), gram-06/07 (…打了针 / 打了一针), scr-02 (…给他打了针),
  scr-05 (…给孩子打针), dialogue turns 3/5/10 (…应该打针 / …去打针).
  WARNING from the Day-08 网 lesson: every in-context 网 was ALSO
  half-third, so an in-context 打 may be half-third too — check F0 +
  spectrum before installing any cut, and do NOT install a half-third take
  without an explicit decision.
- The three tone-1 chars (针/糕/烧） are the next-highest risk: v4 misread
  tone-1 chars before (新 → xìn, 充 → chuàng, 担 → dàn, 心 → xìn, 应/该 →
  falling), though Day-08's 输/微 passed on v4 and Day-09's 需 passed on
  v4. v3 fixed most tone-1 failures. Tone-4 chars (蛋/第/度） have been
  reliable so far — falls are easy for the model.
- Check the 2-char words with Whisper + F0 the same way, not just the
  single characters (田野 was misread on v4/v3 as 便宜/天涯; 一定
  failed 9 isolated takes before extraction solved it).
- Measure Yu-Ting dialogue loudness and raise to match Evan Zhao (Day-01:
  +7.0 dB; Day-02: +6.7 dB after measuring a 6.2 dB gap; Day-04: +6.7 dB
  after measuring a 6.0 dB gap; Day-05: +7.0 dB after measuring a 7.0 dB
  gap; Day-06: +7.2 dB after measuring a 7.2 dB gap; Day-07: +7.6 dB
  after measuring a 7.6 dB gap; Day-08: +7.4 dB after measuring a 7.4 dB
  gap; Day-09: +7.3 dB after measuring a 7.3 dB gap) with a soft limiter
  — measure first, do not apply any of these numbers blindly.

## Reuse for later days

A word/sentence already recorded here can be referenced from another day's
page instead of re-recording: copy the file (or point at
`../day10/<file>`) and add the text→file entry to that day's map.
Keep the same naming scheme (`<kind>-##-<slug>.mp3`) and the same manifest
format so every day stays consistent.

**Batch 1 verification (2026-12-10 10:45, Whisper base + small + F0): 14/15 PASS, installed, md5-verified.**
| File | Expected | Heard | F0 | Verdict |
|---|---|---|---|---|
| char-01-da 打 | dǎ (3) | 打/答(T2) | Falls 182→98 monotonic, no rise in loud vowel at 25/35/50 ms; tail values scattered, no sustained rise | ❌ FAIL — v3 retake needed |
| char-02-zhen 针 | zhēn (1) | 真 (homophone) | Loud core flat 147–152 Hz | ✅ PASS |
| char-03-dan 蛋 | dàn (4) | done (EN artifact) | Clean fall 234→104; vowel /a/ spectrum matches 蛋 in 蛋糕 (F1 ~600–756 vs ~539–713 Hz) | ✅ PASS |
| char-04-gao 糕 | gāo (1) | GO/高(small) | Loud core flat 140–142 Hz ~200 ms | ✅ PASS |
| char-05-di 第 | dì (4) | 第 | Falls 212→100 | ✅ PASS |
| char-06-du 度 | dù (4) | 杜 (homophone) | Falls 225→97 | ✅ PASS |
| char-08-shao 烧 | shāo (1) | 稍 (homophone) | Voiced core flat ~140–146 Hz | ✅ PASS |
| word-01-dazhen 打针 | dǎzhēn | 大针/大真 | 1st syll. falls 133→101 = correct half-third (T3 before T1), NOT T4 (T4s in this batch start 212–234 Hz); 2nd syll. flat 149→167 (T1) | ✅ PASS (half-third is correct connected speech here) |
| word-02-dangao 蛋糕 | — | 蛋糕 exact | — | ✅ PASS |
| word-03-fashao 发烧 | — | 發售/发烧(small) | — | ✅ PASS |
| sent-01…03, 05 | — | exact | — | ✅ PASS |
| sent-04 | 今天三十度，很热。 | 今天30度很热 | — | ✅ PASS (digit rendering only) |
Batch 1 used 69 credits; balance ~3,015 after it.
**Day-10 status: 14/41 clips present** (char-07 发 reuses Day-06). Missing: char-01-da (v3 retake) + batch 2 (gram/scr/read-passage) + dlg-01…dlg-11.

**Batch 2 verification (2026-12-10 10:55, Whisper base + small recheck): 15/15 PASS, installed, md5-verified.**
gram-01, 02, 04, 05, 06, 07 exact on base. gram-03/08, scr-02, read-passage: base "mismatches" were only TRAD-map gaps (網/燒/沒/醫/媽/覺 missing from the map) — small exact. gram-09: base heard 高免, small heard 高烧 exactly (base error). scr-04: 38度 is Whisper digit rendering (same as sent-04 "30"), small exact. 他/她 homophones folded. Batch 2 used 259 credits; balance 2,756 after it.

**Day-10 status: 29/41 clips present** (batch 1: 14, batch 2: 15; char-07 发 reuses Day-06). Missing: char-01-da (v3 retake in progress) + dlg-01…dlg-11 (dialogue in progress).

**Final verification (2026-12-10 11:10, Whisper base + small recheck + F0): 40/41 present.**
- char-01-da 打: v3 take 1 PASS — F0 dips 147→99.5 Hz then rises sustained to 121.3 Hz (+21 Hz over ~80 ms at 68–100% energy); spectrum confirms dip 103.5 Hz → rise 119.1 Hz. (v3 take 2 monotonic fall 160→139, FAIL.) Installed, md5-verified.
- Dialogue 10/11 PASS, installed, md5-verified. Voice check medF0: ming 128–178 Hz, hong 220–264 Hz, correct per turn. Particles 啊 (turn 8) and 呀 (turn 11) confirmed by small model. Base "mismatches" were TRAD-map gaps (別/謝/針/歡/幾) or homophones (在家/再加); small confirmed exact incl. 第几次 (turn 7).
- **dlg-10-ming NOT installed — audio says 早点睡觉, text says 早点儿睡觉.** Both Whisper base + small heard 早点 (no 儿); 点 segment only 0.16 s (normal syllable length, no rhotic tail); F3 check inconclusive. Needs one regeneration of turn 10, then verify + install + re-measure loudness.
- Loudness: ming mean −16.5 dBFS, hong mean −23.9 dBFS (gap 7.4 dB) → hong +7.4 dB, alimiter 0.98 → hong mean −16.8 dBFS, residual gap ~0.7 dB, peaks ≤0.98, no clipping. All 6 re-encoded hong files re-verified PASS.
- This job used 221 credits; balance 2,535 after it. Day-10 total ≈ 549 credits (69 + 259 + 221).

**Day-10 status: 40/41 clips present** (char-07 发 reuses Day-06). Missing only dlg-10-ming (awaiting regeneration).

**dlg-10-ming regeneration (2026-12-10 11:07, v4 Evan Zhao, ~23 credits): 儿 STILL ABSENT — NOT installed.**
New take (-43, 89,243 B): Whisper base + small both hear 早点睡觉 (no 儿), same as rejected take. 点 segment 0.14 s (rejected: 0.16 s) — no lengthening; F3 in the 点儿 region stays 2772–3210 Hz in the vowel core, no rhotic lowering (r-colored vowel would drop F3 to ~1500–2000 Hz); 点 ends 2.78 s and 睡 starts 2.78 s — no tail at all. Browser's own playback transcript of Gen 1 and Gen 2 also showed no 儿. Day-10 remains 40/41; only dlg-10-ming.mp3 missing. Balance ~2,512.

**dlg-10-ming takes 3–4 (2026-12-10 11:11, v4 Evan Zhao, ~46 credits): 儿 STILL ABSENT in both — NOT installed.**
Try 1 (-44) and try 2 (-45), both 91,751 B, 4.68 s: Whisper base + small both hear 早点睡觉 (no 儿). 点 segment 0.14 s in both (real 点儿 ~0.25–0.35 s); F3 in the 点儿 region stays 2727–3476 Hz (try 1) / 2759–4145 Hz (try 2) — one isolated frame at 1807 Hz in try 1, no sustained rhotic lowering to ~1500–2000 Hz; 点 ends exactly where 睡 starts, no tail. That is 4 takes of this turn all dropping the 儿 (original -41, regen -43, -44, -45). Day-10 remains 40/41; only dlg-10-ming.mp3 missing. Balance ~2,466.

**dlg-10-ming v3 take (-46, 2026-12-10 11:13, ~23 credits): 儿 STILL ABSENT — NOT installed. Day-10 remains 40/41.**
Whisper base: "我喝茶你喝水吧早点睡觉明天去打针" (no 好, no 儿); small: "哦 我喝茶 你喝水吧 早点睡觉 明天去打针". 点 2.96–3.10 s = 0.14 s (real 点儿 ~0.25–0.35 s); F3 in 点 region 3007/4025/4190/4478 Hz, no lowering to ~1500–2000 Hz; 睡 starts exactly at 点 end, no tail. Second defect: opening 好 likely dropped/garbled — single ~0.15 s burst at 0.00–0.15 s then 0.3 s silence, vs v4 original's clear 好 (Whisper heard 好 in the v4 original). 5 takes now (4 v4 + 1 v3) all drop the 儿. Balance ~2,443 after unsettled credits settle.
Next: generate just 早点儿 as a standalone clip and splice it into the otherwise-good v4 original (-41), replacing its 早点 segment (validated method: decode to wav, cut in numpy, 15 ms fades, libmp3lame). No earlier installed clip contains 点儿 — only 哪儿/这儿/那儿/玩儿 (e.g. Day-01 dlg-01-ming, Day-02 dlg-01-ming) — so no direct 儿 donor exists.

**dlg-10-ming splice (2026-12-10 11:17): PASS, installed, md5-verified — 41/41 clips present.**
Five full-turn takes (4 v4 + 1 v3) all dropped the 儿 (点 0.14–0.16 s, F3 2700–4500 Hz, no lowering; v3 also dropped opening 好). Standalone 早点儿 take 1 (-47) DID have a real 儿: 点儿 ~0.24 s, F3 falls 3200→1894 Hz in the tail (rhotic range ~1500–2000 Hz); take 2 similar (F3 tail ~2017–2042 Hz). Spliced take 1's 早点儿 (0.10–0.53 s, gain 0.844 to match original 早点 RMS) into the otherwise-good v4 original (-41), replacing [2.53, 2.78], 15 ms crossfades at both joins (numpy cut, libmp3lame 128k). Spliced file 4.70 s, peak 0.821: Whisper small hears the full turn exactly incl. 早点儿睡觉 (base normalizes 儿 away — known caveat); F3 in spliced tail 1896 Hz, matching standalone 1894 Hz; speech loudness −15.1 dBFS vs other ming turns −13.3…−14.6, in line. Day-10 audio complete: 41/41.
