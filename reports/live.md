# Ostrá prevádzka: vyhodnotenie predpovedí

Základná časť: 2026-10-20 – 2026-12-18 · uložené predpovede 411 · s výsledkom 398 · čaká na výsledok 13

Odohrané zápasy bez uloženej predpovede: **0**

| | Ostrá prevádzka | Backtest v1 |
|:--|--:|--:|
| Zápasy | 398 | sezóny 2023/24 – 2025/26 |
| Presnosť | 65,1 % (± 4,7 p. b.) | 67,3 % |
| Log loss | 0,6331 | 0,5996 |
| Brier | 0,2217 | 0,2068 |

Log loss a Brier: nižšie = lepšie. ± je 95 % interval presnosti; pri ~100 zápasoch je asi ±9 p. b., férové porovnanie s backtestom až okolo 500 zápasov.

## Kalibrácia

Keď model dá favoritovi X %, vyhrá favorit naozaj približne X %?

| Pásmo | Zápasy | Predpoveď | Skutočnosť |
|:--|--:|--:|--:|
| 50 – 60 % | 99 | 55,1 % | 58,6 % |
| 60 – 70 % | 116 | 64,8 % | 56,0 % |
| 70 – 80 % | 108 | 74,6 % | 69,4 % |
| 80 – 90 % | 65 | 84,6 % | 80,0 % |
| 90 – 100 % | 10 | 91,9 % | 90,0 % |

## Podľa istoty

| Istota | Zápasy | Presnosť |
|:--|--:|--:|
| vysoká | 374 | 63,9 % |
| stredná | 4 | 100,0 % |
| nízka | 20 | 80,0 % |

## Posledné zápasy

| Dátum | Zápas | Šanca domácich | Skóre | Tip |
|:--|:--|--:|:--|:--|
| 2026-12-17 | ATL @ DEN | 73,4 % | 122 : 115 | ✗ |
| 2026-12-17 | DAL @ PHI | 74,9 % | 108 : 111 | ✓ |
| 2026-12-17 | POR @ IND | 41,4 % | 108 : 100 | ✓ |
| 2026-12-16 | LAL @ MIN | 49,8 % | 121 : 118 | ✓ |
| 2026-12-16 | MIL @ HOU | 89,7 % | 111 : 122 | ✓ |
| 2026-12-16 | SAC @ OKC | 86,4 % | 102 : 113 | ✓ |
| 2026-12-16 | NYK @ NOP | 20,9 % | 114 : 113 | ✓ |
| 2026-12-16 | MIA @ MEM | 43,3 % | 106 : 113 | ✗ |
| 2026-12-16 | UTA @ CHI | 61,9 % | 96 : 131 | ✓ |
| 2026-12-16 | SAS @ TOR | 44,9 % | 106 : 93 | ✓ |
| 2026-12-16 | DAL @ BKN | 39,7 % | 124 : 118 | ✓ |
| 2026-12-16 | CLE @ ORL | 66,5 % | 130 : 112 | ✗ |
| 2026-12-16 | GSW @ IND | 56,3 % | 106 : 129 | ✓ |
| 2026-12-16 | PHX @ DET | 70,2 % | 120 : 108 | ✗ |
| 2026-12-16 | LAC @ CHA | 60,9 % | 86 : 109 | ✓ |
| 2026-12-16 | WAS @ BOS | 88,8 % | 114 : 119 | ✓ |
| 2026-12-15 | DEN @ POR | 51,1 % | 120 : 111 | ✗ |
| 2026-12-15 | SAS @ CLE | 26,2 % | 117 : 113 | ✓ |
| 2026-12-14 | NOP @ LAL | 74,6 % | 103 : 111 | ✓ |
| 2026-12-14 | MIN @ UTA | 33,2 % | 119 : 115 | ✓ |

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
