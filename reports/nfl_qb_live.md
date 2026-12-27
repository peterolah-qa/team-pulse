# NFL – ostré tipy (`nfl-elo-qb-v1`)

Model `nfl-elo-qb-v1` (Elo z G0-NFL + náhradník quarterback −65 Elo), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-11-12 – 2027-01-10: log loss ≤ 0,6602 (`docs/gate-nfl-qb-G2.md`).

Stav k 2026-12-27 16:08 UTC: zamknutých tipov 104, vyhodnotených 93, čaká na výsledok 11.

**Spolu: 64 z 93 (68,8 %), log loss 0,5846, Brier 0,2014**

## Po týždňoch

|   týždeň |   zápasy |   tip vyšiel | presnosť   | log loss   |
|---------:|---------:|-------------:|:-----------|:-----------|
|       10 |       14 |            9 | 64,3 %     | 0,5649     |
|       11 |       13 |            9 | 69,2 %     | 0,5661     |
|       12 |       16 |           11 | 68,8 %     | 0,5776     |
|       13 |       14 |            9 | 64,3 %     | 0,6539     |
|       14 |       15 |           11 | 73,3 %     | 0,5027     |
|       15 |       15 |           10 | 66,7 %     | 0,6444     |
|       16 |        6 |            5 | 83,3 %     | 0,5825     |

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
