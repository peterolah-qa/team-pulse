# NFL – ostré tipy (`nfl-elo-qb-v1`)

Model `nfl-elo-qb-v1` (Elo z G0-NFL + náhradník quarterback −65 Elo), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-11-12 – 2027-01-10: log loss ≤ 0,6602 (`docs/gate-nfl-qb-G2.md`).

Stav k 2026-12-04 08:44 UTC: zamknutých tipov 57, vyhodnotených 44, čaká na výsledok 13.

**Spolu: 29 z 44 (65,9 %), log loss 0,5795, Brier 0,2005**

## Po týždňoch

|   týždeň |   zápasy |   tip vyšiel | presnosť   | log loss   |
|---------:|---------:|-------------:|:-----------|:-----------|
|       10 |       14 |            9 | 64,3 %     | 0,5649     |
|       11 |       13 |            9 | 69,2 %     | 0,5661     |
|       12 |       16 |           11 | 68,8 %     | 0,5776     |
|       13 |        1 |            0 | 0,0 %      | 0,9872     |

## Posledný týždeň (13.)

Výsledok je hostia : domáci.

| zápas   | tip   | šanca   | výsledok   |    |
|:--------|:------|:--------|:-----------|:---|
| KC @ LA | LA    | 63 %    | 17:10      | ❌  |
