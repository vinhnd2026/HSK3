# HSK3 Day-05 — Audio (ElevenLabs)

41 clips (all 41 to generate — no reuse copies), all ElevenLabs (model `eleven_v4`).

## Status (2026-12-09)

- Step 1 (inventory + generation prep) done: `gen-narration.txt` (25 lines),
  `gen-dialogue.json` (16 turns), `manifest.json` (41 clips), this README.
- Audio not yet generated. Balance on the "Alex" account before Day-05:
  **~6,054 credits** (displayed balance; it drifts a few credits between
  readings). Estimated cost below: **~649 credits**, balance after ≈ 5,405.

## Voices

- Narration (chars, words, sentences, grammar, scrambles, reading passage):
  **Evan Zhao** (male) — `audio/day05/*` except `dlg-*-hong.mp3`.
- Dialogue (Bài 8, 16 turns): 小明 = **Evan Zhao**, 小红 = **Yu-Ting** (female).
  On Day-01 the Yu-Ting clips were raised **+7.0 dB with a soft limiter**,
  on Day-02 **+6.7 dB** (measured gap 6.2 dB), on Day-04 **+6.7 dB**
  (measured gap 6.0 dB) — measure and match the same way here, do not
  apply any of these numbers blindly.

## Files

| Prefix | Kind | Count | Source |
|---|---|---|---|
| `char-##-*.mp3` | single character | 7 (all new) | narration recording |
| `word-##-*.mp3` | 2-char word | 3 (all new) | narration recording |
| `rev-##-*.mp3` | review answer (Bài 1) | 0 — none new | Day-04 clips, referenced only |
| `sent-##-*.mp3` | example sentence | 5 | narration recording |
| `gram-##-*.mp3` | grammar example (过) | 5 | narration recording |
| `scr-##-*.mp3` | scramble target (Bài 6) | 4 | narration recording |
| `read-passage-*.mp3` | reading passage (Bài 7), ONE file | 1 | narration recording |
| `dlg-##-ming.mp3` / `dlg-##-hong.mp3` | dialogue line (Bài 8) | 16 (all new) | dialogue recording |

`manifest.json` is the frozen inventory: every clip's filename, Chinese text,
kind, and speaker. `Day-05.html` will embed the same text→file map as
`DAY05_AUDIO` (mirroring `DAY01_AUDIO` in Day-01.html).

## How the clips are made

1. `gen-narration.txt` — the 25 narration texts to generate, one per line, in
   order. Generate EACH line as its OWN file in ElevenLabs Text-to-Speech
   (Evan Zhao, eleven_v4), one line at a time. Do NOT paste all lines in
   one generation and do NOT slice a long file: the sliced version left
   stray sounds and clipped single syllables on Day-03.
2. `gen-dialogue.json` — the 16 dialogue turns. Paste into ElevenLabs
   Dialogue mode (one speaker card per turn, ming = Evan Zhao,
   hong = Yu-Ting, no voice tags). No turn is a copy — all 16 are new.

## Reuse (copies — do not regenerate)

No reuse copies on Day-05: every clip text was checked against the
day01/day02/day03/day04 manifests and none matches an already-recorded
file — not even a dialogue turn (Day-05's dialogue is all new, unlike
Day-04's turn 1 which copied Day-02's dlg-01-ming).

Day-05's Bài 1 review answers are Day-04's words and need NO new files:
the page map points them at the `audio/day04/` clips (same reuse rule as
Day-02's review pointing at Day-01, Day-04's at Day-03):

| Answer | Page map points at |
|---|---|
| 山 | `audio/day04/char-01-shan.mp3` |
| 商店 | `audio/day04/word-01-shangdian.mp3` |
| 生活 | `audio/day04/word-02-shenghuo.mp3` |
| 田野 | `audio/day04/word-03-tianye.mp3` |
| 西边 | `audio/day04/word-04-xibian.mp3` |

## Notes / differences vs Day-04

- Day-05 has 5 new words (小学 · 新 · 新鲜 · 一定 · 站) → 7 distinct
  characters (小 学 新 鲜 一 定 站). The single-character words 新 and 站
  use the char clips — no separate word files for them (the page map is
  text→file, so one file serves both), same rule as Day-04's 山.
- `sent` = the 5 example sentences from the word sections, as on Day-01/02/04.
  Two of them are also Bài 2 listening items (Câu 1 我妹妹在小学学习。,
  Câu 2 这里的鱼很新鲜。); the other 3 still have their own 🔊 buttons.
- Bài 4 is the grammar point 过 (experience — Day-04 was 着) with **5**
  examples (same count as Day-04).
