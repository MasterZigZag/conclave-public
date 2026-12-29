# Ronda A1 - Mercado al corte (2026-12-18)

Datos **observados** de tipos de cambio, tasas e índices a la fecha de corte de la ronda, iguales para todas las
casas. Acompaña a `supuestos_macro.yaml` (escenario macro de referencia). Aquí no hay pronósticos ni opiniones: la
sección 6 solo enumera, como hechos, los pronósticos del escenario de referencia (fechado el 2-dic-2026) que
quedaron desfasados frente a lo observado; no se corrigieron.

Clave: **[P]** serie o documento primario; **[S]** agregador o prensa; **[D]** cálculo aritmético con sus
componentes. Consulta de todas las fuentes: 21-dic-2026. Fuentes completas al final (sección 8).

Convenciones:

- USDMXN es el **FIX de Banxico por fecha de determinación** (serie SF43718), el mismo que usan los paquetes de emisora.
- Monedas de Latinoamérica: unidades de moneda local por dólar. Banxico no publica cotización diaria de estas
  monedas; el dato diario es el cierre de Yahoo Finance (chart API), con la fecha en hora de Londres. Banxico sí
  publica un dato de **fin de mes** (tipos de cambio para revalorización de su balance), que se da como contraste.
- Promedio = media aritmética simple de los datos diarios del periodo (n = número de observaciones).

## 1. Tipos de cambio: niveles

| Par | Unidad | 18-dic-2026 (corte) | 30-sep-2026 | 31-dic-2025 | Fuente |
|---|---|---|---|---|---|
| USDMXN (FIX) | MXN por USD | **20.0927** | 18.0692 | 18.0012 | [P] Banxico SIE SF43718 |
| USDMXN (FIX para solventar obligaciones, por fecha de liquidación) | MXN por USD | n.d. | 17.8413 | n.d. | [P] Banxico SIE SF60653; es el que usan AMX y FUNO para convertir su balance al 30-sep-2026 |
| EURMXN | MXN por EUR | **21.5263** | 20.5248 | 21.1469 | [P] Banxico SIE SF46410 |
| EURUSD | USD por EUR | **1.0713** | 1.1359 | 1.1747 | [D] SF46410 / SF46405 del mismo día |
| EURUSD (contraste) | USD por EUR | 1.0731 | 1.1341 | 1.1747 | [P] Yahoo, EURUSD=X |
| USDBRL | BRL por USD | **5.6638** | 5.2029 | 5.4762 | [P] Yahoo, BRL=X |
| USDCOP | COP por USD | **3,455.13** | 3,333.42 | 3,740.46 | [P] Yahoo, COP=X |
| USDPEN | PEN por USD | **3.4700** (ver sección 4) | 3.3370 (ver sección 4) | 3.3620 | [P] Yahoo, PEN=X |
| USDCLP | CLP por USD | **1,009.05** | 973.00 | 899.94 | [P] Yahoo, CLP=X |
| USDARS | ARS por USD | **1,619.49** | 1,524.90 | 1,451.49 | [P] Yahoo, ARS=X |

El FIX del 18-dic-2026 es el máximo de 2026 (mínimo: 16.8748 el 4-sep-2026). Frente al 30-sep-2026 (fecha del
último balance reportado), el dólar subió 11.2% contra el peso y el euro 4.9% [D].

Contraste de fin de mes con Banxico (tipos de cambio para revalorización de balance; moneda local por USD [D] =
pesos por dólar SF57805 / pesos por unidad de moneda):

| Moneda | 30-sep-2026 Banxico | 30-sep-2026 Yahoo | 31-dic-2025 Banxico | 31-dic-2025 Yahoo | 30-nov-2026 Banxico | Series Banxico |
|---|---|---|---|---|---|---|
| BRL | 5.1706 | 5.2029 | 5.4855 | 5.4762 | 5.5463 | SF57767 (MXN 3.49458 / 3.28162 / 3.55674 por real) |
| COP | 3,308.96 | 3,333.42 | 3,780.29 | 3,740.46 | 3,497.11 | SF57777 (MXN 5.46069 / 4.76186 / 5.64088 por mil pesos colombianos) |
| PEN | 3.4283 | 3.3370 | 3.3625 | 3.3620 | 3.4743 | SF57875 (MXN 5.27060 / 5.35356 / 5.67796 por sol) |
| CLP | 970.9 | 973.00 | 901.0 | 899.94 | 1,031.2 | SF57773 (MXN 0.01861 / 0.01998 / 0.01913 por peso chileno) |
| ARS | no utilizable | 1,524.90 | no utilizable | 1,451.49 | 1,666.1 | SF57751 (ver sección 4) |
| EUR (USD por EUR) | 1.13549 | 1.1341 | 1.17425 | 1.1747 | 1.08792 | SF57922 (dato directo de la serie) |

