# NFL – ostré tipy (`nfl-elo-qb-v1`)

Model `nfl-elo-qb-v1` (Elo z G0-NFL + náhradník quarterback −65 Elo), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-11-12 – 2027-01-10: log loss ≤ 0,6602 (`docs/gate-nfl-qb-G2.md`).

Stav k 2026-12-19 19:06 UTC: zamknutých tipov 88, vyhodnotených 73, čaká na výsledok 15.

**Spolu: 50 z 73 (68,5 %), log loss 0,5669, Brier 0,1944**

## Po týždňoch

|   týždeň |   zápasy |   tip vyšiel | presnosť   | log loss   |
|---------:|---------:|-------------:|:-----------|:-----------|
|       10 |       14 |            9 | 64,3 %     | 0,5649     |
|       11 |       13 |            9 | 69,2 %     | 0,5661     |
|       12 |       16 |           11 | 68,8 %     | 0,5776     |
|       13 |       14 |            9 | 64,3 %     | 0,6539     |
|       14 |       15 |           11 | 73,3 %     | 0,5027     |
|       15 |        1 |            1 | 100,0 %    | 0,1802     |

## Posledný týždeň (15.)

Výsledok je hostia : domáci.

| zápas    | tip   | šanca   | výsledok   |    |
|:---------|:------|:--------|:-----------|:---|
| SF @ LAC | SF    | 84 %    | 31:21      | ✅  |
