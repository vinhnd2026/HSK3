# HSK3 Day-07 — Audio (ElevenLabs)

36 clips (all 36 to generate — no reuse copies), all ElevenLabs (model `eleven_v4`).

## Status (2026-12-10)

- Step 1 (inventory + generation prep) done: `gen-narration.txt` (28 lines),
  `gen-dialogue.json` (8 turns), `manifest.json` (36 clips), this README.
- Audio not yet generated. Balance on the "Alex" account before Day-07:
  **~4,783 credits** (displayed balance; it drifts a few credits between
  readings). Estimated cost below: **~495 credits**, balance after ≈ 4,288.

## Voices

- Narration (chars, words, sentences, grammar, scrambles, reading passage):
  **Evan Zhao** (male) — `audio/day07/*` except `dlg-*-hong.mp3`.
- Dialogue (Bài 8, 8 turns): 小明 = **Evan Zhao**, 小红 = **Yu-Ting** (female).
  On Day-01 the Yu-Ting clips were raised **+7.0 dB with a soft limiter**,
  on Day-02 **+6.7 dB** (measured gap 6.2 dB), on Day-04 **+6.7 dB**
  (measured gap 6.0 dB), on Day-05 **+7.0 dB** (measured gap 7.0 dB),
  on Day-06 **+7.2 dB** (measured gap 7.2 dB) — measure and match the
  same way here, do not apply any of these numbers blindly.

## Files

| Prefix | Kind | Count | Source |
|---|---|---|---|
| `char-##-*.mp3` | single character | 7 (all new) | narration recording |
| `word-##-*.mp3` | 2-char word | 2 (all new) | narration recording |
| `rev-##-*.mp3` | review answer (Bài 1) | 0 — none new | Day-06 clips, referenced only |
| `sent-##-*.mp3` | example sentence | 5 | narration recording |
| `gram-##-*.mp3` | grammar example (会/能/可以/应该/得) | 8 | narration recording |
| `scr-##-*.mp3` | scramble target (Bài 4 + Bài 6) | 5 | narration recording |
| `read-passage-*.mp3` | reading passage (Bài 7), ONE file | 1 | narration recording |
| `dlg-##-ming.mp3` / `dlg-##-hong.mp3` | dialogue line (Bài 8) | 8 (all new) | dialogue recording |

`manifest.json` is the frozen inventory: every clip's filename, Chinese text,
kind, and speaker. `Day-07.html` will embed the same text→file map as
`DAY07_AUDIO` (mirroring `DAY06_AUDIO` in Day-06.html).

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
2. `gen-dialogue.json` — the 8 dialogue turns. Paste into ElevenLabs
   Dialogue mode (one speaker card per turn, ming = Evan Zhao,
   hong = Yu-Ting, no voice tags). No turn is a copy — all 8 are new.

## Reuse (copies — do not regenerate)

No reuse copies on Day-07: every clip text was checked against the
day01/day02/day03/day04/day05/day06 manifests and none matches an
already-recorded file — not even a dialogue turn (Day-07's dialogue is all
new, unlike Day-04's turn 1 which copied Day-02's dlg-01-ming).

Day-07's Bài 1 review answers are Day-06's words and need NO new files:
the page map points them at the `audio/day06/` clips (same reuse rule as
Day-06's review pointing at Day-05, Day-05's at Day-04, Day-04's at Day-03):

| Answer | Page map points at |
|---|---|
| 充值 | `audio/day06/word-01-chongzhi.mp3` |
| 担心 | `audio/day06/word-02-danxin.mp3` |
| 得 | `audio/day06/char-05-de.mp3` |
| 发 | `audio/day06/char-06-fa.mp3` |
| 服务 | `audio/day06/word-03-fuwu.mp3` |

## Notes / differences vs Day-06

- Day-07 has 5 new words (刚 · 介绍 · 卡 · 能 · 容易) → 7 distinct
  characters (刚 介 绍 卡 能 容 易). The single-character words 卡 and 能
  use the char clips — no separate word files for them (the page map is
  text→file, so one file serves both), same rule as Day-06's 得/发,
  Day-05's 新/站 and Day-04's 山.
- `sent` = the 5 example sentences from the word sections, as on Day-01/02/04/05/06.
  Two of them are also Bài 2 listening items (Câu 1 我刚到家。,
  Câu 2 我有一张银行卡。); the other 3 still have their own 🔊 buttons.
- Bài 4 is the grammar point 会 / 能 / 可以 / 应该 / 得 + 动词 with **8**
  examples (Day-06 had 7 of 程度补语, Day-05 had 5, Day-04 had 5). Note
  gram-07 明天你得去学校。 reads 得 as **děi** (tone 3, "must") — same as
  Day-06's char clip, NOT neutral de. The two negative examples (gram-05
  他不会唱歌。 / gram-06 他不能去学校。) and the A-not-A question
  (gram-08 他能不能去学校？) are separate clips, not reuses.
