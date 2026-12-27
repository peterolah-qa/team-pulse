# Ostrá prevádzka: vyhodnotenie predpovedí

Základná časť: 2026-10-20 – 2026-12-27 · uložené predpovede 478 · s výsledkom 465 · čaká na výsledok 13

Odohrané zápasy bez uloženej predpovede: **0**

| | Ostrá prevádzka | Backtest v1 |
|:--|--:|--:|
| Zápasy | 465 | sezóny 2023/24 – 2025/26 |
| Presnosť | 64,3 % (± 4,4 p. b.) | 67,3 % |
| Log loss | 0,6408 | 0,5996 |
| Brier | 0,2246 | 0,2068 |

Log loss a Brier: nižšie = lepšie. ± je 95 % interval presnosti; pri ~100 zápasoch je asi ±9 p. b., férové porovnanie s backtestom až okolo 500 zápasov.

## Kalibrácia

Keď model dá favoritovi X %, vyhrá favorit naozaj približne X %?

| Pásmo | Zápasy | Predpoveď | Skutočnosť |
|:--|--:|--:|--:|
| 50 – 60 % | 116 | 55,1 % | 58,6 % |
| 60 – 70 % | 137 | 64,7 % | 56,2 % |
| 70 – 80 % | 126 | 74,6 % | 68,3 % |
| 80 – 90 % | 75 | 84,7 % | 80,0 % |
| 90 – 100 % | 11 | 91,7 % | 81,8 % |

## Podľa istoty

| Istota | Zápasy | Presnosť |
|:--|--:|--:|
| vysoká | 436 | 63,3 % |
| stredná | 6 | 100,0 % |
| nízka | 23 | 73,9 % |

## Posledné zápasy

| Dátum | Zápas | Šanca domácich | Skóre | Tip |
|:--|:--|--:|:--|:--|
| 2026-12-26 | MEM @ LAC | 39,0 % | 122 : 100 | ✓ |
| 2026-12-26 | PHX @ DAL | 59,4 % | 109 : 117 | ✓ |
| 2026-12-26 | DET @ CHI | 45,4 % | 115 : 106 | ✓ |
| 2026-12-26 | TOR @ ORL | 65,1 % | 84 : 94 | ✓ |
| 2026-12-26 | NOP @ BKN | 65,6 % | 110 : 113 | ✓ |
| 2026-12-26 | IND @ UTA | 50,6 % | 118 : 114 | ✗ |
| 2026-12-26 | CHA @ ATL | 66,8 % | 111 : 107 | ✗ |
| 2026-12-26 | POR @ WAS | 25,1 % | 113 : 123 | ✗ |
| 2026-12-25 | DEN @ GSW | 36,8 % | 116 : 108 | ✓ |
| 2026-12-25 | OKC @ MIN | 60,7 % | 114 : 107 | ✗ |
| 2026-12-25 | PHI @ LAL | 61,2 % | 126 : 104 | ✗ |
| 2026-12-25 | MIA @ BOS | 73,6 % | 85 : 131 | ✓ |
| 2026-12-25 | SAS @ NYK | 39,2 % | 93 : 91 | ✓ |
| 2026-12-23 | GSW @ LAC | 53,8 % | 109 : 114 | ✓ |
| 2026-12-23 | DAL @ SAC | 36,7 % | 117 : 111 | ✓ |
| 2026-12-23 | DEN @ LAL | 70,4 % | 132 : 110 | ✗ |
| 2026-12-23 | IND @ PHX | 70,0 % | 111 : 82 | ✗ |
| 2026-12-23 | OKC @ NOP | 30,1 % | 108 : 98 | ✓ |
| 2026-12-23 | MIN @ MIL | 23,8 % | 104 : 96 | ✓ |
| 2026-12-23 | TOR @ MEM | 72,8 % | 104 : 141 | ✓ |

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
