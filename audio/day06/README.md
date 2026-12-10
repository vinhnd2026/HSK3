# HSK3 Day-06 — Audio (ElevenLabs)

37 clips (all 37 to generate — no reuse copies), all ElevenLabs (model `eleven_v4`).

## Status (2026-12-10)

- Step 1 (inventory + generation prep) done: `gen-narration.txt` (29 lines),
  `gen-dialogue.json` (8 turns), `manifest.json` (37 clips), this README.
- Audio not yet generated. Balance on the "Alex" account before Day-06:
  **~5,315 credits** (displayed balance; it drifts a few credits between
  readings). Estimated cost below: **~506 credits**, balance after ≈ 4,809.

## Voices

- Narration (chars, words, sentences, grammar, scrambles, reading passage):
  **Evan Zhao** (male) — `audio/day06/*` except `dlg-*-hong.mp3`.
- Dialogue (Bài 8, 8 turns): 小明 = **Evan Zhao**, 小红 = **Yu-Ting** (female).
  On Day-01 the Yu-Ting clips were raised **+7.0 dB with a soft limiter**,
  on Day-02 **+6.7 dB** (measured gap 6.2 dB), on Day-04 **+6.7 dB**
  (measured gap 6.0 dB), on Day-05 **+7.0 dB** (measured gap 7.0 dB) —
  measure and match the same way here, do not apply any of these numbers
  blindly.

## Files

| Prefix | Kind | Count | Source |
|---|---|---|---|
| `char-##-*.mp3` | single character | 8 (all new) | narration recording |
| `word-##-*.mp3` | 2-char word | 3 (all new) | narration recording |
| `rev-##-*.mp3` | review answer (Bài 1) | 0 — none new | Day-05 clips, referenced only |
| `sent-##-*.mp3` | example sentence | 5 | narration recording |
| `gram-##-*.mp3` | grammar example (程度补语) | 7 | narration recording |
| `scr-##-*.mp3` | scramble target (Bài 4 + Bài 6) | 5 | narration recording |
| `read-passage-*.mp3` | reading passage (Bài 7), ONE file | 1 | narration recording |
| `dlg-##-ming.mp3` / `dlg-##-hong.mp3` | dialogue line (Bài 8) | 8 (all new) | dialogue recording |

`manifest.json` is the frozen inventory: every clip's filename, Chinese text,
kind, and speaker. `Day-06.html` will embed the same text→file map as
`DAY06_AUDIO` (mirroring `DAY05_AUDIO` in Day-05.html).

## How the clips are made

1. `gen-narration.txt` — the 29 narration texts to generate, one per line, in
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
2. `gen-dialogue.json` — the 8 dialogue turns. Paste into ElevenLabs
   Dialogue mode (one speaker card per turn, ming = Evan Zhao,
   hong = Yu-Ting, no voice tags). No turn is a copy — all 8 are new.

## Reuse (copies — do not regenerate)

No reuse copies on Day-06: every clip text was checked against the
day01/day02/day03/day04/day05 manifests and none matches an already-recorded
file — not even a dialogue turn (Day-06's dialogue is all new, unlike
Day-04's turn 1 which copied Day-02's dlg-01-ming).

Day-06's Bài 1 review answers are Day-05's words and need NO new files:
the page map points them at the `audio/day05/` clips (same reuse rule as
Day-05's review pointing at Day-04, Day-04's at Day-03):

| Answer | Page map points at |
|---|---|
| 小学 | `audio/day05/word-01-xiaoxue.mp3` |
| 新 | `audio/day05/char-03-xin.mp3` |
| 新鲜 | `audio/day05/word-02-xinxian.mp3` |
| 一定 | `audio/day05/word-03-yiding.mp3` (the extracted one — cut from sent-04) |
| 站 | `audio/day05/char-07-zhan.mp3` |

## Notes / differences vs Day-05

- Day-06 has 5 new words (充值 · 担心 · 得 · 发 · 服务) → 8 distinct
  characters (充 值 担 心 得 发 服 务). The single-character words 得 and 发
  use the char clips — no separate word files for them (the page map is
  text→file, so one file serves both), same rule as Day-05's 新/站 and
  Day-04's 山.
