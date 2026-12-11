# Ostrá prevádzka: vyhodnotenie predpovedí

Základná časť: 2026-10-20 – 2026-12-11 · uložené predpovede 356 · s výsledkom 355 · čaká na výsledok 1

Odohrané zápasy bez uloženej predpovede: **0**

| | Ostrá prevádzka | Backtest v1 |
|:--|--:|--:|
| Zápasy | 355 | sezóny 2023/24 – 2025/26 |
| Presnosť | 64,8 % (± 5,0 p. b.) | 67,3 % |
| Log loss | 0,6350 | 0,5996 |
| Brier | 0,2224 | 0,2068 |

Log loss a Brier: nižšie = lepšie. ± je 95 % interval presnosti; pri ~100 zápasoch je asi ±9 p. b., férové porovnanie s backtestom až okolo 500 zápasov.

## Kalibrácia

Keď model dá favoritovi X %, vyhrá favorit naozaj približne X %?

| Pásmo | Zápasy | Predpoveď | Skutočnosť |
|:--|--:|--:|--:|
| 50 – 60 % | 83 | 55,3 % | 57,8 % |
| 60 – 70 % | 106 | 64,9 % | 55,7 % |
| 70 – 80 % | 96 | 74,5 % | 68,8 % |
| 80 – 90 % | 60 | 84,4 % | 80,0 % |
| 90 – 100 % | 10 | 91,9 % | 90,0 % |

## Podľa istoty

| Istota | Zápasy | Presnosť |
|:--|--:|--:|
| vysoká | 335 | 63,9 % |
| stredná | 3 | 100,0 % |
| nízka | 17 | 76,5 % |

## Posledné zápasy

| Dátum | Zápas | Šanca domácich | Skóre | Tip |
|:--|:--|--:|:--|:--|
| 2026-12-10 | HOU @ LAC | 26,3 % | 127 : 113 | ✓ |
| 2026-12-10 | MIN @ SAC | 23,4 % | 106 : 109 | ✗ |
| 2026-12-10 | UTA @ LAL | 70,4 % | 120 : 119 | ✗ |
| 2026-12-10 | DEN @ GSW | 42,9 % | 117 : 142 | ✗ |
| 2026-12-10 | OKC @ PHX | 50,5 % | 123 : 104 | ✗ |
| 2026-12-10 | POR @ DAL | 48,2 % | 95 : 129 | ✗ |
| 2026-12-10 | TOR @ MIL | 34,9 % | 130 : 119 | ✓ |
| 2026-12-10 | CLE @ MIA | 60,8 % | 89 : 139 | ✓ |
| 2026-12-10 | NOP @ BKN | 57,7 % | 116 : 121 | ✓ |
| 2026-12-10 | DET @ PHI | 65,1 % | 110 : 93 | ✗ |
| 2026-12-10 | IND @ WAS | 47,5 % | 105 : 106 | ✗ |
| 2026-12-10 | CHI @ ORL | 78,0 % | 106 : 101 | ✗ |
| 2026-12-10 | NYK @ CHA | 33,3 % | 114 : 103 | ✓ |
| 2026-12-08 | SAS @ MEM | 24,8 % | 109 : 91 | ✓ |
| 2026-12-08 | BOS @ ATL | 48,3 % | 111 : 97 | ✓ |
| 2026-12-07 | GSW @ NOP | 46,5 % | 120 : 119 | ✓ |
| 2026-12-07 | BKN @ CHI | 66,1 % | 118 : 91 | ✗ |
| 2026-12-07 | CHA @ TOR | 67,7 % | 111 : 117 | ✓ |
| 2026-12-07 | MIA @ IND | 50,7 % | 110 : 138 | ✓ |
| 2026-12-06 | SAC @ DEN | 89,4 % | 102 : 115 | ✓ |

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
