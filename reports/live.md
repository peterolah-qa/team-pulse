# Ostrá prevádzka: vyhodnotenie predpovedí

Základná časť: 2026-10-20 – 2027-01-02 · uložené predpovede 522 · s výsledkom 511 · čaká na výsledok 11

Odohrané zápasy bez uloženej predpovede: **0**

| | Ostrá prevádzka | Backtest v1 |
|:--|--:|--:|
| Zápasy | 511 | sezóny 2023/24 – 2025/26 |
| Presnosť | 65,6 % (± 4,1 p. b.) | 67,3 % |
| Log loss | 0,6269 | 0,5996 |
| Brier | 0,2183 | 0,2068 |

Log loss a Brier: nižšie = lepšie. ± je 95 % interval presnosti; pri ~100 zápasoch je asi ±9 p. b., férové porovnanie s backtestom až okolo 500 zápasov.

## Kalibrácia

Keď model dá favoritovi X %, vyhrá favorit naozaj približne X %?

| Pásmo | Zápasy | Predpoveď | Skutočnosť |
|:--|--:|--:|--:|
| 50 – 60 % | 126 | 55,1 % | 57,1 % |
| 60 – 70 % | 146 | 64,7 % | 58,9 % |
| 70 – 80 % | 141 | 74,5 % | 70,2 % |
| 80 – 90 % | 87 | 84,6 % | 80,5 % |
| 90 – 100 % | 11 | 91,7 % | 81,8 % |

## Podľa istoty

| Istota | Zápasy | Presnosť |
|:--|--:|--:|
| vysoká | 480 | 64,8 % |
| stredná | 6 | 100,0 % |
| nízka | 25 | 72,0 % |

## Posledné zápasy

| Dátum | Zápas | Šanca domácich | Skóre | Tip |
|:--|:--|--:|:--|:--|
| 2027-01-01 | BOS @ UTA | 35,9 % | 121 : 107 | ✓ |
| 2027-01-01 | DAL @ HOU | 81,7 % | 114 : 104 | ✗ |
| 2027-01-01 | PHI @ MIL | 17,5 % | 113 : 101 | ✓ |
| 2027-01-01 | LAC @ TOR | 75,9 % | 95 : 130 | ✓ |
| 2027-01-01 | ORL @ DET | 73,1 % | 104 : 119 | ✓ |
| 2027-01-01 | SAS @ WAS | 13,1 % | 120 : 101 | ✓ |
| 2026-12-31 | NYK @ PHX | 47,4 % | 102 : 121 | ✗ |
| 2026-12-31 | MIA @ OKC | 68,3 % | 109 : 114 | ✓ |
| 2026-12-31 | LAL @ NOP | 13,3 % | 116 : 111 | ✓ |
| 2026-12-31 | BKN @ SAC | 45,4 % | 129 : 105 | ✓ |
| 2026-12-31 | DEN @ MIN | 51,2 % | 123 : 114 | ✗ |
| 2026-12-31 | ORL @ IND | 57,1 % | 135 : 110 | ✗ |
| 2026-12-31 | LAC @ CLE | 79,8 % | 123 : 135 | ✓ |
| 2026-12-31 | MIL @ ATL | 83,3 % | 111 : 128 | ✓ |
| 2026-12-31 | SAS @ CHA | 24,7 % | 115 : 93 | ✓ |
| 2026-12-30 | HOU @ GSW | 46,0 % | 105 : 106 | ✗ |
| 2026-12-30 | NYK @ UTA | 33,1 % | 115 : 111 | ✓ |
| 2026-12-30 | PHI @ PHX | 67,1 % | 117 : 123 | ✓ |
| 2026-12-30 | BOS @ CHI | 23,0 % | 115 : 100 | ✓ |
| 2026-12-30 | WAS @ TOR | 71,7 % | 100 : 113 | ✓ |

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
