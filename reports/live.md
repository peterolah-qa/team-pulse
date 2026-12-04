# Ostrá prevádzka: vyhodnotenie predpovedí

Základná časť: 2026-10-20 – 2026-12-04 · uložené predpovede 327 · s výsledkom 325 · čaká na výsledok 2

Odohrané zápasy bez uloženej predpovede: **0**

| | Ostrá prevádzka | Backtest v1 |
|:--|--:|--:|
| Zápasy | 325 | sezóny 2023/24 – 2025/26 |
| Presnosť | 65,5 % (± 5,2 p. b.) | 67,3 % |
| Log loss | 0,6273 | 0,5996 |
| Brier | 0,2192 | 0,2068 |

Log loss a Brier: nižšie = lepšie. ± je 95 % interval presnosti; pri ~100 zápasoch je asi ±9 p. b., férové porovnanie s backtestom až okolo 500 zápasov.

## Kalibrácia

Keď model dá favoritovi X %, vyhrá favorit naozaj približne X %?

| Pásmo | Zápasy | Predpoveď | Skutočnosť |
|:--|--:|--:|--:|
| 50 – 60 % | 71 | 55,6 % | 59,2 % |
| 60 – 70 % | 99 | 64,9 % | 54,5 % |
| 70 – 80 % | 87 | 74,5 % | 70,1 % |
| 80 – 90 % | 58 | 84,3 % | 81,0 % |
| 90 – 100 % | 10 | 91,9 % | 90,0 % |

## Podľa istoty

| Istota | Zápasy | Presnosť |
|:--|--:|--:|
| vysoká | 306 | 64,7 % |
| stredná | 3 | 100,0 % |
| nízka | 16 | 75,0 % |

## Posledné zápasy

| Dátum | Zápas | Šanca domácich | Skóre | Tip |
|:--|:--|--:|:--|:--|
| 2026-12-03 | UTA @ POR | 83,5 % | 109 : 118 | ✓ |
| 2026-12-03 | CLE @ CHI | 47,8 % | 116 : 104 | ✓ |
| 2026-12-03 | WAS @ MIA | 85,1 % | 121 : 125 | ✓ |
| 2026-12-02 | MIN @ LAC | 34,6 % | 124 : 122 | ✓ |
| 2026-12-02 | SAC @ PHX | 75,0 % | 101 : 116 | ✓ |
| 2026-12-02 | TOR @ SAS | 89,9 % | 109 : 120 | ✓ |
| 2026-12-02 | IND @ ATL | 81,8 % | 127 : 119 | ✗ |
| 2026-12-02 | BKN @ OKC | 87,3 % | 119 : 111 | ✗ |
| 2026-12-02 | LAL @ NOP | 21,3 % | 129 : 123 | ✓ |
| 2026-12-02 | NYK @ MIL | 34,3 % | 103 : 114 | ✗ |
| 2026-12-02 | ORL @ DAL | 55,8 % | 104 : 96 | ✗ |
| 2026-12-02 | CHA @ BOS | 81,5 % | 99 : 105 | ✓ |
| 2026-12-02 | DEN @ PHI | 34,4 % | 103 : 119 | ✗ |
| 2026-12-02 | MEM @ DET | 75,2 % | 89 : 97 | ✓ |
| 2026-12-01 | MIN @ POR | 59,4 % | 113 : 104 | ✗ |
| 2026-12-01 | UTA @ GSW | 72,8 % | 114 : 110 | ✗ |
| 2026-12-01 | LAC @ PHX | 71,0 % | 104 : 94 | ✗ |
| 2026-12-01 | TOR @ HOU | 74,7 % | 114 : 119 | ✓ |
| 2026-12-01 | NYK @ CHI | 24,1 % | 117 : 123 | ✗ |
| 2026-12-01 | ATL @ MIA | 58,9 % | 100 : 105 | ✓ |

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