- **Bài 4 has a scramble box again** (`gram-scr-2`, data-target
  他会唱歌也会跳舞。) — Day-06 had one too; Day-04/05 had none. It is
  scr-01 (numbered first because the box appears in Bài 4, before Bài 6).
  The 4 Bài 6 targets are scr-02…05. Total scr = 5.
- The Bài 5 "Nghe cả đoạn" button concatenates the 5 sent sentences; like
  Day-01/02/04/05/06 it needs NO extra clip — the page splits it and plays
  the 5 sent files in sequence.
- The dialogue has **8 turns** (Day-06 had 8, Day-05 had 16, Day-02/04 had 9),
  ming/hong alternating, **ending on 小红** (like Day-05/06; Day-02/04 ended
  on 小明). Turns 6 and 8 keep the colloquial particles verbatim:
  …我可以给你介绍**哇** and …一起去买卡**呀** (like Day-06's 啊/呀 in
  turns 4/6 and Day-05's 哇/呀 in turns 12/14).
- The read passage (Bài 7) is 8 chunks (CHUNK_DATA['read'], chunks 0–7,
  140 Chinese characters / 161 incl. punctuation — Day-06's was 8 chunks /
  130 characters). It is still recorded as ONE continuous file — do NOT
  record the 8 chunks separately. Its first chunk is
  今天我刚来这儿，朋友给我介绍新地方。, hence the file name
  `read-passage-jin-tian-wo-gang-lai-zhe-er.mp3`.
- **Bài 7 has TWO "Nghe đoạn này" section buttons** (same as Day-06, not
  three like Day-05): `playChunked('read', 0.88, 0, 3)` and
  `playChunked('read', 0.88, 4, 7)`. At rebuild time, reuse Day-05/06's
  range-offset approach: Whisper word-timestamps on the finished
  read-passage file to build DAY07_READ_OFFSETS (one offset per chunk,
  8 entries), plus a `day07PlayOne` endAt (ontimeupdate stop) so each button
  reads only its section; pause/resume keeps pos + endAt. Record the
  measured offsets here once the file is verified.
- Filename note: the 7 chars share no toneless pinyin
  (gang/jie/shao/ka/neng/rong/yi are all distinct), so no tone-number
  suffix is needed — unlike Day-01's `rev-01-tian1` / `rev-03-tian2` and
  Day-02's `char-02-bian` / `char-04-bian4`. (易 yì shares toneless "yi"
  with nothing in Day-07.)
- The voice-picker rows and "Nghe thử" preview button
  (`previewCommonVoice`, phrase 你好，很高兴认识你。) were REMOVED in
  Day-01's rebuild and need the same treatment here — no clip for that
  phrase.
- Flashcards (20 words from earlier lessons) have no audio on Day-01/02/04/05/06
  either; no clips for them. The stroke quiz (`speak(ch)`) reuses the
  char clips — no extra files. The Bài phụ pinyin quiz has no audio.

## Credit estimate

Calibrated on Day-01's actuals (355 credits total), Day-02's (306),
Day-04's (~313), Day-05's (~670) and Day-06's (~532): narration cost
exactly the count of non-whitespace characters; dialogue cost ≈ the count
of Chinese characters.

- Narration, 28 lines: char 7 + word 4 + sent 35 + gram 54 + scr 115
  + read 161 = **376 credits**.
- Dialogue, 8 new turns: 119 Chinese characters → **~119 credits**.
- **Total ≈ 495 credits.** Balance 4,783 − 495 ≈ **4,288 after Day-07**.
- If any single character needs a v3 retake (see below), add ~1
  credit per retaken line.

