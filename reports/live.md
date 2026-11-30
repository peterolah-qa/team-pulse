# Ostrá prevádzka: vyhodnotenie predpovedí

Základná časť: 2026-10-20 – 2026-11-30 · uložené predpovede 303 · s výsledkom 296 · čaká na výsledok 7

Odohrané zápasy bez uloženej predpovede: **0**

| | Ostrá prevádzka | Backtest v1 |
|:--|--:|--:|
| Zápasy | 296 | sezóny 2023/24 – 2025/26 |
| Presnosť | 66,6 % (± 5,4 p. b.) | 67,3 % |
| Log loss | 0,6185 | 0,5996 |
| Brier | 0,2154 | 0,2068 |

Log loss a Brier: nižšie = lepšie. ± je 95 % interval presnosti; pri ~100 zápasoch je asi ±9 p. b., férové porovnanie s backtestom až okolo 500 zápasov.

## Kalibrácia

Keď model dá favoritovi X %, vyhrá favorit naozaj približne X %?

| Pásmo | Zápasy | Predpoveď | Skutočnosť |
|:--|--:|--:|--:|
| 50 – 60 % | 65 | 55,6 % | 61,5 % |
| 60 – 70 % | 92 | 64,8 % | 54,3 % |
| 70 – 80 % | 77 | 74,5 % | 71,4 % |
| 80 – 90 % | 52 | 84,2 % | 82,7 % |
| 90 – 100 % | 10 | 91,9 % | 90,0 % |

## Podľa istoty

| Istota | Zápasy | Presnosť |
|:--|--:|--:|
| vysoká | 277 | 65,7 % |
| stredná | 3 | 100,0 % |
| nízka | 16 | 75,0 % |

## Posledné zápasy

| Dátum | Zápas | Šanca domácich | Skóre | Tip |
|:--|:--|--:|:--|:--|
| 2026-11-29 | MIN @ SAC | 27,1 % | 116 : 98 | ✓ |
| 2026-11-29 | LAC @ GSW | 64,0 % | 103 : 105 | ✓ |
| 2026-11-29 | NOP @ POR | 85,4 % | 109 : 112 | ✓ |
| 2026-11-29 | DEN @ TOR | 39,8 % | 105 : 118 | ✗ |
| 2026-11-29 | ATL @ NYK | 76,8 % | 132 : 108 | ✗ |
| 2026-11-29 | ORL @ DET | 72,9 % | 108 : 101 | ✗ |
| 2026-11-29 | PHX @ UTA | 38,8 % | 105 : 112 | ✗ |
| 2026-11-29 | BOS @ SAS | 70,4 % | 105 : 126 | ✓ |
| 2026-11-29 | LAL @ MEM | 36,9 % | 103 : 95 | ✓ |
| 2026-11-29 | MIA @ CLE | 50,3 % | 124 : 119 | ✗ |
| 2026-11-28 | PHI @ HOU | 83,8 % | 93 : 131 | ✓ |
| 2026-11-28 | OKC @ MIL | 16,5 % | 111 : 119 | ✗ |
| 2026-11-28 | IND @ CHI | 68,5 % | 107 : 108 | ✓ |
| 2026-11-28 | BKN @ CHA | 77,9 % | 118 : 116 | ✗ |
| 2026-11-28 | ORL @ WAS | 34,9 % | 116 : 91 | ✓ |
| 2026-11-27 | GSW @ POR | 74,2 % | 94 : 116 | ✓ |
| 2026-11-27 | NOP @ LAC | 67,3 % | 105 : 104 | ✗ |
| 2026-11-27 | DEN @ UTA | 23,0 % | 120 : 107 | ✓ |
| 2026-11-27 | LAL @ SAS | 66,0 % | 96 : 99 | ✓ |
| 2026-11-27 | DAL @ PHX | 67,8 % | 113 : 109 | ✗ |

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
