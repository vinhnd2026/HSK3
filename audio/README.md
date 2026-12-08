# HSK3 audio — file layout

All lesson audio lives under `audio/` at the repo root, one folder per day:
`audio/day01/`, `audio/day02/`, … `audio/day40/`. Audio is never placed in a
lesson page folder or at the repo root.

## Per-day files

Each `audio/dayNN/` folder holds:

- `manifest.json` — the full inventory for that day: every clip with its
  planned filename, Chinese text, kind, and speaker. Filenames are decided
  before generation and frozen; the page JS maps text → file from this
  manifest, so a filename change must be updated in both places.
- `gen-narration.txt` — the day's narration items, one per line, in exact
  order, ready to paste into ElevenLabs single-voice TTS. Lines starting
  with `#` are instructions, never pasted.
- `gen-dialogue.json` — the day's dialogue turns (`{"turns":[{"sp":…,"zh":…}]}`),
  ready for ElevenLabs Dialogue mode (one speaker card per turn, in order).
- `*.mp3` — the generated clips.

## Generation (updated 2026-12-08)

Every clip is generated INDIVIDUALLY on the ElevenLabs web UI (one generation per clip, single-voice TTS for narration, one generation per dialogue line with the line's own voice) — NOT cut from one long recording. Cutting a long recording left stray sounds in some clips, so the split approach is retired for this lesson.

The reading passage (Bài 7) is ONE continuous file (`read-passage-*.mp3`, the whole paragraph read straight through), not 5 per-sentence chunks: the page plays it as a single file.

## Naming scheme

`<kind>-<nn>-<pinyin-slug>.mp3`, where `<kind>` is one of the prefixes below:

| kind prefix | meaning | example |
|---|---|---|
| `char-` | single character (stroke practice + vocab button) | `char-01-li.mp3` — 离 |
| `word-` | 2-character word (matching game, self-check) | `word-01-nanfang.mp3` — 南方 |
| `rev-` | review answer from a previous day | `rev-01-dongbian.mp3` — 东边 |
| `sent-` | example sentence in a vocab section | `sent-01-wojia-li-xuexiao-hen-jin.mp3` |
| `gram-` | grammar example sentence | `gram-01-xuexiao-li-wojia-hen-yuan.mp3` |
| `read-` | reading chunk (`CHUNK_DATA['read']`) | `read-01-wo-de-laojia.mp3` |
| `scr-` | scramble target sentence | `scr-01-wojia-li-xuexiao.mp3` |
| `dlg-` | dialogue turn (`DLG_LINES`) | `dlg-01-ming.mp3`, `dlg-02-hong.mp3` |

- `nn` restarts at 01 within each kind.
- Filenames are ASCII pinyin slugs only (no Chinese characters, no spaces),
  so URLs work unchanged on GitHub Pages. The Chinese text lives in
  `manifest.json`, never in the filename.
- Dialogue files end with the speaker (`-ming` / `-hong`) instead of a text
  slug, because the same speaker alternates and the text slug would be long.

## Voices

- Narration (everything except dialogue): **Evan Zhao** (male), Eleven v4.
- Dialogue: 小明 (`ming`) = **Evan Zhao**; 小红 (`hong`) = **Yu-Ting**.
  No voice tags in dialogue generation.

## Generation workflow

1. Narration: paste the non-`#` lines of `gen-narration.txt` into ElevenLabs
   Text-to-Speech (single voice, Evan Zhao, eleven_v4) as ONE generation.
   Split the result with Whisper alignment against the same 34-line list in
   the same order; each line becomes its own clip named per the manifest.
2. Dialogue: use `gen-dialogue.json` in ElevenLabs Dialogue mode (speaker
   cards in turn order, voices above), then split per turn and name per the
   manifest (`dlg-01-ming.mp3` …).
3. Verify every manifest file exists and matches its text before wiring the
   page; never claim a voice is correct from a filename — listen or check
   the generation's speaker cards.

## Reuse — one recording, many buttons

Many buttons play the same text. Record it ONCE and reuse the file:

- "Nghe cả đoạn" = the day's `sent-` files played in sequence (NOT a
  separate recording).
- Listening MC `speakText` reuses the matching `sent-` file.
- `checkInput` correct answers reuse `char-` / `word-` / `rev-` files.
- Matching-game taps reuse `char-` / `word-` files.
- Scramble completion reuses the matching `scr-` file.
- Stroke-practice completion reuses the matching `char-` file.
- "Slow" buttons (rate 0.6) and the dialogue speed slider (0.5–1.5) are done
  with audio `playbackRate` — no separate slow recordings.
- The flashcard section has no audio.
- The old browser voice picker (and its preview line "你好，很高兴认识你。")
  is removed, not recorded.

## Reusing a clip on a later day

If a later day needs a word/sentence already recorded for an earlier day,
do NOT re-record it. In the later day's `manifest.json`, point the clip's
`file` at the existing file, e.g. `"file": "audio/day03/word-02-nongcun.mp3"`.
If a clip ends up reused by 3+ days, move it to `audio/common/` and update
every manifest that references it. The manifest is the single source of
truth for where each clip lives.
