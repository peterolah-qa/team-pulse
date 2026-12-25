# NFL – ostré tipy (`nfl-elo-v1`)

Model `nfl-elo-v1` (Elo z brány G0-NFL: K 20, výhoda domáceho 48, prenos 0,6), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-10-29 – 2027-01-10: log loss ≤ 0,6620 (`docs/gate-nfl-G2.md`).

Stav k 2026-12-25 01:18 UTC: zamknutých tipov 133, vyhodnotených 116, čaká na výsledok 17.

**Spolu: 76 z 116 (65,5 %), log loss 0,5659, Brier 0,1934**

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

## Posledný týždeň (15.)

Výsledok je hostia : domáci.

| zápas     | tip   | šanca   | výsledok   |    |
|:----------|:------|:--------|:-----------|:---|
| SF @ LAC  | SF    | 84 %    | 31:21      | ✅  |
| SEA @ PHI | SEA   | 80 %    | 25:17      | ✅  |
| CHI @ BUF | BUF   | 60 %    | 28:34      | ✅  |
| ATL @ WAS | WAS   | 68 %    | 22:21      | ❌  |
| CIN @ CAR | CIN   | 57 %    | 20:45      | ❌  |
| CLE @ NYG | NYG   | 54 %    | 13:21      | ✅  |
| IND @ TEN | IND   | 57 %    | 14:20      | ❌  |
| JAX @ HOU | JAX   | 59 %    | 16:10      | ✅  |
| MIA @ GB  | GB    | 83 %    | 7:28       | ✅  |
| NO @ TB   | TB    | 71 %    | 32:20      | ❌  |
| NYJ @ ARI | ARI   | 53 %    | 35:14      | ❌  |
| DAL @ LA  | LA    | 75 %    | 23:30      | ✅  |
| DEN @ LV  | DEN   | 76 %    | 31:30      | ✅  |
| DET @ MIN | MIN   | 56 %    | 27:24      | ❌  |
| NE @ KC   | KC    | 61 %    | 23:20      | ❌  |
