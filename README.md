# Grounding leaderboard

Static leaderboard pages for GUI-grounding (computer-use) evaluation: ScreenSpot-Pro and related suites,
built from per-item results committed in `results/`.

| file | what it is |
|---|---|
| `index.html`, `leaderboard.js` | main leaderboard |
| `screenspot.html`, `leaderboard_screenspot.js` | ScreenSpot-Pro view |
| `results/` | per-item result JSON used to build the tables |
| `assets/`, `style*.css`, `logo.png` | presentation only |

## Run locally

```bash
python3 -m http.server 8000     # then open http://localhost:8000
```

No build step, no dependencies: plain HTML/CSS/JS reading the JSON in `results/`.

## Data provenance

Numbers shown here come from our own runs and from published baselines; each row in `results/` keeps the
per-item predictions so a number can be recomputed rather than trusted. If a result cannot be reproduced
from the committed file, it does not belong on the board.

## Limits

- This is a rendering layer, not a benchmark harness. The evaluation code and oracles live in the
  separate evaluation repositories.
- Screenshot-based grounding is sensitive to resolution and UI theme; compare rows only within the same
  ScreenSpot-Pro revision.

License: Apache-2.0 (see `LICENSE`).
