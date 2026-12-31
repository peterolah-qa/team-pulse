# Ostrá prevádzka: vyhodnotenie predpovedí

Základná časť: 2026-10-20 – 2026-12-31 · uložené predpovede 506 · s výsledkom 496 · čaká na výsledok 10

Odohrané zápasy bez uloženej predpovede: **0**

| | Ostrá prevádzka | Backtest v1 |
|:--|--:|--:|
| Zápasy | 496 | sezóny 2023/24 – 2025/26 |
| Presnosť | 65,3 % (± 4,2 p. b.) | 67,3 % |
| Log loss | 0,6314 | 0,5996 |
| Brier | 0,2203 | 0,2068 |

Log loss a Brier: nižšie = lepšie. ± je 95 % interval presnosti; pri ~100 zápasoch je asi ±9 p. b., férové porovnanie s backtestom až okolo 500 zápasov.

## Kalibrácia

Keď model dá favoritovi X %, vyhrá favorit naozaj približne X %?

| Pásmo | Zápasy | Predpoveď | Skutočnosť |
|:--|--:|--:|--:|
| 50 – 60 % | 122 | 55,2 % | 58,2 % |
| 60 – 70 % | 144 | 64,7 % | 58,3 % |
| 70 – 80 % | 137 | 74,5 % | 69,3 % |
| 80 – 90 % | 82 | 84,6 % | 80,5 % |
| 90 – 100 % | 11 | 91,7 % | 81,8 % |

## Podľa istoty

| Istota | Zápasy | Presnosť |
|:--|--:|--:|
| vysoká | 465 | 64,5 % |
| stredná | 6 | 100,0 % |
| nízka | 25 | 72,0 % |

## Posledné zápasy

| Dátum | Zápas | Šanca domácich | Skóre | Tip |
|:--|:--|--:|:--|:--|
| 2026-12-30 | HOU @ GSW | 46,0 % | 105 : 106 | ✗ |
| 2026-12-30 | NYK @ UTA | 33,1 % | 115 : 111 | ✓ |
| 2026-12-30 | PHI @ PHX | 67,1 % | 117 : 123 | ✓ |
| 2026-12-30 | BOS @ CHI | 23,0 % | 115 : 100 | ✓ |
| 2026-12-30 | WAS @ TOR | 71,7 % | 100 : 113 | ✓ |
| 2026-12-30 | NOP @ DET | 85,8 % | 97 : 115 | ✓ |
| 2026-12-29 | HOU @ LAL | 56,5 % | 113 : 131 | ✓ |
| 2026-12-29 | PHI @ SAC | 28,0 % | 128 : 85 | ✓ |
| 2026-12-29 | BKN @ POR | 75,5 % | 118 : 132 | ✓ |
| 2026-12-29 | MIL @ OKC | 88,7 % | 104 : 116 | ✓ |
| 2026-12-29 | SAS @ MEM | 25,2 % | 123 : 104 | ✓ |
| 2026-12-29 | MIA @ DAL | 58,5 % | 99 : 115 | ✓ |
| 2026-12-29 | LAC @ IND | 70,3 % | 118 : 120 | ✓ |
| 2026-12-29 | ORL @ CHA | 59,1 % | 79 : 102 | ✓ |
| 2026-12-29 | CHI @ ATL | 66,8 % | 111 : 112 | ✓ |
| 2026-12-28 | MIN @ DEN | 72,7 % | 113 : 101 | ✗ |
| 2026-12-28 | GSW @ PHX | 75,3 % | 107 : 110 | ✓ |
| 2026-12-28 | CLE @ BOS | 82,1 % | 120 : 134 | ✓ |
| 2026-12-28 | NOP @ TOR | 68,1 % | 95 : 108 | ✓ |
| 2026-12-27 | MEM @ LAL | 60,5 % | 98 : 110 | ✓ |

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
