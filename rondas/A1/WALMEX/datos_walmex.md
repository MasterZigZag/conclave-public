# Walmart de México y Centroamérica (WALMEX *) - paquete de insumos común

**Fecha de corte: 2026-12-18.** Todas las casas de la ronda reciben exactamente este paquete. Aquí solo hay datos
reportados u observados, con su fuente; no hay proyecciones, valuaciones ni opiniones de nadie. Cifras en millones
de MXN salvo que se indique. Clave: **[P]** documento primario, y también los precios y tipos de cambio de Yahoo
Finance y Banxico, que se toman como dato observado (LEEME de la ronda, convención 9); **[S]** agregador de cifras
financieras o prensa (aquí, los eventos de dividendo de Yahoo); **[D]** cálculo aritmético sobre datos del paquete.
Fuentes al final (sección 11); todas se consultaron el 2026-12-21.

Abreviaturas: CAM = Centroamérica (Costa Rica, Guatemala, El Salvador, Honduras, Nicaragua); m.c. = moneda constante
(sin efecto de tipo de cambio); VMT = ventas a unidades iguales; UO = utilidad de operación; UN = utilidad neta.

## 1. Mercado (al corte)

| Dato | Valor | Fuente |
|---|---|---|
| Precio WALMEX *, cierre 2026-12-18 | MXN 49.23 | [P] Yahoo Finance chart API, WALMEX.MX |
| Cierres previos (9 al 17-dic) | 51.66 / 51.09 / 50.60 / 49.85 / 49.57 / 49.36 / 49.29 | [P] idem |
| Cierre del 30-sep-2026 (fecha del último balance) | MXN 46.11 | [P] idem |
| Rango de 52 semanas, cierres | 45.15 (21-sep-2026) - 59.10 (17-feb-2026) | [P] idem |
| Rango de 52 semanas, intradía | 44.80 - 59.81 | [P] idem |
| Fechas ex-derecho del dividendo 2026 (0.58 cada una) | 17-nov-2026 y 8-dic-2026 | [S] Yahoo (eventos); pagos el 18-nov y el 9-dic [P] |
| Acciones en circulación, 26-nov-2026 | 17,099.92 mn (17,099,920,906) | [P] aviso de recompra BMV |
| Valor de capitalización | 841,829 | [D] 49.23 x 17,099.92 |
| Accionista de control, 31-dic-2025 | Intersalt (subsidiaria indirecta de Walmart Inc.): 12,312 mn de acciones, 71.20% | [P] Reporte Anual 2025 |
| USDMXN FIX: 18-dic-2026 / 30-sep-2026 / 31-dic-2025 | 20.0927 / 18.0692 / 18.0012 | [P] Banxico SIE, SF43718 |

- **El precio al corte es ex-derecho** de las dos exhibiciones del dividendo ordinario 2026. Al corte no queda ningún
  dividendo decretado pendiente de pago.
- Tipos de cambio, tasas e índices al corte, comunes a la ronda: `rondas/A1/mercado_al_corte.md`. Las monedas de
  Centroamérica no están en ese archivo: van en la sección 5 de este.
- Beta al corte: archivo `beta_WALMEX_MX.json`, calculado el 2026-12-21 con precios de Yahoo. Trae regresiones
  observadas de rendimientos semanales contra el IPC a 2 años (104 semanas) y a 5 años (260 semanas), y una de
  referencia contra EEM en dólares a 2 años; cada una con `beta`, `beta_blume` (2/3 x beta + 1/3), error estándar y
  R². Contra el IPC: 0.742 a 2 años (Blume 0.827; error estándar 0.131; R² 0.24) y 0.802 a 5 años (Blume 0.867;
  0.078; 0.29). Qué beta usar, o si fijas tu Ke de otra forma, es decisión de tu casa.

## 2. Estado de resultados anual, como lo reporta WALMEX (post-IFRS 16)

| MXN mn | 2021 | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|---|
| Ventas netas | 730,352 | 813,060 | 880,122 | 951,643 | 1,004,494 |
| Otros ingresos (membresías, rentas, otros) | 5,692 | 6,109 | 6,401 | 6,865 | 7,104 |
| **Total ingresos** (`revenue`) | 736,044 | 819,169 | 886,523 | 958,507 | 1,011,598 |
| Costo de ventas | 564,204 | 627,771 | 675,965 | 727,034 | 766,400 |
| Utilidad bruta | 171,840 | 191,398 | 210,558 | 231,473 | 245,198 |
| Gastos generales | 110,181 | 124,693 | 136,747 | 156,085 | 168,044 |
| Otros ingresos (gastos), neto | 1,249 | 1,307 | -535 | 1,971 | 1,340 |
| Utilidad de operación | 62,908 | 68,012 | 73,276 | 77,359 | 78,494 |
| Depreciación y amortización (`d_and_a`) | 18,306 | 19,359 | 20,577 | 22,639 | 24,953 |
| **EBITDA reportado** (`ebitda`) | 81,214 | 87,370 | 93,853 | 99,998 | 103,447 |
| Margen EBITDA reportado | 11.0% | 10.7% | 10.6% | 10.4% | 10.2% |
| Ingresos financieros | 2,218 | 3,452 | 4,231 | 3,673 | 1,848 |
| Gastos financieros | 7,830 | 8,097 | 8,900 | 12,100 | 11,465 |
| Gastos financieros, neto (`net_interest_expense`) | 5,612 | 4,645 | 4,669 | 8,428 | 9,617 |
| de los cuales, intereses de arrendamientos | 6,479 | 7,050 | 7,837 | 8,593 | 9,115 |
| Utilidad antes de impuestos | 57,296 | 63,367 | 68,607 | 68,931 | 68,877 |
| Impuestos a la utilidad (`tax`) | 13,158 | 14,392 | 17,017 | 15,104 | 18,986 |
| Tasa efectiva [D] | 23.0% | 22.7% | 24.8% | 21.9% | 27.6% |
| **Utilidad neta** (`net_income`; no hay minoritario) | 44,138 | 48,974 | 51,590 | 53,827 | 49,891 |
| Utilidad por acción reportada (MXN) | 2.528 | 2.805 | 2.955 | 3.085 | 2.873 |
| Flujo de operación (después de impuestos pagados) | 64,882 | 64,469 | 85,122 | 72,636 | 82,438 |
| Impuestos a la utilidad pagados | 13,959 | 16,122 | 19,950 | 16,398 | 23,575 |
| Capex en efectivo (`capex`) | 20,466 | 21,304 | 28,792 | 34,764 | 38,982 |

- Identidades: utilidad de operación + D&A = EBITDA reportado (la suma de 2022 da 87,371 por redondeo). Gastos
  financieros, neto = utilidad de operación - utilidad antes de impuestos.
- Los gastos financieros incluyen intereses de arrendamientos, resultado cambiario y cambios en el valor razonable de
  los forwards de tipo de cambio. WALMEX no tiene deuda bancaria ni bursátil.
- Tasas de impuesto sobre la renta de ley: México 30%, Costa Rica 30%, Guatemala 25%, Honduras 30%, Nicaragua 30%,
  El Salvador 30%. [P] XBRL 3T26.
- Fuentes [P]: comunicados de resultados 4T21 (2021), 4T22 (2021-2022), 4T23 (2022-2023), 4T24 (2023-2024) y 4T25
  (2024-2025), estados financieros en miles de pesos.

Partidas no recurrentes que la empresa ha señalado (los históricos del modelo base usan siempre la cifra reportada):

- **2023:** impacto del huracán Otis por 1,490 y ajuste contable positivo por 1,029 (ambos en el 4T23). Sin ellos, según
  la empresa: ingresos 887,333, EBITDA 94,315 y utilidad neta 51,937. [P] comunicado 4T23.
