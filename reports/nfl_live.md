# NFL – ostré tipy (`nfl-elo-v1`)

Model `nfl-elo-v1` (Elo z brány G0-NFL: K 20, výhoda domáceho 48, prenos 0,6), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-10-29 – 2027-01-10: log loss ≤ 0,6620 (`docs/gate-nfl-G2.md`).

Stav k 2026-12-29 17:13 UTC: zamknutých tipov 149, vyhodnotených 132, čaká na výsledok 17.

**Spolu: 86 z 132 (65,2 %), log loss 0,5746, Brier 0,1970**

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
|       16 |       16 |           10 | 62,5 %     | 0,6377     |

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
| ARI @ NO  | NO    | 67 %    | 16:41      | ✅  |
| CAR @ PIT | PIT   | 60 %    | 16:6       | ❌  |
| CLE @ BAL | CLE   | 50 %    | 20:23      | ❌  |
| LAC @ MIA | LAC   | 54 %    | 22:20      | ✅  |
| NE @ NYJ  | NE    | 66 %    | 0:34       | ❌  |
| TB @ ATL  | ATL   | 52 %    | 26:9       | ❌  |
| TEN @ LV  | LV    | 61 %    | 10:16      | ✅  |
| SF @ KC   | SF    | 64 %    | 9:20       | ❌  |
| JAX @ DAL | JAX   | 71 %    | 30:24      | ✅  |
| NYG @ DET | DET   | 75 %    | 10:17      | ✅  |
