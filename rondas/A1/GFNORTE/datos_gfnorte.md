# Grupo Financiero Banorte (GFNORTE O) - paquete de insumos común

**Fecha de corte: 2026-12-18.** Todas las casas de la ronda reciben exactamente este paquete. Aquí solo hay datos
reportados u observados, con su fuente; no hay proyecciones, valuaciones ni opiniones de nadie. Cifras en millones
de MXN salvo que se indique. Clave: **[P]** documento primario o dato de mercado observado (precios y tipos de cambio
de Yahoo Finance y de Banxico, convención 9 de `LEEME.md`); **[S]** agregador de cifras financieras (incluidos los
eventos de dividendo que registra Yahoo), prensa o captura del organizador no cotejada otra vez contra el documento;
**[D]** cálculo aritmético sobre datos del paquete (con sus componentes). Tasas, tipos de cambio e índices al corte:
`rondas/A1/mercado_al_corte.md`.

Documentos primarios (Relación con Inversionistas de GFNorte, `investors.banorte.com`, consultados el 2026-12-21):
"Información Financiera" 4T21, 4T22, 4T23, 4T24, 4T25, 2T25, 3T25, 1T26, 2T26 y 3T26; Reporte de Administración de
Riesgos 3T26; presentación y transcripción de la llamada del 3T26; resúmenes de acuerdos de las asambleas del
23-abr-2026 y del 1-dic-2026; Informe del Fondo de Recompra 2025; evento relevante del 24-jun-2026 (notas AT1).
Rutas al final de cada sección. Las convenciones comunes del modelo están en el encabezado de `modelo_base.yaml`.

## 1. Mercado (al corte)

| Dato | Valor | Fuente |
|---|---|---|
| Precio GFNORTE O, cierre 2026-12-18 | MXN 201.36 | [P] Yahoo Finance chart API, GFNORTEO.MX, barra diaria |
| Cierres previos (9 al 17-dic) | 200.40 / 195.51 / 196.19 / 194.13 / 190.94 / 191.54 / 193.51 | [P] idem |
| Cierre del 8-dic (último con derecho al dividendo extraordinario) | 203.95 | [P] idem |
| Rango de 52 semanas (intradía, 19-dic-2025 a 18-dic-2026) | 166.21 - 218.39 | [P] idem (mínimo 31-dic-2025; máximo 26-oct-2026) |
| Importe operado diario promedio, 3 meses (63 sesiones) | MXN 1,539 mn (7.64 mn de acciones) | [D] volumen x cierre, idem |
| Acciones en circulación (RNV), 30-sep-2026 | 2,813.2 mn (2,813,156,594) | [P] Información Financiera 3T26 |
| Acciones "contables" (netas del fideicomiso del plan de acciones: 33.4 mn) | 2,779.8 mn | [P] idem |
| Valor de capitalización | 566,466 | [D] 201.36 x 2,813.2 |
| USDMXN FIX 2026-12-18 (corte) | 20.0927 | [P] Banxico SIE SF43718; ver `rondas/A1/mercado_al_corte.md`, sección 1 |
| USDMXN FIX 2026-09-30 (fecha del balance) | 18.0692 | [P] idem |

**Evento entre el balance (30-sep-2026) y el precio (18-dic-2026).** La asamblea del 1-dic-2026 aprobó un dividendo
extraordinario en efectivo de MXN 11,758 mn (4.179646 por acción, "aproximadamente 20% de la utilidad neta de 2025"),
pagado el 10-dic-2026 contra el cupón 4. [P] resumen de acuerdos de la asamblea. Fecha ex-dividendo en Yahoo: 9-dic-2026
[S]; el aviso de derechos de la BMV del 2-dic-2026 (`bmv.com.mx/docs-pub/derechos/derechos_1608692_1.pdf`, consultado el
2026-12-21) confirma importe, cupón y fecha de pago [P]. El precio de corte ya es
ex-dividendo. Por la convención 1 de la ronda (`LEEME.md`), `market.book_equity` es el capital mayoritario pro forma de
ese pago [D]:

| MXN mn | Monto | Por acción (2,813.2 mn) | Fuente |
|---|---|---|---|
| Capital contable mayoritario reportado, 30-sep-2026 | 259,276 | 92.17 | [P] Información Financiera 3T26 (262,608 total - 3,332 no controladora) |
| (-) Dividendo extraordinario pagado el 10-dic-2026 | (11,758) | (4.18) | [P] resumen de acuerdos de la asamblea del 1-dic-2026 |
| **Capital mayoritario pro forma = `market.book_equity`** | **247,518** | **87.98** | [D] |

- Es el único dividendo decretado o pagado entre el 30-sep-2026 y el corte: Yahoo registra un solo evento de dividendo
  en el lapso (9-dic-2026, 4.179646) [S] y la asamblea del 1-dic-2026 no adoptó otro acuerdo de capital [P]. El dividendo
  ordinario de 2026 (29,394) se pagó en mayo y ya está en el capital de sep-26.
- Acciones: sin cambio. 11,758,000,000 / 4.179646460164310 = 2,813,156,594 acciones [D], las mismas del RNV al
  30-sep-2026. Recompras entre el 30-sep y el corte: sin dato publicado (`[DATO PENDIENTE]` 9); al 30-sep-2026 no había
  acciones en tesorería por fondo de recompra y las operaciones de 2025 y 2026 conocidas se destinaron al plan de
  incentivos, sin cancelar acciones (sección 9).
- El pro forma NO incluye lo ocurrido después del balance que la emisora aún no reporta: utilidad, ORI y cupones AT1 del
  4T26 (los cupones se pagan trimestralmente y se cargan a capital; sección 6). Eso no es dato del paquete.
- Ver la convención 8 del modelo base.

Beta estadística al corte: archivo `beta_GFNORTEO_MX.json` (regresiones semanales contra el IPC a 2 y 5 años, con R² y
error estándar, sin ajustar y con ajuste de Blume, y una referencia contra EEM en USD a 2 años; salida de
`python -m tools.beta GFNORTEO.MX` del 2026-12-21). Son regresiones observadas, no una recomendación. Qué beta usar, o
si usar alguna, es tu juicio.

## 2. Estado de resultados anual, como lo reporta GFNorte

| MXN mn | 2021 | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|---|
| Ingresos por intereses | 195,788 | 268,628 | 375,497 | 404,605 | 405,038 |
| Gastos por intereses | 101,882 | 152,469 | 248,015 | 266,289 | 258,460 |
| **Ingresos de Intereses Netos (IIN)** | 93,906 | 116,160 | 127,482 | 138,316 | 146,579 |
| Comisiones por servicios netas | 15,458 | 15,809 | 16,954 | 19,787 | 20,711 |
| Primas de seguros y pensiones (neto) | 45,570 | 42,855 | 48,259 | 55,293 | 68,660 |
| Reservas técnicas | (33,818) | (29,541) | (28,288) | (33,318) | (42,894) |
| Costo de adquisición | (1,120) | (1,387) | (1,735) | (1,898) | (2,073) |
| Siniestros y reclamaciones (neto) | (25,664) | (26,566) | (29,222) | (33,498) | (36,576) |
| Intermediación | 3,973 | 3,656 | 3,913 | 4,984 | 8,893 |
| Otros ingresos (egresos) de la operación | (2,086) | (4,544) | (3,278) | (3,446) | (2,038) |
| **Ingresos No Financieros** | 2,313 | 282 | 6,603 | 7,903 | 14,683 |
| Ingreso Total | 96,220 | 116,441 | 134,085 | 146,220 | 161,262 |
| Gasto No Financiero | 41,040 | 43,538 | 48,582 | 52,255 | 57,779 |
| Provisiones para crédito | 11,362 | 11,881 | 15,942 | 18,122 | 21,589 |
| Resultado Neto de Operación | 43,819 | 61,022 | 69,561 | 75,843 | 81,894 |
| Impuestos | 10,557 | 15,963 | 17,832 | 19,532 | 21,772 |
| Participación en subsidiarias no consolidadas | 2,277 | 967 | 1,413 | 1,713 | 1,724 |
| Operaciones discontinuadas (Bineo y TDF) | - | - | - | (1,023) | (2,187) |
| Participación no controladora | 491 | 617 | 724 | 813 | 871 |
| **Utilidad Neta reportada (controladora)** | 35,048 | 45,408 | 52,418 | 56,188 | 58,788 |
| Cupones AT1 cargados a capital | 3,689 | 4,768 | 3,988 | 3,867 | 5,968 |
| **Utilidad al accionista común** [D] | 31,359 | 40,640 | 48,430 | 52,321 | 52,820 |
| UPA reportada (MXN, sobre UN reportada) | 12.155 | 15.748 | 18.179 | 19.973 | 20.898 |
| Dividendo por acción del periodo (MXN) | 5.81 | 11.89 | 13.08 | 12.64 | 16.98 |

