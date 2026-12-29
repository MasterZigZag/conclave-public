# América Móvil (AMX B) - paquete de insumos común

**Fecha de corte: 2026-12-18.** Todas las casas de la ronda A1 reciben exactamente este paquete. Aquí solo hay datos
reportados u observados, con su fuente; no hay proyecciones, valuaciones ni opiniones de nadie. Cifras en millones
de MXN salvo que se indique. Clave: **[P]** documento primario, y también los precios y tipos de cambio observados de
Yahoo Finance y Banxico (convención 9 de `../LEEME.md`); **[S]** agregador de cifras financieras (incluidos los balances,
el EBITDA y el número de acciones que publica Yahoo Finance) o prensa; **[D]** cálculo aritmético sobre datos del
paquete. Fuentes completas en la sección 13; consulta de todas: 21-dic-2026.

Tipos de cambio observados (al corte, al 30-sep-2026 y promedios; USD, EUR, BRL, COP, PEN, CLP, ARS): están en
`../mercado_al_corte.md` y no se repiten aquí. En ese archivo **PEN y ARS están marcados como indicativos**. Este
documento solo agrega los tipos de cambio que publica la propia AMX (sección 6.1) y GBP y JPY, que la deuda necesita.

## 1. Mercado (al corte)

| Dato | Valor | Fuente |
|---|---|---|
| Precio AMX B, cierre 2026-12-18 | MXN 24.78 | [P] Yahoo Finance chart API, AMXB.MX |
| Cierres previos (9 al 17-dic) | 25.15 / 24.43 / 24.29 / 24.49 / 23.98 / 23.85 / 24.16 | [P] idem |
| Rango de 52 semanas | 17.48 - 25.17 | [P] idem |
| Precio AMX B, cierre 2026-09-30 (fecha del último balance) | MXN 19.17 | [P] idem |
| Acciones en circulación tras las operaciones del 17-dic-2026, último aviso publicado antes del corte (`market.shares_outstanding`) | 59,679.55 mn (en tesorería: 490.45 mn) | [P] aviso de recompra BMV 1613251 |
| Acciones en circulación al 30-sep-2026 (fecha del balance) | 59,747.00 mn (en tesorería: 423.00 mn) | [P] XBRL 3T26; aviso de recompra BMV 1592358. El reporte 3T26 la redondea a "59.7 mil mn" |
| Valor de capitalización | 1,478,859 | [D] 24.78 x 59,679.55 |
| USDMXN FIX 2026-12-18 | 20.0927 | [P] Banxico SIE, SF43718 (= `../mercado_al_corte.md`) |
| EURMXN 2026-12-18 | 21.5263 | [P] Banxico SIE, SF46410 (= idem) |
| GBPMXN 2026-12-18 / 2026-09-30 | 25.7056 / 24.0149 | [P] Banxico SIE, SF46407 |
| JPYMXN 2026-12-18 / 2026-09-30 | 0.1244 / 0.1150 | [P] Banxico SIE, SF46406 |
| A1 Telekom Austria (TKA.VI), cierre 2026-12-18 | EUR 8.63 | [P] Yahoo Finance chart API |
| EuroTeleSites (ETS.VI), cierre 2026-12-18 | EUR 4.44 | [P] Yahoo Finance chart API |

Beta estadística al corte: archivo `beta_AMXB_MX.json` (salida de `python -m tools.beta AMXB.MX` del 2026-12-21, con
precios de Yahoo Finance). Trae solo regresiones observadas de rendimientos semanales: contra el IPC a 2 años (104
semanas) y a 5 años (260 semanas) y, como referencia, a 2 años contra EEM en dólares (la misma serie AMXB.MX convertida
a dólares con el tipo de cambio semanal de Yahoo, `MXN=X`; no es el ADR); cada una con la beta sin ajustar, la beta con
ajuste de Blume, el error estándar y la R². El ajuste de Blume del archivo es 0.67 x beta + 0.33 (así lo calcula
`tools/beta.py`; el campo `metodo` del JSON dice «2/3 beta + 1/3», que daría 0.8662 y 0.7216 en vez de los 0.8655 y
0.7202 que trae el archivo para 2 y 5 años [D]). El archivo no trae ninguna beta elegida ni combinada. Qué beta usar, o
si fijas tu Ke de otra forma, es decisión de tu casa.

## 2. Estado de resultados anual, como lo reporta AMX (post-IFRS 16)

| MXN mn | 2021 | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|---|
| Ingresos | 830,687 | 844,501 | 816,013 | 869,221 | 943,638 |
| EBITDA reportado | 323,859 | 329,505 | 319,570 | 344,228 | 372,209 |
| D&A reportada | 156,303 | 158,634 | 151,786 | 164,128 | 180,805 |
| Intereses netos (incluyen arrendamientos) | 31,904 | 36,435 | 34,917 | 47,012 | 51,191 |
| Otros gastos financieros | 14,244 | 19,116 | 26,815 | -5,619 | 18,306 |
| Cambiario (pérdida +) | 16,715 | -20,762 | -14,654 | 70,698 | -19,787 |
| Costo integral de financiamiento | 62,863 | 34,790 | 47,078 | 112,091 | 49,711 |
| Participación en asociadas | 114 | -1,811 | -5,372 | -5,179 | 294 |
| Impuestos | 32,717 | 46,044 | 34,544 | 35,238 | 53,870 |
| Utilidad neta minoritaria | 3,903 | 5,347 | 4,679 | 4,689 | 5,298 |
| Utilidad neta controladora | 192,423 | 76,159 | 76,111 | 22,902 | 82,819 |
| Capex, estado de flujos (ver sección 10) | 152,992 | 157,854 | 156,339 | 130,835 | 130,817 |
| Dividendo por acción decretado en el año (MXN) | 0.40 | 0.44 | 0.46 | 0.48 | 0.52 |

- La utilidad neta controladora incluye operaciones discontinuadas: 124,236 en 2021 (venta de Tracfone) y -6,719 en
  2022. El estado de resultados de 2021 es el reexpresado que presenta el reporte 4T22 (venta de Tracfone y Panamá,
  escisión de Sitios Latinoamérica y desconsolidación de Claro Chile). [P] reporte 4T22.
- Fuentes [P]: reportes trimestrales 4T22 (2021-2022), 4T23 (2022-2023) y 4T25 (2024-2025), en
  `https://s22.q4cdn.com/604986553/files/doc_financials/<año>/q4/4Q<aa>.pdf`; capex, estado de flujos dictaminado
  (XBRL de la BMV, sección 10); dividendo de 2021, estados dictaminados de 2021 (asamblea del 26-abr-2021: MXN 0.40 en
  dos exhibiciones de 0.20).
- Composición de "otros gastos financieros" 2023-2025: sección 11.
- Dividendo 2026: MXN 0.54 por acción en dos exhibiciones de MXN 0.27 (15-jul y 11-nov-2026), aprobado en la
  asamblea del 23-abr-2026; fondo de recompra aprobado para abr-2026 a abr-2027: MXN 21,042.6 mn; en la misma
  asamblea se cancelaron 1,075 mn de acciones de tesorería. [P] evento relevante BMV 1550862 (23-abr-2026) y avisos
  de derechos BMV 1570025 y 1596739. Lo pagado después del balance: sección 12.

## 3. Arrendamientos (IFRS 16) y EBITDAaL: la convención común del paquete