## 2. Tipos de cambio: promedios

| Par | 3T26 (jul-sep) | 9M26 (ene-sep) | 2026 al corte (2-ene a 18-dic) | 3T25 | 9M25 | 2025 | Fuente |
|---|---|---|---|---|---|---|---|
| USDMXN (FIX) | **17.2698** | 17.3953 | 17.7526 | 18.6339 | 19.4984 | **19.1996** | [D] sobre [P] Banxico SF43718 |
| EURMXN | **19.8659** | 20.1961 | 20.3690 | 21.7687 | 21.7879 | **21.6658** | [D] sobre [P] Banxico SF46410 |
| EURUSD | **1.1505** | 1.1611 | 1.1484 | 1.1683 | 1.1194 | **1.1305** | [D] media del cociente diario SF46410 / SF46405 |
| USDBRL | **5.1413** | 5.1526 | 5.2217 | 5.4494 | 5.6536 | **5.5878** | [D] sobre [P] Yahoo, BRL=X |
| USDCOP | **3,199.56** | 3,497.99 | 3,456.50 | 4,005.48 | 4,122.98 | **4,044.80** | [D] sobre [P] Yahoo, COP=X |
| USDPEN | **3.3377** | 3.3646 | 3.3708 | 3.5104 | 3.6017 | **3.5408** | [D] sobre [P] Yahoo, PEN=X (ver sección 4) |
| USDCLP | **931.93** | 906.21 | 926.42 | 957.44 | 954.70 | **949.37** | [D] sobre [P] Yahoo, CLP=X |
| USDARS | **1,498.39** | 1,442.49 | 1,469.15 | 1,327.94 | 1,179.93 | **1,244.58** | [D] sobre [P] Yahoo, ARS=X |

Observaciones por periodo: Banxico 65 / 188 / 243 / 65 / 188 / 251; Yahoo 66 / 194 / 251 / 66 / 192 / 257.
FIX promedio del 1 al 18-dic-2026: 19.8360 (14 observaciones) [D]. En 2026 quedan 8 FIX por determinar después del corte.

## 3. Pesos mexicanos por unidad de moneda local

Para la traslación a pesos. [D] = FIX del día / cotización de Yahoo del mismo día (o media del FIX / media de Yahoo
en los promedios; es una aproximación: no es la media del cruce diario). Las dos fuentes fijan a horas distintas.

| Moneda | 18-dic-2026 (corte) | 30-sep-2026 | 3T26 | 9M26 | 3T25 | 2025 |
|---|---|---|---|---|---|---|
| EUR (por 1) [P] | 21.5263 | 20.5248 | 19.8659 | 20.1961 | 21.7687 | 21.6658 |
| BRL (por 1) | 3.5476 | 3.4946 [P] Banxico; 3.4729 [D] | 3.3590 | 3.3760 | 3.4194 | 3.4360 |
| COP (por 1,000) | 5.8153 | 5.4607 [P] Banxico; 5.4206 [D] | 5.3975 | 4.9729 | 4.6521 | 4.7467 |
| PEN (por 1) | 5.7904 | 5.2706 [P] Banxico; 5.4148 [D] | 5.1741 | 5.1701 | 5.3082 | 5.4224 |
| CLP (por 1,000) | 19.9125 | 18.61 [P] Banxico; 18.5706 [D] | 18.5312 | 19.1956 | 19.4623 | 20.2234 |
| ARS (por 1,000) | 12.4068 | 11.8495 [D] | 11.5256 | 12.0592 | 14.0322 | 15.4265 |

## 4. Calidad de las cotizaciones de Latinoamérica (léase antes de usarlas)

Los bancos centrales de Brasil, Colombia, Perú, Chile y Argentina no se pudieron consultar desde el entorno de
trabajo del organizador. Lo que sí se pudo medir, comparando Yahoo con el dato de fin de mes de Banxico (ago-2025 a nov-2026):