Bases y comparabilidad (leer antes de usar la serie):

- **2024 y 2025** [P] 4T25: re-expresados por la desconsolidación de Bineo y Tarjetas del Futuro (TDF), que pasan a
  "operaciones discontinuadas". Sin re-expresar (4T24), 2024 era: IIN 139,360; comisiones 20,304; Ingresos No Financieros
  8,419; gasto 54,625; provisiones 19,536; impuestos 19,127; no controladora 16; la UN no cambia (56,188).
- **2023** [P] 4T24 y **2022** [P] 4T23: como se reportaron, sin la re-expresión por Bineo/TDF. 2022 lleva las
  reclasificaciones de 2023 (gastos de operación de tarjetas pasan de gasto a comisiones pagadas, entre otras). En su
  base original (4T22), 2022 era: comisiones 17,043; Ingresos No Financieros 1,516; gasto 44,772; el IIN, las
  provisiones, los impuestos y la UN no cambian.
- **2021** [P] 4T22: está en la base ORIGINAL de 2022 (antes de las reclasificaciones de 2023) y con criterios contables
  anteriores a la adopción de IFRS 9 local (2022). Comisiones, Ingresos No Financieros y gasto de 2021 NO son comparables
  con 2022-2025 de la tabla; IIN, provisiones, impuestos y UN sí lo son en lo general. 2021 no está en `historical`.
- Cupones AT1 [P]: "Intereses de obligaciones subordinadas" del estado de cambios en el capital contable (4T21, 4T22,
  4T23, 4T24, 4T25). La emisora no los pasa por resultados.
- UPA reportada = UN reportada / acciones (2021-2023: 2,883.5 mn; 2024-2025: 2,813.2 mn, RNV). La de 2024 se publicó
  primero como 19.980 (4T24, sobre 2,812.2 mn) y luego como 19.973 (4T25).

**Puente a las líneas del modelo** (`historical`; convenciones 2 y 6 del modelo base) [D]:

| MXN mn | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|
| `net_interest_income` = IIN | 116,160 | 127,482 | 138,316 | 146,579 |
| `fee_income` = comisiones netas | 15,809 | 16,954 | 19,787 | 20,711 |
| `other_income` = Ing. No Financieros - comisiones + subsidiarias + discontinuadas | (14,560) | (8,938) | (11,194) | (6,491) |
| Ingresos del motor (suma de las tres) | 117,409 | 135,498 | 146,909 | 160,799 |
| `operating_expenses` | 43,538 | 48,582 | 52,255 | 57,779 |
| `provisions` | 11,881 | 15,942 | 18,122 | 21,589 |
| Utilidad antes de impuestos del motor | 61,990 | 70,974 | 76,532 | 81,431 |
| `tax` | 15,963 | 17,832 | 19,532 | 21,772 |
| `minority_net_income` = no controladora + cupones AT1 | 5,385 | 4,712 | 4,680 | 6,839 |
| `net_income` = UN reportada - cupones AT1 | 40,640 | 48,430 | 52,321 | 52,820 |

2022 en `historical`: `net_income` = 45,408 - 4,768 = 40,640; `minority_net_income` = 617 + 4,768 = 5,385 (cupones 2022
[P] 4T22); `shares` = 2,883.5 mn [P] 4T23. En 2022 la utilidad antes de impuestos del motor menos `tax` y
`minority_net_income` da 40,642, 2 más que `net_income`, por redondeo de las líneas reclasificadas en el 4T23 (en 2023 y
2025 la diferencia es 0; en 2024, 1 de signo contrario).

## 3. Periodo intermedio: nueve meses y tercer trimestre de 2026

Como lo reporta GFNorte [P] Información Financiera 3T26 (4T25: Información Financiera 4T25). Todas las columnas están en
la misma base que 2024-2025 (con Bineo y TDF como operaciones discontinuadas).

| MXN mn | 9M25 | 9M26 | Var. | 3T25 | 2T26 | 3T26 | 4T25 |
|---|---|---|---|---|---|---|---|
| Ingresos por intereses | 311,461 | 268,450 | -14% | 97,168 | 90,196 | 89,682 | 93,577 |
| Gastos por intereses | 204,018 | 153,231 | -25% | 60,924 | 52,581 | 51,555 | 54,442 |
| **IIN** | 107,443 | 115,219 | +7% | 36,244 | 37,614 | 38,127 | 39,135 |
| Comisiones netas | 14,720 | 16,995 | +15% | 4,988 | 5,801 | 5,665 | 5,992 |
| Primas (neto) | 49,792 | 57,422 | +15% | 14,019 | 17,607 | 17,736 | 18,867 |
| Reservas técnicas | (29,630) | (32,927) | +11% | (7,332) | (8,971) | (8,382) | (13,264) |
| Costo de adquisición | (1,431) | (1,564) | +9% | (263) | (226) | (277) | (642) |
| Siniestros (neto) | (26,223) | (29,250) | +12% | (9,000) | (10,468) | (9,940) | (10,353) |
| Intermediación | 7,003 | 6,047 | -14% | 2,437 | 2,769 | 1,522 | 1,890 |
| Otros ingresos (egresos) de la operación | (2,554) | (1,225) | -52% | (741) | (979) | (360) | 516 |
| **Ingresos No Financieros** | 11,677 | 15,497 | +33% | 4,108 | 5,533 | 5,965 | 3,007 |
| Ingreso Total | 119,120 | 130,716 | +10% | 40,352 | 43,147 | 44,092 | 42,142 |
| Gasto No Financiero | 41,798 | 46,122 | +10% | 14,140 | 15,603 | 15,660 | 15,981 |
| Provisiones | 17,260 | 20,668 | +20% | 7,357 | 6,079 | 7,674 | 4,329 |
| Resultado Neto de Operación | 60,061 | 63,926 | +6% | 18,855 | 21,465 | 20,758 | 21,832 |
| Impuestos | 15,665 | 17,407 | +11% | 4,544 | 6,044 | 5,152 | 6,107 |
| Participación en subsidiarias | 1,254 | 1,365 | +9% | 456 | 584 | 421 | 470 |
| Operaciones discontinuadas | (2,097) | (547) | | (1,549) | (225) | (143) | (90) |
| Participación no controladora | 639 | 670 | +5% | 210 | 230 | 225 | 232 |
| **Utilidad Neta reportada** | 42,914 | 46,667 | +9% | 13,008 | 15,550 | 15,658 | 15,874 |
| Otros resultados integrales (ORI) | 5,069 | (2,770) | | 615 | 1,220 | (2,755) | (2,192) |
| Cupones AT1 cargados a capital | 4,545 | 4,322 | | 1,446 | 1,348 | 1,617 | 1,423 |
| **Utilidad al accionista común** [D] | 38,369 | 42,345 | +10.4% | 11,562 | 14,202 | 14,041 | 14,451 |
| UPA reportada (MXN) | 15.255 | 16.589 | +9% | 4.624 | 5.528 | 5.566 | 5.643 |

**El mismo periodo en las líneas del modelo** (misma convención que los años completos de `historical`) [D]:

