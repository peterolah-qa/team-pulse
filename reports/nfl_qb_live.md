# NFL – ostré tipy (`nfl-elo-qb-v1`)

Model `nfl-elo-qb-v1` (Elo z G0-NFL + náhradník quarterback −65 Elo), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-11-12 – 2027-01-10: log loss ≤ 0,6602 (`docs/gate-nfl-qb-G2.md`).

Stav k 2026-12-22 16:43 UTC: zamknutých tipov 104, vyhodnotených 87, čaká na výsledok 17.

**Spolu: 59 z 87 (67,8 %), log loss 0,5847, Brier 0,2019**

## Po týždňoch

|   týždeň |   zápasy |   tip vyšiel | presnosť   | log loss   |
|---------:|---------:|-------------:|:-----------|:-----------|
|       10 |       14 |            9 | 64,3 %     | 0,5649     |
|       11 |       13 |            9 | 69,2 %     | 0,5661     |
|       12 |       16 |           11 | 68,8 %     | 0,5776     |
|       13 |       14 |            9 | 64,3 %     | 0,6539     |
|       14 |       15 |           11 | 73,3 %     | 0,5027     |
|       15 |       15 |           10 | 66,7 %     | 0,6444     |

## Posledný týždeň (15.)

Výsledok je hostia : domáci.

| zápas     | tip   | šanca   | výsledok   |    |
|:----------|:------|:--------|:-----------|:---|
| SF @ LAC  | SF    | 84 %    | 31:21      | ✅  |
| SEA @ PHI | SEA   | 80 %    | 25:17      | ✅  |
| CHI @ BUF | BUF   | 60 %    | 28:34      | ✅  |
| ATL @ WAS | WAS   | 76 %    | 22:21      | ❌  |
| CIN @ CAR | CIN   | 57 %    | 20:45      | ❌  |
| CLE @ NYG | NYG   | 63 %    | 13:21      | ✅  |
| IND @ TEN | TEN   | 53 %    | 14:20      | ✅  |
| JAX @ HOU | JAX   | 59 %    | 16:10      | ✅  |
| MIA @ GB  | GB    | 83 %    | 7:28       | ✅  |
| NO @ TB   | TB    | 78 %    | 32:20      | ❌  |
| NYJ @ ARI | NYJ   | 56 %    | 35:14      | ✅  |
| DAL @ LA  | LA    | 75 %    | 23:30      | ✅  |
| DEN @ LV  | DEN   | 76 %    | 31:30      | ✅  |
| DET @ MIN | MIN   | 56 %    | 27:24      | ❌  |
| NE @ KC   | KC    | 70 %    | 23:20      | ❌  |
