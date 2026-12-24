# Ostrá prevádzka: vyhodnotenie predpovedí

Základná časť: 2026-10-20 – 2026-12-23 · uložené predpovede 453 · s výsledkom 452 · čaká na výsledok 1

Odohrané zápasy bez uloženej predpovede: **0**

| | Ostrá prevádzka | Backtest v1 |
|:--|--:|--:|
| Zápasy | 452 | sezóny 2023/24 – 2025/26 |
| Presnosť | 64,4 % (± 4,4 p. b.) | 67,3 % |
| Log loss | 0,6397 | 0,5996 |
| Brier | 0,2241 | 0,2068 |

Log loss a Brier: nižšie = lepšie. ± je 95 % interval presnosti; pri ~100 zápasoch je asi ±9 p. b., férové porovnanie s backtestom až okolo 500 zápasov.

## Kalibrácia

Keď model dá favoritovi X %, vyhrá favorit naozaj približne X %?

| Pásmo | Zápasy | Predpoveď | Skutočnosť |
|:--|--:|--:|--:|
| 50 – 60 % | 113 | 55,1 % | 58,4 % |
| 60 – 70 % | 129 | 64,8 % | 55,8 % |
| 70 – 80 % | 124 | 74,6 % | 68,5 % |
| 80 – 90 % | 75 | 84,7 % | 80,0 % |
| 90 – 100 % | 11 | 91,7 % | 81,8 % |

## Podľa istoty

| Istota | Zápasy | Presnosť |
|:--|--:|--:|
| vysoká | 423 | 63,4 % |
| stredná | 6 | 100,0 % |
| nízka | 23 | 73,9 % |

## Posledné zápasy

| Dátum | Zápas | Šanca domácich | Skóre | Tip |
|:--|:--|--:|:--|:--|
| 2026-12-23 | GSW @ LAC | 53,8 % | 109 : 114 | ✓ |
| 2026-12-23 | DAL @ SAC | 36,7 % | 117 : 111 | ✓ |
| 2026-12-23 | DEN @ LAL | 70,4 % | 132 : 110 | ✗ |
| 2026-12-23 | IND @ PHX | 70,0 % | 111 : 82 | ✗ |
| 2026-12-23 | OKC @ NOP | 30,1 % | 108 : 98 | ✓ |
| 2026-12-23 | MIN @ MIL | 23,8 % | 104 : 96 | ✓ |
| 2026-12-23 | TOR @ MEM | 72,8 % | 104 : 141 | ✓ |
| 2026-12-23 | HOU @ PHI | 27,5 % | 124 : 97 | ✓ |
| 2026-12-23 | UTA @ NYK | 86,6 % | 127 : 114 | ✗ |
| 2026-12-23 | CHI @ MIA | 79,1 % | 143 : 110 | ✗ |
| 2026-12-23 | SAS @ BKN | 17,3 % | 94 : 90 | ✓ |
| 2026-12-23 | POR @ BOS | 77,0 % | 104 : 107 | ✓ |
| 2026-12-23 | CLE @ WAS | 24,2 % | 125 : 112 | ✓ |
| 2026-12-23 | CHA @ ORL | 64,3 % | 129 : 114 | ✗ |
| 2026-12-23 | DET @ ATL | 57,4 % | 102 : 129 | ✓ |
| 2026-12-22 | DAL @ GSW | 50,5 % | 128 : 118 | ✗ |
| 2026-12-22 | DET @ OKC | 63,0 % | 127 : 117 | ✗ |
| 2026-12-22 | TOR @ WAS | 50,0 % | 102 : 109 | ✗ |
| 2026-12-21 | DEN @ LAC | 27,0 % | 126 : 88 | ✓ |
| 2026-12-21 | IND @ LAL | 87,3 % | 108 : 109 | ✓ |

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