- **BRL, COP, CLP:** la diferencia entre fuentes es casi siempre menor a 1% (máximo 1.4%). Excepción: el cierre de
  Yahoo del 30-nov-2026 queda 3.4% (COP) y 2.3% (CLP) por debajo de Banxico y fuera del rango máximo-mínimo que la
  misma fuente reporta para ese día. En el día de corte los cierres de BRL, COP, CLP y ARS sí están dentro del
  rango máximo-mínimo del día.
- **PEN:** la serie de Yahoo alterna entre dos niveles (alrededor de 3.36 y de 3.47 en diciembre); la variación
  diaria mediana de oct-dic es 2.7%, impropia de esta moneda. El cierre del 18-dic (3.4700) queda fuera del rango
  del día que reporta la misma fuente (3.3512-3.3613). En 8 de 16 fines de mes Yahoo queda entre 1.5% y 3.0% por
  debajo de Banxico; en los otros 8 coincide (±0.3%). Para cierres de mes, el dato de Banxico es el primario
  (30-sep-2026: 3.4283; 30-nov-2026: 3.4743). El nivel al corte y los promedios de PEN tienen una incertidumbre
  del orden de ±3% y ±1.5%: trátalos como indicativos. `[DATO PENDIENTE: USDPEN al 18-dic-2026 y promedios, serie del BCRP]`
- **ARS:** la serie de fin de mes de Banxico (SF57751) está plana en ~1,428 por dólar de sep-2025 a oct-2026 y salta
  a 1,666 en nov-2026; no sirve como referencia de mercado. Se usa Yahoo (ARS=X), que no identifica a qué mercado
  corresponde la cotización (en Argentina coexisten el tipo de cambio oficial y cotizaciones financieras).
  `[DATO PENDIENTE: tipo de cambio oficial mayorista del BCRA (Com. A 3500) al 18-dic-2026, al 30-sep-2026 y promedios]`

## 5. Tasas de referencia e índices

| Dato | 18-dic-2026 (corte) | 30-sep-2026 | Fuente |
|---|---|---|---|
| Banxico, tasa objetivo | **6.25%** | 6.50% | [P] Banxico SIE SF61745 |
| TIIE de fondeo a un día | 6.25% | 6.63% | [P] Banxico SIE SF331451 |
| TIIE a 28 días | 6.4946% | 6.8162% | [P] Banxico SIE SF43783 |
| Cetes 28 días, subasta primaria | 6.21% (subasta del 15-dic) | 6.01% (subasta del 29-sep) | [P] Banxico SIE SF60633 |
| Cetes 28 días, mercado secundario | 6.45% (27 días por vencer) | n.d. en este paquete | [P] Banxico SIE SF45470 (vector «on the run») |
| M Bono 10 años, subasta primaria | 9.14% (fecha de la serie: 17-dic) | n.d. en este paquete | [P] Banxico SIE SF44071 |
| M Bono 10 años, mercado secundario | **9.22%** | n.d. en este paquete | [D] ver nota |
| EUA, rango de fondos federales | **4.00%-4.25%** | n.d. en este paquete | [S] ver nota |
| Bono del Tesoro de EUA a 10 años | **4.979%** | 5.293% | [P] Yahoo, ^TNX (Cboe) |
| Diferencial tasa objetivo Banxico - punto medio del rango de la Fed | 2.125 pp | | [D] 6.25% - 4.125% |
| S&P/BMV IPC | **69,837.42** | 64,214.36 | [P] Yahoo, ^MXX |
| S&P 500 | 7,301.33 | 7,651.54 | [P] Yahoo, ^GSPC |
| INPC, variación anual (noviembre de 2026, último dato publicado) | 3.88% | | [P] Banxico SIE SP30578 (índice SP1: 148.176) |
| INPC subyacente, variación anual (noviembre de 2026) | 3.65% | | [D] SP74625: 147.0723 / 141.8957 - 1; coincide con el comunicado de Banxico del 17-dic |
| EMBIG México (JPMorgan) | `[DATO PENDIENTE]` | | último dato hallado: 228 pb al 2-nov-2026 [S] |

Notas:

- **Banxico, 17-dic-2026:** la Junta de Gobierno mantuvo la tasa objetivo en 6.25% por mayoría (4 votos; 1 voto por
  subirla 25 pb a 6.50%). Fue la última decisión programada de 2026. [P] comunicado de Banxico. La decisión previa
  (5-nov-2026) fue un recorte de 25 pb.
