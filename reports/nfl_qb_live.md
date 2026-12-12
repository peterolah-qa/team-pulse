# NFL – ostré tipy (`nfl-elo-qb-v1`)

Model `nfl-elo-qb-v1` (Elo z G0-NFL + náhradník quarterback −65 Elo), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-11-12 – 2027-01-10: log loss ≤ 0,6602 (`docs/gate-nfl-qb-G2.md`).

Stav k 2026-12-12 02:26 UTC: zamknutých tipov 72, vyhodnotených 58, čaká na výsledok 14.

**Spolu: 39 z 58 (67,2 %), log loss 0,5895, Brier 0,2047**

## Po týždňoch

|   týždeň |   zápasy |   tip vyšiel | presnosť   | log loss   |
|---------:|---------:|-------------:|:-----------|:-----------|
|       10 |       14 |            9 | 64,3 %     | 0,5649     |
|       11 |       13 |            9 | 69,2 %     | 0,5661     |
|       12 |       16 |           11 | 68,8 %     | 0,5776     |
|       13 |       14 |            9 | 64,3 %     | 0,6539     |
|       14 |        1 |            1 | 100,0 %    | 0,5276     |

## Posledný týždeň (14.)

Výsledok je hostia : domáci.

| zápas    | tip   | šanca   | výsledok   |    |
|:---------|:------|:--------|:-----------|:---|
| MIN @ NE | MIN   | 59 %    | 10:9       | ✅  |
