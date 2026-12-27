# NFL – ostré tipy (`nfl-elo-v1`)

Model `nfl-elo-v1` (Elo z brány G0-NFL: K 20, výhoda domáceho 48, prenos 0,6), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-10-29 – 2027-01-10: log loss ≤ 0,6620 (`docs/gate-nfl-G2.md`).

Stav k 2026-12-27 16:08 UTC: zamknutých tipov 133, vyhodnotených 122, čaká na výsledok 11.

**Spolu: 81 z 122 (66,4 %), log loss 0,5677, Brier 0,1938**

## Po týždňoch

|   týždeň |   zápasy |   tip vyšiel | presnosť   | log loss   |
|---------:|---------:|-------------:|:-----------|:-----------|
|        8 |       14 |           10 | 71,4 %     | 0,5423     |
|        9 |       15 |           12 | 80,0 %     | 0,4975     |
|       10 |       14 |            9 | 64,3 %     | 0,5970     |
|       11 |       13 |            9 | 69,2 %     | 0,5486     |
|       12 |       16 |           10 | 62,5 %     | 0,5828     |
|       13 |       14 |            9 | 64,3 %     | 0,5999     |
|       14 |       15 |            9 | 60,0 %     | 0,5316     |
|       15 |       15 |            8 | 53,3 %     | 0,6270     |
|       16 |        6 |            5 | 83,3 %     | 0,6013     |

## Posledný týždeň (16.)

Výsledok je hostia : domáci.

| zápas     | tip   | šanca   | výsledok   |    |
|:----------|:------|:--------|:-----------|:---|
| HOU @ PHI | HOU   | 63 %    | 17:13      | ✅  |
| GB @ CHI  | CHI   | 72 %    | 19:21      | ✅  |
| BUF @ DEN | BUF   | 56 %    | 24:20      | ✅  |
| LA @ SEA  | SEA   | 66 %    | 13:20      | ✅  |
| CIN @ IND | CIN   | 66 %    | 41:23      | ✅  |
| WAS @ MIN | MIN   | 76 %    | 17:10      | ❌  |