| MXN mn | 9M25 | 9M26 | 3T25 | 2T26 | 3T26 | 4T25 | 12 meses a sep-26 (4T25 + 9M26) |
|---|---|---|---|---|---|---|---|
| `net_interest_income` | 107,443 | 115,219 | 36,244 | 37,614 | 38,127 | 39,135 | 154,354 |
| `fee_income` | 14,720 | 16,995 | 4,988 | 5,801 | 5,665 | 5,992 | 22,987 |
| `other_income` | (3,886) | (680) | (1,973) | 91 | 578 | (2,605) | (3,285) |
| Ingresos del motor | 118,277 | 131,534 | 39,259 | 43,506 | 44,370 | 42,522 | 174,056 |
| `operating_expenses` | 41,798 | 46,122 | 14,140 | 15,603 | 15,660 | 15,981 | 62,103 |
| `provisions` | 17,260 | 20,668 | 7,357 | 6,079 | 7,674 | 4,329 | 24,997 |
| Utilidad antes de impuestos del motor | 59,219 | 64,744 | 17,762 | 21,824 | 21,036 | 22,212 | 86,956 |
| `tax` | 15,665 | 17,407 | 4,544 | 6,044 | 5,152 | 6,107 | 23,514 |
| `minority_net_income` (no controladora + cupones) | 5,184 | 4,992 | 1,656 | 1,578 | 1,842 | 1,655 | 6,647 |
| `net_income` (al común) | 38,369 | 42,345 | 11,562 | 14,202 | 14,041 | 14,451 | 56,796 |
| Gasto / ingresos del motor | 35.3% | 35.1% | 36.0% | 35.9% | 35.3% | 37.6% | 35.7% |
| Impuestos / utilidad antes de impuestos del motor | 26.5% | 26.9% | 25.6% | 27.7% | 24.5% | 27.5% | 27.0% |
| Minoritario del motor / utilidad después de impuestos | 11.9% | 10.5% | 12.5% | 10.0% | 11.6% | 10.3% | 10.5% |

- `other_income` de 9M26 = 15,497 - 16,995 + 1,365 - 547 = (680); de 9M25 = 11,677 - 14,720 + 1,254 - 2,097 = (3,886).
- Notas de la emisora sobre el periodo [P] 3T26: los otros ingresos de la operación de 9M26 incluyen la utilidad por la
  venta de la participación en Buró de Crédito (1T26; monto no revelado en el reporte); en 4T25 se reclasificaron
  provisiones de seguros de "otros ingresos (egresos)" a "siniestros" por el cambio en la acreditación del IVA; el 3T25
  incluye las reservas iniciales de "el caso comercial deteriorado" y el deterioro por la desconsolidación de Bineo;
  33% de las provisiones del 3T26 corresponde a variaciones de saldos de cartera y el resto a variaciones de riesgo;
  la tasa efectiva de impuestos del 3T26 fue 24.8%. Provisiones 9M26 por tipo: comercial, corporativo y gobierno 2,408
  (9M25: 3,528); consumo 18,593 (14,604); condonaciones, quitas y otros (333) ((871)).
- Gasto 9M26 por rubro: personal 21,113; honorarios 3,776; administración y promoción 5,111; rentas, depreciaciones y
  amortizaciones 10,615; impuestos diversos 2,591; PTU 1,515; otros 1,401. La emisora indica que, revirtiendo la
  desconsolidación de Bineo y TDF de la base, el gasto creció 8.5% contra 9M25.

## 4. Balance

Saldos al cierre [P] Información Financiera 4T22 (dic-21), 4T23 (dic-22), 4T24 (dic-23), 4T25 (dic-24, dic-25) y 3T26.

| MXN mn | dic-21 | dic-22 | dic-23 | dic-24 | dic-25 | sep-25 | sep-26 |
|---|---|---|---|---|---|---|---|
| Cartera etapas 1 y 2 | 821,419 | 919,881 | 1,031,926 | 1,179,656 | 1,268,827 | 1,199,863 | 1,333,332 |
| Cartera etapa 3 | 7,919 | 9,973 | 10,891 | 11,125 | 17,839 | 16,754 | 19,114 |
| Partidas diferidas + cartera de seguros y fianzas | 4,531 | 5,230 | 5,889 | 6,944 | 8,261 | 7,827 | 9,988 |
| **Cartera Total** (`loans`) | 833,870 | 935,084 | 1,048,706 | 1,197,726 | 1,294,927 | 1,224,444 | 1,362,434 |
| Estimación preventiva (con seguros) | 16,424 | 17,899 | 19,857 | 20,434 | 24,097 | 24,156 | 27,116 |
| **Activo Total** | 1,909,088 | 2,070,072 | 2,274,859 | 2,471,209 | 2,598,663 | 2,509,263 | 2,793,578 |
| **Depósitos Total** (`deposits`) | 799,025 | 897,192 | 1,056,417 | 1,133,500 | 1,242,008 | 1,161,756 | 1,309,241 |
| Capital contable total | 237,239 | 239,033 | 249,206 | 248,428 | 252,213 | 260,944 | 262,608 |
| Participación no controladora | 3,006 | 2,989 | (148) | (981) | 3,123 | (1,860) | 3,332 |
| **Capital contable mayoritario** (`equity`) | 234,234 | 236,041 | 249,353 | 249,409 | 249,090 | 262,804 | 259,276 |
| Activos intangibles | 16,956 | 18,089 | 17,270 | 14,898 | 11,590 | 11,913 | 10,127 |
| Crédito mercantil | 26,732 | 26,741 | 26,825 | 28,067 | 27,478 | 27,644 | 27,521 |
| Activos Productivos Promedio del 4T (`earning_assets`) | 1,746,787 | 1,878,325 | 2,118,661 | 2,262,414 | 2,378,321 | 3T: 2,314,246 | 3T: 2,527,368 |
| Activos Productivos Promedio del año / 9M | 1,733,832 | 1,839,143 | 2,042,400 | 2,227,252 | 2,330,643 | 2,314,750 | 2,467,093 |
| Acciones al cierre (mn) | 2,883.5 | 2,883.5 | 2,883.5 | 2,812.2 | 2,813.2 | 2,813.2 | 2,813.2 |
| Valor en libros por acción (MXN, reportado) | 81.23 | 81.86 | 86.48 | 88.66 | 88.54 | 93.42 | 92.17 |

- Capital mayoritario de dic-22 y dic-23: saldo inicial del estado de cambios del año siguiente (236,041 y 249,353); el
  saldo final publicado un año antes difiere en 1-2 por redondeo (236,043 y 249,352). Dic-21: 234,234 como se reportó;
  233,109 después de ajustes retrospectivos por cambios contables (4T22). Sep-25: 260,944 - (-1,860) = 262,804 [D].
- Acciones de dic-24: 2,812.2 mn en el 4T24 (definición de entonces: BMV menos tesorería del fondo de recompra, con la
  cancelación de 70.3 mn de acciones aprobada el 20-nov-2024 en trámite); el 4T25 muestra 2,813.2 mn (RNV) para dic-24 y
  un valor en libros de 88.66 (el 4T24 publicó 88.69). `historical.shares` usa 2,812.2.
- Activos productivos de dic-21: 1,746,787 con la definición de 2022 (4T22); el 4T21 publicó 1,670,764. Los de dic-23
  son los re-expresados en el 4T24 (el 4T23 publicó 2,111,690; promedio anual 2,017,095). Promedios trimestrales
  recientes: 4T25 2,378,321; 1T26 2,415,576; 2T26 2,458,336; 3T26 2,527,368.
- Capital tangible al 3T26 = 259,276 - 10,127 - 27,521 = 221,628 [D] (78.78 por acción). La emisora define
  "Intangibles" para su ROTE como cargos diferidos + pagos anticipados + activos intangibles; el capital tangible promedio
  que publica fue 210,901 (3T26).
