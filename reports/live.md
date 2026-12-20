# Ostrá prevádzka: vyhodnotenie predpovedí

Základná časť: 2026-10-20 – 2026-12-20 · uložené predpovede 425 · s výsledkom 414 · čaká na výsledok 11

Odohrané zápasy bez uloženej predpovede: **0**

| | Ostrá prevádzka | Backtest v1 |
|:--|--:|--:|
| Zápasy | 414 | sezóny 2023/24 – 2025/26 |
| Presnosť | 64,7 % (± 4,6 p. b.) | 67,3 % |
| Log loss | 0,6397 | 0,5996 |
| Brier | 0,2241 | 0,2068 |

Log loss a Brier: nižšie = lepšie. ± je 95 % interval presnosti; pri ~100 zápasoch je asi ±9 p. b., férové porovnanie s backtestom až okolo 500 zápasov.

## Kalibrácia

Keď model dá favoritovi X %, vyhrá favorit naozaj približne X %?

| Pásmo | Zápasy | Predpoveď | Skutočnosť |
|:--|--:|--:|--:|
| 50 – 60 % | 102 | 55,1 % | 58,8 % |
| 60 – 70 % | 123 | 64,8 % | 56,1 % |
| 70 – 80 % | 110 | 74,6 % | 69,1 % |
| 80 – 90 % | 68 | 84,7 % | 79,4 % |
| 90 – 100 % | 11 | 91,7 % | 81,8 % |

## Podľa istoty

| Istota | Zápasy | Presnosť |
|:--|--:|--:|
| vysoká | 387 | 63,8 % |
| stredná | 5 | 100,0 % |
| nízka | 22 | 72,7 % |

## Posledné zápasy

| Dátum | Zápas | Šanca domácich | Skóre | Tip |
|:--|:--|--:|:--|:--|
| 2026-12-19 | LAL @ DEN | 75,6 % | 114 : 106 | ✗ |
| 2026-12-19 | CHI @ DAL | 73,5 % | 107 : 128 | ✓ |
| 2026-12-19 | ORL @ ATL | 65,0 % | 91 : 99 | ✓ |
| 2026-12-19 | POR @ CHA | 41,3 % | 119 : 108 | ✓ |
| 2026-12-18 | CHI @ SAS | 90,3 % | 111 : 107 | ✗ |
| 2026-12-18 | SAC @ NOP | 67,7 % | 123 : 112 | ✗ |
| 2026-12-18 | LAL @ MIN | 60,3 % | 131 : 116 | ✗ |
| 2026-12-18 | PHX @ MIL | 33,2 % | 119 : 113 | ✓ |
| 2026-12-18 | HOU @ MEM | 37,8 % | 131 : 104 | ✓ |
| 2026-12-18 | LAC @ MIA | 80,3 % | 106 : 117 | ✓ |
| 2026-12-18 | CLE @ DET | 67,2 % | 109 : 118 | ✓ |
| 2026-12-18 | ORL @ BKN | 44,6 % | 101 : 97 | ✓ |
| 2026-12-18 | UTA @ BOS | 89,0 % | 129 : 144 | ✓ |
| 2026-12-18 | GSW @ TOR | 49,8 % | 112 : 115 | ✗ |
| 2026-12-18 | NYK @ WAS | 13,7 % | 105 : 108 | ✗ |
| 2026-12-18 | OKC @ CHA | 39,3 % | 109 : 121 | ✗ |
| 2026-12-17 | ATL @ DEN | 73,4 % | 122 : 115 | ✗ |
| 2026-12-17 | DAL @ PHI | 74,9 % | 108 : 111 | ✓ |
| 2026-12-17 | POR @ IND | 41,4 % | 108 : 100 | ✓ |
| 2026-12-16 | LAL @ MIN | 49,8 % | 121 : 118 | ✓ |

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