- `sent` = the 5 example sentences from the word sections, as on Day-01/02/04/05.
  Two of them are also Bài 2 listening items (Câu 1 我要给手机充值。,
  Câu 2 我今天得去学校。); the other 3 still have their own 🔊 buttons.
- Bài 4 is the grammar point 程度补语 (V + 得 + adj) with **7** examples
  (Day-05 had 5, Day-04 had 5). The two 担 sentences (gram-06/07) are shown
  as gram-ex in Bài 4 AND repeated in the 担心 word section (separable-verb
  examples) — same text, one clip each.
- **Bài 4 has a scramble box again** (`gram-scr-2`, data-target
  他学习得很好工作得非常好。) — Day-04/05 had none; Day-02 had one. It is
  scr-01 (numbered first because the box appears in Bài 4, before Bài 6).
  The 4 Bài 6 targets are scr-02…05. Total scr = 5.
- The Bài 5 "Nghe cả đoạn" button concatenates the 5 sent sentences; like
  Day-01/02/04/05 it needs NO extra clip — the page splits it and plays the
  5 sent files in sequence.
- The dialogue has **8 turns** (Day-05 had 16, Day-02/04 had 9), ming/hong
  alternating, **ending on 小红** (like Day-05; Day-02/04 ended on 小明).
  Turns 4 and 6 keep the colloquial particles verbatim: …我很喜欢商店**啊**
  and …给手机充值**呀** (like Day-05's 哇/呀 in turns 12/14).
- The read passage (Bài 7) is 8 chunks (CHUNK_DATA['read'], chunks 0–7,
  130 Chinese characters / 151 incl. punctuation — Day-05's was 9 chunks /
  163 characters). It is still recorded as ONE continuous file — do NOT
  record the 8 chunks separately. Its first chunk is
  我家在城市的北边，离小学很近。, hence the file name
  `read-passage-wo-jia-zai-chengshi-de-beibian.mp3`.
- **Bài 7 has TWO "Nghe đoạn này" section buttons** (not three like
  Day-05): `playChunked('read', 0.88, 0, 3)` and
  `playChunked('read', 0.88, 4, 7)` — Day-05 had (0,3), (4,7), (8,8).
  At rebuild time, reuse Day-05's range-offset approach: Whisper
  word-timestamps on the finished read-passage file to build
  DAY06_READ_OFFSETS (one offset per chunk, 8 entries), plus a
  `day06PlayOne` endAt (ontimeupdate stop) so each button reads only its
  section; pause/resume keeps pos + endAt. Record the measured offsets
  here once the file is verified.
- Filename note: the 8 chars share no toneless pinyin
  (chong/zhi/dan/xin/de/fa/fu/wu are all distinct), so no tone-number
  suffix is needed — unlike Day-01's `rev-01-tian1` / `rev-03-tian2` and
  Day-02's `char-02-bian` / `char-04-bian4`. (心 xīn shares toneless "xin"
  with Day-05's 新, but filenames live in different day folders — no
  collision.)
- The voice-picker rows and "Nghe thử" preview button
  (`previewCommonVoice`, phrase 你好，很高兴认识你。) were REMOVED in
  Day-01's rebuild and need the same treatment here — no clip for that
  phrase.
- Flashcards (20 words from earlier lessons) have no audio on Day-01/02/04/05
  either; no clips for them. The stroke quiz (`speak(ch)`) reuses the
  char clips — no extra files. The Bài phụ pinyin quiz has no audio.

## Credit estimate

Calibrated on Day-01's actuals (355 credits total), Day-02's (306),
Day-04's (~313) and Day-05's (~670): narration cost exactly the count of
non-whitespace characters; dialogue cost ≈ the count of Chinese characters.

- Narration, 29 lines: char 8 + word 6 + sent 39 + gram 62 + scr 97
  + read 151 = **363 credits**.
- Dialogue, 8 new turns: 143 Chinese characters → **~143 credits**.
- **Total ≈ 506 credits.** Balance 5,315 − 506 ≈ **4,809 after Day-06**.
- If any single character needs a v3 retake (see below), add ~1
  credit per retaken line.

## Verification notes (for install time)