- Otros rubros del balance al 3T26 [P]: efectivo 108,400; inversiones en instrumentos financieros 1,106,813 (negociables
  424,038; para cobrar o vender 232,626; para cobrar principal e interés 450,149); acreedores por reporto 490,537;
  reservas técnicas 399,599; préstamos de bancos 34,808; obligaciones subordinadas en circulación 99,604; activos de larga
  duración disponibles para la venta (Bineo) 2,478; pasivo total 2,530,970.
- Razones al cierre [D]: Cartera Total / Activo Total 45.2% (dic-22), 46.1%, 48.5%, 49.8% (dic-25), 48.8% (sep-26);
  activos productivos promedio del último trimestre / Activo Total 90.7%, 93.1%, 91.6%, 91.5%, 90.5% (sep-26);
  Cartera Total / Depósitos Total 104.2%, 99.3%, 105.7%, 104.3%, 104.1%. En 9M26 (sep-26 contra dic-25): Cartera Total
  +5.2%, Depósitos Total +5.4%, Activo Total +7.5%.

**Cartera en etapas 1 y 2 por segmento** [P] 4T23, 4T24, 4T25, 3T26:

| MXN mn | dic-22 | dic-23 | dic-24 | dic-25 | sep-25 | sep-26 | sep-26 vs sep-25 |
|---|---|---|---|---|---|---|---|
| Hipotecario | 226,932 | 253,138 | 272,692 | 292,405 | 287,802 | 304,350 | +6% |
| Automotriz | 32,173 | 42,604 | 53,197 | 70,201 | 65,245 | 80,463 | +23% |
| Tarjeta de crédito | 45,127 | 58,137 | 68,445 | 77,924 | 75,165 | 82,568 | +10% |
| Crédito de nómina | 67,051 | 74,522 | 82,264 | 90,982 | 90,089 | 100,081 | +11% |
| Consumo (suma de las cuatro) | 371,283 | 428,402 | 476,599 | 531,512 | 518,301 | 567,462 | +9% |
| Comercial | 229,126 | 253,015 | 298,359 | 313,373 | 303,174 | 341,440 | +13% |
| Corporativo | 147,752 | 178,549 | 220,772 | 238,927 | 222,898 | 246,710 | +11% |
| Gobierno | 171,720 | 171,961 | 183,927 | 185,016 | 155,490 | 177,720 | +14% |
| **Total etapas 1 y 2** | 919,881 | 1,031,926 | 1,179,656 | 1,268,827 | 1,199,863 | 1,333,332 | +11% |

- La cartera de TDF se integró al balance de Banorte a mediados de diciembre de 2025. PyMEs (dentro de comercial): 65,905
  al 3T26 (+7% anual; IMOR 1.87%). Los 20 mayores acreditados privados son 13.1% de la cartera en etapas 1 y 2; 35.9% de
  la cartera de gobierno es gobierno federal. Exposición en dólares: 14.6% de la cartera total (presentación 3T26).
- Participación de mercado de Banorte (cifras CNBV a agosto de 2026, citadas por la emisora): cartera total 15.2%;
  hipotecario 20.0%; tarjeta 10.9%; auto 20.9%; nómina 21.9%; comercial 12.6%; gobierno 29.2%. El sistema creció 8.9%
  anual y Banorte 9.4%.

**Captación** [P] 4T23, 4T24, 4T25, 3T26 (Banco, salvo la última fila):

| MXN mn | dic-22 | dic-23 | dic-24 | dic-25 | sep-25 | sep-26 |
|---|---|---|---|---|---|---|
| Vista sin intereses | 412,119 | 424,912 | 460,202 | 513,691 | 449,913 | 503,789 |
| Vista con intereses | 207,440 | 260,650 | 279,348 | 315,814 | 304,426 | 362,343 |
| **Depósitos a la vista** (incluye cuenta global sin movimientos) | 622,812 | 689,217 | 743,559 | 834,043 | 758,778 | 870,948 |
| Depósitos a plazo, ventanilla | 216,787 | 273,207 | 315,805 | 352,807 | 345,369 | 373,684 |
| Depósitos (vista + plazo) | 839,599 | 962,424 | 1,059,364 | 1,186,850 | 1,104,148 | 1,244,632 |
| Mesa de dinero y títulos emitidos | | | | | 68,978 | 77,477 |
| Captación integral del Banco | | | | | 1,173,126 | 1,322,109 |
| Depósitos Total GFNorte | 897,192 | 1,056,417 | 1,133,500 | 1,242,008 | 1,161,756 | 1,309,241 |

- Vista con intereses de dic-22: 207,440 según el 4T23 (el 4T22 publicó 210,693). Depósitos (vista + plazo) de dic-22 a
  dic-25: suma de las dos filas [D]; sep-25 y sep-26 reportados.
- Mezcla al 3T26 [D]: vista 70.0% y plazo 30.0% de los depósitos (la emisora dice "70% / 30%"); la vista sin intereses es
  40.5% de los depósitos. Crecimiento anual al 3T26: vista +15%, plazo +8%.
- Tasas de captación del Banco al 3T26 [P] anexo: exigibilidad inmediata en moneda nacional 1.48%; plazo del público en
  moneda nacional 4.94%; plazo de mesa de dinero 6.40%.

## 5. Calidad de activos

| | 2021 | 2022 | 2023 | 2024 | 2025 | 9M25 | 9M26 | 3T25 | 2T26 | 3T26 | 12M a sep-26 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Índice de morosidad (IMOR) | 0.9% | 1.1% | 1.0% | 0.9% | 1.4% | 1.4% | 1.4% | 1.37% | 1.50% | 1.41% | 1.4% |
| Índice de cobertura | 207.4% | 179.5% | 182.3% | 183.7% | 135.1% | 144.2% | 141.9% | 144.2% | 134.2% | 141.9% | 141.9% |
| Costo de riesgo (emisora) | 1.4% | 1.4% | 1.6% | 1.6% | 1.8% | 1.9% | 2.1% | 2.4% | 1.9% | 2.3% | 1.9% |

- [P] Información Financiera 4T22 a 3T26. Costo de riesgo de la emisora = provisiones del periodo anualizadas / promedio
  de la Cartera Total del periodo. 2024 es el re-expresado (4T25); el 4T24 publicó 1.8% con Bineo y TDF consolidados.
- IMOR por segmento al 3T26 (3T25): tarjeta 3.5% (3.1%); nómina 2.6% (2.5%); automotriz 0.5% (0.5%); hipotecario 1.3%
  (0.9%); comercial 2.3% (2.6%); corporativo 0.4% (0.4%); gobierno 0.0%.
- Cartera etapa 3 al 3T26 (3T25): tarjeta 2,989 (2,426); nómina 2,721 (2,288); automotriz 445 (340); hipotecario 3,902
  (2,604); comercial 8,093 (8,133); corporativo 964 (964); total 19,114 (16,754). La emisora atribuye el aumento anual al
  cambio en la política de castigos de la cartera hipotecaria y al crecimiento de tarjeta.
- Movimientos de la etapa 3 en el 3T26: saldo inicial 19,497; traspasos desde etapas 1 y 2 +11,695; pagos (3,272);
  quitas (143); castigos (6,862); regresos a etapas 1 y 2 (1,790); saldo final 19,114. Castigos, condonaciones y quitas
  contra reservas en el trimestre: 7,421 (comercial 1,106; consumo 5,611; vivienda 704).
- Calificación de la cartera al 3T26: 88% riesgo A, 7% riesgo B, 5% riesgos C, D y E. Pérdida esperada del Banco 2.0% y
  pérdida no esperada 3.3% de la cartera total (2T26: 2.1% y 3.4%; 3T25: 1.8% y 3.4%).

## 6. Capitalización (Banco Mercantil del Norte) y notas AT1

La emisora publica capital regulatorio y activos ponderados por riesgo (APR) del Banco, no del grupo.

