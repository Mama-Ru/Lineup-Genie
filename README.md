# 🎱 APA Pool Performance & Statistics

This repository contains the statistical models and data analysis used by Lineup Genie to evaluate APA pool matchups and optimize team lineups.

## 📊 Statistical Models

- **PPM Tables (`ppm_tables`)**: Expected points per match, calculated using data from 150,000 games.
- **Sigma Tables (`sigma_tables`)**: Standard deviation models built using 30,000 games to estimate scoring variation.

These tables help evaluate player matchups and compare possible lineups.

## 🛠️ Setup

1. Clone or download the repository.
2. Create a `.env` file in the root directory and add your APA token.

**Note:** Keep your APA token private and never commit your `.env` file.

## ✨ Example Responses

1. Fetching Player
```
Sessions being searched:
  Fall 2026 | Barely Legal | Division: 441725
  Summer 2026 | Barely Legal | Division: 433410
  Spring 2026 | Barely Legal | Division: 424238
  Fall 2025 | Barely Legal | Division: 416823
Loading division 441725...
  86 matches returned
Loading division 433410...
  107 matches returned
Loading division 424238...
  106 matches returned
Loading division 416823...
  91 matches returned

[Player Name]
Same-SL matches: 8

2026-12-03T19:00:00-08:00
Points: 2-1
Innings: 50

2026-12-10T19:00:00-08:00
Points: 2-0
Innings: 44

2026-07-16T19:00:00-07:00
Points: 0-3
Innings: 21

2026-08-06T19:00:00-07:00
Points: 2-0
Innings: 36

2026-01-08T19:00:00-08:00
Points: 3-0
Innings: 29

2026-02-05T19:00:00-08:00
Points: 2-0
Innings: 20

2026-03-19T19:00:00-07:00
Points: 2-0
Innings: 30

2026-04-09T19:00:00-07:00
Points: 1-2
Innings: 52
4
```

2. **Put-Up & Response Optimization** — See [`example.py`](example.py) for a full walkthrough of lineup permutation scoring.