- Bài 6 has 4 scramble targets (same as Day-01/04). Like Day-04, Day-05
  has NO second scramble box in Bài 4 — the string `gram-scr` does not
  occur anywhere in Day-05.html, so there is no `scr-05`.
- The Bài 5 "Nghe cả đoạn" button concatenates the 5 sent sentences; like
  Day-01/02/04 it needs NO extra clip — the page splits it and plays the 5
  sent files in sequence.
- The dialogue has **16 turns** (Day-02/04 had 9), ming/hong alternating,
  **ending on 小红** (Day-02/04 ended on 小明). Turns 12 and 14 keep the
  colloquial particles verbatim: 那里的环境很好**哇** and …我很喜欢那里的
  生活**呀** (like Day-02's 去哇 in turn 8, Day-04's 哇/呀 in turns 4/6).
- The read passage (Bài 7) is **NOT** the Bài 5 passage: Bài 5's passage
  is the 5 sent sentences, but Bài 7's passage is a longer 9-sentence
  summary passage (CHUNK_DATA['read'], chunks 0–8, 163 Chinese characters
  / 190 incl. punctuation — the longest read passage so far; Day-04's was
  5 chunks / 67 characters). It is still recorded as ONE continuous file
  — do NOT record the 9 chunks separately. Its first chunk is
  我的老家在南方的农村，那里有山，也有田野。, hence the file name
  `read-passage-wo-de-laojia-zai-nanfang-de-nongcun.mp3`.
- Filename note: the 7 chars share no toneless pinyin
  (xiao/xue/xin/xian/yi/ding/zhan are all distinct), so no tone-number
  suffix is needed — unlike Day-01's `rev-01-tian1` / `rev-03-tian2` and
  Day-02's `char-02-bian` / `char-04-bian4`.
- The voice-picker rows and "Nghe thử" preview button
  (`previewCommonVoice`, phrase 你好，很高兴认识你。) were REMOVED in
  Day-01's rebuild and need the same treatment here — no clip for that
  phrase.
- Flashcards (20 words from earlier lessons) have no audio on Day-01/02/04
  either; no clips for them. The stroke quiz (`speak(ch)`) reuses the
  char clips — no extra files.

## Credit estimate

Calibrated on Day-01's actuals (355 credits total), Day-02's (306) and
Day-04's (~313): narration cost exactly the count of non-whitespace
characters; dialogue cost ≈ the count of Chinese characters.

- Narration, 25 lines: char 7 + word 6 + sent 37 + gram 39 + scr 92
  + read 190 = **371 credits**.
- Dialogue, 16 new turns: 278 Chinese characters → **~278 credits**.
- **Total ≈ 649 credits.** Balance 6,054 − 649 ≈ **5,405 after Day-05**.
- This is the most expensive lesson so far (Day-04 was ~313): the dialogue
  is 16 turns instead of 9 and the read passage is 190 characters instead
  of 67. If any single character needs a v3 retake (see below), add ~1
  credit per retaken line.

## Verification notes (for install time)

- Check every generated file with Whisper against its expected text before
  installing, as on Day-01/Day-02/Day-04.