| Banorte (banco) | dic-21 | dic-22 | dic-23 | dic-24 | dic-25 | sep-25 | jun-26 | sep-26 |
|---|---|---|---|---|---|---|---|---|
| Capital Fundamental (CET1), MXN mn | 131,693 | 129,145 | 139,150 | 135,509 | 131,945 | 152,761 | 140,398 | 146,289 |
| Capital Básico (Tier 1), MXN mn | 204,495 | 191,574 | 193,443 | 221,129 | 205,777 | 227,851 | 235,765 | 244,829 |
| Capital Neto, MXN mn | 212,295 | 194,923 | 195,672 | 223,322 | 209,991 | 229,961 | 240,386 | 249,722 |
| Activos en riesgo totales, MXN mn | 859,798 | 852,616 | 944,437 | 1,025,506 | 1,046,648 | 1,030,639 | 1,118,136 | 1,107,840 |
| Capital Fundamental / APR | 15.32% | 15.15% | 14.73% | 13.21% | 12.61% | 14.82% | 12.56% | 13.20% |
| Capital Básico / APR | 23.78% | 22.47% | 20.48% | 21.56% | 19.66% | 22.11% | 21.09% | 22.10% |
| Índice de Capitalización (ICAP) | 24.69% | 22.86% | 20.72% | 21.78% | 20.06% | 22.31% | 21.50% | 22.54% |

- [P] Información Financiera 4T21 (dic-21), 4T22 (dic-22), 4T24 (dic-23), 4T25 (dic-24, dic-25, sep-25) y 3T26. Algunas
  cifras se revisaron marginalmente de un reporte al siguiente (p. ej. dic-23: 14.72% / 20.69% en el 4T23).
- APR del Banco al 3T26: crédito 735,109 (cartera 613,003; otros 122,106); mercado 219,277; operacional 153,454.
  Razón de apalancamiento 11.55% (capital básico 244,829 / activos ajustados 2,119,519).
- Mínimos regulatorios aplicables al Banco a sep-2026 (banco de importancia sistémica local grado II, con suplemento de
  0.90 pp y suplemento TLAC de 6.50 pp): Capital Fundamental 7.9%; ICAP 17.90%.
- Puente del ICAP 3T26 contra 2T26 (+1.04 pp): utilidades +1.13; APR de crédito (cartera) +0.56; notas de capital
  +0.14; otros efectos de capital +0.11; APR de crédito (otros) +0.09; APR operativo (0.05); valuación de instrumentos y
  derivados de cobertura (0.09); APR de mercado (0.40); dividendo al Grupo (0.45; MXN 5,000 mn el 29-jul-2026).
  Dividendos del Banco al Grupo en los últimos 12 meses: 25,300 (2-dic-2025), 14,000 (27-may-2026) y 5,000 (29-jul-2026).
- GFNorte es dueño de 98.2618% del Banco. Capital contable del Banco al 3T26: 163,605.
- La emisora publica "Activos Ponderados por Riesgo Promedio" de 1,097,034 (3T26) junto a su indicador RAPR del grupo
  (5.7%); el reporte no aclara el perímetro. APR del Banco / Activo Total del grupo = 1,107,840 / 2,793,578 = 39.7% [D];
  APR del Banco / Activo Total del Banco (2,121,381) = 52.2% [D].
- Declaraciones de la administración en la llamada del 3T26 [P] transcripción (4-nov-2026): gestionan el Capital
  Fundamental "alrededor de 13%"; se sentirían cómodos con 13% como mínimo, y el rango para un dividendo extraordinario
  sería al alcanzar 13.5% o más; las AT1 se mantienen en un rango de 30% a 40% del capital básico (Tier 1).

**Obligaciones subordinadas perpetuas (AT1) vigentes al 30-sep-2026** [P] Información Financiera 3T26, anexo de emisiones:

| Emisión | Monto (USD mn) | Cupón | Primera fecha de call | Saldo (MXN mn) |
|---|---|---|---|---|
| 2021, D2_BANOA99 | 500 | 5.875% | 24-ene-2027 | 9,040 |
| 2017, D8_BNRP | 550 | 7.625% | 10-ene-2028 | 9,944 |
| 2019, D8_BANP | 500 | 7.500% | 27-jun-2029 | 9,040 |
| 2020, D2_BANOC21 | 500 | 8.375% | 14-oct-2030 | 9,040 |
| 2024, D2_BANOD06 | 750 | 8.375% | 20-may-2031 | 13,561 |
| 2021, D2_BANOB72 | 550 | 6.625% | 24-ene-2032 | 9,944 |
| 2026, D2_BANOF53 | 600 | 8.000% | 24-ene-2033 | 10,848 |
| 2024, D2_BANOE88 | 750 | 8.750% | 20-may-2035 | 13,561 |
| 2026, D2_BANOG37 | 750 | 8.450% | 24-jun-2036 | 13,561 |
| **Total** | **5,450** | 7.83% ponderado [D] | | **98,539** [D] |

- Cupón anual a tasas vigentes: USD 426.9 mn [D] (suma de monto x cupón). Pago trimestral. Emisor: el Banco. Están en
  dólares: el cargo a capital en pesos depende del tipo de cambio. El saldo en pesos de la tabla es el del balance
  (convención 2 de `LEEME.md`): 9,040 / 500 implica 18.08 por dólar al 30-sep-2026 [D]. FIX de Banxico: 18.0692 el
  30-sep-2026 y 20.0927 el 18-dic-2026 [P] `rondas/A1/mercado_al_corte.md`, sección 1; al FIX del corte, USD 5,450 mn
  = 109,505 [D].
- Las dos emisiones de 2026 (USD 1,350 mn) se colocaron el 24-jun-2026 [P] evento relevante. Sobre la nota con call en
  enero de 2027, la administración dijo en la llamada del 3T26 que no puede adelantar nada y que buscará ventanas de
  mercado para emitir; no hay anuncio de ejercicio del call [P] transcripción.
- AT1 (98,539) / capital básico del Banco (244,829) = 40.2% [D]. El 4-oct-2026 el Banco amortizó anticipadamente su única
  nota Tier 2 (USD 74.0 mn vigentes; saldo 1,338) [P].

## 7. Margen (MIN) y sensibilidad a tasas

| | 2021 | 2022 | 2023 | 2024 | 2025 | 9M25 | 9M26 | 3T25 | 4T25 | 1T26 | 2T26 | 3T26 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MIN del grupo (emisora) | 5.4% | 6.3% | 6.2% | 6.2% | 6.3% | 6.2% | 6.2% | 6.3% | 6.6% | 6.5% | 6.1% | 6.0% |
| MIN sin Seguros y Pensiones | n.d. | 5.7% | 5.9% | 5.9% | 6.1% | 6.1% | 6.3% | 6.4% | 6.3% | 6.3% | 6.5% | 6.3% |
| MIN del Banco | n.d. | n.d. | n.d. | n.d. | n.d. | 6.5% | 6.8% | 6.9% | n.d. | 6.6% | 6.9% | 6.7% |
| Tasa de referencia de Banxico, cierre | 5.50% | 10.50% | 11.25% | 10.00% | 7.00% | 7.50% | 6.50% | 7.50% | 7.00% | 6.75% | 6.50% | 6.50% |
| TIIE 28 días, promedio del periodo | 4.62% | 7.88% | 11.40% | 11.10% | 8.70% | 9.05% | 6.97% | 8.12% | 7.63% | 7.28% | 6.86% | 6.76% |

- [P] Información Financiera 4T22 a 3T26. MIN de la emisora = IIN del periodo anualizado / promedio de activos productivos
  del periodo. 2023 y 2024 son los re-expresados (el 4T23 publicó 6.3% para 2023 y el 4T24, 6.3% para 2024). "n.d." = no
  está en los documentos del paquete.
- MIN anual con el promedio anual de activos productivos [D]: 6.32% (2022), 6.24% (2023), 6.21% (2024), 6.29% (2025);
  9M26 anualizado, 6.23%. MIN del motor (IIN / promedio de dos `earning_assets` consecutivos) [D]: 6.38% (2023), 6.31%
  (2024), 6.32% (2025).
