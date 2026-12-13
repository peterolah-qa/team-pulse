# Ostrá prevádzka: vyhodnotenie predpovedí

Základná časť: 2026-10-20 – 2026-12-13 · uložené predpovede 370 · s výsledkom 363 · čaká na výsledok 7

Odohrané zápasy bez uloženej predpovede: **0**

| | Ostrá prevádzka | Backtest v1 |
|:--|--:|--:|
| Zápasy | 363 | sezóny 2023/24 – 2025/26 |
| Presnosť | 64,5 % (± 4,9 p. b.) | 67,3 % |
| Log loss | 0,6363 | 0,5996 |
| Brier | 0,2231 | 0,2068 |

Log loss a Brier: nižšie = lepšie. ± je 95 % interval presnosti; pri ~100 zápasoch je asi ±9 p. b., férové porovnanie s backtestom až okolo 500 zápasov.

## Kalibrácia

Keď model dá favoritovi X %, vyhrá favorit naozaj približne X %?

| Pásmo | Zápasy | Predpoveď | Skutočnosť |
|:--|--:|--:|--:|
| 50 – 60 % | 87 | 55,2 % | 57,5 % |
| 60 – 70 % | 109 | 64,9 % | 55,0 % |
| 70 – 80 % | 97 | 74,5 % | 69,1 % |
| 80 – 90 % | 60 | 84,4 % | 80,0 % |
| 90 – 100 % | 10 | 91,9 % | 90,0 % |

## Podľa istoty

| Istota | Zápasy | Presnosť |
|:--|--:|--:|
| vysoká | 343 | 63,6 % |
| stredná | 3 | 100,0 % |
| nízka | 17 | 76,5 % |

## Posledné zápasy

| Dátum | Zápas | Šanca domácich | Skóre | Tip |
|:--|:--|--:|:--|:--|
| 2026-12-12 | ATL @ POR | 56,5 % | 121 : 114 | ✗ |
| 2026-12-12 | DEN @ UTA | 32,3 % | 137 : 123 | ✓ |
| 2026-12-12 | MIN @ PHX | 44,1 % | 131 : 119 | ✓ |
| 2026-12-12 | NYK @ MIA | 51,8 % | 98 : 104 | ✓ |
| 2026-12-12 | GSW @ CLE | 60,1 % | 116 : 106 | ✗ |
| 2026-12-12 | ORL @ PHI | 67,7 % | 118 : 100 | ✗ |
| 2026-12-12 | CHA @ WAS | 53,4 % | 96 : 90 | ✗ |
| 2026-12-12 | MIL @ MEM | 75,8 % | 103 : 136 | ✓ |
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
