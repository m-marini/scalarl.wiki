When activated by configuration, the application generates kpi file that is used to analyse the learning behavior of agent.
The file has a record for each lerning interaction and may or not include the planning interaction depending on run configuration.
The file has CSV format with the following structure.

### KPIs File for Policy Actor Agent

The kpis format is

| Length | Offset | Field                 |
|-------:|-------:|-----------------------|
|      1 |      1 | v0                    |
|      1 |      2 | v0*                   |
|      1 |      3 | v0'                   |
|      1 |      4 | Average reward        |
|      1 |      5 | J                     |
|      1 |      6 | J'                    |
|      1 |      7 | alpha direction       |
|      8 |      8 | Direction Actor h(i)  |
|      8 |     16 | Direction Actor h*(i) |
|      8 |     24 | Direction Actor h'(i) |
|      1 |     32 | alpha H Jet           |
|      3 |     33 | H Jet Actor h(i)      |
|      3 |     36 | H Jet Actor h*(i)     |
|      3 |     39 | H Jet Actor h'(i)     |
|      1 |     42 | alpha Z               |
|      5 |     43 | Z Actor h(i)          |
|      5 |     48 | Z Actor h*(i)         |
|      5 |     53 | Z Actor h'(i)         |

### KPIs File for Continuous Actor Agent

The kpis format is

| Length | Offset | Field                    |
|-------:|-------:|--------------------------|
|      1 |      1 | v0                       |
|      1 |      2 | v0*                      |
|      1 |      3 | v0'                      |
|      1 |      4 | Average reward           |
|      1 |      5 | J                        |
|      1 |      6 | J'                       |
|      1 |      7 | Direction alpha mu       |
|      1 |      8 | Direction Actor mu       |
|      1 |      9 | Direction Actor mu*      |
|      1 |     10 | Direction Actor mu'      |
|      1 |     11 | Direction alpha h sigma  |
|      1 |     12 | Direction Actor h sigma  |
|      1 |     13 | Direction Actor h* sigma |
|      1 |     14 | Direction Actor h' sigma |
|      1 |     15 | H Speed alpha mu         |
|      1 |     16 | H Speed Actor mu         |
|      1 |     17 | H Speed Actor mu*        |
|      1 |     18 | H Speed Actor mu'        |
|      1 |     19 | H Speed alpha h sigma    |
|      1 |     20 | H Speed Actor h sigma    |
|      1 |     21 | H Speed Actor h* sigma   |
|      1 |     22 | H Speed Actor h' sigma   |
|      1 |     23 | Z Speed alpha mu         |
|      1 |     24 | Z Speed Actor mu         |
|      1 |     25 | Z Speed Actor mu*        |
|      1 |     26 | Z Speed Actor mu'        |
|      1 |     27 | Z Speed alpha h sigma    |
|      1 |     28 | Z Speed Actor h sigma    |
|      1 |     29 | Z Speed Actor h* sigma*  |
|      1 |     30 | Z Speed Actor h' sigma'  |
