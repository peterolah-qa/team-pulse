# NFL – ostré tipy (`nfl-elo-qb-v1`)

Model `nfl-elo-qb-v1` (Elo z G0-NFL + náhradník quarterback −65 Elo), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-11-12 – 2027-01-10: log loss ≤ 0,6602 (`docs/gate-nfl-qb-G2.md`).

Stav k 2026-12-29 17:13 UTC: zamknutých tipov 120, vyhodnotených 103, čaká na výsledok 17.

**Spolu: 70 z 103 (68,0 %), log loss 0,5872, Brier 0,2024**

## Po týždňoch

|   týždeň |   zápasy |   tip vyšiel | presnosť   | log loss   |
|---------:|---------:|-------------:|:-----------|:-----------|
|       10 |       14 |            9 | 64,3 %     | 0,5649     |
|       11 |       13 |            9 | 69,2 %     | 0,5661     |
|       12 |       16 |           11 | 68,8 %     | 0,5776     |
|       13 |       14 |            9 | 64,3 %     | 0,6539     |
|       14 |       15 |           11 | 73,3 %     | 0,5027     |
|       15 |       15 |           10 | 66,7 %     | 0,6444     |
|       16 |       16 |           11 | 68,8 %     | 0,6008     |

## Posledný týždeň (16.)

Výsledok je hostia : domáci.

| zápas     | tip   | šanca   | výsledok   |    |
|:----------|:------|:--------|:-----------|:---|
| HOU @ PHI | HOU   | 63 %    | 17:13      | ✅  |
| GB @ CHI  | CHI   | 72 %    | 19:21      | ✅  |
| BUF @ DEN | BUF   | 56 %    | 24:20      | ✅  |
| LA @ SEA  | SEA   | 66 %    | 13:20      | ✅  |
| CIN @ IND | CIN   | 74 %    | 41:23      | ✅  |
| WAS @ MIN | MIN   | 76 %    | 17:10      | ❌  |
| ARI @ NO  | NO    | 59 %    | 16:41      | ✅  |
| CAR @ PIT | PIT   | 51 %    | 16:6       | ❌  |
| CLE @ BAL | CLE   | 50 %    | 20:23      | ❌  |
| LAC @ MIA | LAC   | 54 %    | 22:20      | ✅  |
| NE @ NYJ  | NE    | 58 %    | 0:34       | ❌  |
| TB @ ATL  | TB    | 57 %    | 26:9       | ✅  |
| TEN @ LV  | LV    | 61 %    | 10:16      | ✅  |
| SF @ KC   | SF    | 64 %    | 9:20       | ❌  |
| JAX @ DAL | JAX   | 71 %    | 30:24      | ✅  |
| NYG @ DET | DET   | 75 %    | 10:17      | ✅  |