- **2024:** revisión de vidas útiles y valores fiscales de activos fijos, con actualización del impuesto diferido y
  corriente; en el 4T24, efecto negativo de USD 15 mn en la utilidad neta por intereses asociados a impuestos y un
  ajuste fiscal en gastos, compensados en parte por un beneficio en la tasa efectiva. Multa de COFECE de MXN 93.3 mn
  (12-dic-2024), impugnada por amparo el 6-ene-2025. [P] comunicado 4T24.
- **2025:** en el 3T25, ajuste contable extraordinario de ejercicios anteriores en el margen bruto de México, efecto
  extraordinario favorable por una provisión laboral de ejercicios anteriores en gastos y un efecto no recurrente en la
  utilidad neta; en el 4T25, "beneficio de un efecto extraordinario" en gastos generales. La empresa no reveló los
  montos. [P] comunicados 3T25 y 4T25.
- **3T26:** tasa efectiva de impuestos mayor "principalmente como resultado de ajustes no recurrentes relacionados con
  la finalización de cálculos fiscales del año anterior"; la empresa no reveló el monto. [P] reporte trimestral 3T26 /
  XBRL 3T26.
- **1T25:** efecto calendario negativo de ~200 pb en los ingresos (base comparativa de 2024). [P] comunicado 1T25.

## 3. Arrendamientos (IFRS 16): la convención común del paquete

`historical` está **post-IFRS 16, como reporta la empresa**, y la deuda que le corresponde es el **pasivo por
arrendamiento**. No hay serie pre-IFRS 16 reportada; la última fila es un cálculo de referencia.

| MXN mn | 2021 | 2022 | 2023 | 2024 | 2025 | 9M25 | 9M26 |
|---|---|---|---|---|---|---|---|
| EBITDA reportado (post-IFRS 16) | 81,214 | 87,370 | 93,853 | 99,998 | 103,447 | 73,852 | 73,992 |
| Pagos de arrendamiento en efectivo | 9,244 | 10,039 | 11,153 | 12,355 | 13,285 | 9,907 | 10,486 |
| - intereses (en gastos financieros) | 6,479 | 7,050 | 7,837 | 8,593 | 9,115 | 6,773 | 7,036 |
| - principal | 2,765 | 2,989 | 3,316 | 3,762 | 4,170 | 3,133 | 3,450 |
| Depreciación de derechos de uso (dentro de la D&A) | n.d. | 4,583 | 5,110 | 5,533 | 5,858 | 4,363 | 4,620 |
| Renta variable (gasto operativo; ya restada del EBITDA) | n.d. | 4,861 | 4,155 | 4,109 | 4,058 | 2,933 | 3,317 |
| Altas de derechos de uso (sin flujo de efectivo) | 2,516 | 2,592 | 6,197 | 1,821 | 2,772 | 1,807 | 2,156 |
| Modificaciones y actualizaciones (sin flujo de efectivo) | 5,412 | 5,921 | 3,142 | 4,652 | 4,067 | 2,002 | 2,798 |
| Activo por derechos de uso al cierre | 54,138 | 57,621 | 61,484 | 63,958 | 63,545 | 62,249 | 65,504 |
| Pasivo por arrendamiento al cierre (corto + largo plazo) | n.d. | 69,839 | 75,254 | 79,730 | 80,848 | n.d. | 84,020 |
| EBITDA - pagos de arrendamiento [D] | 71,970 | 77,331 | 82,700 | 87,643 | 90,162 | 63,945 | 63,506 |

- Pasivo por arrendamiento = corto plazo + largo plazo: dic-22 3,512 + 66,327; dic-23 4,312 + 70,942; dic-24 4,735 +
  74,995; dic-25 5,187 + 75,661; sep-26 5,676 + 78,344. En el balance de los comunicados el largo plazo viene sumado
  con otros pasivos; el desglose sale de las notas a los estados financieros auditados. Dic-21: corto plazo 3,438 y
  largo plazo no desglosado (la línea agregada con otros pasivos fue 65,060).
- Vencimientos del pasivo al 30-sep-2026, pagos a valor nominal: resto de 2026 4,339; 2027 15,978; 2028 13,854; 2029
  12,148; 2030 11,430; 2031 en adelante 139,657; total 197,405; efecto de actualización -113,385; pasivo neto 84,020.
  Los arrendamientos de inmuebles se contratan normalmente a 15 años, algunos con renovación unilateral.
- "EBITDA - pagos de arrendamiento" es una aproximación a un EBITDA antes de IFRS 16; la empresa no lo reporta.
- En `historical`, `capex` es solo el efectivo; las altas y modificaciones de derechos de uso aumentan el pasivo por
  arrendamiento sin pasar por el flujo. `net_ppe` incluye inmuebles y equipo, derechos de uso y propiedades de
  inversión; no incluye intangibles ni crédito mercantil.
- El pasivo por arrendamiento de dic-22 a dic-25 es la serie `total_debt` de `historical` (dic-21 queda en `null`).
- Fuentes [P]: estados de flujos de los comunicados 4T21-4T25 y 3T26; balances y notas de arrendamientos y de otros
  pasivos a largo plazo de los estados financieros auditados 2023, 2024 y 2025 (Reporte Anual 2025) y del XBRL 3T26.

**Cómo entran los arrendamientos al motor corporativo en esta convención.** Lo que sigue describe el motor
(`tools/modelo/corporativo.py`), no un criterio: cada renglón se comprobó el 2026-12-22 corriendo el motor sobre copias
llenas del modelo base y cambiando un solo campo a la vez. Qué campo usar, o ninguno, sigue siendo decisión de cada casa.

Dónde están los arrendamientos en `historical`:

| Línea de `historical` | Qué contiene de arrendamientos |
|---|---|
| `ebitda` | No trae restada la renta fija; sí la renta variable |
| `d_and_a` | Incluye la depreciación de derechos de uso (5,858 de 24,953 en 2025) |
| `net_interest_expense` | Incluye los intereses de arrendamientos (9,115 de 9,617 en 2025) |
| `capex` | No incluye altas ni modificaciones de derechos de uso |
| `total_debt` | Es el pasivo por arrendamiento (80,848 a dic-2025) |
| `net_ppe` | Incluye el activo por derechos de uso (63,545 de 262,759 a dic-2025) |

Qué hace el motor al proyectar y al valuar:

- El motor no tiene campos de arrendamientos. Trata el pasivo por arrendamiento como su deuda y los derechos de uso
  como parte de su activo fijo neto, y parte de los saldos de dic-2025 de `historical`.
- FCFF = EBIT x (1 - `tax_rate`) + D&A - capex - aumento del capital de trabajo, con EBIT = EBITDA - D&A. En el FCFF no
  se resta ninguna renta fija, interés ni pago de principal de arrendamientos. El valor terminal parte del FCFF de 2035E.
- Del valor empresa del flujo descontado se resta `market.net_debt` (78,619; contiene el pasivo por arrendamiento de
  84,020 al 30-sep-2026) y, si se agrega, `valuation.net_debt_adjustment`.
- Gasto financiero proyectado = `cost_of_debt` x deuda al inicio del año - `cash_yield` x caja al inicio del año. Entra
  a la utilidad neta, a la UPA y a la caja proyectada; no al FCFF. El WACC usa `valuation.cost_of_debt_pre_tax` y
  `valuation.target_debt_to_capital`, no `assumptions.cost_of_debt`.
- Deuda proyectada = deuda del año anterior + `debt_change`. Ningún otro campo la mueve: con `debt_change` en 0 queda en
  80,848 los diez años.
- Activo fijo neto proyectado = el del año anterior + capex - D&A + `acquisitions`. La D&A proyectada es
  `d_and_a_pct_revenue` x ingresos: un monto que se suma al activo fijo neto (por capex o por `acquisitions`) no la
  cambia.
