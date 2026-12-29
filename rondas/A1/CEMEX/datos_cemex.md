# Cemex (CEMEX CPO) - paquete de insumos común

**Fecha de corte: 2026-12-18.** Todas las casas de la ronda reciben exactamente este paquete. Aquí solo hay datos
reportados u observados, con su fuente; no hay proyecciones, valuaciones ni opiniones de nadie. Cifras en millones
de USD (moneda de reporte de Cemex) salvo que se indique. Clave: **[P]** documento primario de la emisora o del
regulador y precio de mercado observado (los precios y tipos de cambio de Yahoo Finance y Banxico se toman como dato
observado: convención 9 de la ronda); **[S]** agregador de cifras financieras o prensa; **[D]** cálculo aritmético
sobre datos del paquete, con sus componentes. Consulta de todas las fuentes: 21-dic-2026. Fuentes completas en la
sección 14.

Acompañan a este archivo: `modelo_base.yaml` (base común del modelo) y `beta_CEMEXCPO_MX.json` (regresiones). El
macro de la ronda y los tipos de cambio observados están en `../supuestos_macro.yaml` y `../mercado_al_corte.md`.

## 0. Convenciones comunes de la base (léelas antes de modelar)

1. **Moneda.** Cemex reporta en USD; el modelo está en USD y el precio en MXN por CPO. El motor convierte con el
   USDMXN del macro. Deuda, EBITDA y balance vienen en USD **a los tipos de cambio de cada fecha de reporte**
   (balance: 30-sep-2026), no al corte.
2. **EBITDA** = "Flujo de operación (Op. EBITDA)" de Cemex = utilidad de operación antes de otros gastos, neto +
   depreciación y amortización. **Post-IFRS 16.** Excluye "otros gastos, neto" (deterioros, reestructura, ventas de activos).
3. **Deuda** = deuda financiera + arrendamientos (IFRS 16) + bursatilización de cuentas por cobrar (así la suma Cemex
   en la línea "Deuda total más otras obligaciones financieras" de su informe anual). La "deuda neta" trimestral de
   Cemex incluye arrendamientos y **excluye** la bursatilización. En `market.net_debt` el componente de
   bursatilización es el saldo del **31-mar-2026** (623), el último publicado; el del 30-sep-2026 no se publicó.
4. **Notas subordinadas** sin vencimiento fijo: en el capital contable controlador (IAS 32). Fuera de la deuda de la
   base; dentro de `equity`. Su tratamiento en la valuación es juicio de cada casa (`market.hybrid_capital`).
5. **Utilidad neta de la base** (`historical.net_income`) = utilidad controladora reportada − cupones pagados de las
   notas subordinadas. Las dos series están en la sección 2.
6. **Perímetro.** Operaciones continuas según la última reexpresión de cada año. 2021 y 2022 incluyen negocios
   vendidos después (R. Dominicana, Panamá): el salto de ventas 2022-2023 de la base no es crecimiento comparable.
7. **Acciones.** 1 CPO = 2 acciones serie A + 1 serie B. 1 ADS (NYSE: CX) = 10 CPO. Todo "por acción" de la base es por CPO.
   `market.shares_outstanding` son los CPO-equivalentes en circulación **al cierre** más reciente reportado
   (30-sep-2026), no un promedio.
8. **Hechos entre el balance (30-sep-2026) y el corte (18-dic-2026)** (convención 1 de la ronda). Los dividendos ya
   pagados y las recompras ya hechas en ese lapso se ajustan en `market`: la tercera exhibición del dividendo 2026 (USD
   45.0 mn, pagada el 16-dic-2026) se suma a `market.net_debt`; no hay avisos de recompra en ese lapso, así que no hay
   ajuste por recompras ni en deuda ni en acciones. No se suma el flujo generado después del balance. Puente en 4.1.
9. **Tipo de cambio de la deuda** (convención 2 de la ronda). La deuda va como en el balance (tipos de cambio del
   30-sep-2026); la deuda por moneda está en 4.2 y los tipos de cambio de ambas fechas en la sección 1.
10. **Campos de `market` que son juicio de cada casa** (van en `null` en el modelo base y deben quedar con un número):
    `hybrid_capital` (4.4), `investments_associates` (4.1 y 8) y `dividends_ntm_per_share` (9).
11. **De dónde parte el motor** (convención 7 de la ronda). Las proyecciones arrancan de dic-2025, no de `market`;
    `market.net_debt` y `market.shares_outstanding` solo entran al flujo descontado. Los hechos de 2026 ya ocurridos
    están en las secciones 3, 4 y 9, y la lista está en la sección 12.
12. **Ke directo** (convención 10 de la ronda). `costo_capital.ke_mxn_fijo` es nominal en pesos; como el modelo está en
    USD, el motor lo convierte con el diferencial de inflación de largo plazo del macro de cada casa.

## 1. Mercado (al corte)

| Dato | Valor | Fuente |
|---|---|---|
| Precio CEMEX CPO, cierre 2026-12-18 | MXN 18.00 | [P] Yahoo Finance chart API, CEMEXCPO.MX |
| Cierres previos (3 al 17-dic) | 20.53 / 20.57 / 19.71 / 19.61 / 19.84 / 18.88 / 18.79 / 18.28 / 17.89 / 17.56 / 17.73 | [P] idem |
| Rango de cierres, 12 meses al corte (251 sesiones) | 16.92 - 23.40 | [P] idem |
| Cierres de diciembre 2021 / 2022 / 2023 / 2024 / 2025 | 13.99 / 7.92 / 13.21 / 11.71 / 20.68 | [P] idem |
| ADS de Cemex (CX, NYSE), cierre 2026-12-18 | USD 8.89 (17-dic: 8.88) | [P] Yahoo Finance chart API, CX |
| Precio del CPO implícito en el ADS | MXN 17.86 | [D] 8.89 / 10 x 20.0927 |
| USDMXN FIX 2026-12-18 | 20.0927 | [P] Banxico SIE, SF43718 |
| USDMXN FIX 2026-09-30 (fecha del balance) | 18.0692 | [P] idem |
| USDMXN FIX 2025-12-31 | 18.0012 | [P] idem |
| EURUSD 2026-12-18 / 2026-09-30 | 1.0713 / 1.1359 | [D] Banxico SF46410 / SF46405 (ver `../mercado_al_corte.md`) |
| GBPUSD 2026-12-18 / 2026-09-30 | 1.2794 / 1.3291 | [D] Banxico SF46407 (25.7056; 24.0149) / FIX |
| CPO-equivalentes en circulación al cierre del 30-sep-2026 (`market.shares_outstanding`) | 14,429.5 mn (básico; saldo al cierre, no promedio) | [D] 43,288,573,611 acciones / 3; [P] XBRL 3T26, "número de acciones en circulación" |
| Recompras del 1-oct al 18-dic-2026 | Sin avisos de recompra en la BMV (el último es del 26-feb-2026) | [P] BMV, información corporativa de Cemex, consulta del 21-dic-2026 |
| CPO-equivalentes promedio 9M26, básico / diluido | 14,429 mn / 14,599 mn | [P] reporte 3T26 |
| Valor de capitalización | MXN 259,731 mn = USD 12,927 mn | [D] 18.00 x 14,429.5; / 20.0927 |
| Calificación Fitch | BBB-, perspectiva positiva (revisada desde estable el 22-abr-2026) | [P] evento relevante BMV |

- El precio al corte es **ex-derecho** de la tercera exhibición del dividendo 2026: USD 45.0 mn en total; MXN 0.061944
  por CPO (USD 0.003117 al tipo de cambio de MXN 19.8735 publicado por Banxico el 14-dic-2026); último día con derecho:
  14-dic-2026; fecha de registro: 15-dic-2026; pago a acciones y CPO: 16-dic-2026; pago a los tenedores de ADS: "en o
  alrededor" del 23-dic-2026 (USD 0.031170 por ADS). [P] eventos relevantes BMV del 4 y 15-dic-2026; aviso de derechos
  BMV del 15-dic-2026. Ese importe salió de la caja después del balance del 30-sep-2026: ver el puente de 4.1.