- Check every generated file with Whisper against its expected text before
  installing, as on Day-01/Day-02/Day-04/Day-05.
- Single characters need a TONE check (Whisper's toneless match cannot
  catch a wrong tone — that is how Day-01's 方 slipped through). Expected
  tones: 充 chōng 1 (flat-high), 值 zhí 2 (rising), 担 dān 1 (flat-high),
  心 xīn 1 (flat-high), 得 děi 3 (dipping — the word-section reading; the
  gram examples use neutral de, but the char clip is děi), 发 fā 1
  (flat-high), 服 fú 2 (rising), 务 wù 4 (falling). Compare F0 against the
  tone-1 control 边 (~132–137 Hz, flat), the tone-2 control 环 (rising
  107→180 Hz) and the tone-4 control 市 (falling 203→103 Hz).
- Known v4 pitfall: isolated single characters can misread their tone on
  Eleven v4 — 方 → fàng, 东 → dòng, 商 → shàng, 野 → tone-4-like,
  新 → xìn — all caught by F0 and fixed with an Eleven **v3** take
  (方/东/商/新 on the first or second v3 try; 野/田野 took 9 attempts in
  total across v4, v3 and History Gen-2 takes). If any Day-06 char misreads
  on v4, retry it on v3 (2 fresh takes; if those fail, pull the Gen-2
  takes from History before generating more).
- The word 田野 was also misread on v4/v3 (heard as 便宜/天涯) — check
  Day-06's two-character words with Whisper + F0 the same way, not just
  the single characters. And 一定 failed 9 isolated takes on v4/v3
  (never produced the yí rise + dìng fall in isolation) before it was
  solved by cutting it out of the verified in-context sent-04 — if 担心
  or 服务 fails the same way, try the extraction route (see "How the
  clips are made" above) instead of burning more takes.
- Measure Yu-Ting dialogue loudness and raise to match Evan Zhao (Day-01:
  +7.0 dB; Day-02: +6.7 dB after measuring a 6.2 dB gap; Day-04: +6.7 dB
  after measuring a 6.0 dB gap; Day-05: +7.0 dB after measuring a 7.0 dB
  gap) with a soft limiter — measure first, do not apply any of these
  numbers blindly.

## Reuse for later days

A word/sentence already recorded here can be referenced from another day's
page instead of re-recording: copy the file (or point at
`../day06/<file>`) and add the text→file entry to that day's map.
Keep the same naming scheme (`<kind>-##-<slug>.mp3`) and the same manifest
format so every day stays consistent.

## Verification status — 2026-12-10 07:37 (36/37 clips)

Narration batch 1 (16 lines, v4, 45 credits): 13/16 passed and installed.
Batch 2 (13 lines, v4, 318 credits): 13/13 passed and installed.
Retries + dialogue job (14 files, 168 credits): v3 retakes ×6 + 8 dialogue
turns on v4. Balance after the job: 4,784 credits.

### Single characters — v3 retakes (F0 decisive; Whisper's isolated-syllable
### character guess is unreliable — see Day-05 一定 lesson)
Controls: tone-1 边 flat ~134 Hz; tone-4 市 falling 203→103 Hz;
tone-2 环 rising 107→180 Hz; tone-3 野 dip-rise 140→102→143 Hz.
F0 checked at 3 frame/threshold settings (0.03/0.08, 0.04/0.10, 0.06/0.10)
— shapes identical at all three.

- char-01-chong 充 (chōng, tone 1): v4 had read chuàng (tone 4, F0 188→99).
  v3 take 1 INSTALLED: F0 core flat 142–148 Hz (first 348/174 frames are
  onset octave artefacts, RMS 0.05–0.12). Base heard 床, small heard 衝
  (chōng, tone 1). v3 take 2 also passed (flat 160–168 Hz, small heard 充)
  but was not needed. Re-verified from the installed path: same flat F0.
- char-03-dan 担 (dān, tone 1): v4 had read dàn (tone 4, F0 142→99).
  v3 take 1 INSTALLED: F0 145→155→151 — flat with a mild +10 Hz arch
  (~1.2 semitones), not a tone-4 fall and far below a tone-2 rise
  (107→180). Base + small heard 'done'/'完' — meaningless isolated
  guesses; F0 decisive. v3 take 2 also passed (flat 131–142 Hz).
  Re-verified from the installed path: same F0.
- char-04-xin 心 (xīn, tone 1): v4 had read xìn (tone 4, F0 170→94).
  BOTH v3 takes FAILED — NOT installed. Day-06 is 36/37; this is the
  only missing clip.
  - v3 take 1: loud-core F0 (RMS≥0.25) 170→152→144→142→139→138→137
    →138→139→140→143→145→148→152 — a clear dip-rise (U-shape):
    dip ~33 Hz from onset, then a real rise 137→152 Hz (+15 Hz,
    ~1.8 semitones) in the last 70 ms at solid energy (RMS 0.27–0.37).
    Base AND small both heard 行 (xíng, tone 2). Not a flat tone 1.
  - v3 take 2: loud-core F0 falls 126→115 then flat 115–121 —
    tone-3-like dip. Base AND small both heard 请 (qǐng, tone 3).
  - Contrast with installed tone-1 发 (char-06-fa, marginal pass):
    loud-core F0 150→145→138→133→130 — monotone decline, no end rise.
  - Next options (parent to decide, no browser work done here):
    History Generation-2 of v3 take 1, or extract 心 from an in-context
    v4 sentence (Day-06 sent-02 别担心，我很好。 contains 心 with the
    correct tone in context — same extraction method as Day-05 一定,
    cut at a silence gap + verify F0 + spectrum), or fresh v3 takes.

### Dialogue (8 turns, v4, single-voice; ming = Evan Zhao, hong = Yu-Ting)
All 8 verified by Whisper base AND small (traditional→simplified
normalized), installed as dlg-01-ming … dlg-08-hong.
Voice check by median F0: ming 136–169 Hz (male), hong 229–271 Hz
(female) — correct voice per turn.
- dlg-04 turn 4 ends …我很喜欢商店啊。: base dropped the final 啊,
  small heard it (…商店啊!). The particle is in the audio; base's drop
  is a transcription artefact.
- dlg-06 turn 6 ends …充值呀。: base heard 充职 (homophone), small
  heard 充值呀 exactly.

### Dialogue loudness balance
Before: ming −16.3/−15.7/−15.7/−15.1 (mean −15.7 dBFS);
hong −24.2/−22.7/−22.3/−22.2 (mean −22.9 dBFS); gap 7.2 dB.
Hong raised +7.2 dB with soft limiter (knee 0.90), re-encoded 128k.
After: hong −17.5/−16.0/−15.6/−15.4 (mean −16.1 dBFS), peaks
0.92/0.97/0.97/0.96 — no clipping. Residual gap 0.4 dB.
Re-encoded hong files re-verified with Whisper base: all 4 texts intact
(dlg-04's 啊 again dropped by base only, as before — small had already
confirmed it pre-encode).

## 心 (char-04) — SOLVED by extraction from sent-02, 2026-12-10 07:47
Isolated 心 failed 6 times: v4 read xìn (tone 4, F0 170→94); v3 take 1 read xíng (tone 2, dip-rise 170→137→152); v3 take 2 read qǐng (tone 3, 126→115 flat); fresh v3 take 1 read qǐng (dip-rise 123→112.7→130.1); fresh v3 take 2 read xíng (dip-rise 125→110.3→122.1); Gen-2 of v3 take 1 read qǐng (dip-rise 158→120.3→131.1). Both Whisper models agreed on the wrong tone every time — v3 never produces a flat tone 1 for isolated 心.
Working solution: cut 心 out of the already-verified v4 sent-02 (别担心，我很好。), where 心 is correct in context. Cut [0.35, 0.62] with 15 ms fades. Boundaries: 担's vowel ends ~0.345 s; 心's [ɕ] fricative starts 0.355 s (HF/LF ratio jumps to 15.5, LF ~0.04); vowel onset 0.445 s; comma pause 0.60–1.06 s (energy ~0.00), so the end is clean — 我 starts at 1.07 s.
Verification of the installed char-04-xin.mp3 (0.27 s):
- F0: flat ~160 Hz through the vowel core (166.7→161.6→160.0×4→161.6→160.0→158.4), gentle final decline to 136.8 — tone 1, matching the 发 control (150→130 monotone decline) and 担's own 155–163 Hz in the same sentence. No dip below start level, no end rise.
- Spectrum: cut start (0.00–0.03 s) ratio 3.75 = fricative [ɕ] onset, no 担 vowel leaked in; vowel (0.10–0.20 s) ratio 0.09 = clean voiced vowel; tail ratio 0.05 = vowel decay, no 我.
- Whisper base heard 轻 (qīng, tone 1) and small heard 请 (qǐng, tone 3): isolated-syllable ambiguity again — the source window contains only the 心 syllable, so F0 + spectrum are decisive, as for Day-05's 一定.
Method lesson: when a single character keeps failing in isolation on both v4 and v3, extract it from a verified in-context sentence (same Day-05 一定 method). The cut needs a fricative/energy boundary at the start and a pause at the end; verify with F0 + spectrum, not Whisper alone.
Day-06 now 37/37 clips. Balance after the 心 job: 4,783 credits.

## Rebuild — Day-06.html file-based player, 2026-12-10 07:47
Rebuilt like Day-05 (commit 3029bc5) by 3-way merge of Day-05's rebuild
onto the original Day-06, then day05→day06 rename + Day-06 map.
DAY06_AUDIO: 42 entries — all 37 manifest clips + 5 Bài 1 review entries
pointing at audio/day05/ files (小学/新/新鲜/一定/站). No duplicate keys.
DAY06_DLG_FILES: 8 files (ming/hong alternating, ending hong).
DAY06_READ_FILE = audio/day06/read-passage-wo-jia-zai-chengshi-de-beibian.mp3
(own 8-sentence passage, 35.2 s — NOT copied from another day; the merge
initially carried Day-05's filename under a day06/ prefix and it was caught
by the static assertion and fixed).
Bài 7 has TWO "Nghe đoạn này" buttons (ranges (0,3) and (4,7) over 8
chunks), not three like Day-05. Range playback reuses Day-05's mechanism:
DAY06_READ_OFFSETS = [0, 3.4, 7.76, 12.06, 16.1, 20.72, 25.58, 30.46]
(Whisper small word-timestamps on the 35.2 s file) + day06PlayOne endAt
(ontimeupdate stop). Section 1 endAt = 16.1 (sentence 3 ends 15.66, next
starts 16.1 — clean gap); section 2 starts 16.1, endAt null (plays to EOF).
"Nghe lại từ đầu" / ▶️ / "Nghe chậm" (no range) still play the whole passage.
Mute localStorage key hsk3-day06-muted; speaker icon kept, grey when muted;
Pinyin button only "⌨️ Pinyin"; one-line top bar; voice pickers and
"Nghe thử" previews removed; zero speechSynthesis.
Static assertions (all pass): every audio/day06/*.mp3 literal in the page
exists in manifest.json (37/37, none unreferenced); exactly 5 audio/day05/
refs (the review entries); read-passage filename correct; no
speechSynthesis/previewCommonVoice/previewDlgVoice/voice-picker functions;
all 4 script blocks pass node --check; function-name diff vs rebuilt Day-05
shows only the day05→day06 renames.
Local Playwright (Range-capable server), 21/21 checks pass at 1280/360/320 px
(top bar one line at all widths): mute toggle + localStorage, "⌨️ Pinyin",
speak 心 → char-04-xin.mp3 playing (0.27 s file — the first check at 700 ms
caught it already finished, re-checked mid-flight at 120 ms: playing),
slow 0.6 → sent-01 @0.6, "Nghe cả đoạn" starts sent-01, Bài 7 plays the
single read-passage file, section 2 seeks to ~16.1 and endAt null, section 1
endAt 16.1, pause keeps pos + endAt and resume continues with endAt, review
小学 resolves to the Day-05 file, dialogue play starts dlg-01 / pause keeps
idx 0 + paused / playDlgLine(7) → dlg-08-hong. Only page error is the known
pre-existing sandbox quirk — HanziWriter is not defined / jsdelivr
ERR_TUNNEL_CONNECTION_FAILED — and the pristine original Day-06.html
produces the exact same two errors, so it is not a rebuild regression.
