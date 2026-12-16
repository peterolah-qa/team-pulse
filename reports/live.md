# Ostrá prevádzka: vyhodnotenie predpovedí

Základná časť: 2026-10-20 – 2026-12-16 · uložené predpovede 396 · s výsledkom 382 · čaká na výsledok 14

Odohrané zápasy bez uloženej predpovede: **0**

| | Ostrá prevádzka | Backtest v1 |
|:--|--:|--:|
| Zápasy | 382 | sezóny 2023/24 – 2025/26 |
| Presnosť | 64,7 % (± 4,8 p. b.) | 67,3 % |
| Log loss | 0,6354 | 0,5996 |
| Brier | 0,2226 | 0,2068 |

Log loss a Brier: nižšie = lepšie. ± je 95 % interval presnosti; pri ~100 zápasoch je asi ±9 p. b., férové porovnanie s backtestom až okolo 500 zápasov.

## Kalibrácia

Keď model dá favoritovi X %, vyhrá favorit naozaj približne X %?

| Pásmo | Zápasy | Predpoveď | Skutočnosť |
|:--|--:|--:|--:|
| 50 – 60 % | 94 | 55,1 % | 57,4 % |
| 60 – 70 % | 112 | 64,9 % | 55,4 % |
| 70 – 80 % | 104 | 74,6 % | 70,2 % |
| 80 – 90 % | 62 | 84,5 % | 79,0 % |
| 90 – 100 % | 10 | 91,9 % | 90,0 % |

## Podľa istoty

| Istota | Zápasy | Presnosť |
|:--|--:|--:|
| vysoká | 360 | 63,6 % |
| stredná | 4 | 100,0 % |
| nízka | 18 | 77,8 % |

## Posledné zápasy

| Dátum | Zápas | Šanca domácich | Skóre | Tip |
|:--|:--|--:|:--|:--|
| 2026-12-15 | DEN @ POR | 51,1 % | 120 : 111 | ✗ |
| 2026-12-15 | SAS @ CLE | 26,2 % | 117 : 113 | ✓ |
| 2026-12-14 | NOP @ LAL | 74,6 % | 103 : 111 | ✓ |
| 2026-12-14 | MIN @ UTA | 33,2 % | 119 : 115 | ✓ |
| 2026-12-14 | ATL @ PHX | 52,8 % | 106 : 124 | ✓ |
| 2026-12-14 | NYK @ HOU | 44,0 % | 113 : 107 | ✓ |
| 2026-12-14 | GSW @ MEM | 56,8 % | 129 : 135 | ✓ |
| 2026-12-14 | MIL @ DAL | 75,9 % | 104 : 119 | ✓ |
| 2026-12-14 | MIA @ CHI | 28,3 % | 125 : 120 | ✓ |
| 2026-12-14 | WAS @ BOS | 75,9 % | 103 : 134 | ✓ |
| 2026-12-14 | PHI @ ORL | 50,8 % | 101 : 133 | ✓ |
| 2026-12-14 | BKN @ DET | 83,4 % | 108 : 106 | ✗ |
| 2026-12-14 | TOR @ CHA | 46,1 % | 99 : 110 | ✗ |
| 2026-12-13 | NOP @ SAC | 53,9 % | 122 : 110 | ✗ |
| 2026-12-13 | LAC @ SAS | 89,2 % | 106 : 111 | ✓ |
| 2026-12-13 | HOU @ CHI | 21,9 % | 107 : 115 | ✗ |
| 2026-12-13 | DET @ IND | 35,2 % | 108 : 122 | ✗ |
| 2026-12-13 | TOR @ OKC | 64,2 % | 110 : 116 | ✓ |
| 2026-12-13 | BOS @ BKN | 21,2 % | 115 : 105 | ✓ |
| 2026-12-12 | ATL @ POR | 56,5 % | 121 : 114 | ✗ |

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