- Caja proyectada = la del año anterior + utilidad neta + D&A - aumento del capital de trabajo - capex - `acquisitions`
  - dividendos + `debt_change` - `buybacks`. El motor no resta de la caja ningún pago de principal de arrendamientos
  por sí mismo. El gasto financiero (`cost_of_debt` x deuda al inicio del año) baja la utilidad neta y, con ella, la
  caja.
- El método de múltiplos VE/EBITDA resta la deuda neta proyectada (deuda - caja, interpolada a la fecha objetivo entre
  dic-2026E y dic-2027E), no `market.net_debt`.

Efecto de cada campo (X = un monto positivo en un año; "-" = sin cambio en ese año; en `acquisitions` y `debt_change`,
con un monto negativo los signos se invierten):

| Campo | FCFF | Caja del año | Deuda | Activo fijo neto | Deuda neta proyectada | Otros efectos |
|---|---|---|---|---|---|---|
| `capex_pct_revenue` (capex +X) | -X | -X | - | +X | +X | Desde el año siguiente, ingreso financiero - `cash_yield` x X |
| `acquisitions` = X | - | -X | - | +X | +X | Desde el año siguiente, ingreso financiero - `cash_yield` x X |
| `debt_change` = X | - | +X | +X | - | - | Desde el año siguiente, gasto financiero + `cost_of_debt` x X e ingreso financiero + `cash_yield` x X |
| `d_and_a_pct_revenue` (D&A +X) | + `tax_rate` x X | + `tax_rate` x X | - | -X | - `tax_rate` x X | En el mismo año, utilidad neta - X x (1 - `tax_rate`) |
| `cost_of_debt` | - | Cambia con el gasto financiero | - | - | Cambia con la caja | Utilidad neta y UPA |

- La fila de D&A es con utilidad antes de impuestos positiva en ese año. Con pérdida antes de impuestos en el año, el
  FCFF sube igual `tax_rate` x X, la caja y la deuda neta no cambian y la utilidad neta baja X.
- Un campo que no mueve el FCFF tampoco mueve el precio objetivo del flujo descontado cuando
  `market.dividends_ntm_per_share` es un número. En `null`, el motor resta ahí el DPA proyectado prorrateado, que
  depende de la utilidad neta.
- `assumptions.acquisitions` es un campo opcional del motor que no viene en la plantilla: monto por año, escalar o lista
  de 10 valores. Si no se agrega o va en `null` vale 0 sin aviso. En las salidas aparece como «Adquisiciones».
- Los efectos de la tabla sobre la caja y la deuda neta son antes del dividendo (se comprobaron con `payout_ratio` en
  0): con `payout_ratio` distinto de cero, un cambio en la utilidad neta cambia también el dividendo del año.
- No existen en el motor: un campo para altas o modificaciones de derechos de uso; un campo para pagos de
  arrendamiento; un campo que separe la depreciación de derechos de uso del resto de la D&A; un modo pre-IFRS 16. Un
  renglón con un nombre que el motor no conoce se ignora sin aviso en cualquier bloque (el resultado no cambia).

## 4. Nueve meses y tercer trimestre de 2026 (lo más reciente reportado)

Misma convención que los años completos (post-IFRS 16, definiciones de `historical`).

| MXN mn | 9M25 | 9M26 | Var. | 3T25 | 3T26 | Var. | 4T25 |
|---|---|---|---|---|---|---|---|
| Ventas netas | 723,512 | 739,479 | +2.2% | 239,795 | 247,001 | +3.0% | 280,982 |
| Otros ingresos | 5,237 | 5,316 | +1.5% | 1,725 | 1,827 | +5.9% | 1,867 |
| Total ingresos (`revenue`) | 728,749 | 744,795 | +2.2% | 241,520 | 248,828 | +3.0% | 282,849 |
| Utilidad bruta | 177,254 | 181,273 | +2.3% | 59,774 | 61,555 | +3.0% | 67,944 |
| Gastos generales | 123,094 | 128,461 | +4.4% | 40,946 | 43,294 | +5.7% | 44,951 |
| Utilidad de operación | 55,177 | 54,174 | -1.8% | 19,021 | 18,683 | -1.8% | 23,317 |
| D&A (`d_and_a`) | 18,675 | 19,815 | +6.1% | 6,245 | 6,687 | +7.1% | 6,278 |
| EBITDA reportado (`ebitda`) | 73,852 | 73,992 | +0.2% | 25,266 | 25,372 | +0.4% | 29,595 |
| Margen EBITDA | 10.1% | 9.9% | | 10.5% | 10.2% | | 10.5% |
| Gastos financieros, neto (`net_interest_expense`) | 7,354 | 6,987 | -5.0% | 2,693 | 2,427 | -9.9% | 2,264 |
| Impuestos (`tax`) | 12,532 | 12,508 | -0.2% | 4,581 | 5,229 | +14.2% | 6,453 |
| Utilidad neta (`net_income`) | 35,291 | 34,679 | -1.7% | 11,747 | 11,027 | -6.1% | 14,600 |
| Utilidad por acción (MXN) | 2.030 | 2.012 | -0.9% | 0.678 | 0.642 | -5.2% | 0.844 |
| Capex en efectivo (`capex`) | 23,150 | 23,461 | +1.3% | | | | 15,832 |
| Pagos de arrendamiento | 9,907 | 10,486 | +5.8% | | | | 3,378 |
| Flujo de operación | 39,123 | 38,247 | -2.2% | | | | |
| Recompra de acciones | 7,569 | 8,000 | | | | | |
| Dividendos pagados | 0 | 0 | | | | | 28,923 |

- D&A trimestral y columna 4T25 de D&A, capex y pagos de arrendamiento: [D] (año 2025 menos 9M25; D&A del 3T25 =
  EBITDA - utilidad de operación). D&A del 3T26: [P] XBRL. Tasa efectiva de 9M26 26.5% y de 9M25 26.2% [P].
- En 9M26 y 3T26 la D&A del XBRL (depreciación y amortización operativa: 19,815 y 6,687) difiere en 3 y en 2 del
  EBITDA menos la utilidad de operación del comunicado (19,818 y 6,689) [D]. En 9M25 y 3T25 coinciden.
- La columna 4T25 es el trimestre comparable del que aún falta por reportar (el 4T26 se publica el 17-feb-2027, según
  el calendario de la empresa). El 4T25 incluyó un efecto extraordinario favorable en gastos (sección 2).
- Doce meses a sep-2026 [D]: ingresos 1,027,644; EBITDA 103,587; D&A 26,093; utilidad neta 49,279; UPA 2.855.

Estado de resultados por trimestre [P] (Anexo 1 de los comunicados 4T25 y 3T26):

| MXN mn | 1T24 | 2T24 | 3T24 | 4T24 | 1T25 | 2T25 | 3T25 | 4T25 | 1T26 | 2T26 | 3T26 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Total ingresos | 226,194 | 227,415 | 230,194 | 274,705 | 240,975 | 246,254 | 241,520 | 282,849 | 245,018 | 250,948 | 248,828 |
| Utilidad bruta | 54,169 | 54,914 | 57,408 | 64,982 | 58,075 | 59,406 | 59,774 | 67,944 | 59,593 | 60,125 | 61,555 |
| EBITDA | 24,622 | 23,539 | 24,455 | 27,383 | 25,091 | 23,495 | 25,266 | 29,595 | 24,979 | 23,641 | 25,372 |
| Utilidad de operación | 19,170 | 17,984 | 18,723 | 21,482 | 18,889 | 17,267 | 19,021 | 23,317 | 18,472 | 17,020 | 18,683 |
| Gastos financieros, neto | 2,024 | 1,677 | 1,625 | 3,101 | 2,470 | 2,190 | 2,693 | 2,264 | 2,295 | 2,266 | 2,427 |
| Impuestos | 3,963 | 3,797 | 4,164 | 3,181 | 4,102 | 3,850 | 4,581 | 6,453 | 3,677 | 3,602 | 5,229 |
| Utilidad neta | 13,183 | 12,510 | 12,934 | 15,200 | 12,317 | 11,227 | 11,747 | 14,600 | 12,500 | 11,152 | 11,027 |