- Explicaciones de la emisora [P] 3T26: el MIN del grupo bajó 9 pb contra 2T26 y 23 pb contra 3T25 por "el impacto de
  menor inflación en la valorización de instrumentos udizados del negocio de pensiones"; el MIN del Banco bajó 20 pb
  secuencial por "la aceleración de la cartera mayorista y su efecto en los activos productivos promedio"; en 12 meses la
  tasa de referencia acumuló una baja de 100 pb. MIN de la cartera crediticia: 8.7% (3T26), 8.8% (9M26).
- Los ingresos y gastos por intereses incluyen en bruto los flujos de derivados de negociación: por eso los ingresos por
  intereses cayeron 14% en 9M26 con un IIN que creció 7%.
- Tasas al corte (18-dic-2026) [P] Banxico, en `rondas/A1/mercado_al_corte.md`, sección 5: tasa objetivo 6.25% (30-sep:
  6.50%); TIIE a 28 días 6.4946% (6.8162%); TIIE de fondeo a un día 6.25% (6.63%). Decisión del 17-dic-2026: la tasa
  objetivo se mantuvo en 6.25%; la decisión previa (5-nov-2026) fue un recorte de 25 pb.

**Sensibilidad del margen financiero del Banco a 100 pb** [P] Reporte de Administración de Riesgos 3T26, sección 4.14.1:

| MXN mn | 2T26 | 3T26 |
|---|---|---|
| Balance en moneda nacional (variación de 100 pb en tasas nacionales) | 281 | 510 |
| Balance en moneda extranjera (variación de 100 pb en tasas extranjeras) | 710 | 774 |

- Es una métrica estática a 12 meses sobre el libro de balance (bandas de re-precio menores a un año; balance constante;
  incluye los modelos de prepago hipotecario y de permanencia de depósitos; el libro de negociación va aparte). El reporte
  agrega: "las posiciones de Mercados Financieros inmunizan, vía resultados por intermediación, el impacto de baja en
  tasas en el Balance". Instrumentos para cobrar o vender del Banco al cierre del 3T26: 216,576.
- La presentación de la llamada del 3T26 la resume así: una sensibilidad en pesos de ~500 mn es ~0.3% del IIN del grupo;
  en moneda extranjera, ~800 mn, ~0.5%. Menciona coberturas dinámicas y cobertura de la rotación del portafolio a tasa fija.
- Valor económico del capital del Banco ante +100 pb paralelo: 143 pb (3T26), como lo publica el reporte.
- La sensibilidad es del Banco. No hay una cifra equivalente para el grupo, cuyo margen incluye además el efecto de la
  inflación (UDIs) en Pensiones.

## 8. Eficiencia y rentabilidad

| | 2021 | 2022 | 2023 | 2024 | 2025 | 9M25 | 9M26 | 3T26 | 12M a sep-26 |
|---|---|---|---|---|---|---|---|---|---|
| Índice de eficiencia (emisora) | 42.7% | 37.4% | 36.2% | 35.7% | 35.8% | 35.1% | 35.3% | 35.5% | 35.9% |
| ROE (emisora) | 15.3% | 19.2% | 21.4% | 22.4% | 22.8% | 22.3% | 24.7% | 24.5% | 24.6% |
| ROTE (emisora) | 19.2% | 25.1% | 27.2% | 28.0% | 28.1% | 27.6% | 30.2% | 29.7% | 30.0% |
| ROA (emisora) | 1.8% | 2.3% | 2.4% | 2.3% | 2.3% | 2.3% | 2.3% | 2.3% | 2.4% |
| ROE del Banco (emisora) | n.d. | n.d. | n.d. | n.d. | n.d. | 28.4% | 31.2% | 31.1% | 31.3% |

- [P] Información Financiera 4T22 a 3T26. Definiciones de la emisora: eficiencia = gasto no financiero / ingreso total;
  ROE = UN reportada anualizada (ANTES de cupones AT1) / promedio del capital contable mayoritario; ROTE sobre capital
  mayoritario menos intangibles y crédito mercantil. Eficiencia de 2022 en la base reclasificada (38.0% en la original,
  4T22); la de 2024, re-expresada (36.96% con Bineo y TDF, 4T24). El ROE de 2023 se publicó como 21.4% (4T23) y 21.3%
  (4T24).
- **Las mismas razones como las calcula el motor con `historical`** [D]:

| Motor | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|
| Gasto / (IIN + comisiones + `other_income`) | 37.1% | 35.9% | 35.6% | 35.9% |
| Impuestos / utilidad antes de impuestos del motor | 25.8% | 25.1% | 25.5% | 26.7% |
| (No controladora + cupones AT1) / utilidad después de impuestos | 11.7% | 8.9% | 8.2% | 11.5% |
| Costo de riesgo: provisiones / promedio de Cartera Total de dos cierres | | 1.61% | 1.61% | 1.73% |
| ROE: utilidad al común / promedio del capital mayoritario de dos cierres | | 20.0% | 21.0% | 21.2% |
| ROA: utilidad al común / promedio del Activo Total de dos cierres | | 2.23% | 2.20% | 2.08% |
| Crecimiento de Cartera Total | | 12.2% | 14.2% | 8.1% |
| Crecimiento de Depósitos Total | | 17.7% | 7.3% | 9.6% |
| Crecimiento de comisiones netas | | 7.2% | 16.7% | 4.7% |

  Componentes en las secciones 2 y 4. El 16.7% de comisiones de 2024 compara una base re-expresada (2024) con una sin
  re-expresar (2023).

## 9. Dividendos, recompras y movimientos del capital

| | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 (decretado al corte) |
|---|---|---|---|---|---|---|
| Dividendos decretados (MXN mn) | 16,759 | 34,283 | 37,704 | 35,938 | 47,750 | 41,152 |
| Dividendo por acción del periodo (MXN) | 5.81 | 11.89 | 13.08 | 12.64 | 16.98 | 14.63 |
| "Payout del periodo" que publica la emisora | 54.9% | 97.8% | 83.0% | 69.1% | 85.0% | 70% |
| Dividendos / UN reportada del mismo año [D] | 47.8% | 75.5% | 71.9% | 64.0% | 81.2% | |
| Dividendos / utilidad al común del mismo año [D] | 53.4% | 84.4% | 77.9% | 68.7% | 90.4% | |
| Recompra neta para el plan de acciones (movimiento de capital) | 921 | (243) | 933 | (11,471) | (1,987) | 9M26: (136) |

- [P] Estados de cambios en el capital contable (4T21 a 4T25, 3T26) y tablas "Información de la Acción". El "payout del
  periodo" de la emisora se mide contra la utilidad del ejercicio ANTERIOR (p. ej. 2025: 47,750 / 56,188).
- 2026: dividendo ordinario de 29,394.2 (10.448829 por acción, "50% de la utilidad neta de 2025"; asamblea del
  23-abr-2026, pagado a más tardar el 29-may-2026) + extraordinario de 11,758.0 (4.179646 por acción; asamblea del
  1-dic-2026, pagado el 10-dic-2026) = 41,152.2, 14.63 por acción [D]. Equivale a 70.0% de la UN reportada de 2025 [D];
  la administración habló de un payout total de 70% (llamada del 3T26). [P] resúmenes de acuerdos.
- Pagos por año según Yahoo [S] (coinciden con lo reportado): 2022, 6.0775 + 5.8121; 2023, 7.8739 + 5.2021; 2024,
  9.0895 + 3.5547; 2025, 9.9867 + 6.9907; 2026, 10.4488 + 4.1796.
- **Política de dividendos vigente** (asamblea del 30-abr-2019) [P] 3T26: "entre el 16% y hasta el 50% de la utilidad del
  ejercicio anterior". Los pagos por encima de ese rango se han aprobado como dividendos adicionales o extraordinarios.