| MXN mn | 2021 | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|---|
| EBITDA reportado | 323,859 | 329,505 | 319,570 | 344,228 | 372,209 |
| - Depreciación de derechos de uso | 25,525 | 28,985 | 31,839 | 32,402 | 39,226 |
| - Intereses de arrendamientos | 7,129 | 8,903 | 10,649 | 16,595 | 16,157 |
| **= EBITDAaL en la convención del paquete** [D] | 291,204 | 291,617 | **277,082** | **295,231** | **316,826** |
| EBITDAaL que reporta AMX ("después de rentas y partidas virtuales") | n.d. | n.d. | n.d. | 297,032 | 310,860 |
| Pagos de arrendamiento (efectivo) | 30,545 | 33,823 | 39,498 | 45,286 | 51,586 |
| Pasivo por arrendamiento al cierre | 98,654 | 134,149 | 125,169 | 213,103 | 214,109 |
| D&A sin depreciación de derechos de uso [D] | 130,778 | 129,649 | 119,947 | 131,726 | 141,579 |
| Costo de rentas (depreciación de derechos de uso + intereses) / ingresos [D] | 3.9% | 4.5% | 5.2% | 5.6% | 5.9% |

- Fuentes [P]: 2023-2025, Form 20-F 2025, nota 15, y reporte 4T25 (EBITDAaL de AMX). 2021-2022, estados financieros
  dictaminados de 2022 en XBRL de la BMV (4D22), nota 15. Las cifras de 2021 son las reexpresadas por operaciones
  discontinuadas (en los estados originales de 2021: depreciación 26,551; intereses 7,301). Pasivo dic-22 = CP 32,902
  + LP 101,247.
- **`historical.ebitda` y `historical.d_and_a` del modelo base son los renglones «EBITDAaL en la convención del
  paquete» y «D&A sin depreciación de derechos de uso» de esta tabla, en los cinco años.** `historical.net_interest_expense`
  = costo integral de financiamiento (sección 2) - intereses de arrendamientos [D]: 55,734 / 25,887 / 36,429 / 95,496 /
  33,554. `historical.other_income` = participación en asociadas (sección 2).
- **Por qué el EBITDAaL de AMX no coincide con el del paquete:** AMX resta del EBITDA los *pagos* de arrendamiento en
  efectivo y además "partidas virtuales" que no desglosa; el paquete resta el costo *devengado* (depreciación de
  derechos de uso + intereses de arrendamiento). EBITDA menos EBITDAaL de AMX [D]: 47,196 en 2024 (pagos 45,286 +
  otras partidas 1,910); 61,349 en 2025 (51,586 + 9,763); 39,019 en 9M25 (38,710 + 309); 51,330 en 9M26 (39,639 +
  11,691). [P] reportes 4T25, 3T25 y 3T26 (glosario: «EBITDAaL: EBITDA ajustado después de pagos por arrendamiento»).
- **Nueve meses, en la convención del paquete:** `[DATO PENDIENTE]`. Ni el reporte 3T26 ni el XBRL trimestral de la
  BMV (3T26, 3T25) separan la depreciación de derechos de uso ni los intereses de arrendamiento; AMX solo publica ese
  desglose en la nota anual. Lo que sí hay [P] (reportes trimestrales y XBRL):

| MXN mn | 1T25 | 6M25 | 9M25 | 2025 | 1T26 | 6M26 | 9M26 |
|---|---|---|---|---|---|---|---|
| Pagos de arrendamiento (efectivo, acumulado) | 13,219 | 25,993 | 38,710 | 51,586 | 13,389 | 26,425 | 39,639 |

| MXN mn | sep-25 | dic-25 | mar-26 | jun-26 | sep-26 |
|---|---|---|---|---|---|
| Pasivo por arrendamiento (CP + LP) | 201,710 | 214,109 | 217,906 | 214,400 | 218,991 |
| Activo por derechos de uso | 185,564 | 197,544 | 201,367 | 197,101 | 200,072 |

## 4. Nueve meses de 2026 (lo más reciente reportado)

| MXN mn | 9M25 | 9M26 | Var. | 3T26 | 4T25 |
|---|---|---|---|---|---|
| Ingresos | 698,741 | 728,549 | +4.3% | 250,634 | 244,897 |
| EBITDA reportado | 277,280 | 292,568 | +5.5% | 102,156 | 94,928 |
| D&A reportada | 135,005 | 133,122 | | 45,043 | |
| Intereses netos | 39,726 | 35,484 | | 11,796 | |
| Otros gastos financieros | 10,426 | 19,321 | | 7,169 | |
| Cambiario (pérdida +) | -16,084 | -9,710 | | 3,603 | |
| Costo integral de financiamiento | 34,068 | 45,095 [D] | | 22,568 [D] | |
| Impuestos | 40,577 | 38,405 | | 8,728 | |
| Participación en asociadas | 106 | 445 | | 85 | |
| Utilidad neta minoritaria | 4,051 | 4,376 | | 1,621 | |
| Utilidad neta controladora | 63,685 | 72,015 | +13.1% | 24,282 | 19,134 |

- Utilidad neta controladora del 3T25: 22,700. EBITDA de los últimos 12 meses a sep-26: 387,496 [D] (292,568 + 94,928);
  ingresos de los últimos 12 meses: 973,446 [D].
- Intereses netos 9M26 = devengados 41,705 - ganados 6,221; 9M25 = 46,628 - 6,902. [P] XBRL 3T26.
- 3T26: EBITDA +8.9% a/a, margen 40.8%; ingresos por servicios a tipo de cambio constante +5.3%; deuda neta /
  EBITDAaL 1.21x (cifra de AMX, con su definición de EBITDAaL). México pesa 36.6% de la suma de segmentos (sección 8)
  y 36.0% del ingreso consolidado [D].
- **Guía de la administración (publicada por AMX el 28-abr-2026; no es un estimado del organizador):** capex 2026
  presupuestado de alrededor de USD 7.0 mil mn (Ps. 129.4 mil mn): «We have budgeted capital expenditures for 2026 of
  approximately U.S.$ 7.0 billion (Ps.129.4 billion), which will be primarily funded by our operating activities» [P]
  Form 20-F 2025, presentado ante la SEC el 28-abr-2026. Los reportes trimestrales 1T26 a 3T26 no dan cifra de capex
  para el año completo. Lo que la administración haya dicho sobre el capex en las llamadas de resultados de 2026:
  `[DATO PENDIENTE]` (el paquete no tiene las transcripciones). Capex ejercido en 9M26: 75,915 (sección 4.1).
- Fuente [P]: reporte 3T26, `https://s22.q4cdn.com/604986553/files/content_files/3Q26.pdf` (español: `.../3T26.pdf`),
  reporte 3T25 y XBRL 3T26 de la BMV.

### 4.1 Flujo libre de efectivo, como lo reporta AMX

| MXN mn | 2024 | 2025 | 9M25 | 9M26 |
|---|---|---|---|---|
| EBITDAaL (definición de AMX, sección 3) | 297,032 | 310,860 | 238,261 [D] | 241,238 |
| - Intereses netos pagados | 37,081 | 28,537 | | |
| - Impuestos pagados | 48,416 | 53,258 | | |
| - Aumento del capital de trabajo | 21,971 | 16,363 | 33,536 | 32,313 |
| = Fondos de la operación | 189,565 | 212,702 | | 150,875 |
| - Capex | 130,835 | 130,817 | 84,870 | 75,915 |
| **= Flujo libre de efectivo** | **58,730** | **81,884** | **52,992** | **74,960** |

