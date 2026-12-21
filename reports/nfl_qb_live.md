# NFL – ostré tipy (`nfl-elo-qb-v1`)

Model `nfl-elo-qb-v1` (Elo z G0-NFL + náhradník quarterback −65 Elo), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-11-12 – 2027-01-10: log loss ≤ 0,6602 (`docs/gate-nfl-qb-G2.md`).

Stav k 2026-12-21 18:54 UTC: zamknutých tipov 88, vyhodnotených 86, čaká na výsledok 2.

**Spolu: 59 z 86 (68,6 %), log loss 0,5777, Brier 0,1986**

## Po týždňoch

|   týždeň |   zápasy |   tip vyšiel | presnosť   | log loss   |
|---------:|---------:|-------------:|:-----------|:-----------|
|       10 |       14 |            9 | 64,3 %     | 0,5649     |
|       11 |       13 |            9 | 69,2 %     | 0,5661     |
|       12 |       16 |           11 | 68,8 %     | 0,5776     |
|       13 |       14 |            9 | 64,3 %     | 0,6539     |
|       14 |       15 |           11 | 73,3 %     | 0,5027     |
|       15 |       14 |           10 | 71,4 %     | 0,6053     |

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