- **Fondo de recompra** [P] acuerdos del 23-abr-2026 e Informe del Fondo de Recompra: hasta MXN 32,344 mn para 2026 y
  hasta abril de 2027 (mismo monto autorizado para 2025). En 2025 se operaron 19.5 mn de acciones netas por 3,251.8 mn y,
  al 20-mar-2026, 6.35 mn por 1,207.3 mn; todas se destinaron al plan de incentivos de empleados. Al 30-sep-2026 no hay
  acciones en tesorería por fondo de recompra; el fideicomiso del plan de acciones tiene 33.4 mn. Las acciones RNV pasaron
  de 2,883.5 mn (2023) a 2,813.2 mn tras la cancelación de 70.3 mn de acciones aprobada el 20-nov-2024.
- **Otros movimientos del capital mayoritario**: 2025, efecto por la adquisición de Tarjetas del Futuro (6,309) y ORI
  +2,877; 2024, efecto de subsidiarias (1,980) y ORI (2,876).
- **Puente del capital mayoritario en 9M26** [P] 3T26: 249,090 (dic-25) + UN 46,667 - dividendo ordinario 29,394 - cupones
  AT1 4,322 - ORI 2,770 (instrumentos para cobrar o vender (1,967); coberturas de flujo de efectivo (910); conversión
  (160); beneficios a empleados +148; reserva de riesgos en curso +119) - plan de acciones 136 + efecto de subsidiarias
  141 = 259,276 (sep-26).
- **Del capital reportado a `market.book_equity`** [D]: 259,276 (sep-26) - dividendo extraordinario 11,758 (pagado el
  10-dic-2026) = 247,518. No incluye utilidad, ORI ni cupones AT1 posteriores al 30-sep-2026 (sección 1).

## 10. Subsidiarias

Contribución a la Utilidad Neta reportada del grupo [P] Información Financiera 4T23, 4T24, 4T25, 3T26:

| MXN mn | 2022 | 2023 | 2024 | 2025 | 9M25 | 9M26 | 3T26 |
|---|---|---|---|---|---|---|---|
| Banco Mercantil del Norte | 33,949 | 41,217 | 44,074 | 46,498 | 34,041 | 36,408 | 12,313 |
| Seguros Banorte (sin Afore) | 3,993 | 4,429 | 5,580 | 6,854 | 5,276 | 4,498 | 1,214 |
| Pensiones Banorte | 2,733 | 2,470 | 2,827 | 2,800 | 2,076 | 2,726 | 1,262 |
| Afore XXI Banorte (participación) | 788 | 1,206 | 1,303 | 1,473 | 1,065 | 1,185 | 357 |
| Casa de Bolsa Banorte | 1,287 | 369 | 480 | 875 | 830 | 536 | 125 |
| Operadora de Fondos Banorte | 361 | 382 | 479 | 597 | 442 | 508 | 186 |
| Arrendadora, Factor y Almacenadora | 663 | 715 | 1,022 | 1,265 | 702 | 776 | 257 |
| BAP (controladora) | (5) | 50 | 4 | 1 | 1 | 5 | (0) |
| G. F. Banorte (controladora) y otros | 1,638 | 1,580 | 418 | (1,575) | (1,519) | 25 | (56) |
| **Utilidad Neta reportada** | 45,408 | 52,418 | 56,188 | 58,788 | 42,914 | 46,667 | 15,658 |

- 2024 según el 4T25 (re-expresado: Bineo sale de la tabla; el 4T24 mostraba Bineo (981) y controladora 1,399). 2023
  según el 4T24. La controladora de 2025 incluye el efecto de Bineo en operaciones discontinuadas.
- **Banco** (al 100%, 9M26; 9M25): IIN 95,674 (86,436); ingresos no financieros 18,724 (16,283); gasto 42,675 (38,681);
  provisiones 20,533 (17,040); impuestos 13,997 (12,434); utilidad neta 37,052 (34,643). Cartera total 1,326,362; activo
  2,121,381; capital contable 163,605; eficiencia 37.3%; IMOR 1.4%; cobertura 140.4%.
- **Seguros Banorte** (9M26; 9M25): primas netas 41,385 (38,724); primas emitidas 48,111 (45,152); siniestros 16,252
  (14,524); costo de adquisición 5,910 (4,483); resultado neto de operación 6,283 (7,080); utilidad neta 5,682 (6,341),
  que incluye su participación en la Afore. Índice de siniestralidad 68.2% (67.8%); índice combinado 82.1% (80.2%);
  3T26: 72.3% y 90.1%. Capital contable 26,812; reservas técnicas 103,170; ROE 28.3% (sin Banorte Futuro, 52.8%).
- **Pensiones Banorte** (9M26; 9M25): ingresos por intereses netos 14,641 (15,360); primas 16,993 (11,967); utilidad neta
  2,726 (2,076). Activo 315,393; reservas técnicas 296,424; capital contable 15,517; ROE 25.7%.
- **Afore XXI Banorte** (al 100%): utilidad neta 9M26 2,412 (9M25: 2,168); capital contable 25,202; activos administrados
  (SIEFORE) 1,724,109 (+12% anual); ROE 13.1%. Se reconoce por método de participación.
- **Sector bursátil** (Casa de Bolsa y Operadora): utilidad 9M26 1,044 (1,273); capital 6,127; activos de fondos de
  inversión 530 mil mn (+19% anual). **Arrendadora y Factor**: utilidad 9M26 741; cartera 49,262; capital 15,996.
- **Bineo** (banco digital, en operaciones discontinuadas; "proceso de venta en marcha"): pérdida 9M26 (537) y 9M25
  (725); capital contable 2,881; activo 2,998. **TDF** (tarjetas, antes RappiCard): en liquidación tras ceder su cartera
  al Banco en diciembre de 2025. La Comisión Nacional Antimonopolio impuso al Banco una multa de 19.9 mn relacionada con
  TDF (evento relevante del 25-may-2026), que la emisora califica de no material e impugnará.
- Activos en administración del grupo: 5,624,206 (3T26; +11% anual).

## 11. Guía 2026 de la administración y otros hechos

Guía de la emisora para 2026 [P] presentación de la llamada del 3T26 (lámina "Guidance 2026"; es la guía de la
administración, no un estimado del organizador): crecimiento de cartera 8% a 11% (sin gobierno, 10% a 12%); MIN 6.2% a
6.5%; MIN del Banco 6.4% a 6.8%; gasto 63.8 a 65.0 mil mn (incluye 300 mn de TDF reconocidos en operaciones
discontinuadas); eficiencia 36.0% a 37.5%; costo de riesgo 1.8% a 2.1%; tasa de impuestos 27% a 29%; utilidad neta 62.0
a 64.0 mil mn; ROE 22% a 24%; ROE del Banco 28% a 30%; ROA 2.2% a 2.4%. Supuestos macro de la emisora para 2026: PIB
1.9%; inflación 3.5% a 4.0%; tasa de referencia 6.5% al cierre. La emisora no ha publicado guía para 2027.

- En la llamada del 3T26 la administración cuantificó en más de 2,000 mn las provisiones del "caso comercial" y en 850 mn
  el efecto de Bineo sobre la utilidad [P] transcripción.
- Cambio al ISR aplicable a la banca: la emisora reconoció que tendrá impacto, sin cuantificarlo [S] El CEO, consultado
  por el organizador el 2026-11-26.
- Aviso de entrega extemporánea de información a la BMV del 6-oct-2026 [S]; contenido no revisado.

## 12. Múltiplos observados (referencia)

**GFNORTE.** Base de cada múltiplo: precio / valor en libros por acción reportado (capital mayoritario contable / acciones
RNV) y precio / UPA de los ÚLTIMOS doce meses o del último año completo. Ninguno está sobre próximos 12 meses. El motor
aplica el P/VL justificado al valor en libros proyectado a la fecha objetivo y, si se captura, el P/U objetivo a la UPA
al común de los próximos 12 meses en la fecha objetivo.

