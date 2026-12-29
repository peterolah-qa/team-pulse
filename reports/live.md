# Ostrá prevádzka: vyhodnotenie predpovedí

Základná časť: 2026-10-20 – 2026-12-29 · uložené predpovede 491 · s výsledkom 481 · čaká na výsledok 10

Odohrané zápasy bez uloženej predpovede: **0**

| | Ostrá prevádzka | Backtest v1 |
|:--|--:|--:|
| Zápasy | 481 | sezóny 2023/24 – 2025/26 |
| Presnosť | 64,4 % (± 4,3 p. b.) | 67,3 % |
| Log loss | 0,6391 | 0,5996 |
| Brier | 0,2238 | 0,2068 |

Log loss a Brier: nižšie = lepšie. ± je 95 % interval presnosti; pri ~100 zápasoch je asi ±9 p. b., férové porovnanie s backtestom až okolo 500 zápasov.

## Kalibrácia

Keď model dá favoritovi X %, vyhrá favorit naozaj približne X %?

| Pásmo | Zápasy | Predpoveď | Skutočnosť |
|:--|--:|--:|--:|
| 50 – 60 % | 118 | 55,1 % | 57,6 % |
| 60 – 70 % | 141 | 64,7 % | 57,4 % |
| 70 – 80 % | 131 | 74,5 % | 67,9 % |
| 80 – 90 % | 80 | 84,6 % | 80,0 % |
| 90 – 100 % | 11 | 91,7 % | 81,8 % |

## Podľa istoty

| Istota | Zápasy | Presnosť |
|:--|--:|--:|
| vysoká | 452 | 63,5 % |
| stredná | 6 | 100,0 % |
| nízka | 23 | 73,9 % |

## Posledné zápasy

| Dátum | Zápas | Šanca domácich | Skóre | Tip |
|:--|:--|--:|:--|:--|
| 2026-12-28 | MIN @ DEN | 72,7 % | 113 : 101 | ✗ |
| 2026-12-28 | GSW @ PHX | 75,3 % | 107 : 110 | ✓ |
| 2026-12-28 | CLE @ BOS | 82,1 % | 120 : 134 | ✓ |
| 2026-12-28 | NOP @ TOR | 68,1 % | 95 : 108 | ✓ |
| 2026-12-27 | MEM @ LAL | 60,5 % | 98 : 110 | ✓ |
| 2026-12-27 | PHI @ LAC | 38,7 % | 119 : 117 | ✓ |
| 2026-12-27 | MIN @ GSW | 45,1 % | 104 : 105 | ✗ |
| 2026-12-27 | IND @ DEN | 83,9 % | 102 : 125 | ✓ |
| 2026-12-27 | ATL @ SAS | 70,3 % | 96 : 132 | ✓ |
| 2026-12-27 | POR @ DET | 60,9 % | 97 : 104 | ✓ |
| 2026-12-27 | UTA @ SAC | 57,0 % | 122 : 117 | ✗ |
| 2026-12-27 | MIL @ ORL | 75,8 % | 92 : 113 | ✓ |
| 2026-12-27 | BKN @ NYK | 85,1 % | 106 : 115 | ✓ |
| 2026-12-27 | CHA @ MIA | 73,5 % | 129 : 123 | ✗ |
| 2026-12-27 | WAS @ CLE | 80,6 % | 104 : 123 | ✓ |
| 2026-12-27 | OKC @ HOU | 81,0 % | 119 : 102 | ✗ |
| 2026-12-26 | MEM @ LAC | 39,0 % | 122 : 100 | ✓ |
| 2026-12-26 | PHX @ DAL | 59,4 % | 109 : 117 | ✓ |
| 2026-12-26 | DET @ CHI | 45,4 % | 115 : 106 | ✓ |
| 2026-12-26 | TOR @ ORL | 65,1 % | 84 : 94 | ✓ |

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