Balance al 30-sep-2026 con las definiciones de `historical` (comparativo 30-sep-2025):

| MXN mn | sep-25 | sep-26 |
|---|---|---|
| Efectivo (`cash`) | 35,182 | 27,065 |
| Pasivo por arrendamiento (`total_debt`) | n.d. (corto plazo 4,981) | 84,020 |
| Capital de trabajo (`net_working_capital`) [D] | 25,105 | 27,780 |
| Inmuebles, derechos de uso y propiedades de inversión (`net_ppe`) [D] | 251,387 | 275,373 |
| Capital contable (`equity`) | 223,439 | 248,297 |
| Acciones en circulación (mn) | 17,312.30 [D] | 17,137.42 |

- Capital de trabajo en otras fechas [D]: dic-24 13,586; sep-25 25,105; dic-25 10,182; sep-26 27,780.
- "Otras cuentas por pagar" al 30-sep-2026 (55,123) incluye el dividendo decretado y aún no pagado: 19,664. Lo mismo
  ocurrió al 30-sep-2025 (64,420, con 28,924 de dividendo por pagar).
- Fuentes [P]: comunicado 3T26 y XBRL 3T26.

## 5. Balance, deuda neta y tipos de cambio

| MXN mn | dic-21 | dic-22 | dic-23 | dic-24 | dic-25 | sep-26 |
|---|---|---|---|---|---|---|
| Efectivo y equivalentes | 42,817 | 47,427 | 40,669 | 36,514 | 28,591 | 27,065 |
| Cuentas por cobrar, neto | 16,827 | 16,719 | 22,960 | 24,862 | 26,635 | 28,722 |
| Inventarios | 80,317 | 89,462 | 95,088 | 110,695 | 107,451 | 112,788 |
| Cuentas por pagar (proveedores) | 96,638 | 98,956 | 114,430 | 121,971 | 123,904 | 113,730 |
| Capital de trabajo [D] | 506 | 7,225 | 3,618 | 13,586 | 10,182 | 27,780 |
| Inmuebles y equipo, neto | 140,497 | 145,533 | 156,127 | 180,715 | 195,080 | 205,838 |
| Activos por derechos de uso | 54,138 | 57,621 | 61,484 | 63,958 | 63,545 | 65,504 |
| Propiedades de inversión | 5,584 | 5,480 | 4,995 | 4,352 | 4,134 | 4,031 |
| Intangibles (incluye crédito mercantil) | 38,758 | 39,218 | 38,336 | 47,393 | 42,647 | 44,672 |
| Activo total | 394,389 | 418,808 | 436,547 | 493,893 | 495,273 | 518,745 |
| Pasivo por arrendamiento, corto plazo | 3,438 | 3,512 | 4,312 | 4,735 | 5,187 | 5,676 |
| Pasivo por arrendamiento, largo plazo | n.d. | 66,327 | 70,942 | 74,995 | 75,661 | 78,344 |
| Deuda bancaria y bursátil | 0 | 0 | 0 | 0 | 0 | 0 |
| Otras cuentas por pagar | 29,535 | 31,356 | 36,262 | 39,900 | 38,820 | 55,123 |
| Capital contable (sin minoritario) | 185,882 | 202,468 | 199,086 | 232,875 | 235,580 | 248,297 |
| Acciones en circulación al cierre (mn) | n.d. | 17,461.40 | 17,446.32 | 17,446.32 | 17,292.21 | 17,137.42 |

- Sep-26: crédito mercantil 40,689 dentro de intangibles. Líneas de crédito y sobregiro disponibles sin usar: 79,573
  (72,164 a dic-25). [P] XBRL 3T26.
- "Otras cuentas por pagar" de dic-24 es la cifra reexpresada del comunicado 4T25 (42,694 en el comunicado 4T24).
- Acciones al cierre [P], notas de capital social de los estados financieros auditados: 17,461,402,631 (dic-22);
  17,446,322,177 (dic-23 y dic-24); 17,292,211,803 (dic-25). Es la serie `shares` de `historical` (dic-21 en `null`).
- Acciones al cierre de 2021: no hay documento en el paquete; el estado de flujos no registra recompras en 2021 ni
  en 2022, y el promedio ponderado implícito en la UPA de 2021 es 17,460 mn [D] (44,138 / 2.528).
- Fuentes [P]: comunicados 4T21-4T25 y 3T26; XBRL 3T26; estados financieros auditados 2023-2025 (Reporte Anual 2025).

**Deuda neta del modelo base (`market.net_debt`), con sus componentes:**

| Concepto | MXN mn | Fuente |
|---|---|---|
| Pasivo por arrendamiento al 30-sep-2026 (5,676 + 78,344) | 84,020 | [P] XBRL 3T26 |
| - Efectivo y equivalentes al 30-sep-2026 | -27,065 | [P] XBRL 3T26 |
| = Deuda neta reportada al 30-sep-2026 | 56,955 | [D] |
| + Recompras del 1-oct al 26-nov-2026 (37.50 mn de acciones) | 2,000 | [P] avisos de recompra BMV: remanente del fondo 2,000.0 mn el 14-sep y MXN 9 el 26-nov; el estado de flujos de 9M26 registra 8,000 de los 10,000 autorizados |
| + Dividendo ordinario 2026 decretado (1.16 por acción), pagado el 18-nov y el 9-dic | 19,664 | [P] XBRL 3T26 (dividendos decretados; sin pago en 9M26) |
| **= `market.net_debt`** | **78,619** | [D] |

- Razón de la convención (LEEME de la ronda, convención 1): el precio al corte ya no trae el dividendo y las
  acciones al corte ya descuentan las recompras; la caja del 30-sep todavía tenía ambos importes. Las acciones de
  `market` (17,099.92 mn) son las del 26-nov-2026: 17,137.42 mn al 30-sep menos 37.50 mn recompradas después. El
  capital contable no es un campo de `market` en este modelo.
- Tipo de cambio (convención 2): WALMEX no tiene deuda bancaria ni bursátil; el pasivo por arrendamiento va como en
  el balance del 30-sep-2026 y la empresa no lo revela por moneda. Tipos de cambio de ambas fechas, abajo.
- El importe pagado de dividendos se conocerá con el reporte del 4T26; 19,664 es el monto decretado que la empresa
  registró. En 2025 lo decretado fue 28,924 y lo pagado 28,923.
- No se incluye el flujo que generó la operación entre el 30-sep y el corte (no reportado). Referencia de un año antes
  [D]: del 30-sep al 31-dic-2025 el efectivo pasó de 35,182 a 28,591 después de pagar 28,923 de dividendos y 1,231
  de recompras.
- Con la deuda neta reportada (56,955) en lugar de la del modelo base, el valor del capital cambia en MXN 1.27 por
  acción [D] (21,664 / 17,099.92).

**Exposición cambiaria:**

- Tipo de cambio de cierre que usó la empresa: MXN 18.0469 por dólar al 30-sep-2026 (17.9952 al 31-dic-2025). Monedas de
  Centroamérica al 30-sep-2026, en unidades de moneda local por peso: colón 25.402147; quetzal 0.423262; lempira
  1.490212; córdoba 2.029396; dólar (El Salvador) 0.055411. [P] XBRL 3T26.
- Forwards de tipo de cambio para cuentas por pagar de importaciones (sin contabilidad de coberturas; plazo máximo de
  cuatro meses): 370 contratos vigentes por USD 438 mn (MXN 7,583 mn) al 30-sep-2026. Una variación de 5% del dólar
  sobre la posición monetaria neta en dólares mueve MXN 453 mn el resultado financiero y el capital. [P] XBRL 3T26.