| Fecha | Precio (MXN) | P/VL reportado | P/U, UN reportada del año | P/U, utilidad al común del año [D] |
|---|---|---|---|---|
| dic-21 | 133.02 | 1.64x | 10.9x | 12.2x |
| dic-22 | 139.91 | 1.71x | 8.9x | 9.9x |
| dic-23 | 171.10 | 1.98x | 9.4x | 10.2x |
| dic-24 | 133.97 | 1.51x | 6.7x | 7.2x |
| dic-25 | 166.94 | 1.89x | 8.0x | 8.9x |
| mar-26 | 198.78 | 2.14x | | |
| jun-26 | 184.57 | 2.10x | | |
| sep-26 | 190.20 | 2.06x | | |
| **Corte, 18-dic-26** | 201.36 | 2.18x sobre VL reportado de sep-26 (92.17) [D] | 9.6x (UPA 2025: 20.898) [D] | 10.7x (UPA al común 2025: 18.776) [D] |

- Precio y P/VL de cierre de periodo: los que publica la emisora [P] (tabla "Información de la Acción" de cada reporte).
  Otros cierres de trimestre: sep-22 1.54x; sep-23 1.68x; jun-24 1.69x; sep-24 1.55x (1.58x en el 3T25); mar-25 1.50x;
  jun-25 1.91x; sep-25 1.97x. Los cierres de Yahoo difieren ligeramente de los precios que usa la emisora (p. ej. sep-26:
  190.75 contra 190.20; dic-25: 166.84 contra 166.94).
- P/U de cierre de año [D] = precio de la emisora / UPA del año que termina (UN reportada / acciones), y la misma cuenta
  con la utilidad al común (UN - cupones AT1) / acciones: 10.875, 14.094, 16.796, 18.605 y 18.776 por acción (2021-2025).
- Al corte, con los últimos doce meses a sep-26 [D]: UN reportada 62,541 (UPA 22.23) = 9.1x; utilidad al común 56,796
  (20.19 por acción) = 10.0x.
- Al corte, sobre otras bases de capital [D]: capital pro forma tras el dividendo extraordinario (87.98 por acción; es
  el `market.book_equity` del modelo base) = 2.29x; capital tangible de sep-26 (78.78 por acción) = 2.56x. La serie
  histórica de P/VL de la tabla está sobre capital reportado; el 2.18x mezcla precio ex-dividendo y capital anterior al pago.
- Dividendos pagados en los últimos doce meses (10.4488 + 4.1796 = 14.63 por acción) / precio de corte = 7.3% [D].

**Pares mexicanos al corte.** Precio: cierre del 2026-12-18, Yahoo Finance chart API [P]. Capital, utilidad y acciones:
captura del organizador de los reportes de cada emisora [S] (no se cotejaron otra vez contra los documentos para este
paquete). Base: P/VL sobre el capital contable controlador reportado al 30-sep-2026; P/U sobre la utilidad neta
controladora de 2025 (último año completo); ROE 2025 = utilidad 2025 / promedio del capital de dic-24 y dic-25.

| Emisora (símbolo) | Precio | Acciones (mn) | Capital sep-26 | UN 2025 | P/VL [D] | P/U 2025 [D] | ROE 2025 [D] |
|---|---|---|---|---|---|---|---|
| GFNORTE (GFNORTEO.MX), UN reportada | 201.36 | 2,813.2 | 259,276 | 58,788 | 2.18x | 9.6x | 23.6% |
| GFNORTE, utilidad al común | | | | 52,820 | | 10.7x | 21.2% |
| Banco del Bajío (BBAJIOO.MX) | 53.70 | 1,189.9 | 49,249 | 9,079 | 1.30x | 7.0x | 19.5% |
| Regional (RA.MX) | 150.62 | 327.9 | 39,444 | 6,619 | 1.25x | 7.5x | 19.2% |
| Gentera (GENTERA.MX) | 37.44 | 1,579.2 | 39,200.5 | 8,215 | 1.51x | 7.2x | 24.6% |
| Grupo Financiero Inbursa (GFINBURO.MX) | 41.56 | 5,958 | 289,059 | 30,866 | 0.86x (no comparable) | 8.0x | 11.5% |

- Regional pagó un dividendo de 8.55 por acción (2,803.8 mn) el 26-nov-2026, después del balance: sobre el capital pro
  forma (36,640), 1.35x [D]. Gentera: precio ex-dividendo desde el 12-nov-2026; su capital de sep-26 ya descuenta el
  dividendo decretado en abril.
- Inbursa: la escisión parcial (INCA) surtió efectos el 1-dic-2026 y el precio cayó de 47.77 (9-dic) a 41.17 (14-dic); el
  capital de sep-26 es anterior a la escisión (capital escindido de alrededor de 41,240 [S]). Su P/VL de la tabla mezcla
  precio posterior y capital anterior.
- Instrumentos de capital (AT1) de los pares y sus cupones: la captura no los trae (`[DATO PENDIENTE]` 11). La tabla da
  a GFNORTE en las dos bases (UN reportada y utilidad al común).

**Damodaran, promedios de industria** [P] `pbvemerg.xls`, `pbvGlobal.xls`, `betaemerg.xls`, `betaGlobal.xls`
(pages.stern.nyu.edu/~adamodar/pc/datasets, actualizados el 5-ene-2026):

| | Emisoras | P/VL | ROE | Beta apalancada |
|---|---|---|---|---|
| Bank (Money Center), emergentes | 455 | 0.90x | 11.0% | 0.59 |
| Bank (Money Center), global | 604 | 1.14x | 11.5% | 0.70 |
| Banks (Regional), emergentes | 104 | 0.54x | 9.4% | 0.60 |
| Banks (Regional), global | 825 | 0.85x | 8.7% | 0.51 |

## 13. Lo que el paquete NO tiene

`[DATO PENDIENTE]`:

1. Resultados del 4T26 y del año 2026 (aún no se reportan) y cualquier cifra de balance posterior al 30-sep-2026: capital
   al corte, cupones AT1 del 4T26, dividendo del Banco al Grupo para fondear el extraordinario y Capital Fundamental
   posterior a ese pago.
2. (No es pendiente.) La decisión de Banxico del 17-dic-2026 y las tasas al corte están en
   `rondas/A1/mercado_al_corte.md`, sección 5, y resumidas en la sección 7 de este documento. Los pronósticos del macro
   de referencia de la ronda tienen fecha 2-dic-2026, anterior a esa decisión.
3. Sensibilidad del margen: signo por escenario (alza o baja), nocional y plazo de las coberturas, y una cifra para el
   grupo (incluido el efecto de la inflación en Pensiones). Solo hay la del Banco (sección 7).
4. Activos ponderados por riesgo e índices de capital a nivel GRUPO: la emisora publica los del Banco.
5. 2021 en la base contable y de presentación de 2022-2025 (comisiones, gasto, activos productivos) y 2022-2023
   re-expresados por la desconsolidación de Bineo y TDF. MIN del Banco y ROE del Banco anuales 2021-2025.
6. Monto de la utilidad por la venta de Buró de Crédito (1T26) y precio, fecha y efecto en resultados del cierre de la
   venta de Bineo.
7. Magnitud del cambio al ISR para la banca y contenido del aviso de entrega extemporánea a la BMV del 6-oct-2026.
8. Ejercicio del call de la nota AT1 de 5.875% (24-ene-2027) y emisiones nuevas: sin anuncio.
9. Dividendo ordinario de 2027 (no decretado), guía 2027 de la emisora y recompras ejecutadas después del 20-mar-2026.
10. Cifras mensuales de la CNBV posteriores a agosto de 2026 (el organizador no pudo consultar el portal).
11. Pares: utilidad de los últimos doce meses y valor en libros tangible de los pares mexicanos; capital de Inbursa
    posterior a la escisión; instrumentos AT1 de los pares mexicanos (saldo y cupones) y su utilidad después de esos
    cupones; P/VL, P/U y ROE de pares de Latinoamérica.
