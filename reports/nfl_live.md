# NFL – ostré tipy (`nfl-elo-v1`)

Model `nfl-elo-v1` (Elo z brány G0-NFL: K 20, výhoda domáceho 48, prenos 0,6), tipy zamknuté pred výkopom (`team_pulse.nfl.predict`), výsledky z nflverse games.csv (zdroj nflverse / Lee Sharpe). Brána G2 2026-10-29 – 2027-01-10: log loss ≤ 0,6620 (`docs/gate-nfl-G2.md`).

Stav k 2026-12-12 02:26 UTC: zamknutých tipov 101, vyhodnotených 87, čaká na výsledok 14.

**Spolu: 59 z 87 (67,8 %), log loss 0,5628, Brier 0,1917**

## Po týždňoch

|   týždeň |   zápasy |   tip vyšiel | presnosť   | log loss   |
|---------:|---------:|-------------:|:-----------|:-----------|
|        8 |       14 |           10 | 71,4 %     | 0,5423     |
|        9 |       15 |           12 | 80,0 %     | 0,4975     |
|       10 |       14 |            9 | 64,3 %     | 0,5970     |
|       11 |       13 |            9 | 69,2 %     | 0,5486     |
|       12 |       16 |           10 | 62,5 %     | 0,5828     |
|       13 |       14 |            9 | 64,3 %     | 0,5999     |
|       14 |        1 |            0 | 0,0 %      | 0,6982     |

## Posledný týždeň (14.)

Výsledok je hostia : domáci.

| zápas    | tip   | šanca   | výsledok   |    |
|:---------|:------|:--------|:-----------|:---|
| MIN @ NE | NE    | 50 %    | 10:9       | ❌  |