- **Reserva Federal, 9-dic-2026:** alza de 25 pb, de 3.75%-4.00% a 4.00%-4.25%. El comunicado de la Fed no se pudo
  abrir desde el entorno de trabajo; el dato sale de [P] el comunicado de Banxico del 17-dic («La Reserva Federal
  aumentó en 25 puntos base el rango para la tasa de fondos federales en su reunión de diciembre»), del rango previo
  (comunicado del FOMC del 28-oct-2026) y de [S] titulares de prensa que citan 4.00%-4.25%.
- **M Bono a 10 años, secundario:** rendimiento a vencimiento calculado con el vector de precios «on the run» que
  publica Banxico (cuadro CF300, «Bonos 7 a 10 años») al 18-dic-2026: 3,352 días por vencer (SF45430), cupón 8.00%
  (SF45478), precio limpio 92.463174 (SF45454), precio sucio 94.818730 (SF45455); cupones cada 182 días, base
  360, 19 cupones por cobrar y 106 días transcurridos del cupón vigente. La misma fórmula reproduce rendimientos
  redondos en los días previos (9.14% el 14, 15 y 16-dic; 9.17% el 17-dic; 9.25% el 25-nov) y los intereses
  devengados del vector. Con «Bonos 10 a 20 años» (5,809 días, cupón 7.75%): 9.73%.
- El INPC de la primera quincena de diciembre y el de diciembre completo no estaban publicados al corte.

## 6. Pronósticos del escenario de referencia desfasados frente al corte

El escenario de `supuestos_macro.yaml` (`mercado.usdmxn_12m`, `pronosticos`, `largo_plazo`) tiene fecha 2-dic-2026 y
**no se modificó**. Hechos al corte:

| Clave del archivo | El escenario supone | Dato observado al corte (2026-12-18) |
|---|---|---|
| `pronosticos.2026.usdmxn_dic` | 19.70 al cierre de 2026 | FIX 20.0927 (2.0% arriba), máximo del año; quedan 8 FIX en 2026 |
| `mercado.usdmxn_12m` | 20.00 a 12 meses (se fijó con el FIX en 19.65: depreciación de 1.8%) | El FIX ya está en 20.0927: el nivel a 12 meses queda 0.5% **por debajo** del spot. El motor usa esta clave para convertir a pesos el precio objetivo de emisoras que reportan en dólares |
| `pronosticos.2027.usdmxn_promedio` y `usdmxn_dic` | 19.95 promedio de 2027; 20.10 al cierre de 2027 | El FIX al corte (20.0927) ya supera el promedio supuesto para 2027 e iguala el cierre supuesto para dic-2027 |
| `pronosticos.2026.usdmxn_promedio` | 17.80 (FIX observado al 1-dic y 19.65 en los 21 FIX restantes) | Promedio del 2-ene al 18-dic: 17.7526 (243 obs.); promedio del 1 al 18-dic: 19.8360. Para promediar 17.80 en el año, los 8 FIX restantes tendrían que promediar cerca de 19.24 [D] |
| `pronosticos.2026.eurusd_dic` | 1.090 al cierre de 2026 | 1.0713 (1.7% abajo) |
| `pronosticos.2026.m_bono_10y_dic` | 9.30% al cierre de 2026 | 9.22% en el secundario [D]; 9.14% en la última subasta |
| `pronosticos.2027.salario_minimo_aumento` | 12% para 2027 (el aumento no se había anunciado el 2-dic) | 10.5% en la zona general y 5% en la Zona Libre de la Frontera Norte, vigente desde el 1-ene-2027, anunciado el 7-dic-2026. [S] prensa; resolución de la CONASAMI no consultada en fuente primaria |
| (sin clave) tasa de la Reserva Federal | El escenario se elaboró con el rango en 3.75%-4.00%, antes de la reunión del 9-dic | 4.00%-4.25% |
| `mercado.embi_mexico_pb` | 228 pb | No es dato al corte (2-nov-2026); dato al corte pendiente |
| bloque `damodaran` | Datos al 1-dic-2026: T-bond 4.96%, S&P 500 en 7,404.20 | UST 10 años 4.979% y S&P 500 en 7,301.33 al corte (1.4% abajo); la prima implícita no se recalculó |

Supuestos del escenario que el dato al corte **no contradice**:

