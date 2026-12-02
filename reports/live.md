# Ostrá prevádzka: vyhodnotenie predpovedí

Základná časť: 2026-10-20 – 2026-12-02 · uložené predpovede 322 · s výsledkom 311 · čaká na výsledok 11

Odohrané zápasy bez uloženej predpovede: **0**

| | Ostrá prevádzka | Backtest v1 |
|:--|--:|--:|
| Zápasy | 311 | sezóny 2023/24 – 2025/26 |
| Presnosť | 65,6 % (± 5,3 p. b.) | 67,3 % |
| Log loss | 0,6258 | 0,5996 |
| Brier | 0,2187 | 0,2068 |

Log loss a Brier: nižšie = lepšie. ± je 95 % interval presnosti; pri ~100 zápasoch je asi ±9 p. b., férové porovnanie s backtestom až okolo 500 zápasov.

## Kalibrácia

Keď model dá favoritovi X %, vyhrá favorit naozaj približne X %?

| Pásmo | Zápasy | Predpoveď | Skutočnosť |
|:--|--:|--:|--:|
| 50 – 60 % | 69 | 55,6 % | 59,4 % |
| 60 – 70 % | 96 | 64,8 % | 55,2 % |
| 70 – 80 % | 84 | 74,4 % | 69,0 % |
| 80 – 90 % | 52 | 84,2 % | 82,7 % |
| 90 – 100 % | 10 | 91,9 % | 90,0 % |

## Podľa istoty

| Istota | Zápasy | Presnosť |
|:--|--:|--:|
| vysoká | 292 | 64,7 % |
| stredná | 3 | 100,0 % |
| nízka | 16 | 75,0 % |

## Posledné zápasy

| Dátum | Zápas | Šanca domácich | Skóre | Tip |
|:--|:--|--:|:--|:--|
| 2026-12-01 | MIN @ POR | 59,4 % | 113 : 104 | ✗ |
| 2026-12-01 | UTA @ GSW | 72,8 % | 114 : 110 | ✗ |
| 2026-12-01 | LAC @ PHX | 71,0 % | 104 : 94 | ✗ |
| 2026-12-01 | TOR @ HOU | 74,7 % | 114 : 119 | ✓ |
| 2026-12-01 | NYK @ CHI | 24,1 % | 117 : 123 | ✗ |
| 2026-12-01 | ATL @ MIA | 58,9 % | 100 : 105 | ✓ |
| 2026-12-01 | MEM @ PHI | 72,2 % | 97 : 103 | ✓ |
| 2026-12-01 | IND @ CLE | 73,0 % | 124 : 107 | ✗ |
| 2026-11-30 | NOP @ SAC | 55,5 % | 113 : 105 | ✗ |
| 2026-11-30 | SAS @ MIL | 31,4 % | 125 : 132 | ✗ |
| 2026-11-30 | BOS @ DAL | 50,3 % | 125 : 101 | ✗ |
| 2026-11-30 | LAL @ HOU | 66,7 % | 105 : 110 | ✓ |
| 2026-11-30 | OKC @ BKN | 23,6 % | 109 : 101 | ✓ |
| 2026-11-30 | DEN @ DET | 61,5 % | 99 : 112 | ✓ |
| 2026-11-30 | WAS @ CHA | 67,8 % | 103 : 115 | ✓ |
| 2026-11-29 | MIN @ SAC | 27,1 % | 116 : 98 | ✓ |
| 2026-11-29 | LAC @ GSW | 64,0 % | 103 : 105 | ✓ |
| 2026-11-29 | NOP @ POR | 85,4 % | 109 : 112 | ✓ |
| 2026-11-29 | DEN @ TOR | 39,8 % | 105 : 118 | ✗ |
| 2026-11-29 | ATL @ NYK | 76,8 % | 132 : 108 | ✗ |

## Príprava (skúška archívu, mimo G2)

Uložené predpovede 60 · s výsledkom 60 · presnosť 50,0 %

Hviezdy v príprave hrajú menej a model je naučený na základnú časť, takže tieto čísla nič nehovoria o kvalite modelu. Overujú len, že sa predpovede ukladajú a výsledky dopĺňajú.

| Dátum | Zápas | Šanca domácich | Skóre | Tip |
|:--|:--|--:|:--|:--|
| 2026-10-16 | DEN @ LAL | 53,9 % | 121 : 106 | ✗ |
| 2026-10-16 | UTA @ PHX | 78,0 % | 119 : 116 | ✗ |
| 2026-10-16 | POR @ GSW | 44,7 % | 118 : 128 | ✗ |
| 2026-10-16 | SAC @ SAS | 90,5 % | 97 : 126 | ✓ |
| 2026-10-16 | WAS @ NOP | 75,9 % | 106 : 107 | ✓ |
| 2026-10-16 | CHA @ MEM | 26,4 % | 98 : 116 | ✗ |
| 2026-10-16 | MIN @ CHI | 40,4 % | 116 : 133 | ✗ |
| 2026-10-16 | ATL @ DAL | 41,8 % | 135 : 111 | ✓ |
| 2026-10-16 | MIL @ IND | 61,5 % | 128 : 127 | ✗ |
| 2026-10-16 | TOR @ DET | 76,8 % | 125 : 129 | ✓ |