- Los pasivos por arrendamiento por moneda o por país no se revelan en los documentos del paquete.
- Efecto de conversión de las operaciones de Centroamérica en el capital (otro resultado integral): +16,620 en 2024,
  -10,232 en 2025, +5,050 en 9M26. [P] comunicados.

Pesos por unidad de moneda, fin de mes [P] (Banxico SIE, tipos de cambio para revalorización de balance; dólar = FIX):

| Fin de mes | USD (SF57805) | CRC (SF57783) | GTQ (SF57817) | HNL (SF57823) | NIO (SF57861) |
|---|---|---|---|---|---|
| dic-2024 | 20.7862 | 0.04074 | 2.69389 | 0.81898 | 0.56331 |
| mar-2025 | 20.4380 | 0.04067 | 2.64876 | 0.79913 | 0.55591 |
| jun-2025 | 18.8332 | 0.03729 | 2.45020 | 0.72131 | 0.51226 |
| sep-2025 | 18.3342 | 0.03630 | 2.39445 | 0.70037 | 0.49686 |
| oct-2025 | 18.5725 | 0.03696 | 2.42371 | 0.70761 | 0.50517 |
| nov-2025 | 18.3075 | 0.03716 | 2.39096 | 0.69752 | 0.49613 |
| dic-2025 | 18.0012 | 0.03618 | 2.34916 | 0.68405 | 0.48783 |
| mar-2026 | 18.0033 | 0.03871 | 2.35483 | 0.67692 | 0.48969 |
| jun-2026 | 17.4693 | 0.03843 | 2.29197 | 0.65335 | 0.47516 |
| sep-2026 | 18.0692 | 0.03975 | 2.36707 | 0.67037 | 0.49329 |
| oct-2026 | 18.7962 | 0.04154 | 2.45854 | 0.69734 | 0.51126 |
| nov-2026 | 19.7268 | 0.04478 | 2.58027 | 0.73186 | 0.53460 |

- El Salvador usa el dólar. Variación nov-2026 contra nov-2025 [D]: dólar +7.8%, colón +20.5%, quetzal +7.9%, lempira
  +4.9%, córdoba +7.8%. Del 30-nov al 18-dic-2026 el FIX subió otro 1.9% (19.7268 a 20.0927).
- Contraste con las tasas de cierre de la empresa al 30-sep-2026 (invertidas a pesos por unidad [D]): colón 0.03937,
  quetzal 2.36260, lempira 0.67105, córdoba 0.49276; la mayor diferencia es 1.0% (colón).
- FIX promedio [D] sobre [P] Banxico SF43718: 9M25 19.4984; 9M26 17.3953; 3T25 18.6339; 3T26 17.2698; 4T25 18.3077;
  del 1-oct al 18-dic-2026 18.9740 (55 observaciones; mismo tramo de 2025: 18.3585).

## 6. Segmentos y operación

**México y Centroamérica** (total ingresos, EBITDA y utilidad de operación; crecimiento de ingresos de CAM en pesos y en m.c.):

| MXN mn | 2022 | 2023 | 2024 | 2025 | 9M25 | 9M26 | 3T25 | 3T26 | 4T25 |
|---|---|---|---|---|---|---|---|---|---|
| México: ingresos | 679,378 | 742,537 | 797,595 | 836,428 | 599,115 | 620,306 | 200,567 | 206,759 | 237,314 |
| México: crecimiento | | +9.3% | +7.4% | +4.9% | | +3.5% | | +3.1% | +4.9% |
| México: EBITDA | 74,593 | 80,750 | 85,176 | 87,332 | 61,843 | 62,860 | 21,490 | 21,491 | 25,489 |
| México: margen EBITDA | 11.0% | 10.9% | 10.7% | 10.4% | 10.3% | 10.1% | 10.7% | 10.4% | 10.7% |
| México: utilidad de operación | 59,236 | 63,958 | 66,574 | 67,054 | 46,695 | 46,551 | 16,402 | 15,979 | 20,360 |
| CAM: ingresos | 139,791 | 143,986 | 160,912 | 175,170 | 129,634 | 124,489 | 40,953 | 42,069 | 45,535 |
| CAM: crecimiento en pesos | | +3.0% | +11.8% | +8.9% | | -4.0% | | +2.7% | -6.2% |
| CAM: crecimiento en m.c. | | +9.4% | +5.2% | +3.5% | | +4.0% | | +6.0% | +2.4% |
| CAM: EBITDA | 12,777 | 13,103 | 14,822 | 16,115 | 12,009 | 11,132 | 3,776 | 3,881 | 4,106 |
| CAM: margen EBITDA | 9.1% | 9.1% | 9.2% | 9.2% | 9.3% | 8.9% | 9.2% | 9.2% | 9.0% |
| CAM: utilidad de operación | 8,775 | 9,318 | 10,785 | 11,440 | 8,482 | 7,623 | 2,619 | 2,704 | 2,957 |

- Las cifras de 2023 son las reportadas (con los dos efectos no recurrentes de la sección 2, ambos en México).
- 9M26, gastos financieros netos por segmento: México 6,184; CAM 803. [P] XBRL 3T26.
- Ventas netas (sin otros ingresos): México 673,658 / 736,465 / 791,122 / 829,718 y CAM 139,402 / 143,657 / 160,520 /
  174,776 en 2022-2025. [P] Reporte Anual 2025.
- Fuentes [P]: comunicados 4T23 (2022-2023), 4T24, 4T25 y 3T26.

**Ventas a unidades iguales (VMT), crecimiento anual; ticket y tráfico cuando se reportan:**

| | 2023 | 2024 | 2025 | 1T25 | 2T25 | 3T25 | 4T25 | 1T26 | 2T26 | 3T26 | 9M26 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| México: VMT | 7.9% | 5.8% | 3.3% | 1.4% | 4.4% | 3.9% | 3.3% | 3.1% | 1.8% | 1.7% | 2.2% |
| México: ticket | | | | 4.6% | 6.0% | 4.5% | 3.9% | 4.0% | 2.9% | 1.6% | |
| México: tráfico | | | | -3.2% | -1.4% | -0.6% | -0.5% | -0.9% | -1.1% | estable | |
| CAM: VMT (m.c.) | 8.4% | 4.3% | 1.7% | 1.9% | 4.0% | 0.6% | 0.6% | 0.9% | 2.4% | 4.8% | 2.6% |
| CAM: ticket | | | | 1.9% | 2.6% | 1.2% | 1.5% | 1.2% | 0.1% | 1.4% | |
| CAM: tráfico | | | | estable | 1.4% | -0.6% | -0.8% | -0.3% | 2.3% | 3.4% | |

- Otros periodos: 4T24 México 4.3% (ticket 4.5%, tráfico -0.2%) y CAM 3.1% (0.8%, 2.3%); 1S25 México 2.9% y CAM 3.0%;
  9M25 México 3.2% y CAM 2.1%; 1S26 México 2.4% y CAM 1.6%.
- Fuentes [P]: comunicados trimestrales 4T23 a 3T26.

**Mezcla de ventas netas** [P] (notas de ingresos de los estados financieros; Reporte Anual 2025):

| % de ventas netas consolidadas | 2022 | 2023 | 2024 | 2025 | 9M25 | 9M26 |
|---|---|---|---|---|---|---|
| México, autoservicio | 61.3% | 61.7% | 61.2% | 61.0% | 60.9% | 61.3% |
| México, club de precios | 21.6% | 22.0% | 21.9% | 21.6% | 21.2% | 21.9% |
| Centroamérica | 17.1% | 16.3% | 16.9% | 17.4% | 17.9% | 16.8% |

- Ventas netas de México por formato, 2025 (2024 / 2023 / 2022): Bodega Aurrera 40% (41 / 41 / 41); Walmart 25% (25 /
  25 / 26); Sam's Club 24% (24 / 25 / 24); Walmart Express 3% (3 / 3 / 3); eCommerce 7% (6 / 6 / 6); Bait 1% (1 / - / -).
