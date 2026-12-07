# NFL – ostré tipy (`nfl-elo-v1`)

Model `nfl-elo-v1` (Elo z brány G0-NFL: K 20, výhoda domáceho 48, prenos 0,6), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-10-29 – 2027-01-10: log loss ≤ 0,6620 (`docs/gate-nfl-G2.md`).

Stav k 2026-12-07 22:50 UTC: zamknutých tipov 86, vyhodnotených 85, čaká na výsledok 1.

**Spolu: 58 z 85 (68,2 %), log loss 0,5648, Brier 0,1926**

## Po týždňoch

|   týždeň |   zápasy |   tip vyšiel | presnosť   | log loss   |
|---------:|---------:|-------------:|:-----------|:-----------|
|        8 |       14 |           10 | 71,4 %     | 0,5423     |
|        9 |       15 |           12 | 80,0 %     | 0,4975     |
|       10 |       14 |            9 | 64,3 %     | 0,5970     |
|       11 |       13 |            9 | 69,2 %     | 0,5486     |
|       12 |       16 |           10 | 62,5 %     | 0,5828     |
|       13 |       13 |            8 | 61,5 %     | 0,6262     |

## Posledný týždeň (13.)

Výsledok je hostia : domáci.

| zápas     | tip   | šanca   | výsledok   |    |
|:----------|:------|:--------|:-----------|:---|
| KC @ LA   | LA    | 63 %    | 17:10      | ❌  |
| CIN @ CLE | CIN   | 66 %    | 10:27      | ❌  |
| DET @ ATL | DET   | 71 %    | 20:12      | ✅  |
| GB @ NO   | GB    | 62 %    | 33:20      | ✅  |
| JAX @ CHI | CHI   | 60 %    | 9:27       | ✅  |
| LAC @ TB  | TB    | 69 %    | 12:20      | ✅  |
| SF @ NYG  | SF    | 67 %    | 33:23      | ✅  |
| WAS @ TEN | WAS   | 69 %    | 20:27      | ❌  |
| MIA @ DEN | DEN   | 87 %    | 10:41      | ✅  |
| PHI @ ARI | PHI   | 54 %    | 38:39      | ❌  |
| BUF @ NE  | BUF   | 65 %    | 24:26      | ❌  |
| CAR @ MIN | MIN   | 71 %    | 17:30      | ✅  |
| HOU @ PIT | PIT   | 61 %    | 10:13      | ✅  |