- El importe por acción de la tercera exhibición (USD 0.001039, "con base en el número de acciones en circulación a la
  fecha de registro del 15 de diciembre de 2026") es igual al de las exhibiciones de junio y septiembre. [P] avisos
  BMV. Es consistente con 43,288.6 mn de acciones [D]: 45.0 / 43,288.6 = 0.0010395.
- Entre el 26-oct-2026 (reporte del 3T26) y el corte la empresa solo publicó en la BMV los avisos del dividendo (4 y
  15-dic-2026); no hay evento relevante que anuncie el cierre de la venta de Colombia ni otro hecho corporativo en ese
  lapso. [P] listado de eventos relevantes de la BMV, consulta del 21-dic-2026.
- Beta estadística al corte: `beta_CEMEXCPO_MX.json` (salida de `python -m tools.beta CEMEXCPO.MX` del 2026-12-21).
  Trae tres regresiones de rendimientos semanales, cada una con `beta` (sin ajustar), `beta_blume` (2/3 x beta + 1/3),
  error estándar, R² y número de semanas: `ipc_2y` y `ipc_5y` (contra el IPC, 2 y 5 años) y `referencia_eem_usd_2y`
  (contra EEM en USD, 2 años). Son estadísticas observadas; el archivo no trae ninguna beta elegida ni regla de
  combinación. Qué beta usar, o si fijas tu costo de capital de otra forma, es tu juicio.

## 2. Estado de resultados anual

### 2.1 En la convención de la base (`historical`): operaciones continuas, última reexpresión

| USD mn | 2021 | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|---|
| Ingresos | 14,379 | 14,706 | 16,404 | 16,063 | 16,132 |
| Utilidad de operación antes de otros gastos, neto | 1,719 | 1,361 | 1,946 | 1,823 | 1,789 |
| Depreciación y amortización | 1,120 | 1,072 | 1,173 | 1,234 | 1,291 |
| **Op. EBITDA (`ebitda`)** [D] | **2,839** | **2,433** | **3,119** | **3,057** | **3,080** |
| Margen de Op. EBITDA [D] | 19.7% | 16.5% | 19.0% | 19.0% | 19.1% |
| Otros gastos, neto | -82 | -488 | -205 | -1 | -784 |
| Gastos financieros | -576 | -505 | -529 | -545 | -454 |
| Productos financieros | 22 | 25 | 37 | 36 | 48 |
| Resto de "productos financieros y otros resultados, neto" (cambiario, derivados, pensiones, costo amortizado) [D] | -183 | 147 | -21 | -415 | 100 |
| Participación en asociadas | 54 | 30 | 98 | 93 | 90 |
| Impuestos a la utilidad | -137 | -168 | -1,205 | -67 | -385 |
| Operaciones discontinuadas | -39 | 483 | 78 | 36 | 566 |
| Participación no controladora | 25 | 27 | 17 | 21 | 10 |
| **Utilidad neta controladora (reportada)** | **753** | **858** | **182** | **939** | **960** |
| Cupones de notas subordinadas pagados (flujo de efectivo) | 24 | 51 | 120 | 143 | 99 |
| **Utilidad al accionista común (`net_income`)** [D] | **729** | **807** | **62** | **796** | **861** |
| `other_income` de la base (partida de cuadre) [D] | -274 | 121 | -170 | -430 | -127 |

- `other_income` [D] = otros gastos + resto de otros resultados financieros + asociadas + operaciones discontinuadas −
  cupones. Ejemplo 2025: −784 + 100 + 90 + 566 − 99 = −127. No es una línea reportada: existe para que la base cuadre.
- Detalle 2025 del resto financiero: resultado cambiario +232; instrumentos financieros −41; costo financiero de
  pensiones −39; efectos de costo amortizado −49; otros −3; (más productos financieros 48 = 148 reportado).
- `net_interest_expense` de la base = gastos financieros − productos financieros (554 / 480 / 492 / 509 / 406).
  Incluye intereses de arrendamientos (70 / 74 / 72 en 2023-2025) y el descuento de la bursatilización (52 / 52 / 43).
- Partidas de mayor tamaño identificadas en los estados: 2023, impuestos 1,205 (incluye baja de impuestos diferidos);
  2025, otros gastos −784 (deterioros) y discontinuadas +566 (venta de R. Dominicana); 2022, discontinuadas +483.
- Cupones: el estado de variaciones en el capital registra "cupones devengados" de 54 (2022) y "cupones devengados y
  primas" de 127 (2025; incluye la prima de 1% por la redención de las notas 9.125%), frente a 51 y 99 pagados en el
  flujo de efectivo. La base usa lo pagado.
- Utilidad por CPO básica reportada (USD) [D, UPA por acción x 3]: 0.0513 / 0.0591 / 0.0126 / 0.0651 / 0.0663.
- Fuente [P]: estados financieros dictaminados 2025 (años 2023-2025), 2024 (año 2022) y 2023 (año 2021), incluidos en
  el Reporte Anual 2025 presentado a la BMV.

### 2.2 Tal como se reportó en su momento (perímetro original de cada año)

| USD mn | 2021 | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|---|
| Ingresos | 14,548 | 15,577 | 17,388 | 16,200 | 16,132 |
| Op. EBITDA [D] | 2,861 | 2,681 | 3,347 | 3,079 | 3,080 |

- [D] utilidad de operación + otros gastos + D&A operativa del XBRL del cuarto trimestre dictaminado de cada año
  (2021: 1,618 + 116 + 1,127; 2022: 1,093 + 467 + 1,120; 2023: 1,849 + 265 + 1,233; 2024: 1,821 + 7 + 1,251). El informe
  anual 2024 muestra 3,078 para 2024 (diferencia de redondeo). [P] XBRL BMV 4T21D-4T25D.
- La diferencia con 2.1 son los negocios reclasificados después a operaciones discontinuadas.

## 3. Nueve meses de 2026 (lo más reciente reportado; publicado el 26-oct-2026)

Misma convención que los años completos de la sección 2.1.

| USD mn | 9M25 | 9M26 | Var. | 3T25 | 3T26 | Var. | 4T25 |
|---|---|---|---|---|---|---|---|
| Ingresos | 11,952.2 | 13,202.9 | +10% (comparable +5%) | 4,245.4 | 4,590.4 | +8% (comp. +5%) | 4,179.7 |
| Utilidad bruta | 3,947.8 | 4,566.6 | +16% | 1,425.6 | 1,628.4 | +14% | |
| Utilidad de operación antes de otros gastos | 1,332.1 | 1,785.3 | +34% | 547.3 | 652.0 | +19% | 457.1 |
| Depreciación y amortización | 967.0 | 1,016.9 | | 334.9 | 338.2 | | |
| **Op. EBITDA** | **2,299.0** | **2,802.2** | **+22% (comp. +16%)** | **882.3** | **990.2** | **+12% (comp. +9%)** | **781.0** |
| Margen de Op. EBITDA | 19.2% | 21.2% | +2.0 pp | 20.8% | 21.6% | +0.8 pp | 18.7% [D] |
| Otros gastos, neto | -208.6 | -66.8 | | -95.1 | 25.9 | | |
| Gastos financieros | -345.7 | -307.4 | | -110.1 | -102.9 | | |
| Productos financieros | 31.3 | 37.3 | | | | | |
| Resto de otros resultados financieros [D] | 106.8 | -92.9 | | | | | |
| Participación en asociadas | 55.9 | 45.6 | | | | | |
| Utilidad antes de impuestos | 971.7 | 1,401.1 | | 360.8 | 580.3 | | |
| Impuestos a la utilidad | -272.5 | -404.6 | | -120.9 | -170.9 | | |
| Operaciones discontinuadas | 631.7 | 4.0 | | | | | |
| Participación no controladora | 15.2 | 18.8 | | | | | |
| **Utilidad neta controladora** | **1,315.7** | **981.7** | | **263.7** | **407.5** | | -356 |
| Cupones de notas subordinadas pagados | n.d. | 113 (1T 62; 2T 15; 3T 36) | | | 36 | | |
| Utilidad al accionista común (convención de la base) [D] | n.d. | 868.7 | | | 371.5 | | |
| `other_income` en la convención de la base [D] | n.d. | -223.1 | | | | | |
| Flujo de efectivo libre de operaciones (definición de Cemex) | 473 | 1,389 | | 540 | 723 | | |

- Resto de otros resultados financieros 9M26 (9M25): instrumentos financieros 11.9 (−40.1); resultado cambiario −28.6
  (213.9); valor presente de activos y pasivos y otros −76.2 (−67.1).
- `other_income` 9M26 [D] = −66.8 − 92.9 + 45.6 + 4.0 − 113 = −223.1 (sin restar cupones: −110.1).
- Tasa efectiva 9M26 [D]: 404.6 / 1,401.1 = 28.9%.
- **Últimos doce meses a sep-2026:** Op. EBITDA [D] = 3,080.1 − 2,299.0 + 2,802.2 = **3,583.3**; ingresos 17,382.6;
  D&A 1,340.8; utilidad neta controladora 626.3 (incluye la pérdida del 4T25). [P] contextos de 12 meses del XBRL 3T26.
- Flujo 9M26 [P]: compras de PP&E 503.4 (9M25: 703.9); intangibles 100.0 (205.0); pagos de arrendamiento 200.0 (214.2);
  intereses pagados 263.0; impuestos pagados 234.4; venta de activo fijo 158.9; dividendos pagados 120.3; recompra de
  acciones 99.8. Tabla de flujo libre de Cemex 9M26: interés neto pagado −226; inversión de mantenimiento y
  arrendamientos −495; capital de trabajo −505; impuestos −234; otros −112; venta de activo fijo +159.
- Puente de deuda neta reportada 9M26 (4,958 → 5,423): flujo libre −1,389; inversión de crecimiento +208;
  adquisiciones y ventas netas +281; intangibles +100; cupones de subordinadas +113; dividendos +120; recompra +100;
  **redención de las notas subordinadas 5.125% +1,000**; otros −67 (incluye una subvención de EUR 200 mn del gobierno
  español para captura de carbono recibida en el 3T26, compensada por aportaciones a pensiones y por la reducción de
  la bursatilización).
- Ahorros del programa "Cutting Edge" que reporta la empresa: 200 (2025), 120 (1S26), 60 (3T26); espera 15 en el 4T26
  y 80 en 2027 (total 475). [P] presentación 3T26.
- Soluciones Urbanas 9M26: ventas 694 (9M25: 597); Op. EBITDA 157 (124); margen 22.6%.
- Tipos de cambio que usa Cemex (moneda local por dólar): peso promedio 9M26 17.48 (9M25 19.49), 3T26 17.47 (3T25
  18.62), cierre 3T26 18.08 (3T25 18.32); euro promedio 9M26 0.8612 (0.8934), cierre 0.8827; libra promedio 9M26
  0.7438, cierre 0.7539. [P] reporte 3T26.
- Fuente [P]: reporte y XBRL del 3T26 (BMV, 25/26-oct-2026).

## 4. Balance y deuda

### 4.1 Balance en la convención de la base

| USD mn | dic-21 | dic-22 | dic-23 | dic-24 | dic-25 | sep-26 |
|---|---|---|---|---|---|---|
| Caja y equivalentes | 613 | 495 | 624 | 864 | 1,822 | 652 |
| Deuda financiera (CP + LP) | 7,379 | 6,971 | 6,228 | 5,529 | 5,644 | 5,116 |
| Pasivos por arrendamiento | 1,176 | 1,176 | 1,258 | 1,171 | 1,135 | 959 |
| Bursatilización de cuentas por cobrar | 602 | 678 | 678 | 658 | 681 | n.d. (623 a mar-26) |
| **Deuda total de la base (`total_debt`)** [D] | **9,157** | **8,825** | **8,164** | **7,358** | **7,460** | 6,698 con la bursatilización de mar-26 (623) |
| Deuda neta como la reporta Cemex (deuda + arrendamientos − caja) [D] | 7,942 | 7,652 | 6,862 | 5,836 | 4,957 | 5,423 |
| Notas subordinadas en el capital (libros) | 994 | 994 | 1,986 | 1,986 | 1,983 | 974 |
| Capital de trabajo (clientes + inventarios − proveedores) | 20 | 347 | 431 | -23 | 205 | 624 |
| PP&E + derechos de uso + crédito mercantil + intangibles | 21,085 | 20,577 | 21,996 | 20,601 | 21,328 | 20,533 |
| Inversiones en asociadas | 535 | 640 | 729 | 753 | 792 | 800 |
| Participación no controladora | 444 | 408 | 352 | 301 | 308 | 306 |
| Capital contable controlador (incluye notas subordinadas) | 9,827 | 10,501 | 11,764 | 12,176 | 13,330 | 12,901 |
| CPO-equivalentes al cierre (mn) | 14,729.0 | 14,508.3 | 14,508.3 | 14,508.3 | 14,508.3 | 14,429.5 |
| CPO-equivalentes promedio básico (`shares`) | 14,678 | 14,518 | 14,444 | 14,424 | 14,480 | 14,429 (9M) |

- sep-26 [P] XBRL y reporte 3T26: deuda 5,116.3 (bancaria CP 48.2 + LP 68.6; bursátil y otros con costo CP 170.8 + LP
  4,828.7); arrendamientos 959.0 (CP 226.6 + LP 732.3); caja 652.0; clientes 2,040.1; inventarios 1,498.9; proveedores
  2,914.8; PP&E 10,613.1 + derechos de uso 894.5; crédito mercantil 7,093.9; intangibles 1,931.2; asociadas 799.7;
  capital controlador 12,900.5; no controladora 305.8; capital total 13,206.3; activo total 27,968.7; activos
  mantenidos para la venta 754.0 y pasivos relacionados 249.5.
- Crédito mercantil: 7,170 (dic-25), 7,441 (dic-24). Capital de trabajo dic-25: clientes 1,770 + inventarios 1,527 −
  proveedores 3,092.
- Acciones propias: 20.5 mn de CPO en poder de subsidiarias a dic-25 (incluidos en los CPO en circulación de la tabla).
- Fuentes [P]: estados dictaminados 2021-2025 (Reporte Anual 2025 BMV); XBRL 3T26; evento relevante BMV del 1-jun-2026
  (estados intermedios al 31-mar-2026, saldo de bursatilización).

**Deuda neta del modelo base (`market.net_debt`), con sus componentes:**

| Concepto | USD mn | Fecha del dato | Fuente |
|---|---|---|---|
| Deuda financiera (CP + LP) | 5,116 | 30-sep-2026 | [P] XBRL y reporte 3T26 |
| + Pasivos por arrendamiento | 959 | 30-sep-2026 | [P] idem |
| − Caja y equivalentes | −652 | 30-sep-2026 | [P] idem |
| = Deuda neta reportada por Cemex | 5,423 | 30-sep-2026 | [P] reporte 3T26 |
| + Bursatilización de cuentas por cobrar | 623 | **31-mar-2026** (último saldo publicado) | [P] estados intermedios al 31-mar-2026 (evento relevante BMV del 1-jun-2026) |
| + Tercera exhibición del dividendo 2026, pagada el 16-dic-2026 | 45 | Entre el balance y el corte | [P] eventos relevantes BMV del 4 y 15-dic-2026; aviso de derechos BMV del 15-dic-2026 |
| + Recompras del 1-oct al 18-dic-2026 | 0 | Entre el balance y el corte | [P] BMV: sin avisos de recompra después del 26-feb-2026 (consulta del 21-dic-2026) |
| **= `market.net_debt`** | **6,091** | | [D] |

- **Bursatilización: el 623 es de marzo, no de septiembre.** La empresa no publicó el saldo al 30-sep-2026 ni al
  30-jun-2026; el reporte del 3T26 solo dice que en lo que va del año hubo una "reducción en el saldo de los programas
  de bursatilización" (nota de "otros, neto" del puente de deuda neta, sin monto). Saldo al 31-dic-2025: 681. Saldo al
  30-sep-2026: `[DATO PENDIENTE]`. La base mantiene la convención (deuda con bursatilización) con el último saldo
  publicado.
- **Dividendo.** La tercera exhibición es de USD 45.0 mn (monto decretado, pagadero en pesos al tipo de cambio de
  19.8735); el precio de corte ya no la trae y la caja del 30-sep-2026 todavía la tenía. El importe en dólares que
  registre el flujo de efectivo se conocerá con el reporte del 4T26 (en el 3T26 la tabla de deuda neta registra 44
  por la segunda exhibición, también de USD 45.0 mn decretados). La parte de los tenedores de ADS se les paga "en o
  alrededor" del 23-dic-2026; el ADS ya cotiza sin derecho desde el 15-dic-2026.
- **Otros dividendos y recompras del lapso.** No hay otro dividendo de Cemex, S.A.B. de C.V. pagado entre el
  30-sep y el corte. La cuarta exhibición (USD 45.0 mn, a partir del 3-mar-2027) **no** está pagada: el precio de
  corte todavía la trae y no se resta. Dividendos de subsidiarias a la participación no controladora en ese lapso:
  `[DATO PENDIENTE]` (no se publican avisos; se conocerán con el 4T26). Recompras: el listado de la BMV no tiene
  avisos de recompra posteriores al 26-feb-2026; el monto se confirmará con el estado de flujos del 4T26.
- **Lo que el puente no incluye:** el flujo generado por la operación entre el 30-sep y el corte, el cobro de la venta
  de Colombia (no cerrada; sección 8) y la revaluación de la deuda en moneda extranjera (4.2). La amortización de
  CEMEX 23L (MXN 3,000 mn, 1-oct-2026) es un pago de deuda: por sí misma no cambia la deuda neta.
- Alternativas con datos del paquete [D]: 5,423 (definición de Cemex, 30-sep-2026); 6,046 (con bursatilización de
  mar-26, sin el dividendo); 5,468 (definición de Cemex más el dividendo).

### 4.2 Deuda al 30-sep-2026 (deuda + arrendamientos = 6,075, definición de Cemex)

| Dato | 30-sep-2026 | 30-sep-2025 | 30-jun-2026 |
|---|---|---|---|
| Deuda total con arrendamientos | 6,075 | 6,789 | 6,879 |
| Caja | 652 | 1,198 | 654 |
| Deuda neta reportada | 5,423 | 5,592 | 6,225 |
| Corto plazo / largo plazo | 7% / 93% | 11% / 89% | 6% / 94% |
| Razón de apalancamiento reportada: (deuda neta + notas subordinadas) / Op. EBITDA 12 meses | 1.80x | 2.52x | 2.08x |
| Moneda (después de derivados): USD / EUR / MXN / otras | 79% / 16% / 2% / 3% | 68% / 21% / 7% / 3% | |
| Tasa fija / variable | 87% / 13% | 67% / 33% | |

- Razones del contrato de crédito al 30-sep-2026: apalancamiento 1.50x (límite 3.75x); cobertura de intereses 10.62x
  (mínimo 2.75x). Al 31-dic-2025: 1.63x y 8.37x.
- **Perfil de vencimientos al 30-sep-2026, con arrendamientos** (presentación 3T26): 2026: 260; 2027: 237; 2028: 183;
  2029: 901; 2030: 1,282; 2031: 1,728; 2036: 1,483. Vida promedio 5.2 años. Por instrumento: renta fija 82%,
  arrendamientos 16%, otra deuda bancaria 2%.
- Anexo de créditos del XBRL 3T26 (sin arrendamientos, 5,116): año en curso 183.0; hasta 1 año 36.0; hasta 2 años 5.4;
  hasta 3 años 23.5; hasta 4 años 777.9; 5 años o más 4,090.6.
- **Deuda por moneda en montos, antes de derivados** (sin arrendamientos): 31-mar-2026: USD 3,620 (tasa efectiva 4.7%);
  EUR 518 (3.3%); MXN 949 (9.6%); otras 68 (5.2%); total 5,155. 31-dic-2025: USD 3,623; EUR 996; MXN 974; otras 51;
  total 5,644 (tasa variable 1,384; fija 4,260). Al 30-sep-2026 la empresa solo publica porcentajes después de
  derivados (tabla de arriba); los montos por moneda antes de derivados a esa fecha son `[DATO PENDIENTE]` (el anexo
  de créditos del XBRL 3T26 no los desglosa). Después de marzo: pagos y emisiones listados en 4.3.
- **Montos implícitos por moneda al 30-sep-2026, después de derivados** [D]: porcentajes de la tabla aplicados a la
  deuda total con arrendamientos de la misma tabla del reporte (6,075): USD ~4,799; EUR ~972; MXN ~122; otras ~182.
  Los porcentajes se publican redondeados al entero (cada punto son 61) y el reporte no dice de forma expresa sobre
  qué saldo se calculan; no incluyen la bursatilización (623 a mar-26; moneda `[DATO PENDIENTE]`).
- **Tipo de cambio.** El balance está convertido al 30-sep-2026 (FIX 18.0692; EURUSD 1.1359). Al corte: FIX 20.0927
  (dólar +11.2% contra el peso) y EURUSD 1.0713 (euro −5.7% contra el dólar) [D]. `market.net_debt` **no** está
  ajustado por ese movimiento (convención 2 de la ronda): revaluar la deuda al corte es juicio de cada casa.
- Derivados al 30-sep-2026 (nominal / valor razonable): cobertura cambiaria de inversión neta 1,045 / −37; tasas e
  intercambio de divisas 1,723 / −11; combustibles 203 / +84; total 2,971 / +36.
- Línea revolvente comprometida: USD 3,000 mn (contrato del 28-may-2026, 5 años, SOFR + 85 a 137.5 pb, ligada a
  sostenibilidad). Saldo dispuesto al 30-sep-2026: `[DATO PENDIENTE]` (a dic-25 había 2,352 disponibles de la línea anterior).

### 4.3 Emisiones vigentes y movimientos de 2026

- Notas senior en USD: 5.450% nov-2029 (750); 5.200% sep-2030 (715); 3.875% jul-2031 (1,104); **5.750% 2036 (1,500,
  colocadas el 2/5-jun-2026)**. Certificados bursátiles: CEMEX 23-2L, tasa fija 11.48%, vence 26-sep-2030 (475 a
  dic-25); **CEMEX 26, MXN 5,500 mn (~USD 320 mn), colocados el 19-feb-2026**. [P] estados 2025; eventos relevantes BMV.
- Pagados en 2026: notas en euros 3.125% (EUR 400 mn, vencieron en mar-2026); créditos a plazo por USD 1,000 mn y EUR
  450 mn (junio); CEMEX 23L (MXN 3,000 mn, TIIE + 0.45%, amortizado el 1-oct-2026, un día después del
  balance del 30-sep). [P] eventos relevantes BMV del 11-jun y 6-oct-2026.
- Vencimientos de largo plazo a dic-25 (sin arrendamientos, antes de las operaciones de 2026): 2027: 628; 2028: 628;
  2029: 881; 2030: 1,192; 2031 en adelante: 1,128.

### 4.4 Notas subordinadas sin vencimiento fijo

| Emisión | Nominal | Cupón | Estado |
|---|---|---|---|
| Junio 2021 | 1,000 | 5.125% | Redimidas el 26-jun-2026 a 100% |
| Marzo 2023 | 1,000 | 9.125% | Redimidas el 10-abr-2025 a 101% (pago total 1,028) |
| Junio 2025 | 1,000 | 7.200% | **Vigentes.** Neto recibido 989; 974 en libros al 30-sep-2026 |

- Términos (nota 22.2 de los estados 2025): sin fecha de vencimiento; subordinadas a toda obligación senior; no son
  pagaderas a opción de los tenedores; la emisora puede diferir intereses; opción de recompra de la emisora en el
  quinto aniversario de la emisión. Cemex las clasifica como capital (IAS 32) y las **suma** a la deuda neta para su
  razón de apalancamiento reportada (no para la del contrato de crédito).
- Cupones pagados: 2021: 24; 2022: 51; 2023: 120; 2024: 143; 2025: 99; 9M26: 113 (1T 62, 2T 15, 3T 36). Cupón anual
  contractual de la emisión vigente [D]: 7.200% x 1,000 = 72.
- Tasa de reajuste del cupón después del quinto año y tratamiento fiscal de los cupones: `[DATO PENDIENTE]`.

## 5. Arrendamientos (IFRS 16)

| USD mn | 2021 | 2022 | 2023 | 2024 | 2025 | 9M26 |
|---|---|---|---|---|---|---|
| Pasivo por arrendamiento al cierre | 1,176 | 1,176 | 1,258 | 1,171 | 1,135 | 959 |
| Pagos totales de arrendamiento (efectivo) | 381 | 342 | 331 | 371 | 357 | 200 (flujo de financiamiento) |
| Intereses de arrendamientos (en gastos financieros) | n.d. | n.d. | 70 | 74 | 72 | n.d. |
| Altas de derechos de uso (dentro de `capex` de la base) | 227 | 296 | 341 | 290 | 192 | n.d. |

- Vencimientos del pasivo a dic-25: corto plazo 267; 2027: 195; 2028: 153; 2029: 118; 2030: 86; 2031 en adelante: 316.
- El EBITDA de la base **no** resta la renta. Quien quiera una base pre-IFRS 16 tiene aquí los pagos y el pasivo.
- "Inversiones de capital" que publica Cemex (mantenimiento + crecimiento; medida distinta a `capex` de la base):
  1,417 (2023), 1,380 (2024), 1,243 (2025). `capex` de la base como % de ingresos [D]: 8.3% / 8.2% / 8.5% / 9.8% / 8.7%.
- Fuente [P]: estados dictaminados 2021-2025; XBRL 3T26.

## 6. Regiones

### 6.1 Nueve meses y tercer trimestre de 2026

| USD mn | Ventas 9M26 | Ventas 9M25 | Var. (comp.) | Op. EBITDA 9M26 | Op. EBITDA 9M25 | Var. (comp.) | Margen 9M26 / 9M25 |
|---|---|---|---|---|---|---|---|
| México | 3,866.2 | 3,158.1 | +22% (+10%) | 1,425.0 | 1,024.5 | +39% (+24%) | 36.9% / 32.4% |
| Estados Unidos | 3,883.5 | 3,806.2 | +2% (+2%) | 697.4 | 737.6 | -5% (-5%) | 18.0% / 19.4% |
| Europa | 2,950.1 | 2,849.3 | +4% (+1%) | 503.3 | 430.5 | +17% (+15%) | 17.1% / 15.1% |
| Medio Oriente y África | 1,165.2 | 940.4 | +24% (+13%) | 198.3 | 162.6 | +22% (+14%) | 17.0% / 17.3% |
| Centro, Sudamérica y el Caribe | 935.3 | 863.6 | +8% (-1%) | 194.7 | 169.8 | +15% (+6%) | 20.8% / 19.7% |
| Otros y eliminaciones | 402.6 | 334.6 | | -216.6 | -225.9 | | |
| **Consolidado** | **13,202.9** | **11,952.2** | **+10% (+5%)** | **2,802.2** | **2,299.0** | **+22% (+16%)** | **21.2% / 19.2%** |

| USD mn | Ventas 3T26 | Ventas 3T25 | Var. (comp.) | Op. EBITDA 3T26 | Op. EBITDA 3T25 | Var. (comp.) | Margen 3T26 / 3T25 |
|---|---|---|---|---|---|---|---|
| México | 1,299.3 | 1,117.2 | +16% (+9%) | 480.4 | 369.4 | +30% (+22%) | 37.0% / 33.1% |
| Estados Unidos | 1,372.8 | 1,309.9 | +5% (+5%) | 259.3 | 269.3 | -4% (-4%) | 18.9% / 20.6% |
| Europa | 1,022.2 | 1,026.4 | 0% (+1%) | 189.1 | 183.9 | +3% (+4%) | 18.5% / 17.9% |
| Medio Oriente y África | 412.5 | 352.3 | +17% (+11%) | 68.2 | 63.2 | +8% (+3%) | 16.5% / 17.9% |
| Centro, Sudamérica y el Caribe | 333.2 | 297.5 | +12% (0%) | 62.0 | 65.0 | -5% (-14%) | 18.6% / 21.9% |
| Otros y eliminaciones | 150.4 | 142.1 | | -68.8 | -68.5 | | |
| **Consolidado** | **4,590.4** | **4,245.4** | **+8% (+5%)** | **990.2** | **882.3** | **+12% (+9%)** | **21.6% / 20.8%** |

- "Comparable" (comp.) es la variación de Cemex ajustada por tipo de cambio y por inversiones y desinversiones.
- Peso de cada región en las ventas 9M26 [D]: México 29.3%; EUA 29.4%; Europa 22.3%; MEA 8.8%; SCAC 7.1%; otros 3.0%.
  En el Op. EBITDA antes de "otros y eliminaciones" (3,018.8) [D]: México 47.2%; EUA 23.1%; Europa 16.7%; MEA 6.6%; SCAC 6.5%.
- Mezcla del Op. EBITDA de EUA 9M26 (presentación 3T26): agregados 41%; cemento 39%; concreto y soluciones urbanas 20%.
- Fuente [P]: reporte 3T26, "Resumen operativo por país".

### 6.2 Años completos (nota de segmentos de los estados dictaminados 2025)

| USD mn (ventas con intragrupo / Op. EBITDA) | 2023 | 2024 | 2025 |
|---|---|---|---|
| México | 5,060 / 1,488 | 4,881 / 1,475 | 4,364 / 1,404 |
| Estados Unidos | 5,338 / 1,040 | 5,194 / 1,031 | 5,008 / 979 |
| Europa | 3,718 / 529 | 3,681 / 510 | 3,819 / 569 |
| Medio Oriente y África | 1,093 / 134 | 1,010 / 127 | 1,299 / 219 |
| Sur, Centroamérica y el Caribe | 1,072 / 199 | 1,100 / 214 | 1,144 / 223 |
| Otras actividades (ingresos externos / Op. EBITDA) | 451 / -271 | 468 / -300 | 641 / -314 |

Ingresos 2025 por línea de producto (antes de eliminaciones), nota de segmentos:

| USD mn | Cemento | Concreto | Agregados | Soluciones urbanas | Otros | Eliminaciones | Ingresos externos |
|---|---|---|---|---|---|---|---|
| México | 2,965 | 1,287 | 344 | 774 | 15 | -1,103 | 4,282 |
| Estados Unidos | 1,825 | 2,751 | 1,374 | 601 | 1 | -1,551 | 5,001 |
| Europa | 1,640 | 1,602 | 1,000 | 339 | 88 | -872 | 3,797 |
| Medio Oriente y África | 311 | 888 | 227 | 140 | 12 | -279 | 1,299 |
| Sur, Centroamérica y el Caribe | 949 | 195 | 63 | 83 | 28 | -206 | 1,112 |

Detalle por país de 2024, tal como se reportó en los estados dictaminados 2024 (ventas con intragrupo / Op. EBITDA):
Reino Unido 953 / 186; Francia 756 / 34; Alemania 476 / 23; Polonia 543 / 100; España 455 / 60; Israel 724 / 79; resto
de EMEA 784 / 155; **Colombia 468 / 65**; Panamá 148 / 29; Caribe TCL 330 / 87; resto de SCAC 302 / 54. El detalle por
país de 2025 y 2026 no se publica en los documentos consultados. `[DATO PENDIENTE]`

## 7. Volúmenes y precios

### 7.1 Volúmenes consolidados

| | 2024 | 2025 | 9M25 | 9M26 | Var. | 3T25 | 3T26 | Var. |
|---|---|---|---|---|---|---|---|---|
| Cemento gris doméstico (miles de t) | 43,851 | 43,272 | 32,456 | 32,984 | +2% [D] | 11,145 | 11,492 | +3% [D] |
| Cemento consolidado total (miles de t) | n.d. | n.d. | 39,319 | 38,817 | -1% | 13,938 | 13,408 | -4% |
| Concreto (miles de m³) | 43,814 | 42,921 | 32,506 | 31,989 | -2% | 11,314 | 11,043 | -2% |
| Agregados (miles de t) | 135,463 | 132,497 | 98,650 | 97,319 | -1% | 35,084 | 34,179 | -3% |

Cemento consolidado total = doméstico y exportación de cemento gris, blanco, especial, mortero y clínker.

### 7.2 Variación de volumen y precio por región, 9M26 contra 9M25

| Región | Cemento: volumen / precio USD / precio moneda local | Concreto | Agregados |
|---|---|---|---|
| México | +7% / +17% / +6% | -3% / +15% / +3% | +2% / +16% / +4% |
| Estados Unidos | +1% / -3% / -3% | 0% / 0% / 0% | +5% / +1% / +1% |
| Europa | -5% / +3% / +1% | -6% / +5% / +2% | -7% / +7% / +4% |
| Medio Oriente y África | +2% / +8% / +10% | +5% / +24% / +10% | -3% / +24% / +8% |
| Centro, Sudamérica y el Caribe | +2% / +7% / 0% | -6% / +16% / -1% | -25% / +19% / +1% |

### 7.3 Tercer trimestre de 2026 contra tercer trimestre de 2025

| Región | Cemento: volumen / precio USD / precio moneda local | Concreto | Agregados |
|---|---|---|---|
| México | +7% / +12% / +5% | -2% / +11% / +4% | -2% / +11% / +4% |
| Estados Unidos | +4% / -4% / -4% | -1% / +1% / +1% | +4% / -1% / -1% |
| Europa | -5% / 0% / +1% | -7% / +1% / +2% | -8% / +4% / +5% |
| Medio Oriente y África | +12% / -5% / 0% | +1% / +21% / +12% | -7% / +19% / +8% |
| Centro, Sudamérica y el Caribe | +3% / +9% / 0% | -2% / +22% / -2% | -19% / +30% / +4% |

### 7.4 Tercer trimestre de 2026 contra segundo trimestre de 2026 (secuencial)

| Región | Cemento: volumen / precio moneda local | Concreto | Agregados |
|---|---|---|---|
| México | 0% / -1% | +2% / +2% | +1% / -3% |
| Estados Unidos | +3% / -3% | +3% / +1% | +9% / -2% |
| Europa | -3% / -1% | -2% / 0% | -1% / -2% |
| Medio Oriente y África | +8% / -3% | +4% / 0% | +2% / 0% |
| Centro, Sudamérica y el Caribe | +5% / -2% | +10% / -2% | +14% / +1% |

- Precios FOB; el precio en moneda local de Europa, MEA y SCAC es promedio ponderado por volumen a tipo de cambio constante.
- Comentarios de la empresa en el reporte 3T26 (citados como hechos reportados, no como opinión del paquete): en
  México el precio secuencial del cemento fue "estable ajustado por efecto mezcla"; en EUA hubo "una interrupción no
  programada", mayor inflación de materias primas y "menores precios de cemento", con "cierta erosión en los precios de
  cemento en algunos mercados" frente al 4T25 y precios de concreto y agregados arriba un dígito medio; en Europa los
  precios subieron un dígito bajo a medio desde el 4T25 en los mercados afectados por el CBAM; en SCAC, mayores
  compras de cemento en Jamaica por mantenimiento y mayores costos de energía.
- Precio promedio de venta del cemento de Cemex en 2025: USD 141.2 por tonelada, sin flete. [P] Reporte Anual 2025.
- Costo de ventas por naturaleza (2023 / 2024 / 2025): materia prima y materiales para reventa 5,207 / 4,964 / 5,179;
  nómina 1,701 / 1,787 / 1,751; electricidad, combustibles y otros servicios 1,558 / 1,429 / 1,272; depreciación y
  amortización 969 / 1,008 / 1,047; mantenimiento 908 / 947 / 943; transporte 454 / 525 / 568; otros 71 / −5 / 61;
  total 10,868 / 10,655 / 10,821. [P] estados dictaminados 2025, nota de costo de ventas.
- Fuente [P]: reporte 3T26 (resúmenes de volúmenes y de precios); XBRL 4T25D para los volúmenes anuales.

## 8. Desinversiones y adquisiciones

- **Colombia (firmada, no cerrada al corte).** Anuncio del 12-mar-2026: desinversión total de ~USD 555 mn (~10 veces el
  flujo de operación 2025 de los activos, según la empresa). Acuerdo con Holcim por USD 485 mn: planta de cemento
  Caracolito, molienda Santa Rosa, concreto, agregados, mortero y aditivos; cierre esperado al final de 2026, sujeto a
  autorizaciones. Otros activos por ~USD 70 mn, en negociación. Cemex conserva Maceo y Cúcuta (1.6 mn t) y Clemencia.
  Reporte 3T26 (26-oct-2026): "Se espera que esta transacción se cierre antes de finalizar el año". Al corte no hay
  evento relevante en la BMV que anuncie el cierre (consulta del 21-dic-2026; el último evento es el aviso de
  dividendo del 15-dic-2026). Ventas y Op. EBITDA de Colombia en 2024 (país completo): 468 / 65. Ventas y EBITDA de
  los activos vendidos: `[DATO PENDIENTE]` (solo el múltiplo citado).
- **Cómo está la venta de Colombia en la base:** `market.net_debt` no resta el efectivo por recibir (USD 485 mn) y
  el EBITDA de esos activos sigue dentro de las cifras de 2026 (`historical` termina en 2025, con Colombia adentro).
  `market.investments_associates` va en `null` (juicio de cada casa): el saldo reportado de asociadas es 799.7 al
  30-sep-2026.
- **Qué hace el motor con cada campo:** `market.investments_associates` se suma al valor del capital en el DCF y en
  el múltiplo, y es el único campo de `market` que suma valor fuera del flujo proyectado. `assumptions.acquisitions`
  (signo negativo = desinversión) lleva el monto a la caja y al balance proyectados: llega al método de múltiplo por
  la deuda neta proyectada, no al DCF. Los supuestos de ingresos y margen son consolidados: el motor no tiene
  renglón por país.
- Activos mantenidos para la venta al 30-sep-2026 (Colombia y Francia): activos 715, pasivos 246, neto 469 (dentro de
  754.0 y 249.5 del balance). Estos activos siguen en operaciones continuas: su EBITDA está en las cifras de 2026.
- **Francia.** 1-oct-2026: negociaciones exclusivas con Vicat para vender concreto y agregados en el sureste de Francia.
  Monto: `[DATO PENDIENTE]`.
- **EUA.** Compra de Omega Products International (estuco y morteros; EBITDA ~USD 23 mn al año; múltiplo menor a 7
  veces después de sinergias, según la empresa), anunciada el 26-feb-2026, consolidada en 2026. Venta de activos de
  concreto en Atlanta en el 3T26. Montos: `[DATO PENDIENTE]`. Flujo neto de adquisiciones y ventas 9M26: salida de 281.
- **2025 y antes.** Las ventas de R. Dominicana y Panamá (reexpresión de los estados 2025) y de Filipinas y Guatemala
  (reexpresión de los estados 2024) se reclasificaron a operaciones discontinuadas; por eso difieren las secciones
  2.1 y 2.2.
- **Regulatorio.** 20-jul-2026: pliego de cargos de la Comisión Europea (aditivos; Francia y Alemania). La empresa
  dice que no puede estimar el resultado.
- Fuente [P]: eventos relevantes BMV 2026; reporte 3T26.

## 9. Dividendos y recompras

| Ejercicio | Dividendo decretado | Pagos |
|---|---|---|
| 2023 | Ninguno | |
| 2024 | USD 120 mn | |
| 2025 | USD 130 mn | 4 x USD 32.5 mn (USD 0.002250 por CPO); la última, el 12-mar-2026 |
| 2026 | USD 180 mn (asamblea del 26-mar-2026) | 4 x USD 45.0 mn (USD 0.003117 por CPO): 18-jun-2026 (MXN 0.053619), 17-sep-2026 (MXN 0.053385), 16-dic-2026 (MXN 0.061944) y **3-mar-2027 (pendiente)** |

- Dividendos pagados (flujo de efectivo): 90 (2024); 127 (2025); 120.3 (9M26).
- Dividendo por CPO pagado en 2026 [D]: 0.002250 + 3 x 0.003117 = USD 0.011601. Decretado en 2026 [D]: 180 / 14,429.5 =
  USD 0.012474 por CPO.
- Recompras: 2022: 111 (se cancelaron 662 mn de acciones); 2023-2025: ninguna; 1T26: 78,803,711 CPO, ~USD 100 mn
  (inicio el 10-feb-2026; primera operación a MXN 22.2839); sin recompras del 26-mar al 30-sep-2026. Después del
  30-sep-2026: el listado de la BMV no tiene avisos de recompra (los de 2026 van del 11 al 26-feb-2026; consulta del
  21-dic-2026). El monto recomprado en el 4T26 se confirmará con el estado de flujos de ese trimestre.
- Del dividendo 2026 (USD 180 mn), al 30-sep-2026 se habían pagado dos exhibiciones (USD 90 mn decretados); la tercera
  (USD 45.0 mn) se pagó el 16-dic-2026, entre el balance y el corte, y está sumada a `market.net_debt` (puente en
  4.1); la cuarta (USD 45.0 mn) está pendiente.
- Autorización: la asamblea del 26-mar-2026 fijó un máximo de USD 500 mn para recompras hasta la asamblea de 2027.
- Fuente [P]: eventos relevantes BMV (avisos de dividendo de marzo, junio, septiembre y diciembre de 2026; recompra,
  11-feb-2026; asamblea, 26-mar-2026); avisos de recompra y de derechos de la BMV; reporte 3T26; estados 2025.

## 10. Guía y objetivos de la administración (hechos citados, con fecha)

Lo que sigue es la guía publicada por la administración de Cemex, citada como hecho. No es un estimado del organizador
ni tiene por qué ser el de tu casa. Todas las cifras de esta sección se cotejaron contra los documentos de la BMV
(eventos relevantes 1597618, 1576211, 1537164 y 1536914) el 21-dic-2026.

**Guía 2026 vigente, publicada el 26-oct-2026 con el reporte del 3T26** ("Estimados 2026"; "refleja las expectativas
de Cemex al 26 de octubre de 2026"):

| Concepto | Guía 2026 |
|---|---|
| Op. EBITDA | Crecimiento de 16% a 17% (comparable, operaciones continuas; supone MXN 18.25-18.50 por dólar en el 4T26) |
| Costo de energía por tonelada de cemento | Crecimiento de un dígito bajo |
| Inversiones de capital | Mantenimiento ~USD 900 mn; crecimiento ~USD 300 mn; más ~USD 210 mn de intangibles |
| Inversión en capital de trabajo | USD 50-100 mn |
| Impuestos pagados | ~USD 400 mn |
| Interés neto pagado (incluye cupones de subordinadas y derivados) | Reducción de USD 40 mn |

Guía de volúmenes 2026 contra 2025 (cemento / concreto / agregados), misma presentación: consolidado, alza de un
dígito bajo / baja de un dígito bajo / baja de un dígito bajo; México, alza de un dígito bajo a medio / estable a baja
de un dígito bajo / estable a baja de un dígito bajo; EUA, estable / baja de un dígito bajo / alza de un dígito bajo;
EMEA, baja de un dígito bajo / baja de un dígito bajo / baja de un dígito medio; Europa, baja de un dígito medio en
los tres; MEA, alza de un dígito bajo / alza de un dígito medio / estable; SCAC, alza de un dígito bajo / baja de un
dígito medio / no aplica.

- El rango de 16% a 17% para el Op. EBITDA se publicó por primera vez el 23-jul-2026 con el reporte del 2T26 (antes:
  "crecimiento de un dígito alto") y se repite en la presentación del 3T26. [P] eventos relevantes BMV.

- FIX promedio observado: octubre 18.4340, noviembre 18.9643, 1 al 18 de diciembre 19.8360. [P] Banxico
  (`../supuestos_macro.yaml` y `../mercado_al_corte.md`).
- **Objetivos de mediano plazo (Cemex Day, 26-feb-2026), plan 2025-2027:** ventas ~+5% y flujo de operación ~+10%
  anual compuesto en 2026-2027; conversión de flujo libre a EBITDA de 47% en 2027 (objetivo 50%); ROIC +170 pb frente a
  2025; distribuir a los accionistas 40%-50% del flujo libre disponible hacia 2030; intención de recomprar hasta USD 500
  mn en tres años.
- No hay guía de 2027 publicada al corte.
- Fuente [P]: presentación de resultados 3T26 (evento relevante BMV 1597618, 26-oct-2026); reporte 2T26 (1576211,
  23-jul-2026); comunicado y presentación del Cemex Day (1537164 y 1536914, 26-feb-2026).

## 11. Múltiplos observados (referencia; lee la base de cada uno)

### 11.1 Cemex al cierre de cada año: VE / Op. EBITDA del año que termina (últimos 12 meses; NO es NTM)

| USD mn | dic-21 | dic-22 | dic-23 | dic-24 | dic-25 | Corte 18-dic-2026 |
|---|---|---|---|---|---|---|
| Precio del CPO (MXN) | 13.99 | 7.92 | 13.21 | 11.71 | 20.68 | 18.00 |
| FIX | 20.4672 | 19.4715 | 16.9190 | 20.7862 | 18.0012 | 20.0927 |
| CPO al cierre (mn) | 14,729.0 | 14,508.3 | 14,508.3 | 14,508.3 | 14,508.3 | 14,429.5 |
| Capitalización [D] | 10,068 | 5,901 | 11,328 | 8,173 | 16,667 | 12,927 |
| Deuda neta reportada (con arrendamientos) | 7,942 | 7,652 | 6,862 | 5,836 | 4,957 | 5,423 (sep-26) |
| No controladora (libros) | 444 | 408 | 352 | 301 | 308 | 306 |
| **VE A** = capitalización + deuda neta reportada + no controladora [D] | 18,454 | 13,961 | 18,542 | 14,310 | 21,932 | 18,656 |
| Bursatilización | 602 | 678 | 678 | 658 | 681 | 623 (mar-26) |
| Notas subordinadas (libros) | 994 | 994 | 1,986 | 1,986 | 1,983 | 974 (sep-26) |
| Asociadas (libros) | 535 | 640 | 729 | 753 | 792 | 800 |
| **VE B** = VE A + bursatilización + notas subordinadas − asociadas [D] | 19,515 | 14,993 | 20,477 | 16,201 | 23,804 | 19,453 |
| Op. EBITDA del año, como se reportó entonces (sección 2.2) | 2,861 | 2,681 | 3,347 | 3,079 | 3,080 | 3,583 (12 meses a sep-26) |
| **VE A / EBITDA** [D] | 6.4x | 5.2x | 5.5x | 4.6x | 7.1x | 5.2x |
| **VE B / EBITDA** [D] | 6.8x | 5.6x | 6.1x | 5.3x | 7.7x | 5.4x |
| VE B / Op. EBITDA del año **siguiente**, ya realizado (ex-post) [D] | 7.3x | 4.5x | 6.7x | 5.3x | n.d. | n.d. |
| Precio / utilidad controladora reportada del año [D] | 13.4x | 6.9x | 62.2x | 8.7x | 17.4x | 20.6x (12 meses) |

- **Base:** todos son sobre EBITDA de los **últimos doce meses** (año que termina), no sobre el EBITDA esperado de
  los siguientes doce meses. La fila ex-post usa el EBITDA que después se reportó para el año siguiente (no es el
  consenso que existía en la fecha). No hay en el paquete una serie histórica de múltiplos sobre consenso NTM.
  `[DATO PENDIENTE]`
- Los cierres de 2021-2025 usan balances y tipos de cambio de la misma fecha. La columna del corte mezcla el precio y el
  FIX del 18-dic-2026 con el balance del 30-sep-2026, **sin** sumar la exhibición del dividendo pagada el 16-dic-2026.
  Sumándola (45, como en `market.net_debt`) [D]: VE A 18,701 y VE B 19,498; los múltiplos quedan en 5.2x y 5.4x.
- Con el EBITDA reexpresado de la base (sección 2.1), VE B / EBITDA [D]: 6.9x / 6.2x / 6.6x / 5.3x / 7.7x.
- Las notas subordinadas van a valor en libros en toda la fila. El nominal vigente al corte es 1,000 (libros 974);
  con el nominal [D], VE B al corte = 19,479 (19,524 con el dividendo) y el múltiplo sigue en 5.4x.
- La utilidad de 2023 incluye la baja de impuestos diferidos y la de los 12 meses a sep-26 incluye la pérdida del
  4T25 (secciones 2.1 y 3).

### 11.2 Pares al corte (precios del 18-dic-2026)

| Emisora | VE / EBITDA últimos 12 meses | Base y componentes |
|---|---|---|
| GCC (GCC.MX) | 4.8x | [D] sobre [P] XBRL 3T26 BMV. Precio MXN 165.02; 325.776 mn de acciones; capitalización USD 2,676 mn; deuda con arrendamientos 691.9; caja 887.7; no controladora 0.7; asociadas 39.0 (restadas); VE 2,441.5; EBITDA 12 meses a sep-26 507.0 (utilidad de operación 379.5 + D&A 127.5). No incluye USD 71.5 mn cobrados el 19-oct-2026 (laudo SOBOCE) |
| Cementos Moctezuma (CMOCTEZ.MX) | 5.9x (6.1x) | [D] sobre [P] XBRL 3T26 BMV, MXN mn. Precio 84.00 (ex-dividendo de MXN 3.00 pagado el 8-dic-2026); 846.143 mn de acciones; caja 10,089.4; arrendamientos 311.6; sin deuda financiera; VE 61,298; EBITDA 12 meses 10,429.7 (9,582.3 + 847.4). Entre paréntesis, restando de la caja el dividendo pagado después del balance (2,534.6) |
| Holcim (HOLN.SW) | 10.7x | [S] Yahoo. CHF: precio 70.56; 553.1 mn de acciones; deuda 8,724 y caja 5,443 (dic-25); no controladora 708; EBITDA "normalizado" 12 meses a jun-26 4,002 (después de la escisión de Amrize) |
| Heidelberg Materials (HEI.DE) | 7.7x | [S] Yahoo. EUR: precio 163.40; 176.4 mn de acciones; deuda 8,111.9; caja 2,536.5; no controladora 1,136.3; EBITDA 2025 4,588.3 (todo a dic-25) |
| CRH (CRH, NYSE) | 9.2x | [S] Yahoo. USD: precio 85.83; 665.9 mn de acciones; deuda 21,581; caja 5,108; no controladora 1,428; EBITDA 12 meses a sep-26 8,182 |
| Buzzi (BZU.MI) | 4.7x | [S] Yahoo. EUR: precio 43.24; 177.0 mn de acciones; deuda 501.6; caja e inversiones temporales 1,380.2; no controladora 47.9; EBITDA 12 meses a jun-26 1,442.8 |
| Eagle Materials (EXP) | 9.5x | [S] Yahoo. USD: precio 168.79; 30.5 mn de acciones; deuda 1,794.2; caja 241.2; EBITDA 12 meses a sep-26 707.8 |
| Vulcan Materials (VMC) | 17.7x | [S] Yahoo. USD: precio 276.44; 128.2 mn de acciones; deuda 5,262.7; caja 106.6; EBITDA 12 meses a sep-26 2,299 |
| Martin Marietta (MLM) | 23.3x | [S] Yahoo. USD: precio 545.24; 71.1 mn de acciones; deuda 13,250; caja 140; EBITDA 12 meses a sep-26 2,232. La deuda de Yahoo no se verificó contra el reporte de la empresa |
| Damodaran, Building Materials, ene-2026 | 12.4x global / 14.3x emergentes | [P] vebitdaGlobal / vebitdaemerg (promedio sectorial; capturado el 30-nov-2026) |

- **Base:** todos sobre EBITDA de los últimos doce meses, VE con deuda total (incluye arrendamientos) − caja + no
  controladora; sin restar asociadas salvo GCC. GCC y Moctezuma están calculados con documentos primarios.
- **Clave:** en todas las filas el precio es el cierre del 18-dic-2026 de Yahoo Finance chart API [P]. El [S] de los
  pares internacionales se refiere a sus cifras financieras (acciones, deuda, caja, EBITDA), que vienen del agregador.
- **Advertencia sobre los pares internacionales:** vienen de un agregador y **no están homologados** a la definición
  de Cemex. El "EBITDA normalizado" de Yahoo difiere del reportado por las empresas donde se pudo contrastar: para
  Cemex da 3,792 (contra 3,583 de la empresa) y caja de 945 (contra 652); para GCC, 429 (contra 507 calculado del
  XBRL). Úsalos como orden de magnitud. Múltiplos homologados con reportes de cada empresa: `[DATO PENDIENTE]`.

### 11.3 Referencias de Damodaran (capturadas el 30-nov-2026; no reconsultadas al corte)

- Beta desapalancada y corregida por caja del sector Building Materials (ene-2026): 0.903 global; 0.891 emergentes.
  [P] betaGlobal / betaemerg.
- Prima de riesgo país (jul-2026, ctrypremJuly26): México 2.72%; EUA 0.22%; Reino Unido 0.74%; Francia 0.74%;
  Alemania 0.00%; Polonia 1.05%; España 1.48%; Rep. Checa 0.74%; Croacia 1.48%; Israel 1.98%; Egipto 9.28%; EAU 0.61%;
  Colombia 2.72%; Trinidad y Tobago 3.72%; Jamaica 4.45%; Nicaragua 6.81%; Perú 1.98%; Bahamas 4.45%.
- Razón deuda a capitalización al corte, para quien la necesite [D]: deuda de la base con arrendamientos y
  bursatilización 6,698 (5,116 + 959 + 623) contra capitalización 12,927; notas subordinadas aparte (1,000 nominal;
  974 en libros).

## 12. Datos de la base que llevan una decisión de convención (transparencia)

Estos campos de `modelo_base.yaml` son aritmética sobre datos reportados, pero alguien eligió la definición. Se
dejan fijos para que las casas sean comparables; aquí está con qué se armaron, por si tu casa quiere medir el efecto.
(`market.hybrid_capital`, `market.investments_associates` y `market.dividends_ntm_per_share` no están en la tabla:
van en `null` porque son juicio de cada casa.)

| Campo | Convención elegida | Alternativa con datos del paquete |
|---|---|---|
| `market.net_debt` = 6,091 | Deuda neta reportada al 30-sep-2026 (5,423) + bursatilización (623, saldo de mar-26) + dividendo pagado el 16-dic-2026 (45) | 5,423 (definición de Cemex); 6,046 (sin el dividendo); puente en 4.1 |
| `historical.total_debt` | Incluye arrendamientos y bursatilización | Sin bursatilización: 8,555 / 8,147 / 7,486 / 6,700 / 6,779 [D] |
| `historical.net_income` | Después de cupones de subordinadas | Utilidad controladora reportada: 753 / 858 / 182 / 939 / 960 |
| `historical.other_income` | Partida de cuadre; incluye operaciones discontinuadas y cupones | Desglose en la sección 2.1 |
| `historical.capex` | Incluye altas de arrendamientos (no son efectivo) | Solo PP&E + intangibles: 968 / 906 / 1,059 / 1,283 / 1,212 [D] |
| `historical.net_ppe` | Incluye crédito mercantil (7,170 a dic-25) e intangibles | |
| `historical.equity` | Incluye las notas subordinadas | Sin ellas: 8,833 / 9,507 / 9,778 / 10,190 / 11,347 [D] |
| `historical.shares` | Promedio ponderado básico del año | Al cierre: sección 4.1 |
| `market.shares_outstanding` = 14,429.5 | CPO-equivalentes en circulación al cierre más reciente reportado (30-sep-2026), básico; no es un promedio | Promedio básico 9M26: 14,429; promedio diluido 9M26: 14,599 |
| Años 2021-2022 | Perímetro anterior a las ventas de R. Dominicana y Panamá | Sin reexpresión comparable: `[DATO PENDIENTE]` |

**De dónde parte el motor.** El motor proyecta caja, deuda, capital contable y acciones desde el cierre de 2025;
`market.net_debt` y `market.shares_outstanding` solo entran al puente del DCF. El método de múltiplo usa la deuda neta
y las acciones proyectadas a la fecha objetivo, así que lo ya ocurrido en 2026 solo cuenta en ese método si la casa lo
captura en sus supuestos de 2026E; el motor no avisa si faltan (`debt_change`, `buybacks`, `share_change`,
`acquisitions` y `hybrid_coupons` en `null` valen 0). Hechos de 2026 ya reportados, con su sección:

| Hecho de 2026 | USD mn | Fuente en este archivo |
|---|---|---|
| Redención de las notas subordinadas 5.125% (26-jun-2026); salió de la caja y del capital contable, no de la deuda de la base | 1,000 | 3 y 4.4 |
| Recompra de acciones, 1T26 (78.8 mn de CPO) | 99.8 | 3 y 9 |
| Dividendos pagados en 9M26; más la tercera exhibición, el 16-dic-2026 | 120.3; 45 | 3 y 9 |
| Cupones de notas subordinadas pagados en 9M26 | 113 | 3 y 4.4 |
| Adquisiciones y ventas netas, 9M26 (salida) | 281 | 3 y 8 |
| Deuda financiera, dic-25 a sep-26 | 5,644 a 5,116 | 4.1 |
| Pasivos por arrendamiento, dic-25 a sep-26 | 1,135 a 959 | 4.1 |
| Bursatilización, dic-25 a mar-26 (sep-26: `[DATO PENDIENTE]`) | 681 a 623 | 4.1 |
| Caja, dic-25 a sep-26 | 1,822 a 652 | 4.1 |
| CPO-equivalentes al cierre, dic-25 a sep-26 | 14,508.3 a 14,429.5 mn | 4.1 |

Las acciones proyectadas parten de `historical.shares` de 2025 = 14,480 mn (promedio del año), no del saldo al cierre:
la diferencia contra 14,429.5 es −50.5 mn [D]. El método de múltiplo no usa `market.shares_outstanding`.

## 13. Lo que el paquete NO tiene

`[DATO PENDIENTE]`:

- Resultados del 4T26 y del año 2026 (aún no se reportan) y guía de 2027.
- Saldo de la bursatilización de cuentas por cobrar al 30-sep-2026 (último publicado: 623 al 31-mar-2026, que es el
  que usa `market.net_debt`).
- Deuda por moneda en montos al 30-sep-2026 (solo porcentajes después de derivados) y saldo dispuesto de la línea revolvente.
- Estado de la venta de Colombia al corte (firmada; sin aviso de cierre en la BMV en la consulta del 21-dic-2026);
  ventas y EBITDA de los activos vendidos; montos de Omega, Atlanta y de la posible venta en Francia.
- Ventas y EBITDA por país de 2025 y 2026 (solo regiones); precios en dólares por tonelada por región (solo
  variaciones porcentuales; el único nivel es el promedio consolidado de 2025).
- Altas de arrendamientos e intereses de arrendamientos de 9M26; cupones de subordinadas pagados en 9M25; desglose
  trimestral de cupones antes de 2026.
- Tasa de reajuste del cupón de las notas 7.200% después del quinto año y tratamiento fiscal de los cupones.
- Costo de energía por tonelada y mezcla de combustibles; coberturas de energía por año (solo el nominal de derivados de combustible).
- Monto de recompras del 4T26 en el estado de flujos (la BMV no tiene avisos de recompra posteriores al 26-feb-2026);
  importe en dólares que el flujo de efectivo registre por la exhibición del dividendo del 16-dic-2026; dividendos
  pagados a la participación no controladora después del 30-sep-2026.
- Caja y deuda neta a la fecha de corte: solo se conoce el balance del 30-sep-2026 y el dividendo pagado después.
- Múltiplos históricos sobre consenso NTM; múltiplos de pares internacionales homologados con reportes primarios.
- Transcripción de la llamada de resultados del 3T26.
- Reexpresión de 2021-2022 con el perímetro actual.
- Datos de industria (INEGI, PCA, USGS): no se incluyen; cada casa usa sus fuentes.

## 14. Fuentes

Todos los documentos de la empresa se consultaron en la BMV (el sitio de la empresa no fue accesible desde el entorno
de trabajo del organizador y los Form 20-F / 6-K de la SEC no se consultaron para este paquete; los estados
dictaminados y reportes de la BMV contienen las mismas cifras).

- [P] BMV, XBRL trimestral de Cemex: `https://www.bmv.com.mx/docs-pub/ifrsxbrl/ifrsxbrl_<id>_1.zip` con id
  `1597617_2026-03` (3T26), `1576207_2026-02` (2T26), `1550619_2026-01` (1T26), `1502214_2025-03` (3T25),
  `1544769_2025-04d` (4T25 dictaminado), `1452029_2024-04d`, `1358155_2023-04d`, `1266330_2022-04d`, `1175341_2021-04d`.
- [P] BMV, Reporte Anual 2025 de Cemex (anexo N; incluye los estados dictaminados 2025, 2024 y 2023, presentado el
  24-abr-2026): `https://www.bmv.com.mx/docs-pub/anexon/anexon_1551477_2025_1.zip`
- [P] BMV, eventos relevantes de Cemex: `https://www.bmv.com.mx/docs-pub/eventemi/eventemi_<id>_1.pdf` con id 1597618
  (reporte y presentación 3T26, 26-oct-2026), 1564282 (estados intermedios al 31-mar-2026, 1-jun-2026), y los avisos
  de 2026 citados en las secciones 4, 8, 9 y 10 (Cemex Day 26-feb; recompra 11-feb; certificados 19-feb; Colombia
  12-mar; asamblea 26-mar; revolvente 28-may; notas 2036 2/5-jun; redención de subordinadas 11-jun; Comisión Europea
  20-jul; Vicat 1-oct; CEMEX 23L 6-oct; dividendos: 1540315, 1568105, 1588655, 1609529 y 1612176; reporte 2T26:
  1576211; Cemex Day: 1537164 y 1536914). Listado (consulta del 21-dic-2026):
  `https://www.bmv.com.mx/es/emisoras/eventosrelevantes/CEMEX-5203-CGEN_CAPIT`
- [P] BMV, información corporativa de Cemex (avisos de recompra y avisos de derechos; consulta del 21-dic-2026):
  `https://www.bmv.com.mx/es/emisoras/informcioncorporativa/CEMEX-5203-CGEN_CAPIT`. Aviso de derechos de la tercera
  exhibición: `https://www.bmv.com.mx/docs-pub/derechos/derechos_1611906_1.pdf`. Último aviso de recompra (operación
  del 25-feb-2026): `https://www.bmv.com.mx/docs-pub/recompra/recompra_1537163_1.pdf`.
- [P] BMV, XBRL 3T26 de GCC (`ifrsxbrl_1598120_2026-03`) y de Cementos Moctezuma (`ifrsxbrl_1599898_2026-03`).
- [P] Yahoo Finance chart API, cierres diarios: `https://query1.finance.yahoo.com/v8/finance/chart/<símbolo>` (CEMEXCPO.MX,
  CX, GCC.MX, CMOCTEZ.MX, HOLN.SW, HEI.DE, CRH, BZU.MI, EXP, VMC, MLM).
- [S] Yahoo Finance, fundamentales de pares internacionales:
  `https://query1.finance.yahoo.com/ws/fundamentals-timeseries/v1/finance/timeseries/<símbolo>`
- [P] Banxico SIE API, FIX (SF43718), euro (SF46410), libra (SF46407), dólar canasta (SF46405):
  `https://www.banxico.org.mx/SieAPIRest/service/v1/series/SF43718,SF46410,SF46407,SF46405/datos/2025-12-15/2026-12-21`
- [P] Damodaran, `ctrypremJuly26.xlsx`, `betaGlobal`, `betaemerg`, `vebitdaGlobal`, `vebitdaemerg` (ene-2026):
  `https://pages.stern.nyu.edu/~adamodar/pc/datasets/` (capturado el 30-nov-2026).
