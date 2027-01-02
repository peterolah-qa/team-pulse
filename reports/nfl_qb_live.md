# NFL – ostré tipy (`nfl-elo-qb-v1`)

Model `nfl-elo-qb-v1` (Elo z G0-NFL + náhradník quarterback −65 Elo), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-11-12 – 2027-01-10: log loss ≤ 0,6602 (`docs/gate-nfl-qb-G2.md`).

Stav k 2027-01-02 01:58 UTC: zamknutých tipov 120, vyhodnotených 104, čaká na výsledok 16.

**Spolu: 71 z 104 (68,3 %), log loss 0,5846, Brier 0,2011**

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
|       17 |        1 |            1 | 100,0 %    | 0,3117     |

## Posledný týždeň (17.)

Výsledok je hostia : domáci.

| zápas     | tip   | šanca   | výsledok   |    |
|:----------|:------|:--------|:-----------|:---|
| BAL @ CIN | CIN   | 73 %    | 30:37      | ✅  |
