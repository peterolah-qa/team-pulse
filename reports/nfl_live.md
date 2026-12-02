# NFL – ostré tipy (`nfl-elo-v1`)

Model `nfl-elo-v1` (Elo z brány G0-NFL: K 20, výhoda domáceho 48, prenos 0,6), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-10-29 – 2027-01-10: log loss ≤ 0,6620 (`docs/gate-nfl-G2.md`).

Stav k 2026-12-02 06:53 UTC: zamknutých tipov 86, vyhodnotených 72, čaká na výsledok 14.

**Spolu: 50 z 72 (69,4 %), log loss 0,5537, Brier 0,1876**

## Po týždňoch

|   týždeň |   zápasy |   tip vyšiel | presnosť   | log loss   |
|---------:|---------:|-------------:|:-----------|:-----------|
|        8 |       14 |           10 | 71,4 %     | 0,5423     |
|        9 |       15 |           12 | 80,0 %     | 0,4975     |
|       10 |       14 |            9 | 64,3 %     | 0,5970     |
|       11 |       13 |            9 | 69,2 %     | 0,5486     |
|       12 |       16 |           10 | 62,5 %     | 0,5828     |

## Posledný týždeň (12.)

Výsledok je hostia : domáci.

| zápas     | tip   | šanca   | výsledok   |    |
|:----------|:------|:--------|:-----------|:---|
| GB @ LA   | LA    | 67 %    | 13:26      | ✅  |
| CHI @ DET | DET   | 57 %    | 39:35      | ❌  |
| PHI @ DAL | DAL   | 65 %    | 39:38      | ❌  |
| KC @ BUF  | BUF   | 70 %    | 10:13      | ✅  |
| DEN @ PIT | DEN   | 59 %    | 5:27       | ❌  |
| ATL @ MIN | MIN   | 78 %    | 14:28      | ✅  |
| BAL @ HOU | HOU   | 69 %    | 23:26      | ✅  |
| NO @ CIN  | CIN   | 80 %    | 9:19       | ✅  |
| NYG @ IND | NYG   | 59 %    | 34:30      | ✅  |
| NYJ @ MIA | MIA   | 57 %    | 23:12      | ❌  |
| TEN @ JAX | JAX   | 90 %    | 20:37      | ✅  |
| NE @ LAC  | NE    | 65 %    | 35:10      | ✅  |
| SEA @ SF  | SF    | 62 %    | 17:20      | ✅  |
| WAS @ ARI | WAS   | 57 %    | 27:17      | ✅  |
| LV @ CLE  | CLE   | 66 %    | 16:13      | ❌  |
| CAR @ TB  | TB    | 61 %    | 38:20      | ❌  |
