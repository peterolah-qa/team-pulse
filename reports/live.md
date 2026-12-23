# Ostrá prevádzka: vyhodnotenie predpovedí

Základná časť: 2026-10-20 – 2026-12-23 · uložené predpovede 453 · s výsledkom 437 · čaká na výsledok 16

Odohrané zápasy bez uloženej predpovede: **0**

| | Ostrá prevádzka | Backtest v1 |
|:--|--:|--:|
| Zápasy | 437 | sezóny 2023/24 – 2025/26 |
| Presnosť | 64,3 % (± 4,5 p. b.) | 67,3 % |
| Log loss | 0,6373 | 0,5996 |
| Brier | 0,2232 | 0,2068 |

Log loss a Brier: nižšie = lepšie. ± je 95 % interval presnosti; pri ~100 zápasoch je asi ±9 p. b., férové porovnanie s backtestom až okolo 500 zápasov.

## Kalibrácia

Keď model dá favoritovi X %, vyhrá favorit naozaj približne X %?

| Pásmo | Zápasy | Predpoveď | Skutočnosť |
|:--|--:|--:|--:|
| 50 – 60 % | 111 | 55,1 % | 57,7 % |
| 60 – 70 % | 125 | 64,7 % | 56,0 % |
| 70 – 80 % | 117 | 74,6 % | 68,4 % |
| 80 – 90 % | 73 | 84,7 % | 80,8 % |
| 90 – 100 % | 11 | 91,7 % | 81,8 % |

## Podľa istoty

| Istota | Zápasy | Presnosť |
|:--|--:|--:|
| vysoká | 409 | 63,3 % |
| stredná | 6 | 100,0 % |
| nízka | 22 | 72,7 % |

## Posledné zápasy

| Dátum | Zápas | Šanca domácich | Skóre | Tip |
|:--|:--|--:|:--|:--|
| 2026-12-22 | DAL @ GSW | 50,5 % | 128 : 118 | ✗ |
| 2026-12-22 | DET @ OKC | 63,0 % | 127 : 117 | ✗ |
| 2026-12-22 | TOR @ WAS | 50,0 % | 102 : 109 | ✗ |
| 2026-12-21 | DEN @ LAC | 27,0 % | 126 : 88 | ✓ |
| 2026-12-21 | IND @ LAL | 87,3 % | 108 : 109 | ✓ |
| 2026-12-21 | MIL @ SAS | 86,9 % | 103 : 118 | ✓ |
| 2026-12-21 | MEM @ NOP | 40,2 % | 102 : 90 | ✓ |
| 2026-12-21 | PHX @ MIN | 72,3 % | 119 : 113 | ✗ |
| 2026-12-21 | CHI @ MIA | 76,0 % | 122 : 128 | ✓ |
| 2026-12-21 | POR @ BKN | 26,9 % | 95 : 112 | ✗ |
| 2026-12-21 | SAC @ ORL | 81,0 % | 103 : 136 | ✓ |
| 2026-12-21 | NYK @ CLE | 41,1 % | 100 : 107 | ✗ |
| 2026-12-21 | PHI @ CHA | 47,9 % | 96 : 107 | ✗ |
| 2026-12-20 | IND @ LAC | 55,4 % | 132 : 124 | ✗ |
| 2026-12-20 | GSW @ MIL | 34,7 % | 116 : 101 | ✓ |
| 2026-12-20 | DET @ BOS | 74,3 % | 115 : 118 | ✓ |
| 2026-12-20 | SAS @ NOP | 15,7 % | 109 : 96 | ✓ |
| 2026-12-20 | OKC @ ATL | 45,3 % | 120 : 110 | ✓ |
| 2026-12-20 | SAC @ MIA | 86,8 % | 107 : 119 | ✓ |
| 2026-12-20 | UTA @ CLE | 76,2 % | 115 : 119 | ✓ |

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