- Usos del flujo libre en 2025, según AMX: dividendos pagados 33,160; recompras 11,944; inversiones de capital 1,302;
  obligaciones laborales 18,535; reducción de deuda neta 19,989; menos dividendos cobrados (3,045). En 2024 las
  obligaciones laborales fueron 25,395.
- Usos en 9M26: dividendos pagados netos 16,650 (pagados 18,132 menos cobrados 1,482); recompras 10,821 (516.5 mn de
  acciones); obligaciones laborales 13,013 (9M25: 10,025).
- Puente con el estado de flujos (2025): flujo de operación 272,399 - pagos de arrendamiento 51,586 - intereses netos
  32,325 + beneficios a empleados 18,535 + otras partidas 5,678 = 212,702 [D]. En 9M26: 204,793 - 39,639 - 26,145 +
  13,013 - 1,147 = 150,875 [D]. El flujo libre de AMX es **antes** de los pagos por obligaciones laborales.
- Fuente [P]: reportes 4T25 y 3T26 (tablas de flujo de efectivo) y XBRL de la BMV (4D25, 3T26).

## 5. Balance

| MXN mn | dic-21 | dic-22 | dic-23 | dic-24 | dic-25 | sep-26 |
|---|---|---|---|---|---|---|
| Caja e inversiones (incluye acciones de Verizon) | 156,383 | 122,129 | 100,353 | 83,336 | 77,384 | 83,829 |
| Deuda financiera (CP + LP), sin arrendamientos | 564,030 | 510,589 | 500,677 | 567,586 | 524,907 | 483,910 |
| Pasivos por arrendamiento | 98,654 | 134,149 | 125,169 | 213,103 | 214,109 | 218,991 |
| Capital de trabajo (CxC + inventarios - proveedores) | n.c. | 60,680 | 74,192 | 99,845 | 116,854 | 153,950 |
| PP&E neto + intangibles (sin crédito mercantil ni derechos de uso) | 874,423 | 786,119 | 750,150 | 855,521 | 826,512 | 825,287 |
| Capital minoritario | 64,407 | 64,025 | 54,990 | 63,099 | 65,602 | 64,974 |
| Capital contable controladora | 389,635 | 373,805 | 366,713 | 369,085 | 362,070 | 402,402 |
| Acciones en circulación al cierre (mn) | 64,689.74 | 63,325 | 62,450 | 61,000 | 60,263.5 | 59,747 |

- sep-26 [P] reporte 3T26: deuda CP 85,275 + LP 398,634; arrendamientos CP 39,012 + LP 179,979; CxC 261,578; inventarios
  33,410; proveedores 141,038; PP&E neto 688,994; intangibles 136,293; derechos de uso 200,072; crédito mercantil 157,298;
  afiliadas y otras inversiones 25,375; capital total 467,376 (controladora 402,402 = 467,376 - 64,974 [D]).
- Deuda neta financiera reportada, sep-26: **400,080** [D] = deuda CP 85,275 + LP 398,634 - caja e inversiones 83,829.
  La tabla de deuda del reporte 3T26 imprime 400,081 (deuda total 483,910 - 83,829); la diferencia de 1 es redondeo.
  Es del balance al 30-sep-2026: no incluye lo pagado después ni el valor razonable de los derivados (sección 6.3), y
  la deuda en moneda extranjera está convertida a los tipos de cambio del 30-sep (sección 6.2).
  **`market.net_debt` = 417,675**: esta cifra más el dividendo y las recompras pagados entre el balance y el corte;
  puente en la sección 12.1.
- Composición de la caja, sep-26 [P] XBRL 3T26: efectivo y equivalentes 74,367 (dic-25: 34,954); otros activos
  financieros circulantes 11,154 (dic-25: 44,847; mar-26: 41,387; jun-26: 24,766). Estos dos renglones del XBRL no
  suman la caja e inversiones del reporte: a sep-26, 74,367 + 11,154 = 85,521, es decir 1,692 más que 83,829 [D]; a
  dic-25, 34,954 + 44,847 = 79,801, es decir 2,417 más que 77,384 [D], monto igual al activo por derivados de dic-25
  (2,417; sección 6.3). Qué partida explica los 1,692 de sep-26: `[DATO PENDIENTE]` (el XBRL trimestral no desglosa
  «otros activos financieros circulantes»). La caja del paquete y de `market.net_debt` es la del reporte (83,829). El
  reporte 3T26 no dice cuánto valen las acciones de Verizon a sep-26 (a dic-25: 42.1 mil mn, dentro de la caja; no
  deben sumarse otra vez).
- Afiliadas y otras inversiones sep-26: 25,375 = inversiones en asociadas 4,695 + otros activos financieros no
  circulantes 20,680. [P] XBRL 3T26.
- dic-21 [P] reporte 4T21 y XBRL dictaminado 4D21: capital minoritario 64,407; capital de la controladora 389,635. El
  balance de dic-21 es el original, anterior a la escisión de Sitios Latinoamérica.
