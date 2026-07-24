# Music Maker

A browser-based step sequencer for sketching melodies and beats. Paint notes on a pitch grid, pick sounds per column, and play them back with the Web Audio API — no install, no build step.

## Demo

Open [`index.html`](index.html) in a modern browser (Chrome, Firefox, Safari, or Edge).

```bash
# Optional: serve locally
npx serve .
# or
python3 -m http.server
```

Then visit the URL shown in the terminal.

## Features

- **Paint grid** — click or drag to place notes (20 pitches × 4–50 columns)
- **Transport** — play/stop, loop, optional metronome
- **Sounds** — sine, square, saw, triangle, bell, pluck, soft, bass, lead, pad, kick, snare, hi-hat, organ, harp, chiptune
- **Mix** — tempo (60–240 BPM), volume, column count, scale (pentatonic, major, minor, blues)
- **Pattern tools** — randomize, invert, shift, clear, fill beat, and presets
- **Save / load** — three localStorage slots in the browser
- **Undo / redo** and keyboard shortcuts

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Space` | Play / stop |
| `Z` | Undo |
| `Y` | Redo |

## How it works

Columns play left to right. Each column can use a different sound from the palette. Click a pitch label to clear that row; click a sound button to mute a column (double-click to solo). Patterns and settings persist in the browser via `localStorage`.

## License

MIT — see [LICENSE](LICENSE).
