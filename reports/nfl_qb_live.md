# NFL – ostré tipy (`nfl-elo-qb-v1`)

Model `nfl-elo-qb-v1` (Elo z G0-NFL + náhradník quarterback −65 Elo), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-11-12 – 2027-01-10: log loss ≤ 0,6602 (`docs/gate-nfl-qb-G2.md`).

Stav k 2026-12-10 00:03 UTC: zamknutých tipov 72, vyhodnotených 57, čaká na výsledok 15.

**Spolu: 38 z 57 (66,7 %), log loss 0,5906, Brier 0,2053**

## Po týždňoch

|   týždeň |   zápasy |   tip vyšiel | presnosť   | log loss   |
|---------:|---------:|-------------:|:-----------|:-----------|
|       10 |       14 |            9 | 64,3 %     | 0,5649     |
|       11 |       13 |            9 | 69,2 %     | 0,5661     |
|       12 |       16 |           11 | 68,8 %     | 0,5776     |
|       13 |       14 |            9 | 64,3 %     | 0,6539     |

## Posledný týždeň (13.)

Výsledok je hostia : domáci.

| zápas     | tip   | šanca   | výsledok   |    |
|:----------|:------|:--------|:-----------|:---|
| KC @ LA   | LA    | 63 %    | 17:10      | ❌  |
| CIN @ CLE | CIN   | 74 %    | 10:27      | ❌  |
| DET @ ATL | DET   | 71 %    | 20:12      | ✅  |
| GB @ NO   | GB    | 70 %    | 33:20      | ✅  |
| JAX @ CHI | CHI   | 60 %    | 9:27       | ✅  |
| LAC @ TB  | TB    | 77 %    | 12:20      | ✅  |
| SF @ NYG  | SF    | 67 %    | 33:23      | ✅  |
| WAS @ TEN | WAS   | 69 %    | 20:27      | ❌  |
| MIA @ DEN | DEN   | 91 %    | 10:41      | ✅  |
| PHI @ ARI | PHI   | 63 %    | 38:39      | ❌  |
| BUF @ NE  | BUF   | 73 %    | 24:26      | ❌  |
| CAR @ MIN | MIN   | 63 %    | 17:30      | ✅  |
| HOU @ PIT | PIT   | 51 %    | 10:13      | ✅  |
| DAL @ SEA | SEA   | 77 %    | 10:36      | ✅  |
