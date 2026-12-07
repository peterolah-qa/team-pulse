# Ostrá prevádzka: vyhodnotenie predpovedí

Základná časť: 2026-10-20 – 2026-12-07 · uložené predpovede 340 · s výsledkom 336 · čaká na výsledok 4

Odohrané zápasy bez uloženej predpovede: **0**

| | Ostrá prevádzka | Backtest v1 |
|:--|--:|--:|
| Zápasy | 336 | sezóny 2023/24 – 2025/26 |
| Presnosť | 65,5 % (± 5,1 p. b.) | 67,3 % |
| Log loss | 0,6287 | 0,5996 |
| Brier | 0,2196 | 0,2068 |

Log loss a Brier: nižšie = lepšie. ± je 95 % interval presnosti; pri ~100 zápasoch je asi ±9 p. b., férové porovnanie s backtestom až okolo 500 zápasov.

## Kalibrácia

Keď model dá favoritovi X %, vyhrá favorit naozaj približne X %?

| Pásmo | Zápasy | Predpoveď | Skutočnosť |
|:--|--:|--:|--:|
| 50 – 60 % | 75 | 55,5 % | 58,7 % |
| 60 – 70 % | 100 | 64,8 % | 55,0 % |
| 70 – 80 % | 91 | 74,5 % | 70,3 % |
| 80 – 90 % | 60 | 84,4 % | 80,0 % |
| 90 – 100 % | 10 | 91,9 % | 90,0 % |

## Podľa istoty

| Istota | Zápasy | Presnosť |
|:--|--:|--:|
| vysoká | 317 | 64,7 % |
| stredná | 3 | 100,0 % |
| nízka | 16 | 75,0 % |

## Posledné zápasy

| Dátum | Zápas | Šanca domácich | Skóre | Tip |
|:--|:--|--:|:--|:--|
| 2026-12-06 | SAC @ DEN | 89,4 % | 102 : 115 | ✓ |
| 2026-12-06 | LAL @ OKC | 45,8 % | 117 : 113 | ✓ |
| 2026-12-06 | LAC @ MIN | 76,0 % | 104 : 105 | ✓ |
| 2026-12-06 | WAS @ NYK | 85,7 % | 115 : 112 | ✗ |
| 2026-12-06 | ORL @ CLE | 54,9 % | 118 : 105 | ✗ |
| 2026-12-06 | MIL @ UTA | 61,3 % | 109 : 136 | ✓ |
| 2026-12-06 | PHX @ HOU | 80,0 % | 110 : 121 | ✓ |
| 2026-12-05 | MEM @ POR | 72,3 % | 102 : 88 | ✗ |
| 2026-12-05 | BOS @ DET | 50,1 % | 117 : 103 | ✗ |
| 2026-12-04 | SAS @ DAL | 28,3 % | 129 : 122 | ✓ |
| 2026-12-04 | PHI @ ATL | 54,5 % | 98 : 107 | ✓ |
| 2026-12-03 | UTA @ POR | 83,5 % | 109 : 118 | ✓ |
| 2026-12-03 | CLE @ CHI | 47,8 % | 116 : 104 | ✓ |
| 2026-12-03 | WAS @ MIA | 85,1 % | 121 : 125 | ✓ |
| 2026-12-02 | MIN @ LAC | 34,6 % | 124 : 122 | ✓ |
| 2026-12-02 | SAC @ PHX | 75,0 % | 101 : 116 | ✓ |
| 2026-12-02 | TOR @ SAS | 89,9 % | 109 : 120 | ✓ |
| 2026-12-02 | IND @ ATL | 81,8 % | 127 : 119 | ✗ |
| 2026-12-02 | BKN @ OKC | 87,3 % | 119 : 111 | ✗ |
| 2026-12-02 | LAL @ NOP | 21,3 % | 129 : 123 | ✓ |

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
