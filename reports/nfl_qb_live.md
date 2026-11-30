# NFL – ostré tipy (`nfl-elo-qb-v1`)

Model `nfl-elo-qb-v1` (Elo z G0-NFL + náhradník quarterback −65 Elo), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-11-12 – 2027-01-10: log loss ≤ 0,6602 (`docs/gate-nfl-qb-G2.md`).

Stav k 2026-11-30 02:42 UTC: zamknutých tipov 43, vyhodnotených 41, čaká na výsledok 2.

**Spolu: 29 z 41 (70,7 %), log loss 0,5424, Brier 0,1834**

## Po týždňoch

|   týždeň |   zápasy |   tip vyšiel | presnosť   | log loss   |
|---------:|---------:|-------------:|:-----------|:-----------|
|       10 |       14 |            9 | 64,3 %     | 0,5649     |
|       11 |       13 |            9 | 69,2 %     | 0,5661     |
|       12 |       14 |           11 | 78,6 %     | 0,4978     |

## Posledný týždeň (12.)

Výsledok je hostia : domáci.

| zápas     | tip   | šanca   | výsledok   |    |
|:----------|:------|:--------|:-----------|:---|
| GB @ LA   | LA    | 67 %    | 13:26      | ✅  |
| CHI @ DET | DET   | 57 %    | 39:35      | ❌  |
| PHI @ DAL | DAL   | 73 %    | 39:38      | ❌  |
| KC @ BUF  | BUF   | 70 %    | 10:13      | ✅  |
| DEN @ PIT | DEN   | 59 %    | 5:27       | ❌  |
| ATL @ MIN | MIN   | 70 %    | 14:28      | ✅  |
| BAL @ HOU | HOU   | 77 %    | 23:26      | ✅  |
| NO @ CIN  | CIN   | 80 %    | 9:19       | ✅  |
| NYG @ IND | NYG   | 68 %    | 34:30      | ✅  |
| NYJ @ MIA | NYJ   | 52 %    | 23:12      | ✅  |
| TEN @ JAX | JAX   | 90 %    | 20:37      | ✅  |
| NE @ LAC  | NE    | 65 %    | 35:10      | ✅  |
| SEA @ SF  | SF    | 70 %    | 17:20      | ✅  |
| WAS @ ARI | WAS   | 66 %    | 27:17      | ✅  |