- Acciones al cierre [P]: XBRL dictaminado de la BMV (4D21 a 4D25; «Número de acciones en circulación») y XBRL 3T26.
  dic-21: 64,689,740,633. dic-22: 63,325,000,000 (nota de capital de los estados de 2022; el reporte 4T22 dice "63.6
  mil mn" y el 4T23 da 63.3 como comparativo). sep-26: 59,747,000,000 (el reporte 3T26 redondea a "59.7 mil mn").
- dic-24: el balance da deuda de 567,586; la tabla de deuda del mismo reporte 4T24 suma 568,482.
- "n.c.": AMX reclasificó proveedores en 2022 y 2021 no es comparable.

### 5.1 Capital de trabajo por trimestre (estacionalidad)

| MXN mn | sep-24 | dic-24 | mar-25 | jun-25 | sep-25 | dic-25 | mar-26 | jun-26 | sep-26 |
|---|---|---|---|---|---|---|---|---|---|
| Cuentas por cobrar | 238,578 | | 242,528 | 243,617 | 248,742 | | 240,354 | 249,251 | 261,578 |
| Inventarios | 25,247 | | 27,339 | 26,115 | 24,947 | | 27,034 | 30,436 | 33,410 |
| Proveedores | 143,045 | | 149,797 | 140,485 | 140,213 | | 140,403 | 137,574 | 141,038 |
| Capital de trabajo [D] | 120,780 | 99,845 | 120,070 | 129,247 | 133,476 | 116,854 | 126,985 | 142,113 | 153,950 |
| % de los ingresos de 12 meses [D] | | 11.5% | | | 14.3% | 12.4% | | | 15.8% |

- Ingresos de 12 meses: sep-25 935,682; sep-26 973,446 [D]. Componentes de dic-24 y dic-25: no se copiaron al paquete
  (el total sale de los reportes 4T24 y 4T25).
- Fuente [P]: balances de los reportes trimestrales 3T24 a 3T26.

## 6. Deuda, tipo de cambio y coberturas

### 6.1 Tipos de cambio que publica AMX (reporte 3T26)

Unidades de moneda por dólar. [P] reporte 3T26, tabla de tipos de cambio.

| Moneda | Cierre 3T26 | Cierre 3T25 | Promedio 3T26 | Promedio 3T25 | Promedio 9M26 | Promedio 9M25 |
|---|---|---|---|---|---|---|
| MXN | 17.8413 | 18.3825 | 17.2477 | 18.6398 | 17.3981 | 19.5409 |
| EUR | 0.8826 | 0.8522 | 0.8690 | 0.8555 | 0.8612 | 0.8940 |
| BRL | 5.1809 | 5.3186 | 5.1369 | 5.4458 | 5.1507 | 5.6559 |
| COP | 3,341.23 | 3,901.29 | 3,193.56 | 4,006.19 | 3,500.90 | 4,131.85 |
| PEN | 3.4370 | 3.4760 | 3.3864 | 3.5388 | 3.4042 | 3.6346 |
| CLP | 972.60 | 962.39 | 932.42 | 958.78 | 906.17 | 956.76 |
| ARS | 1,517.00 | 1,380.00 | 1,499.62 | 1,332.68 | 1,442.57 | 1,179.85 |
| GTQ | 7.6386 | 7.6571 | 7.6250 | 7.6644 | 7.6383 | 7.6878 |
| DOP | 60.22 | 62.80 | 59.01 | 62.02 | 60.27 | 61.36 |

- **El balance de AMX al 30-sep-2026 usa 17.8413 pesos por dólar, no 18.0692.** 17.8413 es el FIX que Banxico
  determinó el 28-sep-2026 y publicó en el DOF para liquidar obligaciones el 30-sep (serie SF60653, por fecha de
  liquidación). El FIX *determinado* el 30-sep-2026 (serie SF43718, la que usa `../mercado_al_corte.md`) es 18.0692.
  [P] Banxico SIE: SF43718 28-sep 17.8413, 29-sep 18.0710, 30-sep 18.0692; SF60653 30-sep 17.8413.
- Del tipo de cambio de cierre del balance de AMX (17.8413) al FIX del corte (20.0927) el dólar sube 12.6% [D]; medido
  desde el FIX determinado el 30-sep (18.0692), 11.2% [D].
- Pesos por unidad de moneda al cierre de AMX [D] (17.8413 / cotización): EUR 20.2145; BRL 3.4437; COP 5.340 por mil;
  PEN 5.1910; CLP 18.344 por mil; ARS 11.761 por mil; GTQ 2.3357; DOP 0.2963.

### 6.2 Deuda por moneda: en pesos al 30-sep-2026 y a los tipos de cambio del corte

Deuda financiera sin arrendamientos y **sin efecto de coberturas**. Las columnas del corte son aritmética: el mismo
saldo en moneda de origen del 30-sep multiplicado por el tipo de cambio del 18-dic-2026. No es un saldo reportado (no
recoge emisiones, pagos ni recompras posteriores al balance) y no dice nada del efecto en resultados.

| Moneda | Saldo en moneda de origen (mn) | MXN mn al 30-sep-2026 [P] | Tipo implícito 30-sep [D] | Tipo al corte | MXN mn al corte [D] | Diferencia [D] |
|---|---|---|---|---|---|---|
| MXN | 129,522 | 129,522 | | | 129,522 | 0 |
| USD | 9,001 | 160,591 | 17.8413 | 20.0927 | 180,854 | +20,264 |
| EUR | 3,432 | 69,380 | 20.2156 | 21.5263 | 73,878 | +4,498 |
| GBP | 2,200 | 52,066 | 23.6665 | 25.7056 | 56,552 | +4,486 |
| BRL | 10,000 | 34,437 | 3.4437 | 3.5476 | 35,476 | +1,039 |
| PEN | 3,628 [D] | 18,833 | 5.1910 | 5.7904 (indicativo) | 21,008 | +2,175 |
| CLP | 909,393 [D] | 16,682 | 18.344 por mil | 19.9125 por mil | 18,108 | +1,426 |
| JPY | 13,000 | 1,474 | 0.1133 | 0.1244 | 1,617 | +144 |
| Otras (línea a tasa BELIBOR 917; arrendamientos financieros 8) | n.d. | 925 | | sin revaluar | 925 | 0 |
| **Total** | | **483,910** | | | **517,942** | **+34,032 (+7.0%)** |

- Columna del 30-sep [P]: XBRL 3T26 de la BMV, nota de deuda (certificados y notas + líneas bancarias). "Otras monedas"
  del reporte (37,914) = PEN 18,833 + CLP 16,682 + JPY 1,474 + 925. Los saldos en PEN y CLP en moneda de origen no se
  reportan: se derivan con el tipo de cierre de AMX.
- Tipos al corte: USD y EUR, Banxico (sección 1); GBP y JPY, Banxico SF46407 y SF46406; BRL, PEN y CLP, pesos por
  unidad de `../mercado_al_corte.md`, sección 3 (FIX / Yahoo). **El de PEN es indicativo** (incertidumbre del orden
  de ±3% según ese archivo): con el dato de Banxico de fin de noviembre (5.6780) la deuda en soles serían 20,600 [D].
- La misma deuda a los tipos que Banxico determinó el 30-sep-2026 (USD 18.0692; EUR 20.5248; GBP 24.0149) en vez de
  los de AMX: USD 162,641; EUR 70,441; GBP 52,833 [D].
- Sensibilidad que publica AMX [P] Form 20-F 2025: con una variación de 5% del tipo de cambio, la deuda de dic-25
  (524,907) pasaría a 551,152 o a 498,662.
- Costo promedio ponderado de la deuda (sin comisiones): 6.28% a sep-26; 6.29% a dic-25 [P] XBRL 3T26. En 2025, 5.7%
  incluyendo derivados de tasa [P] Form 20-F 2025, nota 7.
- Vencimientos al 30-sep-2026 [P] XBRL 3T26: corto plazo 85,275 (deuda bursátil 54,520; líneas bancarias 30,747;
  arrendamientos financieros 8). Largo plazo: 2027 1,559; 2028 42,625; 2029 53,368; 2030 46,364; 2031 22,000; 2032 en
  adelante 232,719. Notas con vencimiento en 2026 aún vigentes al 30-sep: Telekom Austria EUR 1.500% 2026 (15,161) y
  AMX GBP 5.000% 2026 (11,833); el reporte solo da el año de vencimiento.
- Líneas comprometidas sin disponer [P] Form 20-F 2025: USD 2,500 mn y el equivalente en euros de USD 1,500 mn; Telekom
  Austria, EUR 1,000 mn. Obligaciones financieras: deuda / EBITDA no mayor a 4x; EBITDA / intereses no menor a 2.5x.

### 6.3 Coberturas cambiarias de la deuda

AMX sí las revela. [P] XBRL 3T26 de la BMV, «Reporte trimestral de instrumentos financieros derivados»; posiciones de
dic-25 en Form 20-F 2025, nota 7. Al 30-sep-2026 AMX reporta swaps de divisas (cross currency swaps) por el
equivalente a USD 12,262 mn; en el 3T26 contrató USD 100 mn más, sobre el bono en dólares con vencimiento en 2035.

| Instrumento (lo que AMX recibe - lo que paga) | Nocional (mn, moneda del nocional) | Valor razonable jun-26 (MXN mn) | Valor razonable sep-26 (MXN mn) | Colateral (USD mn) |
|---|---|---|---|---|
| Swap de divisas USD-MXN: deuda en USD 2029-2049, AMX paga pesos | USD 7,290 | -5,621 | -8,301 | 109.7 |
| Swap de divisas MXN-USD: revierte parte de la cobertura del bono 2029 | MXN 2,018 | 343 | 316 | -4.1 |
| Swap de divisas USD-EUR: deuda en USD 2035-2042, AMX paga euros | USD 950 | -756 | -949 | 14.7 |
| Swap de divisas EUR-USD: deuda en EUR 2027-2028, AMX paga dólares | EUR 802 | -1,154 | -1,311 | 19.3 |
| Swap de divisas GBP-USD | GBP 1,560 | -8,020 | -8,262 | 124.0 |
| Swap de divisas GBP-EUR | GBP 640 | -1,351 | -1,149 | 18.0 |
| Swap de divisas JPY-USD | JPY 13,000 | -735 | -645 | 9.8 |
| Forward de dólares contra pesos | USD 555 | 0 | 433 | |
| Forward de euros contra pesos | EUR 146 | -9 | 65 | |
| Forward de euros contra dólares | EUR 338 | -72 | -137 | |
| Forward de reales contra dólares | BRL 1,416 | -317 | 52 | |
| Forward de dólares contra reales (revierte cobertura en reales) | USD 270 | 0 | -18 | |
| Forward de pesos chilenos contra dólares | CLP 426,185 | 0 | -43 | |
| **Valor razonable neto de los renglones listados** [D] | | **-17,692** | **-19,949** | |

- La tabla no incluye los swaps de tasa de la deuda de VTR, que ya no estaban vigentes al 30-sep-2026.
- Valor razonable neto a dic-25: -13,715 (activo 2,417 - pasivo 16,132) [P] Form 20-F 2025. Este pasivo neto **no**
  está dentro de la deuda financiera de 483,910 ni de `market.net_debt`.
- Lectura mecánica de los nocionales contra la deuda de la sección 6.2 [D]: la deuda en libras (2,200) y en yenes
  (13,000) está permutada al 100%; de la deuda en dólares (9,001), USD 8,240 mn están permutados a pesos (7,290, con
  una reversión parcial de MXN 2,018 mn) o a euros (950); de la deuda en euros (3,432), EUR 802 mn están permutados a
  dólares. Las libras y los yenes permutados a dólares (GBP 1,560 mn; JPY 13,000 mn) y esos EUR 802 mn generan
  exposición a dólares que no aparece en la columna USD de la sección 6.2.
- `[DATO PENDIENTE]` exposición neta de la deuda por moneda **después** de coberturas: AMX no publica el nocional de
  la pata contraria de cada swap (cuántos pesos, euros o dólares paga), así que no se puede calcular con exactitud.
- AMX declara que no cubre la exposición de conversión de sus operaciones en el extranjero. [P] Form 20-F 2025.

## 7. Minoritario y asociadas

- Capital minoritario en libros, sep-26: 64,974. De la utilidad minoritaria de 2025 (5,298), A1 aportó 4,723 y
  EuroTeleSites 312. Participación de AMX: A1 Telekom Austria 61.0%; EuroTeleSites 57.0%; Claro Brasil 99.7%; Colombia 99.4%.
- Datos para quien prefiera valuar el minoritario a mercado: A1 tiene 664,084,841 acciones en circulación ([S] RI de A1 y
  Yahoo); EuroTeleSites 166.125 mn (1 por cada 4 de A1); precios y EURMXN al corte en la sección 1. En libros a dic-25:
  minoritario de A1 35,554; 43% de los activos netos de EuroTeleSites (8,731) = 3,754.
- Asociadas y otras inversiones (libros / valor razonable, sep-26): 25,375 (composición en la sección 5).
- Dividendos decretados en 9M26: a la controladora 32,343; al minoritario 2,202. [P] XBRL 3T26.

## 8. Ingresos por segmento, 3T26

| Segmento | MXN mn | Peso | Crecimiento a/a en moneda local |
|---|---|---|---|
| México | 90,295 | 36.6% | +5.6% |
| Brasil | 46,353 | 18.8% | +6.1% |
| Austria y Europa del Este | 29,087 | 11.8% | +4.6% (EUR) |
| Colombia | 23,985 | 9.7% | +7.4% |
| Centroamérica y Caribe | 22,724 | 9.2% | +8.5% (USD) |
| Argentina | 13,242 | 5.4% | +12.1% (real, IAS 29) |
| Perú | 9,333 | 3.8% | +5.2% |
| Cono Sur (Chile, Paraguay, Uruguay) | 6,817 | 2.8% | +9.7% |
| Ecuador | 4,621 | 1.9% | +4.4% |
| Suma (98% del consolidado de 250,634) | 246,456 | 100% | |

Fuente [P]: reporte 3T26 (estados por segmento en moneda local, convertidos con los tipos promedio que publica AMX,
sección 6.1) [D]. Los pesos son sobre la suma de segmentos, no sobre el consolidado.

## 9. Múltiplos observados y primas de riesgo país (referencia)

**Base de los múltiplos, léase antes de comparar.** Los históricos de AMX de esta sección dividen el valor empresa de
cada cierre de diciembre entre el EBITDA del **año que termina** en esa fecha (12 meses pasados), no entre el de los
12 meses siguientes. El motor de modelos aplica `valuation.multiples.ev_ebitda_target` al EBITDA de los **12 meses
siguientes** a la fecha objetivo. Los múltiplos de pares son sobre los últimos 12 meses reportados. Son tres bases
distintas.

| AMX [D] | dic-21 | dic-22 | dic-23 | dic-24 | dic-25 | 18-dic-2026 |
|---|---|---|---|---|---|---|
| Precio de cierre (MXN) | 20.08 | 18.20 | 15.74 | 14.95 | 18.59 | 24.78 |
| VE con arrendamientos / EBITDA reportado del año | 5.8x | 5.3x | 4.9x | 4.9x | 5.0x | 5.6x (EBITDA 12 meses a sep-26) |
| VE sin arrendamientos / EBITDAaL (convención del paquete) del año | 6.1x | 5.5x | 5.2x | 4.9x | 5.2x | `[DATO PENDIENTE]` |

- VE = capitalización + deuda financiera (+ pasivos por arrendamiento, en la primera fila) - caja + capital
  minoritario en libros. Precios [P] Yahoo; balances de la sección 5; EBITDA de las secciones 2 y 3.
- 18-dic-2026: (1,478,859 + 417,675 + 218,991 + 64,974) / 387,496 = 5.6x, con la capitalización y la deuda neta de
  `market` (sección 12.1), los arrendamientos y el minoritario en libros del 30-sep-2026. Con la deuda neta reportada
  al 30-sep (400,080) también redondea a 5.6x. En la convención del paquete no se puede calcular: falta el desglose de
  arrendamientos de los nueve meses (sección 3).
- dic-21: 5.8x incluye el capital minoritario (64,407); sin él serían 5.6x.
- Acciones de cada cierre: sección 5.

| Pares, al 18-dic-2026 | Precio [P] | Acciones (mn) | Deuda total con arrendamientos | de la cual arrendamientos | Caja e inversiones CP | EBITDA 12 meses a sep-26 | VE / EBITDA |
|---|---|---|---|---|---|---|---|
| TIM Brasil (TIMS3.SA), BRL | 21.46 | 2,376.8 | 15,753 | 13,778 | 5,180 | 14,470 | 4.3x |
| Telefônica Brasil (VIVT3.SA), BRL | 35.30 | 3,195.6 | 20,999 | 16,181 | 7,071 | 25,335 | 5.0x |
| Millicom (TIGO), USD | 86.41 | 167.71 | 11,839 | 3,190 | 848 | 3,544 | 7.2x |
| Entel (ENTEL.SN), CLP | 5,755 | 302.0 | 2,339,969 | 686,280 | 256,464 | 863,949 | 4.4x |
| A1 Telekom Austria (TKA.VI), EUR | 8.63 | 664.08 | 2,532 | 1,736 | 1,022 | 2,149 | 3.4x |

- Pares, Yahoo Finance, consultado el 21-dic-2026: precios [P] del chart API; acciones, balances y EBITDA [S] de
  fundamentals-timeseries (3T26); el múltiplo es [D] sobre ambos. Cifras en millones de la moneda indicada. VE = precio x acciones + deuda total - caja e inversiones de
  corto plazo; **sin** capital minoritario ni asociadas (a diferencia del VE de AMX de arriba). EBITDA = «normalized
  EBITDA» de Yahoo, últimos 12 meses; no es el EBITDA que reporta cada compañía ni está en la convención EBITDAaL del
  paquete. La «deuda total» de Yahoo **incluye** arrendamientos (comprobado con AMX: 702,900 = 483,910 + 218,991), así
  que el múltiplo de A1 (3.4x) está en la misma base que los demás pares.
- Damodaran, VE/EBITDA de Telecom (Wireless), emergentes / global, ene-26, con arrendamientos: 7.0x / 8.4x [P]
  vebitdaemerg / vebitdaGlobal. Beta desapalancada del sector Telecom (Wireless) en emergentes, corregida por caja:
  0.668 [P] betaemerg (ene-26).

### 9.1 Prima de riesgo país de Damodaran (tabla de julio de 2026)

[P] `ctrypremJuly26.xlsx`, hoja «ERPs by country» (actualización del 1-jul-2026, corregida el 9-jul); prima de mercado
maduro 4.20%; multiplicador de volatilidad 1.554. Columna «Country Risk Premium».

| País | Prima | País | Prima | País | Prima |
|---|---|---|---|---|---|
| México | 2.72% | Guatemala | 3.10% | Austria | 0.34% |
| Brasil | 3.10% | El Salvador | 8.04% | Bulgaria | 1.98% |
| Colombia | 2.72% | Honduras | 5.57% | Croacia | 1.48% |
| Perú | 1.98% | Nicaragua | 6.81% | Bielorrusia | 27.20% |
| Chile | 1.05% | Costa Rica | 4.45% | Eslovenia | 1.05% |
| Argentina | 9.28% | Panamá | 2.72% | Serbia | 3.72% |
| Ecuador | 9.28% | Rep. Dominicana | 3.72% | Macedonia del Norte | 4.45% |
| Paraguay | 3.10% | Puerto Rico | `[DATO PENDIENTE]` | Estados Unidos | 0.22% |
| Uruguay | 1.98% | | | | |

- Puerto Rico no aparece en la hoja «ERPs by country» de esa tabla. Estados Unidos: 0.22%.
- Panamá está en la tabla pero no en la lista de subsidiarias del reporte 3T26 de AMX.
- AMX no publica ingresos país por país dentro de «Centroamérica y Caribe» ni de «Austria y Europa del Este» en el
  reporte trimestral; los pesos por segmento están en la sección 8.

## 10. Capex, espectro y licencias

**El capex del paquete SÍ incluye las licencias y el espectro pagados en efectivo.** AMX define su capex como compras
de propiedad, planta y equipo más adquisición de intangibles: «Our capital expenditures on property, plant and equipment and acquisition or renewal of licenses were
Ps.130.8 billion in 2025» [P] Form 20-F 2025.

| MXN mn (estado de flujos) | 2021 | 2022 | 2023 | 2024 | 2025 | 9M25 | 9M26 |
|---|---|---|---|---|---|---|---|
| Compras de propiedad, planta y equipo | 140,790 | 146,192 | 131,102 | 113,083 | 114,431 | 76,843 | 73,501 |
| Adquisición de intangibles (licencias, espectro y otros) | 12,202 | 11,662 | 25,237 | 17,752 | 16,386 | 8,027 | 2,414 |
| **Suma = capex del paquete (`historical.capex`)** [D] | 152,992 | 157,854 | 156,339 | 130,835 | 130,817 | 84,870 | 75,915 |
| Capex del «resumen de flujo» de los reportes trimestrales (referencia) | 170,336 | 159,798 | 156,300 | 130,835 | 130,817 | | |

- [P] XBRL de la BMV (4D21 a 4D25, 3T26), estado de flujos. `historical.capex` es el estado de flujos dictaminado en
  los cinco años. 2021: cifra reexpresada por operaciones discontinuadas, del comparativo de los estados de 2022,
  consistente con los ingresos y el EBITDA de 2021 del paquete; en los estados originales de 2021 eran 158,071
  (145,279 + 12,792). 2022: igual en los estados de 2022 y en el comparativo de los de 2023.
- El «resumen de flujo» de los reportes 4T21 y 4T22 da 170,336 y 159,798; el paquete no tiene la conciliación de esas
  cifras con el estado de flujos (sección 14). 2023: el reporte 4T23 da la cifra redondeada ("156.3 mil mn").
- **No** están en el capex: las altas de derechos de uso (arrendamientos); los derechos anuales por uso de espectro,
  que van en costos y gastos y cuyo monto AMX no revela `[DATO PENDIENTE]`; y las licencias adquiridas a plazos aún no
  pagadas.
- Altas de «licencias y derechos de uso» en el año (devengado, [P] Form 20-F 2025, nota 11): 2023 18,815; 2024 12,646;
  2025 14,642. Altas totales de intangibles: 25,603 / 18,321 / 20,059. Amortización de intangibles: 17,119 / 19,864 /
  21,441. Altas de licencias de 2021-2022: `[DATO PENDIENTE]`.
- Principales adquisiciones de espectro y licencias (misma nota): 2023, Argentina 2.6 GHz 8,731; Croacia 2,221;
  Colombia 1,949; Guatemala 1,859; México (prórrogas) 1,239; Brasil 593; Uruguay 465; Bulgaria 423. 2024, Colombia
  (incluye derechos irrevocables de uso) 10,594; Austria y Bulgaria 848; Ecuador 739; Uruguay 325. 2025, Ecuador
  (renovación y derechos irrevocables de uso) 6,657; Bulgaria, Bielorrusia y Serbia 3,218; Perú 3.5 GHz 2,163; Puerto
  Rico 923 (cuatro pagos, de mayo de 2025 a 2028); México 729; Brasil 469; Costa Rica 314.
- Compromisos de inversión a dic-25 [P] Form 20-F 2025: 68,814 en total (2026 3,103; 2027 10,894; 2028 6,966; 2029
  5,088; 2030-2031 11,654; 2032 en adelante 31,109).

## 11. Otros gastos financieros y beneficios a empleados

Composición de «otros gastos financieros» (signo: gasto negativo, como en la nota). [P] Form 20-F 2025, nota 22.

| MXN mn | 2023 | 2024 | 2025 |
|---|---|---|---|
| Costo financiero de obligaciones laborales | -13,574 | -14,117 | -17,259 |
| Resultado por posición monetaria (hiperinflación, Argentina) | 9,321 | 27,387 | 5,420 |
| Valuación de derivados | -10,269 | -2,142 | -697 |
| Dividendos cobrados | 4,552 | 2,779 | 3,016 |
| Intereses capitalizados | 1,442 | 1,623 | 1,570 |
| Comisiones | -1,190 | -1,787 | -1,524 |
| Comisiones y otros intereses | | -1,259 | -2,007 |
| Estimación de cuentas incobrables (financieras) | -1,051 | -1,324 | -865 |
| Intereses sobre impuestos | -221 | -939 | -354 |
| Compensación contractual a Verizon | | | -3,940 |
| Deterioro de pagarés del negocio conjunto | -12,185 | -4,595 | |
| Deterioro del negocio conjunto | -4,678 | | |
| Reciclaje por bonos de VTR | | 4,675 | |
| Pérdida por el intercambio de acciones de KPN | | -2,566 | |
| Pérdida en la adquisición de Claro Chile | | -781 | |
| Contraprestación contingente (earn-out) | 2,207 | 15 | |
| Compensación contractual de una combinación de negocios | -647 | | |
| Compensaciones fiscales | | -293 | |
| Otros costos financieros | -522 | -1,056 | -1,665 |
| **Total** | **-26,815** | **5,619** | **-18,306** |

- Nueve meses [P] XBRL 3T26: otros financieros 9M26 19,321 = pérdida por valor razonable de instrumentos financieros
  7,250 + otros gastos financieros 12,071; 9M25 10,426 = 10,743 - ganancia por valor razonable 316; 3T26 7,169 = 2,654
  + 4,515. El XBRL trimestral no desglosa más.

Beneficios a empleados:

| MXN mn | dic-24 | dic-25 | sep-26 |
|---|---|---|---|
| Pasivo neto por beneficios a empleados (nota anual) | 167,152 | 203,387 | n.d. |
| Provisión de largo plazo por beneficios a empleados (balance) | | | 205,459 |
| Provisión de corto plazo por beneficios a empleados (balance) | | 18,476 | 26,206 |

- dic-25 por país: México 185,513; Europa 7,921; Brasil 4,587; Puerto Rico 4,446; el resto, otros países. Planes de
  beneficio definido: obligación 380,630; activos del plan 190,156; efecto del techo del activo 3,981; pasivo neto
  194,454. Costo neto del periodo 2025: 21,445; beneficios pagados en 2025: 21,578. [P] Form 20-F 2025, nota de
  beneficios a empleados.
- sep-26 [P] XBRL 3T26 (balance). El desglose por país y por plan solo se publica al cierre anual.
- Pagos por «obligaciones laborales» que AMX presenta después de su flujo libre: sección 4.1.
- Este pasivo no está en la deuda financiera ni en `market.net_debt`.

## 12. Hechos posteriores al balance del 30-sep-2026 (hasta el corte)

- **Desktop (Brasil).** 22-mar-2026: una subsidiaria de AMX acordó comprar alrededor de 73% de Desktop S.A., sujeto a
  CADE y Anatel. 1-oct-2026: AMX informó que la subsidiaria **cerró** la adquisición de 72.83%. [P] eventos
  relevantes BMV 1542823 y 1592736. **Fecha de cierre: 1-oct-2026**, un día después del balance: ni el pago ni la
  deuda de Desktop están en el balance del 30-sep. Los comunicados de AMX no dan monto ni deuda. Prensa [S], no
  verificada contra documento primario: Claro NXT Telecomunicações pagó BRL 1,747.1 mn por 84.7 mn de acciones (BRL
  20.63 por acción; cerca de USD 334 mn) (El CEO, 1-oct-2026); en marzo la prensa habló de un valor empresa de
  alrededor de BRL 4,000 mn y un precio base de BRL 2,414 mn ajustable por deuda neta al cierre. `[DATO PENDIENTE]`:
  monto en fuente primaria (fato relevante de Claro / Desktop), deuda neta de Desktop al cierre y si habrá oferta
  pública por el 27.17% restante.
- **Dividendo.** Segunda exhibición de MXN 0.27 por acción, cupón 67, pagada el 11-nov-2026 [P] aviso de derechos BMV
  1596739 (21-oct-2026). AMX no publica el monto total. Con las acciones en circulación tras las operaciones del
  10-nov-2026 (59,702.0 mn, [P] aviso de recompra BMV 1603113): 0.27 x 59,702.0 = **16,120** [D]. El precio del corte
  ya es ex-dividendo; el balance del 30-sep no lo descuenta de la caja. Dividendos decretados a la controladora en
  9M26: 32,343; pagados en 9M26: 18,132 [P] XBRL 3T26.
- **Recompras.** Acciones en circulación: 59,747.00 mn al 30-sep-2026 y 59,679.55 mn tras las operaciones del
  17-dic-2026: 67.45 mn de acciones menos [D]. Remanente del fondo de recompra: MXN 12,169,269,194 al 30-sep y MXN
  10,694,435,336 al 17-dic: **MXN 1,474.8 mn** usados [D] (precio promedio 21.87 por acción [D]). [P] avisos de
  recompra BMV 1592358 y 1613251. No había aviso por operaciones del 18-dic al momento de la consulta.
- **WOW Perú.** 20-jul-2026: acuerdo para comprar 100% de WOW Perú a Liberty Latin America y Narvik, sujeto a
  INDECOPI; monto no revelado; sin aviso de cierre al corte. [P] evento relevante BMV 1575524.
- **Deuda.** Notas que vencen en 2026 y seguían vigentes al 30-sep: sección 6.2. `[DATO PENDIENTE]` si se pagaron o
  refinanciaron: AMX no publicó eventos relevantes en la BMV después del 20-oct-2026 (lista consultada el 21-dic-2026).
- **Tipo de cambio.** El peso se depreció después del balance: sección 6.2 y `../mercado_al_corte.md`.
- Resultados del 4T26: aún no se reportan.

### 12.1 Puente de `market`: del balance del 30-sep-2026 al corte

Convención 1 de la ronda (`../LEEME.md`): el precio del corte ya descuenta los dividendos pagados y las recompras
hechas después del balance, así que `market` los ajusta. Todo en MXN mn salvo acciones.

| Deuda neta | MXN mn | Fuente |
|---|---|---|
| Deuda financiera al 30-sep-2026, sin arrendamientos: CP 85,275 + LP 398,634 (el reporte imprime un total de 483,910) | 483,909 | [P] reporte 3T26 |
| - Caja e inversiones (incluye acciones de Verizon) | 83,829 | [P] reporte 3T26 |
| = Deuda neta financiera reportada (la tabla de deuda del reporte imprime 400,081, por redondeo) | 400,080 | [D] |
| + Dividendo pagado el 11-nov-2026 (0.27 x 59,702.0 mn de acciones) | 16,120 | [D]; [P] avisos BMV 1596739 (derechos) y 1603113 (recompra) |
| + Recompras del 1-oct al 17-dic-2026 | 1,475 | [D]; [P] avisos de recompra BMV 1592358 y 1613251 |
| **= `market.net_debt`** | **417,675** | [D] |

| Acciones en circulación | mn | Fuente |
|---|---|---|
| Al 30-sep-2026 | 59,747.00 | [P] XBRL 3T26; aviso de recompra BMV 1592358 |
| - Recompradas del 1-oct al 17-dic-2026 | 67.45 | [D] |
| **= `market.shares_outstanding`** | **59,679.55** | [P] aviso de recompra BMV 1613251 |

- El monto del dividendo es un cálculo: AMX no publica el total pagado. Las acciones usadas son las que había en
  circulación tras las operaciones del 10-nov-2026, día anterior al pago.
- El dividendo de 2026 se decretó en abril: el capital contable del 30-sep ya lo descuenta (dividendos decretados a la
  controladora en 9M26: 32,343 [P] XBRL 3T26); la caja del 30-sep, no. El modelo corporativo no lleva capital contable
  en `market`.
- `market.minority_interest` e `investments_associates` no se ajustan: no hay hechos reportados después del balance
  que los cambien.
- Convención 7 de la ronda: `market.net_debt` y `market.shares_outstanding` solo entran al flujo descontado del motor.
  El método de múltiplos usa la deuda neta y las acciones que proyecta el modelo desde el cierre de dic-2025 (deuda
  524,907; caja 77,384; 60,263.5 mn de acciones), así que este puente no llega a ese método: lo ocurrido en 2026 se
  captura en los supuestos de 2026E (hechos en las secciones 4.1, 5, 7 y 12; detalle en el encabezado del modelo base).

**Hechos que NO están ajustados en `market.net_debt`** (se dan con su monto; ajustarlos o no es decisión de cada casa):

| Hecho | Monto | Dónde está |
|---|---|---|
| Deuda en moneda extranjera a los tipos de cambio del corte en vez de los del 30-sep, antes de coberturas | +34,032 [D] | sección 6.2 |
| Valor razonable neto de los derivados al 30-sep-2026 (pasivo) | 19,949 [P]/[D] | sección 6.3; su valor al corte no se ha reportado |
| Compra de 72.83% de Desktop, cerrada el 1-oct-2026 | BRL 1,747.1 mn según prensa [S], no verificado en fuente primaria: MXN 6,016 al tipo de cierre de AMX del 30-sep (3.4437) o MXN 6,198 al tipo del corte (3.5476) [D]. Deuda neta de Desktop: `[DATO PENDIENTE]` | sección 12 |
| Flujo generado por la operación del 1-oct al corte | no reportado | resultados del 4T26 |
| Recompras del 18-dic-2026 | sin aviso al momento de la consulta | sección 12 |
| Pago o refinanciamiento de las notas que vencían en 2026 (EUR 1.500%: 15,161; GBP 5.000%: 11,833) | `[DATO PENDIENTE]` | secciones 6.2 y 12 |

Por convención del paquete (encabezado del modelo base) tampoco están en la deuda neta los pasivos por arrendamiento
(218,991; sección 3) ni los beneficios a empleados (sección 11).

## 13. Fuentes

- [P] Reportes trimestrales de AMX: `https://s22.q4cdn.com/604986553/files/doc_financials/<año>/q<n>/<n>Q<aa>.pdf`
  (1T25 a 2T26, 4T21 a 4T25); 3T26: `https://s22.q4cdn.com/604986553/files/content_files/3Q26.pdf`.
- [P] Form 20-F 2025, presentado ante la SEC el 28-abr-2026 (copia en el sitio de relación con inversionistas de AMX):
  `https://s22.q4cdn.com/604986553/files/doc_financials/2025/ar/AS-FILED-AMERICA-MOVIL-SAB-DE-CV-20F-2025.pdf`
- [P] BMV, estados financieros en XBRL (índice: `https://www.bmv.com.mx/en/issuers/standard-xbrl-files`):
  `https://www.bmv.com.mx/docs-pub/ifrsxbrl/ifrsxbrl_<id>_<periodo>_1.zip`, con id y periodo 1596479_2026-03 (3T26),
  1575696_2026-02 (2T26), 1549927_2026-01 (1T26), 1498875 (3T25), 1552478 (4D25), 1465755 (4D24), 1371131 (4D23),
  1277189 (4D22), 1181728 (4D21).
- [P] BMV, eventos relevantes, avisos de derechos y avisos de recompra de AMX (página de la emisora:
  `https://www.bmv.com.mx/es/emisoras/eventosrelevantes/AMX-6024-CGEN_CAPIT`): documentos
  `https://www.bmv.com.mx/docs-pub/<tipo>/<tipo>_<id>_1.pdf` con tipo `eventemi` (1542823, 1550862, 1575524, 1592736),
  `derechos` (1570025, 1596739) y `recompra` (1592358, 1603113, 1613251).
- [P] Comunicado de AMX sobre Desktop (22-mar-2026):
  `https://s22.q4cdn.com/604986553/files/doc_downloads/2026/03/20260322-ER-ENG-Desktop-Brasil.pdf`
- [P] Banxico SIE API: `https://www.banxico.org.mx/SieAPIRest/service/v1/series/SF43718,SF60653,SF46410,SF46407,SF46406,SF46405/datos/2026-09-25/2026-10-01`
  y el mismo conjunto para `2026-12-14/2026-12-21`.
- [P] Damodaran, primas de riesgo país: `https://pages.stern.nyu.edu/~adamodar/pc/datasets/ctrypremJuly26.xlsx`
- Yahoo Finance: [P] precios, `https://query1.finance.yahoo.com/v8/finance/chart/<símbolo>`; [S] acciones, balances y
  EBITDA de pares, `https://query1.finance.yahoo.com/ws/fundamentals-timeseries/v1/finance/timeseries/<símbolo>`.
- [S] Prensa sobre Desktop: El CEO (1-oct-2026) y notas de marzo de 2026, leídas solo en extractos de buscador.
- No consultados (sin acceso desde el entorno de trabajo, o vedados por regla de la casa): EDGAR de la SEC, Banco
  Central do Brasil (PTAX), sitio de relación con inversionistas de Claro Brasil / Desktop (fato relevante).

## 14. Lo que el paquete NO tiene

`[DATO PENDIENTE]`:

- Depreciación de derechos de uso e intereses de arrendamiento de 9M26 y 9M25 (AMX solo los publica al cierre anual);
  por lo mismo, EBITDAaL de los últimos 12 meses en la convención del paquete.
- EBITDAaL con la definición de AMX para 2021-2023.
- Exposición neta de la deuda por moneda después de coberturas (falta el nocional de la pata contraria de los swaps).
- Desktop: monto pagado en fuente primaria, deuda neta de Desktop al cierre y oferta por el 27.17% restante.
- Monto total del dividendo pagado el 11-nov-2026 publicado por AMX (el paquete da un cálculo, que está dentro de
  `market.net_debt`).
- Avisos de recompra del 18-dic-2026 en adelante; pago o refinanciamiento de las notas con vencimiento en 2026.
- Prima de riesgo país de Puerto Rico (no está en la tabla de Damodaran).
- Lo dicho por la administración sobre el capex de 2026 en las llamadas de resultados (el paquete solo tiene la guía
  del Form 20-F 2025, sección 4).
- Partida que explica la diferencia de 1,692 entre los renglones de caja del XBRL 3T26 y la caja del reporte (sección 5).
- Derechos anuales por uso de espectro (monto); altas de licencias de 2021-2022; conciliación entre el capex del
  «resumen de flujo» de los reportes 4T21 y 4T22 y el estado de flujos dictaminado.
- Valor de las acciones de Verizon a sep-26; composición del "resto" del capital minoritario; desglose de beneficios
  a empleados a sep-26.
- Tipos de cambio de Latinoamérica en la fuente oficial de cada banco central (ver `../mercado_al_corte.md`, sección 7).
- Resultados del 4T26 (aún no se reportan).
