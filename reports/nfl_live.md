# NFL – ostré tipy (`nfl-elo-v1`)

Model `nfl-elo-v1` (Elo z brány G0-NFL: K 20, výhoda domáceho 48, prenos 0,6), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-10-29 – 2027-01-10: log loss ≤ 0,6620 (`docs/gate-nfl-G2.md`).

Stav k 2026-12-16 04:18 UTC: zamknutých tipov 117, vyhodnotených 101, čaká na výsledok 16.

**Spolu: 68 z 101 (67,3 %), log loss 0,5568, Brier 0,1891**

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

## Posledný týždeň (14.)

Výsledok je hostia : domáci.

| zápas     | tip   | šanca   | výsledok   |    |
|:----------|:------|:--------|:-----------|:---|
| MIN @ NE  | NE    | 50 %    | 10:9       | ❌  |
| ATL @ CLE | CLE   | 69 %    | 13:27      | ✅  |
| CHI @ MIA | CHI   | 85 %    | 29:23      | ✅  |
| DEN @ NYJ | DEN   | 74 %    | 24:22      | ✅  |
| HOU @ WAS | HOU   | 55 %    | 19:22      | ❌  |
| IND @ PHI | PHI   | 63 %    | 27:0       | ❌  |
| KC @ CIN  | KC    | 50 %    | 20:30      | ❌  |
| NO @ CAR  | CAR   | 71 %    | 35:52      | ✅  |
| TB @ BAL  | BAL   | 53 %    | 33:32      | ❌  |
| TEN @ DET | DET   | 88 %    | 24:31      | ✅  |
| LAC @ LV  | LV    | 67 %    | 41:18      | ❌  |
| LA @ SF   | SF    | 69 %    | 12:27      | ✅  |
| NYG @ SEA | SEA   | 75 %    | 10:38      | ✅  |
| BUF @ GB  | BUF   | 64 %    | 40:37      | ✅  |
| PIT @ JAX | JAX   | 60 %    | 9:27       | ✅  |
