# NFL – ostré tipy (`nfl-elo-v1`)

Model `nfl-elo-v1` (Elo z brány G0-NFL: K 20, výhoda domáceho 48, prenos 0,6), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-10-29 – 2027-01-10: log loss ≤ 0,6620 (`docs/gate-nfl-G2.md`).

Stav k 2026-12-20 19:19 UTC: zamknutých tipov 117, vyhodnotených 104, čaká na výsledok 13.

**Spolu: 71 z 104 (68,3 %), log loss 0,5496, Brier 0,1858**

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
|       15 |        3 |            3 | 100,0 %    | 0,3061     |

## Posledný týždeň (15.)

Výsledok je hostia : domáci.

| zápas     | tip   | šanca   | výsledok   |    |
|:----------|:------|:--------|:-----------|:---|
| SF @ LAC  | SF    | 84 %    | 31:21      | ✅  |
| SEA @ PHI | SEA   | 80 %    | 25:17      | ✅  |
| CHI @ BUF | BUF   | 60 %    | 28:34      | ✅  |
