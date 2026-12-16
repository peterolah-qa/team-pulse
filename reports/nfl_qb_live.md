# NFL – ostré tipy (`nfl-elo-qb-v1`)

Model `nfl-elo-qb-v1` (Elo z G0-NFL + náhradník quarterback −65 Elo), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-11-12 – 2027-01-10: log loss ≤ 0,6602 (`docs/gate-nfl-qb-G2.md`).

Stav k 2026-12-16 19:26 UTC: zamknutých tipov 88, vyhodnotených 72, čaká na výsledok 16.

**Spolu: 49 z 72 (68,1 %), log loss 0,5723, Brier 0,1967**

## Po týždňoch

|   týždeň |   zápasy |   tip vyšiel | presnosť   | log loss   |
|---------:|---------:|-------------:|:-----------|:-----------|
|       10 |       14 |            9 | 64,3 %     | 0,5649     |
|       11 |       13 |            9 | 69,2 %     | 0,5661     |
|       12 |       16 |           11 | 68,8 %     | 0,5776     |
|       13 |       14 |            9 | 64,3 %     | 0,6539     |
|       14 |       15 |           11 | 73,3 %     | 0,5027     |

## Posledný týždeň (14.)

Výsledok je hostia : domáci.

| zápas     | tip   | šanca   | výsledok   |    |
|:----------|:------|:--------|:-----------|:---|
| MIN @ NE  | MIN   | 59 %    | 10:9       | ✅  |
| ATL @ CLE | CLE   | 60 %    | 13:27      | ✅  |
| CHI @ MIA | CHI   | 85 %    | 29:23      | ✅  |
| DEN @ NYJ | DEN   | 74 %    | 24:22      | ✅  |
| HOU @ WAS | HOU   | 55 %    | 19:22      | ❌  |
| IND @ PHI | PHI   | 71 %    | 27:0       | ❌  |
| KC @ CIN  | KC    | 50 %    | 20:30      | ❌  |
| NO @ CAR  | CAR   | 78 %    | 35:52      | ✅  |
| TB @ BAL  | TB    | 56 %    | 33:32      | ✅  |
| TEN @ DET | DET   | 88 %    | 24:31      | ✅  |
| LAC @ LV  | LV    | 59 %    | 41:18      | ❌  |
| LA @ SF   | SF    | 69 %    | 12:27      | ✅  |
| NYG @ SEA | SEA   | 75 %    | 10:38      | ✅  |
| BUF @ GB  | BUF   | 64 %    | 40:37      | ✅  |
| PIT @ JAX | JAX   | 69 %    | 9:27       | ✅  |