- Ventas netas de CAM por país, 2025 (2024 / 2023 / 2022): Costa Rica 43% (43 / 43 / 39); Guatemala 24% (24 / 24 / 25);
  El Salvador 11% (11 / 11 / 13); Honduras 11% (12 / 12 / 12); Nicaragua 11% (10 / 10 / 11).

**Comercio electrónico** [P]:

| | 2022 | 2023 | 2024 | 2025 | 9M25 | 9M26 |
|---|---|---|---|---|---|---|
| Ventas netas de eCommerce en México (MXN miles de mn) | 34.3 | 40.5 | 48.4 | 57.0 | 39.3 | 45.4 |
| Ventas netas de eCommerce en CAM (MXN miles de mn) | n.d. | n.d. | 1.9 | 2.6 | 1.8 | 2.0 |

- México, 3T26 (9M26): ventas netas de eCommerce +15.8% (+15.5%); GMV +14.8% (+11.9%); GMV de Entrega desde Tienda
  +20.8% (+20.5%); GMV de Marketplace +12.2% (-3.0%); eCommerce = 8.6% del GMV total; ~1,500 tiendas omnicanal.
- CAM, 3T26 (9M26): GMV de eCommerce +23.4% (+23.7%); 1.8% del GMV total.

**Soluciones Comerciales (México), 3T26** [P] (la empresa no reporta sus ingresos en pesos):

- Servicios financieros: créditos otorgados +85% (775 mil en el trimestre); en 9M26, valor total procesado -4% e
  ingresos por factoraje +5%.
- Bait (telefonía): 27.6 mn de usuarios activos (+17.1% a/a); ingresos +25.7% en 3T26 y +37.4% en 9M26.
- Walmart Connect (publicidad): ventas +9.7% en 3T26 y +23.5% en 9M26.
- Programas de salud vendidos: 2.3 mn en 3T26 y 6.6 mn en 9M26. Clientes activos del programa de beneficios: 46 mn.
- Otros indicadores del 3T26 en México: percepción de precio +260 pb a/a; penetración de marcas propias 18.1%;
  disponibilidad total +340 pb a/a.

**Unidades y piso de venta** [P] (comunicados del 4T de cada año y 3T26):

| | dic-21 | dic-22 | dic-23 | dic-24 | dic-25 | sep-25 | sep-26 |
|---|---|---|---|---|---|---|---|
| Unidades en México | 2,756 | 2,863 | 3,007 | 3,154 | 3,316 | 3,214 | 3,389 |
| Unidades en Centroamérica | 864 | 882 | 896 | 925 | 949 | 936 | 957 |
| Total | 3,620 | 3,745 | 3,903 | 4,079 | 4,265 | 4,150 | 4,346 |
| Piso de venta en México (miles de m²) | 6,530.7 | 6,655.4 | 6,831.8 | 6,994.8 | 7,176.1 | n.d. | 7,219.3 |
| Piso de venta en Centroamérica (miles de m²) | 806.1 | 815.4 | 821.8 | 839.3 | 858.5 | n.d. | 864.9 |

- México al 30-sep-2026: Bodega Aurrera 2,768 (Bodega 645, Mi Bodega 514, Bodega Aurrera Express 1,609); Walmart 445
  (Supercenter 341, Express 104); Sam's Club 176. Centroamérica: tiendas de descuento 640, bodegas 179,
  supermercados 99, Walmart Supercenter 39.
- Piso de venta al 30-sep-2026 (m²): México, bodegas y descuento 3,330,032, Walmart 2,449,038, Sam's Club 1,275,201,
  supermercados 165,008; Centroamérica, 530,659 / 198,032 / 0 / 136,218.
- Aperturas: 102 en México y 13 en CAM en el 4T25; 39 y 3 en el 3T26. Empleados al 30-sep-2026: 239,176.

## 7. Dividendos y recompras

| | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|
| Dividendo ordinario por acción (MXN) | 0.90 | 1.00 | 1.12 | 1.18 | 1.30 | 1.16 |
| Dividendo extraordinario por acción (MXN) | 0.73 | 0.71 | 1.57 | 0.99 | 0.39 | 0 al corte |
| **Total pagado en el año (`dps`)** | 1.63 | 1.71 | 2.69 | 2.17 | 1.69 | 1.16 |
| Dividendos pagados en efectivo (MXN mn) | 28,189 | 29,558 | 46,349 | 37,399 | 28,923 | 19,664 decretados |
| Recompra de acciones (MXN mn) | 0 | 0 | 988 | 0 | 8,800 | 10,000 |
| Acciones recompradas (mn) | 0 | 0 | 15.08 [D] | 0 | 154.11 | 192.29 [D] |

- 2026 [P]: la asamblea del 20-abr-2026 decretó un ordinario de 1.16 en dos exhibiciones de 0.58 (18-nov y 9-dic),
  autorizó hasta 10,000 mn para recompras y un dividendo extraordinario por el monto que determine el Consejo "con base
  en el remanente del monto máximo destinado a la recompra de acciones propias que no hubiere sido utilizado al 30
  de noviembre de 2026". El remanente era de MXN 9 al 26-nov-2026. En la BMV no hay evento relevante de WALMEX
  posterior al 23-nov-2026 (consulta del 21-dic-2026).
- Recompras de 2026: 154.79 mn de acciones por 8,000 en 9M26 y 37.50 mn por 2,000 del 1-oct al 26-nov [D]. Acciones
  en circulación: 17,292.21 mn (31-dic-2025), 17,137.42 mn (30-sep-2026) y 17,099.92 mn (26-nov-2026). La asamblea de
  2026 aprobó cancelar las 154,110,374 acciones recompradas en 2025.
- El monto pagado es menor que el dividendo por acción multiplicado por las acciones en circulación: dividendos
  pagados / dividendo por acción = 17,294 / 17,285 / 17,230 / 17,235 / 17,114 mn de acciones en 2021-2025 [D].
- Composición del dividendo de 2021 (0.90 + 0.73): no se localizó el acuerdo de asamblea en la BMV. El total de 1.63
  coincide con los eventos de dividendo de Yahoo (0.81 + 0.82) [S] y con el efectivo pagado.
- Fuentes [P]: acuerdos de asamblea 2022 y 2026; eventos relevantes de 2023 y 2024; XBRL 3T26 (2025 y 2026); Reporte
  Anual 2025 (dividendo pagado por acción 2022-2025); estados de flujos de los comunicados 4T21-4T25.

**Qué hace el motor con `payout_ratio`, `buybacks` y `share_change`** (hechos del motor, comprobados el 2026-12-22
corriéndolo sobre copias llenas del modelo base; LEEME de la ronda, convención 12(e)):

- Dividendo del año = `payout_ratio` x utilidad neta controladora proyectada de ese mismo año. El de 2026E se calcula
  sobre la utilidad de 2026E, no sobre la de 2025. Si la utilidad del año es negativa, el dividendo es 0. El dividendo
  sale de la caja en el mismo año.
- Dividendo por acción (DPA) = dividendo del año / promedio simple de las acciones al inicio y al cierre del año.
  UPA = utilidad neta controladora del año / ese mismo promedio.
- Acciones al cierre de un año = acciones al cierre del año anterior + `share_change`. El inicio de 2026E son las
  17,292.21 mn de `historical` (dic-2025).
- `buybacks` resta el monto de la caja y del capital contable; no cambia el número de acciones. `share_change` cambia
  el número de acciones; no mueve la caja.
- `market.shares_outstanding` (17,099.92 mn) no entra a la UPA ni al DPA: en el precio objetivo solo entra dividiendo
  el valor del capital del flujo descontado; en las salidas también fija la capitalización, el VE/EBITDA a precio
  actual y el rendimiento FCF de la hoja Ratios. El método VE/EBITDA divide entre las acciones proyectadas,
  interpoladas a la fecha objetivo; el método P/U usa la UPA proyectada.
