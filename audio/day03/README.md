# HSK3 Day-03 — Audio (ElevenLabs)

42 clips, all recorded with ElevenLabs (model `eleven_v4`).

## Voices

- Narration (chars, words, review answers, sentences, grammar, reading, scrambles):
  **Evan Zhao** (male) — `audio/day03/*` except `dlg-*-hong.mp3`.
- Dialogue (Bài 8, 8 turns): 小明 = **Evan Zhao**, 小红 = **Yu-Ting** (female).
  Yu-Ting clips were raised +6.7 dB (soft limiter) so both speakers sound equally loud.

## Files

| Prefix | Kind | Count | Source |
|---|---|---|---|
| `char-##-*.mp3` | single character | 7 | narration recording |
| `word-##-*.mp3` | 2-char word | 3 | narration recording |
| `rev-##-*.mp3` | review answer (Bài 1) | 5 | narration recording |
| `sent-##-*.mp3` | example sentence | 5 | narration recording |
| `gram-##-*.mp3` | grammar example | 4 | narration recording |
| `read-##-*.mp3` | reading chunk (Bài 7) | 5 | narration recording |
| `scr-##-*.mp3` | scramble target (Bài 6) | 5 | narration recording |
| `dlg-##-ming.mp3` / `dlg-##-hong.mp3` | dialogue line (Bài 8) | 8 | dialogue recording |

`manifest.json` is the frozen inventory: every clip's filename, Chinese text,
kind, and speaker. `Day-03.html` embeds the same text→file map as `DAY03_AUDIO`.

## How the clips were made

1. `gen-narration.txt` — the 34 narration texts, one per line, in order.
   Pasted into ElevenLabs Text-to-Speech (Evan Zhao, eleven_v4) with a
   `[pause]` between lines, one generation, then split by Whisper alignment.
2. `gen-dialogue.json` — the 8 dialogue turns. Pasted into ElevenLabs
   Dialogue mode (one speaker card per turn, ming = Evan Zhao,
   hong = Yu-Ting, no voice tags), one generation, then split by alignment.

## Reuse for later days

A word/sentence already recorded here can be referenced from another day's
page instead of re-recording: copy the file (or point at
`../day03/<file>`) and add the text→file entry to that day's map.
Keep the same naming scheme (`<kind>-##-<slug>.mp3`) and the same manifest
format so every day stays consistent.

## Note (2026-12-09)

- `char-03-fang.mp3` replaced: the original v4 take read fàng (tone 4,
  F0 falling ~152→106 Hz) instead of fāng (tone 1). Replaced with an
  Eleven v3 take of Evan Zhao, F0 flat ~150 Hz (tone 1, verified the
  same way Day-01's bad take was caught). Same file now serves Day-01,
  Day-02 and Day-03.