- Single characters need a TONE check (Whisper's toneless match cannot
  catch a wrong tone — that is how Day-01's 方 slipped through). Expected
  tones: 小 xiǎo 3 (dipping — low onset, dip, then rise; the half-third
  tone, a low fall with no final rise, was accepted for Day-02's 老),
  学 xué 2 (rising), 新 xīn 1 (flat-high), 鲜 xiān 1 (flat-high),
  一 yī 1 (flat-high in isolation), 定 dìng 4 (falling),
  站 zhàn 4 (falling). Compare F0 against the tone-1 control 边
  (~132–137 Hz, flat), the tone-2 control 环 (rising 107→180 Hz) and the
  tone-4 control 市 (falling 203→103 Hz).
- Known v4 pitfall: isolated single characters can misread their tone on
  Eleven v4 — 方 → fàng, 东 → dòng, 商 → shàng, 野 → tone-4-like — all
  caught by F0 and fixed with an Eleven **v3** take (方/东/商 on the first
  or second v3 try; 野/田野 took 9 attempts in total across v4, v3 and
  History Gen-2 takes). If any Day-05 char misreads on v4, retry it on v3
  (2 fresh takes; if those fail, pull the Gen-2 takes from History before
  generating more).
- The word 田野 was also misread on v4/v3 (heard as 便宜/天涯) — check
  Day-05's two-character words with Whisper + F0 the same way, not just
  the single characters.
- Measure Yu-Ting dialogue loudness and raise to match Evan Zhao (Day-01:
  +7.0 dB; Day-02: +6.7 dB after measuring a 6.2 dB gap; Day-04: +6.7 dB
  after measuring a 6.0 dB gap) with a soft limiter — measure first, do not
  apply any of these numbers blindly.

## Reuse for later days

A word/sentence already recorded here can be referenced from another day's
page instead of re-recording: copy the file (or point at
`../day05/<file>`) and add the text→file entry to that day's map.
Keep the same naming scheme (`<kind>-##-<slug>.mp3`) and the same manifest
format so every day stays consistent.

## Verification status (2026-12-09 22:08 +07, after retries + dialogue)

40/41 clips installed and verified. Only missing: `word-03-yiding.mp3`.

- Batch 1 (13/15): char-01-xiao ✓ (tone-3 low dip, Whisper 笑 = tone-4-default
  bias, F0 decisive), char-02-xue ✓ (rising 104→157), char-04-xian ✓ (flat
  ~145–150), char-05-yi ✓ (flat ~131–138, F0 decisive), char-06-ding ✓
  (falling 188→98), char-07-zhan ✓ (falling 172→105), word-01-xiaoxue ✓,
  word-02-xinxian ✓, sent-01…05 ✓ (exact on both models).
- Batch 2 (10/10): gram-01…05 ✓, scr-01…04 ✓, read-passage ✓ (44.4 s, all
  9 sentences present; Whisper heard 做 for 坐 once — homophone zuò, input
  text was 坐地铁, generation reads the input text).
- V3 retries: char-03-xin ✓ INSTALLED from v3 take 1 (Whisper 新 on both
  models; F0 flat-high core 162–163 Hz = tone 1, tail rise 162→188 Hz is a
  v3 terminal-rise artifact also present, smaller, in the accepted 鲜 clip
  145→158 Hz; the failed v4 take fell 163→104 Hz). V3 take 2 heard as 请
  (qǐng, F0 dip-rise) — not used.
- word-03-yiding ✗ STILL MISSING — v4 take failed (heard 移動/痛, F0 flat
  ~117–126 / ~126–144 with a 150 ms gap between syllables) and BOTH v3
  takes failed: take 1 heard 一滴/一丁 (F0 syllable 1 falling 163→122,
  syllable 2 flat ~127 — should be yí rising + dìng falling); take 2 heard
  一天 / "It's Day" (F0 falling then flat ~120–127). Do NOT install any of
  these. Next step: pull the Gen-2 takes of these generations from History
  (free), or generate fresh takes (v3 or v4, or "一定。" with punctuation).
  Note the same word IS correctly recorded inside sent-04 你一定要来 and
  dlg-15 — but do not slice it out (slicing clips syllables).
- Dialogue 16/16 ✓: all turns verified with Whisper base + small
  (traditional→simplified normalized with opencc). Three ming turns passed
  erhua-tolerant only (Whisper drops 儿 in 哪儿; dlg-03 base heard 里 for
  离 while small heard 离 — complementary, both confirmed from the two
  models). Turn 12 哇 heard as 啊 — light-particle normalization, accepted
  like Day-02/04. Turn 14 呀 heard exactly.
- Dialogue loudness: ming −13.9 dBFS vs hong −20.9 dBFS before (gap 7.0 dB).
  Hong clips raised +7.0 dB with a soft limiter (linear below 0.95, tanh
  knee above); dlg-12 redone with knee 0.93, dlg-14 at +6.5 dB — both after
  the mp3 encode pushed a single sample to 1.0000. After: hong −14.9 dBFS,
  residual gap 1.0 dB (the limiter ate ~1 dB of RMS gain), all peaks
  0.94–0.99, zero samples ≥0.999. Re-encoded hong files re-verified with
  Whisper (7/8 exact on base; dlg-04 needed the small model — base heard
  李 for 离, small heard 离 exactly).
- Day-05.html NOT rebuilt yet (blocked on word-03-yiding). Do not commit
  until the rebuild is done.

## 一定 (word-03) — 9 failed attempts, 2026-12-09 22:14
Isolated 一定 never gets the right tones from the model: correct is yí (tone 2, rising) + dìng (tone 4, falling) — proven by the in-sentence 一定 in sent-04 and dlg-15, where F0 rises ~120→174 then falls from ~246. All isolated takes are fall-then-flat or flat-flat:
- v4 take: heard 移動/痛, flat F0, 150 ms gap between syllables
- v3 take 1: heard 一滴/一丁, F0 falls 163→122 then flat ~127
- v3 take 2: heard 一天/"It's Day", F0 falls then flat ~120–127
- Gen-2 of v3 take 1: Whisper 一定 but F0 identical to failed take 1 (163→122, flat 127) — lexicon bias, NOT a pass
- Gen-2 of v3 take 2: heard 一丁, F0 falls then flat
- Fresh v3 take 1: Whisper 一定 but F0 falls 145→124 then flat ~128 — same wrong shape
- Fresh v3 take 2: heard 一丁, F0 flat ~131–139
- 一定。 v3 take 1: heard 一天, F0 falls 145→119 then flat
- 一定。 v3 take 2: heard 哒哒, F0 flat
Do NOT install any of these. 一定 is heard correctly in 4 other places on the page (sent-04, scr-02, dlg-15, read passage). Awaiting Anh's decision: leave the word button silent, or accept the best take (fresh v3 take 1, heard as 一定 but flat tones). Do NOT slice 一定 out of a sentence file.
Balance after these attempts: 5,348 credits.

## 一定 (word-03) — SOLVED by extraction from sent-04, 2026-12-10 06:52
Isolated 一定 failed 9 times (v4, v3 x2, Gen-2 x2, fresh v3 x2, 一定。 x2): the model never produces the yí rise + dìng fall in isolation — always flat/falling. The [pause] method (Anh's idea: read it in context, then cut it out) gave clean boundaries but v3 still read 一 flat — the v3 "你[pause]一定[pause]要来。" file has 一 flat ~120 Hz, no rise, so it was NOT used.
Working solution: cut 一定 out of the already-verified v4 sent-04 (你一定要来。), where 一定 is correct. Cut [0.25, 0.70]: start in the natural ~50 ms silence gap after 你 (0.23–0.27 s), end before 要's vowel onset (its [a] formant ~750 Hz only appears at 0.83 s+). 15 ms fades both ends.
Verification of the installed word-03-yiding.mp3 (0.45 s):
- F0: rise 113→174 Hz (yí, tone 2) then fall 246→151 Hz (dìng, tone 4) — matches the in-sentence reference exactly.
- Spectrum: tail 0.60–0.70 s shows only 定's falling harmonics (~150 Hz), no 要 formants — no 要 in the clip.
- Whisper base + small both transcribe 一定要: this is language-model completion bias (一定要 is a very common phrase), NOT acoustic evidence — the F0 shows a single smooth fall with no pitch reset for a third syllable. Do not let Whisper's phrase completion override F0 + spectrum on isolated words.
Method lesson (Anh's "làm cả đoạn rồi cắt ra" idea): extracting from a v4 in-context recording works when (a) there is a real silence gap or energy dip at the cut points, (b) F0 of the cut matches the in-context reference, (c) spectrum confirms no neighbouring syllable leaked in. [pause] tags insert real silences on v3 (one of the two tags in the test file produced no gap — the first one — so check each gap). Single characters in a [pause] list may still misread tones on v4 — verify every cut clip.
Day-05 now 41/41 clips. Balance after the [pause] tests: 5,315 credits.

## Rebuild status (2026-12-10, commit pending)
Day-05.html rebuilt like Day-04 (3-way merge of the Day-04 rebuild onto
Day-05 + DAY05_AUDIO map from this manifest + 5 Bài 1 review entries
pointing at audio/day04/). 41/41 clips, zero speechSynthesis, mute key
hsk3-day05-muted, Pinyin button just "⌨️ Pinyin", one-line top bar.
Difference vs Day-04 template: Bài 7 has THREE "Nghe đoạn này" buttons
for chunk ranges (0,3), (4,7), (8,8) — Day-04 had one range covering the
whole passage, so its playChunked 'read' branch played the whole file.
Day-05 keeps per-section playback: DAY05_READ_OFFSETS (Whisper
word-timestamps on the 44.4 s file: 0, 5.0, 10.2, 16.0, 21.6, 27.0,
31.9, 37.1, 40.4) + day05PlayOne endAt (ontimeupdate stop) so each
button reads only its section; pause/resume keeps pos + endAt.
Local Playwright (range server): 19/20 + 5/5 checks pass at 1280/360/
320 px — mute + localStorage, 一定 → word-03-yiding.mp3, slow 0.6 →
sent-01, "Nghe cả đoạn" → sent-01, Bài 7 single file, section 3 seeks
~40.4 s and stops at file end, section 2 endAt 40.4, section 1 endAt
21.6, pause/resume keeps endAt, review 山 → Day-04 file, dialogue
dlg-01 start / pause keeps idx 0 / playDlgLine(2) → dlg-03-ming /
playDlgLine(15) → dlg-16-hong. Only page error is the known sandbox
quirk (jsdelivr ERR_TUNNEL_CONNECTION_FAILED → HanziWriter is not
defined), identical on the pristine original — not a regression.