- La UPA histórica que muestra el motor es `net_income` / `shares` de cierre: 49,891 / 17,292.21 = 2.885 en 2025 [D],
  contra 2.873 reportada. El crecimiento de la UPA de 2026E en las salidas del motor se mide contra 2.885.
- Con `market.dividends_ntm_per_share` capturado como número, el DPA proyectado no entra al rendimiento por dividendo
  de los próximos 12 meses (el del rendimiento total y la calificación) ni se resta en el precio objetivo del flujo
  descontado; el dividendo pagado sí reduce la caja proyectada. La fila anual «Rendimiento por dividendo» de la hoja
  Ratios sí usa el DPA proyectado.

## 8. Lo que ha dicho la administración (guía y planes)

Son declaraciones de la empresa, con su fecha y su documento; no son estimados del organizador ni tienen por qué ser
los tuyos.

- **Programa de inversión 2026** [P] (25-mar-2026): capex de aproximadamente 43,000 mn (+10% contra 2025); 42%
  tiendas existentes, 26% tiendas nuevas, 24% cadena de suministro, 8% tecnología. Más de 1,500 tiendas nuevas entre
  2025 y 2029. En 2026 las tiendas nuevas aportarían entre 1.5% y 1.7% al crecimiento de las ventas totales. Centros
  de distribución automatizados de Guanajuato y Tlaxcala planeados para 2027.
- Capex en efectivo de 9M26: 23,461 (9M25: 23,150; año 2025: 38,982).
- **Guía 2026, tres fechas** [P]:
  - 25-mar-2026 (Walmex Day 2026, guion "Creación de Valor"): "Para 2026, esperamos avanzar en nuestros principales
    drivers, con mayor crecimiento en ventas y EBITDA en comparación con el año pasado. En cuanto a este último,
    esperamos márgenes estables." Tiendas nuevas: contribución de entre 1.5% y 1.7% al crecimiento de ventas.
  - 22-jul-2026 (reporte trimestral 2T26, comentarios de la administración): "ahora esperamos que el crecimiento de
    ventas para el año completo se ubique entre 3.5% y 4.5% en moneda constante, con un margen EBITDA ligeramente por
    debajo del nivel del año anterior". La empresa lo llamó "actualización de nuestra guía". En el mismo documento:
    "Mantenemos nuestra expectativa de que, para el año completo, los gastos generales crezcan a un ritmo de un
    dígito alto en moneda constante."
  - 27-oct-2026 (reporte trimestral 3T26, comentarios de la administración): "reafirmamos nuestra guía para 2026:
    esperamos un crecimiento de ventas consolidadas de entre 3.5% y 4.5% en moneda constante, con un margen EBITDA
    ligeramente por debajo del nivel del año anterior". Impuestos: "Esperamos que nuestra tasa efectiva de impuestos
    se normalice en el cuarto trimestre, llevando la tasa del año completo relativamente alineada con nuestras
    expectativas originales." Aperturas: la empresa espera que el 4T sea el trimestre con más aperturas del año.
  - Lo reportado contra esa guía: ingresos totales en moneda constante +3.6% en el 1S26 y +3.6% en el 3T26; tiendas
    nuevas, 1.6% del crecimiento en el 2T26 y en el 3T26; margen EBITDA en la sección 4. [P] reportes 2T26 y 3T26.
- **Marco de largo plazo y política de distribución, Walmex Day del 25-mar-2026** [P] (guiones "Creación de Valor" y
  "Estrategia Walmex"):
  - Marco financiero que la empresa describió como "sin cambios": "un algoritmo de crecimiento de largo plazo que
    implica un CAGR de ventas de 8%"; "márgenes operativos estables"; "expansión de ROIC durante el periodo en el que
    duplicamos el negocio".
  - "Triplicaremos nuestro negocio de comercio electrónico en México y Centroamérica en los próximos 5 años."
  - Distribución: dividendo ordinario de 1.16 por acción "manteniendo un payout de 40%"; fondo de recompra de
    "aproximadamente 20% de la utilidad neta del año anterior" (10 mil millones); "en caso de no utilizarse
    completamente, el remanente será distribuido como dividendo extraordinario, resultando en un payout total
    cercano a 60%".
  - Inventarios: "oportunidad de reducir adicionalmente nuestros días de inventario en 10 días en los próximos 3 años".
- Calendario [P]: resultados del 4T26 el miércoles 17-feb-2027.
- Salario mínimo 2027: ver `rondas/A1/mercado_al_corte.md`, sección 6.

## 9. Múltiplos observados (referencia)

**Base de todos los múltiplos de esta sección: resultados reportados de los últimos 12 meses (o del año que termina),
no de los próximos 12 meses.** El motor aplica el múltiplo objetivo a los próximos 12 meses en la fecha objetivo.
VE = valor de capitalización + pasivo por arrendamiento + deuda financiera + minoritario a libros - efectivo. EBITDA
post-IFRS 16.

WALMEX [D]:

| | dic-21 | dic-22 | dic-23 | dic-24 | dic-25 | Corte 18-dic-2026 |
|---|---|---|---|---|---|---|
| Precio de cierre (MXN) | 76.09 | 68.88 | 71.39 | 54.88 | 56.01 | 49.23 |
| Acciones (mn) | 17,461.40 | 17,461.40 | 17,446.32 | 17,446.32 | 17,292.21 | 17,099.92 |
| Valor de capitalización | 1,328,638 | 1,202,741 | 1,245,493 | 957,454 | 968,537 | 841,829 |
| Deuda neta con arrendamientos | n.d. | 22,412 | 34,585 | 43,216 | 52,257 | 78,619 |
| EBITDA del periodo | 81,214 | 87,370 | 93,853 | 99,998 | 103,447 | 103,587 |
| **VE / EBITDA** | 15.9x - 16.7x | 14.0x | 13.6x | 10.0x | 9.9x | 8.9x |
| UPA del periodo (MXN) | 2.528 | 2.805 | 2.955 | 3.085 | 2.873 | 2.855 |
| **P / U** | 30.1x | 24.6x | 24.2x | 17.8x | 19.5x | 17.2x |

- Precios: cierre del último día hábil de cada año [P] Yahoo. Balances y resultados: secciones 2 y 5.
- Dic-21: las acciones son las de dic-22 (sin recompras en 2022) y el rango de VE/EBITDA va de contar solo el pasivo
  por arrendamiento de corto plazo (3,438) a contar además la línea agregada de largo plazo con otros pasivos (65,060).
- Corte: EBITDA y UPA de los doce meses a sep-2026; deuda neta del modelo base. Con la deuda neta reportada al 30-sep
  (56,955) el múltiplo es 8.7x.

Pares mexicanos de autoservicio [D], precios del 18-dic-2026 [P] Yahoo y cifras de doce meses y balance a sep-2026
[P] XBRL 3T26 de cada emisora (sin ajustar por dividendos o recompras posteriores al 30-sep):

| | Precio (MXN) | Valor de capitalización | VE | EBITDA 12 meses | Margen EBITDA | VE / EBITDA | P / U |
|---|---|---|---|---|---|---|---|
| Chedraui (CHDRAUIB.MX) | 118.07 | 113,810 | 163,727 | 24,329 | 8.5% | 6.7x | 18.1x |
| Soriana (SORIANAB.MX) | 35.45 | 63,810 | 84,953 | 11,616 | 6.7% | 7.3x | 17.4x |
| La Comer (LACOMERUBC.MX) | 29.00 | 31,494 | 33,074 | 4,961 | 10.0% | 6.7x | 13.0x |