## Verification notes (for install time)

- Check every generated file with Whisper against its expected text before
  installing, as on Day-01/Day-02/Day-04/Day-05/Day-06.
- Single characters need a TONE check (Whisper's toneless match cannot
  catch a wrong tone — that is how Day-01's 方 slipped through). Expected
  tones: 刚 gāng 1 (flat-high), 介 jiè 4 (falling), 绍 shào 4 (falling),
  卡 kǎ 3 (dipping), 能 néng 2 (rising), 容 róng 2 (rising),
  易 yì 4 (falling). Compare F0 against the tone-1 control 边 (~132–137 Hz,
  flat), the tone-2 control 环 (rising 107→180 Hz), the tone-3 control 野
  (dip-rise 140→102→143 Hz) and the tone-4 control 市 (falling 203→103 Hz).
- Known v4 pitfall: isolated single characters can misread their tone on
  Eleven v4 — 方 → fàng, 东 → dòng, 商 → shàng, 野 → tone-4-like,
  新 → xìn, 充 → chuàng, 担 → dàn, 心 → xìn — all caught by F0 and fixed
  with an Eleven **v3** take (方/东/商/新/充/担 on the first or second v3
  try; 野/田野 took 9 attempts in total across v4, v3 and History Gen-2
  takes). **刚 (tone 1) is the highest-risk char here** — v4 has misread
  every tone-1 char tried so far except 发 (marginal pass). If any Day-07
  char misreads on v4, retry it on v3 (2 fresh takes; if those fail, pull
  the Gen-2 takes from History before generating more). **心 failed 6
  isolated takes on v4+v3** (tone 2 and tone 3 readings) and was finally
  solved by cutting it out of the verified in-context sent-02 — if 刚 or
  卡 fails the same way, try the extraction route (see "How the clips are
  made" above) instead of burning more takes. Good extraction sources on
  Day-07: 刚 appears in sent-01 (我刚到家。) and in the read passage;
  卡 appears in sent-03 (我有一张银行卡。) and in the read passage.
- The word 容易 was not misread before, but check Day-07's two-character
  words with Whisper + F0 the same way, not just the single characters
  (田野 was misread on v4/v3 as 便宜/天涯; 一定 failed 9 isolated takes
  before extraction solved it).
- Measure Yu-Ting dialogue loudness and raise to match Evan Zhao (Day-01:
  +7.0 dB; Day-02: +6.7 dB after measuring a 6.2 dB gap; Day-04: +6.7 dB
  after measuring a 6.0 dB gap; Day-05: +7.0 dB after measuring a 7.0 dB
  gap; Day-06: +7.2 dB after measuring a 7.2 dB gap) with a soft limiter
  — measure first, do not apply any of these numbers blindly.

## Reuse for later days

A word/sentence already recorded here can be referenced from another day's
page instead of re-recording: copy the file (or point at
`../day07/<file>`) and add the text→file entry to that day's map.
Keep the same naming scheme (`<kind>-##-<slug>.mp3`) and the same manifest
format so every day stays consistent.

## Batch 1 verification status (2026-12-10, v4 takes, Whisper base + small, F0 at 3 frame/threshold settings)

11/14 installed; 3 failed on tone (v4 misread), need v3 retakes. Batch 1 used 38 credits; balance 4,745 after it.

Per-file verdicts:
- char-01-gang 刚 gāng (T1): PASS (marginal). Whisper base + small both heard "Come" (isolated-syllable English mapping, tone-uninformative). F0 core flat 157→142, matching in-context 刚 in sent-01 (flat 158–163); tail fall to 101 happens as RMS decays 0.22→0.06 = final lowering, not a tone-4 fall (contrast 市 T4: steep fall from 219 from the start). Same marginal-pass shape as Day-06 发.
- char-02-jie 介 jiè (T4): PASS. Whisper 借 (jiè, exact homophone). F0 falls 178→107, matching word-01 介 in context (262→158 fall).
- char-03-shao 绍 shào (T4): PASS. Whisper 稍 (shāo) is tone-unreliable on isolated syllables; F0 falls 178→110, matching sent-02 绍 in context (200→157 fall).
- char-04-ka 卡 kǎ (T3): FAIL — NOT installed. F0 monotonic fall 140→100, no dip-rise at any setting; in-context 卡 in sent-03 RISES 144→186. Either a half-third (21) or a tone-4 (kà, onset doubling suggests ~178 start like 介/绍) — either way it contradicts the in-context tone 3 and the installed T3 control 野 (dip-rise 140→102→143). Whisper base + small both heard 卡 (segmental content fine; tone is the problem).
- char-05-neng 能 néng (T2): FAIL — NOT installed. F0 dip-rise 152→106→160 — the tone-3 shape (cf. 野 151→102→143), not tone 2. In-context 能 in sent-04 rises cleanly from low 116→137 (cf. installed T2 control 环 115→104→170, shallow dip, low start). Small heard 能 (segmental fine).
- char-06-rong 容 róng (T2): FAIL — NOT installed. F0 dip-rise 147→103→178 — tone-3 shape. In-context 容 in sent-05 rises from low ~99. Small heard 容 (segmental fine). Same failure mode as 能: v4 read both tone-2 chars as tone 3.
- char-07-yi 易 yì (T4): PASS. Whisper base heard 一 (yī), small "E" — tone-unreliable; F0 falls 205→93, clear tone-4 fall (cf. 市 219→103).
- word-01-jieshao 介绍: PASS (exact, base + context). word-02-rongyi 容易: PASS (exact).
- sent-01…sent-05: all PASS (text exact; the only "mismatches" in the raw check were Whisper dropping the final 。/? punctuation, content identical).

Failed chars (3): char-04-ka, char-05-neng, char-06-rong. Next step: v3 retakes (the established fix — v3 fixed 方/东/商/新/充/担). Extraction fallback if v3 also fails: 卡 from sent-03 (sentence-final, rises 144→186; start boundary after 行, [kʰ] burst may mark it); 能 from sent-04 (rises 116→137); 容 has no clean in-context source in batch 1 (sent-05's 容易 window is misaligned) — try the read passage if needed.
Day-07 so far: 11/36 clips present (batch 2 gram/scr/read-passage verification is a separate parallel task).

## Dialogue verification status (2026-12-10, v4 takes, Whisper base + small, F0 voice check)

8/8 verified and installed; dialogue used 141 credits; balance 4,266 after it.

Per-turn verdicts (Whisper base; small-model recheck where base disagreed; traditional→simplified normalized — the first raw run showed false mismatches only because the norm map lacked 剛/機/嗎/貴/務/紹, fixed on recheck):
- dlg-01-ming 你刚去哪儿了？我给你打电话，你不在家。: PASS — base exact. F0 median 158 Hz (Evan Zhao, male).
- dlg-02-hong 我刚去商店了。我的手机卡不能用了，我去买新卡。: PASS — base traditional chars, small exact simplified. F0 median 281 Hz (Yu-Ting, female).
- dlg-03-ming 买卡容易吗？贵吗？: PASS — base traditional chars (map gaps), small exact. F0 median 147 Hz (male).
- dlg-04-hong 很容易，也不贵。商店的服务很好，我很快就买好了。: PASS — base + small both exact after map fix (貴/務 were map gaps). F0 median 281 Hz (female).
- dlg-05-ming 哪个商店？我也想去买卡。: PASS — base misheard 卡 as 塔 (tǎ); small heard 買卡 exactly. F0 median 161 Hz (male).
- dlg-06-hong 学校对面的商店。你想去，我可以给你介绍哇。: PASS — both models heard the final particle as 啊 (Whisper normalizes 哇→啊). Acoustic check of the final syllable (onset ~3.67 s): energy dip at 3.66 s (the [w] constriction) then F2 rising ~880→1400 Hz across the onset — the [w] glide signature, not a plain [a] which would start at the ~1200 Hz target directly. So the audio is 哇 as generated.
- dlg-07-ming 好！你能明天跟我一起去吗？: PASS — base 嗎 (map gap), small exact. F0 median 182 Hz (male).
- dlg-08-hong 能。明天上午我们在学校见，一起去买卡呀。: PASS — base exact, including 呀. F0 median 267 Hz (female).

Voice check by median F0: ming 147–182 Hz (Evan Zhao), hong 267–291 Hz (Yu-Ting) — correct voice per turn.

### Dialogue loudness balance
Before: ming −14.5/−14.0/−14.6/−13.3 (mean −14.1 dBFS); hong −22.8/−21.7/−20.8/−21.5 (mean −21.7 dBFS); gap 7.6 dB.
Hong raised +7.6 dB with limiter (ffmpeg volume + alimiter limit 0.98), re-encoded 128k.
After: hong −15.9/−15.1/−14.0/−14.8 (mean −14.9 dBFS), peaks 0.90/0.94/0.95/0.95 — no clipping. Residual gap 0.8 dB.
Re-encoded hong files re-verified with Whisper base: all 4 texts intact.

Day-07 so far: 33/36 clips present. Missing only char-04-ka, char-05-neng, char-06-rong (v3 retakes in progress).

## v3 char retakes + extraction — final 3 clips (2026-12-10, Whisper base + small, F0 at 3 frame/threshold settings)

v3 retakes (6 files, 3 credits; balance 4,263 after): **only 1 of 6 passed — 卡 take 2.**
- char-04-ka 卡 kǎ (T3): v3 take 1 FAIL — F0 core falls 172→132 (tone-4-like, with a 179.8 blip); onset shows a double burst (quiet part then real vowel at 0.16 s). v3 take 2 **PASS (marginal)** — F0 shallow dip-rise 136→122→134.5 (dip 14 Hz, rise 12 Hz, consistent across all 3 settings); onset spectrum shows [kʰ] aspiration (HF/LF 7.4–9.9 in the first 40 ms, decaying — not sustained [s] frication), so Whisper hearing 沙/撒 on both models is its isolated-syllable confusion (cf. 刚→"Come", 能→"No"). Installed take 2, md5-verified against the download, re-verified from the installed path. Note: the in-context 卡 tokens (sent-03 final, RP "我有卡，") are only a half-third low fall (119→94 / 117→99), no dip-rise — worse than take 2 for an isolated citation clip, so no extraction was used.
- char-05-neng 能 néng (T2): v3 take 1 FAIL — F0 dip-rise 144→112→129 (deep 32 Hz dip, weak 17 Hz rise = tone-3 shape). v3 take 2 FAIL — dip-rise 161→120→148 (dip 41 Hz, rise 28 Hz = tone-3 shape). **Solved by extraction from the read passage** (Day-05 一定 / Day-06 心 method): cut [8.94, 9.13] from read-passage-jin-tian-wo-gang-lai-zhe-er.mp3 ("我有卡，能坐地铁" — 能 starts in the comma pause, ends before 坐's onset). Verification of the installed cut (0.19 s): small heard 能; F0 core rises 119.4→164.9 with only a ~6 Hz shallow dip (125→119.4) — a clean tone-2 rise, no deep dip; tail spectrum shows no 坐 [ts] frication leak (E3–7k low). Installed, re-verified from the installed path.
- char-06-rong 容 róng (T2): v3 take 1 FAIL — F0 flat ~105–110 Hz, no rise; Whisper heard nothing on either model. v3 take 2 FAIL — flat core ~116–119 Hz with only a terminal rise to ~154 Hz at decaying energy (RMS 0.13→0.05), not a rise spanning the vowel. **Solved by extraction from word-02-rongyi.mp3**: cut [0.05, 0.40] (容 is the first syllable; file start is clean; end at the F0 peak 179.8 Hz, before 易's tone-4 fall). Verification of the installed cut (0.35 s): Whisper base + small heard 容易 — language-model completion (as with 一定要 for 一定), not evidence of 易 in the clip; F0 core dips shallowly 113.5→101.9 (12 Hz) then rises 101.9→170.2 (68 Hz, dominant, at solid energy RMS 0.17–0.29); tail spectrum [0.30–0.35] is still 容's [ʊ] vowel (E<1k dominant, E2–3k only 60 — no 易 [i] formants). The RP 容易 candidate ([10.85, 11.21], F0 ~97→184) was also good but too quiet (RMS 0.05–0.14, Whisper heard nothing / hallucinated), so the word-02 cut was chosen. Installed, re-verified from the installed path.
- Method note: ffmpeg `-ss`/`-to` cuts AFTER `-i` silently produced all-zero files for the read-passage cuts (and truncated the first word-02 cut at ~0.28 s). Reliable method: decode the source to wav with ffmpeg, slice in numpy, apply 15 ms fades in numpy, encode to mp3 with libmp3lame — as used for the 能/容 extractions here (and the Day-05/06 extractions).
- Correction to the batch-1 README note: sent-05's 容易 was NOT a usable 容 source (its window is misaligned); the working sources were word-02 (容 first syllable) and the read passage (容易 at 10.88 s and 27.40 s, both rising ~97→184–190). Also, sent-03's 卡 does NOT "rise 144→186" — that rise is 有 (sandhi tone 2 before 卡); 卡 itself falls 119→94 (half-third).

Day-07 now **36/36 clips present, none missing**. Total Day-07 cost ≈ 38 (batch 1) + 338 (batch 2) + 141 (dialogue) + 3 (v3 retakes) = ~520 credits; balance 4,263. Ready for the page rebuild.

## Rebuild status (2026-12-10)

Page rebuilt with the file-based player (same pattern as Day-06, commit
90f3f2f): 3-way merge of Day-06's rebuilt template onto the original
Day-07, one conflict (the `CHUNK_DATA['read']` line — deleted, as on
Day-05/06), then day06→day07 rename + generated `DAY07_AUDIO` map.
`DAY07_AUDIO`: 42 entries — all 36 manifest clips + 5 Bài 1 review
entries pointing at `audio/day06/` files (充值/担心/得/发/服务), plus an
alias "刚（刚）" → `char-01-gang.mp3` for the Bài 5 cloze label variant.
No duplicate keys. `DAY07_DLG_FILES`: 8 dialogue files.
`DAY07_READ_FILE = "audio/day07/read-passage-jin-tian-wo-gang-lai-zhe-er.mp3"`
— Day-07's own 8-sentence passage (the rename bug from Day-06's rebuild,
Day-05's filename under a day06/ prefix, was guarded against and asserted).
Mute localStorage key `hsk3-day07-muted`; speaker icon kept, grey when
muted; Pinyin button only "⌨️ Pinyin"; one-line top bar (incl. ≤380px
label hiding); voice-picker rows and "Nghe thử" previews removed; zero
`speechSynthesis`.

Bài 7 range playback (two "Nghe đoạn này" buttons, ranges (0,3) and
(4,7), like Day-06): `DAY07_READ_OFFSETS = [0, 3.64, 8.08, 11.26, 16.5,
20.18, 24.68, 29.44]` (Whisper small word-timestamps on the 34.69 s file;
full passage verified present in order) + `day07PlayOne` endAt
(ontimeupdate stop). Section 1 endAt = 16.5 (chunk 3 ends 15.96, clean
0.54 s gap); section 2 starts 16.5 with endAt null (plays to EOF).
"Nghe lại từ đầu" / ▶️ / "Nghe chậm" (no range) still play the whole
passage. Pause/resume keeps both pos and endAt.

Static assertions (all pass): every `audio/day07/*.mp3` literal in the
page exists in `manifest.json` (36/36, none unreferenced); exactly 5
`audio/day06/` refs (the review entries); read-passage filename correct;
no `speechSynthesis`/`previewCommonVoice`/`previewDlgVoice`/voice-picker
functions; all 4 script blocks pass `node --check`; function-name diff
vs rebuilt Day-06 shows only the day06→day07 renames.

Local Playwright (Range-capable server), 21/21 checks pass at 1280px,
360px and 320px (top bar one line at all widths): mute toggle +
localStorage, "⌨️ Pinyin", speak 卡 → `char-04-ka.mp3` playing,
slow 0.6 → sent-01, "Nghe cả đoạn" starts sent-01, Bài 7 plays the
single read-passage file, section 2 seeks to ~16.5 with endAt null,
section 1 endAt 16.5, pause keeps pos + endAt and resume continues with
endAt, review 充值 resolves to the Day-06 file, dialogue play starts
dlg-01 / pause keeps idx 0 + paused / `playDlgLine(7)` → dlg-08-hong.
The only page error is the known pre-existing sandbox quirk —
`HanziWriter is not defined` / jsdelivr `ERR_TUNNEL_CONNECTION_FAILED`
— and the pristine original Day-07.html produces the exact same two
errors, so it is not a rebuild regression.