- `pronosticos.2026.tasa_banxico_dic` = 6.25%: es la tasa vigente y no quedan decisiones programadas en 2026.
- `pronosticos.2026.eurusd_promedio` = 1.147: el promedio observado del 2-ene al 18-dic es 1.1484.
- `pronosticos.2026.inflacion_dic` = 4.0%: el dato de diciembre no se ha publicado; noviembre fue 3.88%. El escenario
  cita entre sus fuentes el pronóstico de Banxico de 3.7% para el 4T26; el 17-dic Banxico lo revisó a 4.0% (y el del
  1T27, de 3.4% a 3.8%).

## 7. Datos pendientes

- `[DATO PENDIENTE]` EMBIG de México al 18-dic-2026 (el último valor hallado en fuente pública es del 2-nov-2026).
- `[DATO PENDIENTE]` Monedas de Latinoamérica en la fuente oficial de cada banco central (PTAX del BCB, TRM de
  Colombia, BCRP, dólar observado del Banco Central de Chile, Com. A 3500 del BCRA): al corte, al 30-sep-2026 y
  promedios. Prioridad: PEN y ARS (sección 4).
- `[DATO PENDIENTE]` Comunicado de la Reserva Federal del 9-dic-2026 en fuente primaria (el rango de 4.00%-4.25%
  está tomado de fuentes indirectas).
- `[DATO PENDIENTE]` Resolución de la CONASAMI / DOF sobre el salario mínimo de 2027 en fuente primaria.
- No se incluyen, por no haberse publicado al corte: INPC de diciembre, remesas de noviembre, IGAE de octubre.

## 8. Fuentes

- [P] Banxico SIE API, FIX (SF43718), euro en pesos (SF46410) y dólar en pesos (SF46405), diario:
  `https://www.banxico.org.mx/SieAPIRest/service/v1/series/SF43718,SF46410,SF46405/datos/2025-01-01/2026-12-21`
- [P] Banxico SIE API, tipos de cambio para revalorización de balance del Banco de México (fin de mes):
  `https://www.banxico.org.mx/SieAPIRest/service/v1/series/SF57750,SF57766,SF57772,SF57776,SF57874,SF57922,SF57805,SF57751,SF57767,SF57773,SF57777,SF57875,SF57923/datos/2025-08-01/2026-12-21`
- [P] Banxico SIE API, tasa objetivo, TIIE 28, TIIE de fondeo, subastas de Cetes 28 y Bono M 10 años:
  `https://www.banxico.org.mx/SieAPIRest/service/v1/series/SF61745,SF43783,SF331451,SF60633,SF44071/datos/2026-09-01/2026-12-21`
- [P] Banxico SIE API, vector de precios «on the run» (cuadro CF300):
  `https://www.banxico.org.mx/SieAPIRest/service/v1/series/SF45430,SF45454,SF45455,SF45478,SF45431,SF45456,SF45457,SF45479,SF45470/datos/2026-11-17/2026-12-21`
- [P] Banxico SIE API, INPC (SP1, SP30578) y subyacente (SP74625):
  `https://www.banxico.org.mx/SieAPIRest/service/v1/series/SP1,SP30578,SP74625/datos/2025-11-01/2026-12-21`
- [P] Banxico, anuncio de política monetaria del 17-dic-2026:
  `https://www.banxico.org.mx/publicaciones-y-prensa/anuncios-de-las-decisiones-de-politica-monetaria/%7B14AC4FB4-390E-3B0C-BA3D-C035E78959FF%7D.pdf`
- [P] Yahoo Finance chart API, cierres diarios (símbolos EURUSD=X, BRL=X, COP=X, PEN=X, CLP=X, ARS=X, ^TNX, ^MXX, ^GSPC):
  `https://query1.finance.yahoo.com/v8/finance/chart/<símbolo>?period1=1735603200&period2=1798156800&interval=1d`
- [S] Reserva Federal, comunicado del 9-dic-2026 (no consultado directamente):
  `https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm`
- [S] Salario mínimo 2027 (prensa, no consultada en texto completo):
  `https://www.elcontribuyente.mx/2026/12/es-oficial-el-salario-minimo-sube-10-5-en-2027-y-5-en-la-frontera/` y
  `https://www.larepublica.co/globoeconomia/mexico-aumentara-10-5-el-salario-minimo-general-a-partir-de-enero-de-2027-4542370`