- Componentes: Chedraui, 963.92 mn de acciones; pasivos financieros 9,469 (créditos bancarios 6,364 y otros créditos
  sin costo 3,106); arrendamientos 49,222; minoritario 787; efectivo 9,561; utilidad neta controladora 6,300. Sin
  los créditos sin costo, 6.6x. Soriana, 1,800.00 mn de acciones; deuda 12,000; arrendamientos 12,129; minoritario
  149; efectivo 3,134; utilidad neta controladora 3,677. La Comer, 1,086.00 mn de unidades UBC; sin deuda;
  arrendamientos 2,556; efectivo 976; utilidad neta 2,427.
- EBITDA = utilidad de operación + depreciación y amortización operativa de los doce meses a sep-2026.
- La cifra de La Comer son unidades vinculadas UBC según su XBRL; no se verificó contra otro documento.

Referencias sectoriales de Damodaran [P], Retail (Grocery and Food), datos del 5-ene-2026:

| | Emergentes | Global | EUA |
|---|---|---|---|
| VE / EBITDA (últimos 12 meses) | 12.7x | 10.3x | 8.9x |
| Beta desapalancada corregida por caja | 0.856 | 0.691 | 0.848 |
| Número de empresas | 97 | 215 | 15 |

- Prima de riesgo país de Damodaran (jul-2026, por calificación de Moody's): México 2.72% (Baa3); Costa Rica 4.45%
  (Ba3); Guatemala 3.10% (Ba1); El Salvador 8.04% (B3); Honduras 5.57% (B1); Nicaragua 6.81% (B2). [P] ctrypremJuly26.

## 10. Lo que el paquete NO tiene

`[DATO PENDIENTE]`:

- Resultados del 4T26 (se publican el 17-feb-2027) y cualquier dato operativo posterior al 30-sep-2026. WALMEX no
  publica ventas mensuales en los documentos del paquete; no se incluyen cifras de ANTAD.
- Efectivo y deuda neta a la fecha de corte: solo se conoce el balance del 30-sep-2026 y las salidas por dividendos y
  recompras (sección 5).
- Confirmación del dividendo extraordinario 2026 (remanente del fondo de recompra de MXN 9 al 26-nov) y aviso de
  derechos de la exhibición del 9-dic-2026.
- Programa de inversión y guía de 2027 (la empresa los anunció en marzo en 2025 y 2026). La guía de 2026 anterior a
  la actualización del 22-jul-2026 solo se conoce en los términos del 25-mar-2026 (sección 8), sin rango numérico de
  ventas; los guiones de Walmex Day no dan el año base ni el año final del marco de largo plazo.
- Montos de los efectos extraordinarios del 3T25 y del 4T25, y del ajuste fiscal no recurrente del 3T26.
- Pasivo por arrendamiento de largo plazo al 31-dic-2021; pasivo por arrendamiento por moneda y por país; depreciación
  de derechos de uso y renta variable de 2021.
- Acciones en circulación al 31-dic-2021 en fuente primaria; composición del dividendo de 2021 en fuente primaria.
- México y Centroamérica por separado en 2021; VMT anuales de 2021 y 2022; ticket y tráfico anuales; VMT, ventas por
  metro cuadrado y márgenes por formato; ingresos en pesos de Soluciones Comerciales.
- Monedas de Centroamérica al 18-dic-2026 y promedios del periodo (Banxico solo publica fin de mes; el último es
  nov-2026). El macro de referencia de la ronda no trae pronósticos para estas monedas ni años posteriores a 2031
  (el horizonte del modelo llega a 2035; para 2032-2035 solo está el bloque `largo_plazo`).
- Múltiplos de pares fuera de México (Walmart Inc., Cencosud y otros de Latinoamérica) y múltiplos sobre estimados de
  los próximos 12 meses.
- Estimados de consenso: no se incluyen por regla de la ronda.

## 11. Fuentes

Documentos de la BMV en `https://www.bmv.com.mx/docs-pub/<tipo>/<archivo>`, descargados con el agente de usuario de la casa organizadora.

| Documento | Archivo |
|---|---|
| Comunicados de resultados 4T21, 4T22, 4T23, 4T24, 4T25 | `eventemi/eventemi_1165270_1.pdf`, `eventemi_1255209_1.pdf`, `eventemi_1347235_1.pdf`, `eventemi_1441178_1.pdf`, `eventemi_1534519_1.pdf` |
| Comunicados 1T25, 2T25, 3T25 | `eventemi/eventemi_1459107_1.pdf`, `eventemi_1479268_1.pdf`, `eventemi_1502576_1.pdf` |
| Comunicados 1T26, 2T26, 3T26 | `eventemi/eventemi_1552394_1.pdf`, `eventemi_1576009_1.pdf`, `eventemi_1598123_1.pdf` |
| XBRL 3T26 (estados financieros y notas) | `ifrsxbrl/ifrsxbrl_1598127_2026-03_1.zip` |
| Reporte Anual 2025 (incluye estados financieros auditados 2025, 2024 y 2023) | `anexon/anexon_1553220_2025_1.zip` |
| Calendario de información 2026 | `eventemi/eventemi_1524201_1.pdf` |
| Programa de inversión 2026 y propuesta de dividendos | `eventemi/eventemi_1543943_1.pdf` |
| Acuerdos de asamblea del 20-abr-2026 | `acueorda/acueorda_1549578_1.pdf`, `acueorda_1549607_1.pdf`; `eventemi/eventemi_1549609_1.pdf` |
| Aviso de derechos, pago del 18-nov-2026 | `derechos/derechos_1602403_1.pdf` |
| Avisos de recompra del 14-sep y 26-nov-2026 | `recompra/recompra_1588693_1.pdf`, `recompra_1607762_1.pdf` |
| Acuerdos de asamblea 2022; dividendos 2023 y 2024 | `acueorda/acueorda_1178406_1.pdf`; `eventemi/eventemi_1267171_1.pdf`, `eventemi_1369734_1.pdf` |
| Eventos relevantes de WALMEX (lista) | `https://www.bmv.com.mx/es/emisoras/eventosrelevantes/WALMEX-5214-CGEN_CAPIT` |
| XBRL 3T26 de Chedraui, Soriana y La Comer | `ifrsxbrl/ifrsxbrl_1598177_2026-03_1.zip`, `ifrsxbrl_1600319_2026-03_1.zip`, `ifrsxbrl_1596544_2026-03_1.zip` |

Documentos del sitio de la emisora, en `https://files.walmex.mx/upload/files/2026/ES/<ruta>` (sección 8):

| Documento | Ruta |
|---|---|
| Reporte trimestral 2T26 (formato BMV, con comentarios de la administración; 22-jul-2026) | `Trimestral/2T26/WALMEX 2T26 BMV.pdf` |
| Reporte trimestral 3T26 (formato BMV; 27-oct-2026). Mismo texto que el XBRL 3T26 de la BMV | `Trimestral/3T26/WALMEX_3T26_BMV.pdf` |
| Walmex Day 2026, guion "Creación de Valor" (25-mar-2026) | `Walmex Day/Walmex Day 2026 - Creacion de Valor script VF.pdf` |
| Walmex Day 2026, guion "Estrategia Walmex" (25-mar-2026) | `Walmex Day/Walmex Day 2026 - Estrategia Walmex script VF.pdf` |

- Precios [P]: `https://query1.finance.yahoo.com/v8/finance/chart/<símbolo>` (WALMEX.MX, CHDRAUIB.MX, SORIANAB.MX,
  LACOMERUBC.MX), barras diarias, sin ajustar por dividendos.
- Tipos de cambio [P]: Banxico SIE, `https://www.banxico.org.mx/SieAPIRest/service/v1/series/<series>/datos/<inicio>/<fin>`
  (SF43718 diario; SF57805, SF57783, SF57817, SF57823, SF57861 fin de mes).
- Damodaran [P]: `https://pages.stern.nyu.edu/~adamodar/pc/datasets/` (betaemerg, betaGlobal, betas, vebitdaemerg,
  vebitdaGlobal, vebitda, del 5-ene-2026; ctrypremJuly26.xlsx).
