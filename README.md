# Position Poster

A poster generator for chess.irl №4 (12 May 2026, Greenpoint, Brooklyn) that sets an event title on the final position of a chess game.

Each character of the title, in capitals, is placed on one of the pieces left on the board. The generator picks the point in the game where the number of pieces matches the number of characters. For CHESS.IRL №4, ten characters, that is Kasparov–Kasimdzhanov, Batumi 2001, after 70.Ra8. If the title's length has no matching position in the chosen game, it switches to the longest win that fits. Spare squares carry the date, and the squares behind the type are tinted by how often each was occupied during the game.

## Features

- All 2,128 of Garry Kasparov's games from PGN Mentor (1976–2021), or paste any game as PGN
- Title, info lines, typeface, tint pattern, ground color and format controls
- Formats: Instagram post (1080 × 1350), Instagram story (1080 × 1920), A-series poster (1000 × 1414 before export scaling)
- SVG and PNG export with fonts embedded

## Run locally

The fonts load over HTTP, so serve the folder rather than opening the file directly:

```bash
python3 -m http.server 4920
```

Then open http://localhost:4920. Games are replayed with chess.js, loaded from cdnjs.

## Files

- `index.html`: the generator
- `games.json`: Kasparov's games, one record each (players, event, site, date, result, moves, capture and ply counts)
- `fonts/`: Ofform, Serrif Light, Panell (seven widths) and PP Mori. Ofform, Serrif and Panell are trial versions, licensed for testing only; replace them with licensed copies before printing or publishing.
- `design/project/`: static layouts of the poster at 900 × 1200 and 1080 × 1920
