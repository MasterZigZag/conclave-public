# Fibra Uno (FUNO 11) - paquete de insumos común

**Fecha de corte: 2026-12-18.** Todas las casas de la ronda reciben exactamente este paquete. Aquí solo hay datos
reportados u observados, con su fuente; no hay proyecciones, valuaciones ni opiniones de nadie. Cifras en millones
de MXN salvo que se indique; ABR en miles de m². Clave: **[P]** documento primario, o precio o tipo de cambio de
mercado observado en Yahoo Finance (precios, volúmenes y eventos de dividendo del chart API) o en Banxico (convención
9 de la ronda); **[S]** agregador de cifras financieras o prensa; **[D]** cálculo aritmético sobre datos del paquete
(con sus componentes). "n.d." = no disponible en el paquete.

Documentos primarios (todos consultados entre el 18 y el 21-dic-2026; prefijo común
`https://funo.mx/site_media/uploads/documentos/`):

| Clave | Documento | URL |
|---|---|---|
| S4T21 | Suplemento informativo 4T21 | `data-wMHV9i2kKd.pdf` |
| S4T22 | Suplemento informativo 4T22 | `documento-mSlf5-1682705402.pdf` |
| S4T23 | Suplemento informativo 4T23 | `documento-fyY1K-1708982359.pdf` |
| S4T24 | Suplemento informativo 4T24 | `documento-I3tAz-1740599539.pdf` |
| S4T25 | Suplemento informativo 4T25 | `documento-NH89O-1778186303.pdf` |
| S1T26 | Suplemento informativo 1T26 | `documento-JkGK6-1784661096.pdf` |
| S2T26 | Suplemento informativo 2T26 | `documento-5NoCv-1785442612.pdf` |
| S3T26 | Suplemento informativo 3T26 (28-oct-2026) | `documento-uKwld-1794333463.pdf`; mismo texto en `https://www.bmv.com.mx/docs-pub/eventfid/eventfid_1599236_1401_1.pdf` |
| EF3T26 | Estados financieros intermedios consolidados al 30-sep-2026, con notas | `documento-bsnU2-1793221229.pdf` |
| EF2025 | Estados financieros auditados 2025 | `documento-Vx0B1-1778181519.pdf` |
| FD26 | Presentación FUNO Day 2026 (12-nov-2026) | `documento-zcClD-1795721370.pdf` |
| INT25 | Presentación de la internalización (19-jun-2025) | `documento-Ds98L-1750346589.pdf` |
| AD3T26 | Aviso de derechos de tenedores FUNO 11, BMV (29-oct-2026): distribución del 3T26 | `https://www.bmv.com.mx/docs-pub/fibderec/fibderec_1599738_1.pdf` |
| SN3T26 | Suplemento informativo 3T26 de Fibra NEXT, BMV (27-oct-2026) | `https://www.bmv.com.mx/docs-pub/eventfid/eventfid_1597901_7401_1.pdf` |

Avisos de la BMV (derechos, recompras, asambleas) consultados el 21-dic-2026 en
`https://www.bmv.com.mx/es/emisoras/informcioncorporativa/FUNO-7556-CGEN_CAPIT` y `.../NEXT-36546-CGEN_CAPIT`.

## 1. Mercado (al corte)

| Dato | Valor | Fuente |
|---|---|---|
| Precio FUNO 11, cierre 2026-12-18 | MXN 35.07 | [P] Yahoo Finance chart API, FUNO11.MX |
| Cierres previos (9 al 17-dic) | 36.80 / 35.71 / 35.39 / 35.73 / 35.62 / 35.06 / 35.09 | [P] idem |
| Rango de 52 semanas (19-dic-2025 a 18-dic-2026) | cierres 26.48 - 37.12; intradía 26.20 - 37.66 | [P] idem |
| Cierre del 30-sep-2026 (fecha del balance) | 29.19 | [P] idem |
| Cierres de diciembre 2021 / 2022 / 2023 / 2024 / 2025 | 21.64 / 23.00 / 30.50 / 20.69 / 27.06 | [P] idem |
| Importe operado promedio diario, 3 meses (63 sesiones, solo BMV) | MXN 222.3 mn | [D] cierre x volumen, Yahoo |
| CBFIs en circulación al 30-sep-2026 | 3,838,823,784 | [P] S3T26 |
| CBFIs con derecho a la distribución pagada el 9-nov-2026 (registro 6-nov) | 3,838,823,784 | [P] AD3T26 |
| Valor de capitalización | 134,627.6 | [D] 35.07 x 3,838.823784 |
| USDMXN FIX 2026-12-18 | 20.0927 | [P] Banxico SIE, SF43718 |
| USDMXN FIX determinado el 30-sep-2026 | 18.0692 | [P] idem |
| Tipo de cambio que usa FUNO en su balance del 30-sep-2026 | 17.8413 (FIX determinado el 28-sep) | [P] EF3T26, nota de préstamos; Banxico |
| FIX del corte contra el tipo de cambio del balance | +12.6% | [D] 20.0927 / 17.8413 - 1 |
| Fibra NEXT (NEXT25.MX), cierre 2026-12-18 | MXN 97.43 | [P] Yahoo Finance chart API |

Tasas, inflación y M Bono a 10 años al corte: `rondas/A1/mercado_al_corte.md` (común a la ronda).

**Hechos entre el balance (30-sep-2026) y el precio (18-dic-2026)** (convención 1 de la ronda):

- **Distribución del 3T26:** 0.6800 por CBFI sobre 3,838,823,784 CBFIs = MXN 2,610,400,173.12 (2,610.4 mn); fecha
  ex-derecho y de registro 6-nov-2026; pago 9-nov-2026. [P] AD3T26, S3T26; el evento de dividendo de Yahoo trae 0.68
  con fecha 6-nov-2026. El precio del corte ya es ex-derecho; la caja del 30-sep-2026 todavía tenía ese importe. Por
  eso `market.net_debt` = 150,707.6 + 2,610.4 = **153,318.0** [D] (puente en la sección 5).
- **Recompras de CBFIs de FUNO:** la BMV no tiene avisos de recompra de FUNO posteriores al 14-feb-2025
  (`recofib_1441558`; consulta del 21-dic-2026), y el aviso de derechos del 29-oct-2026 paga sobre el mismo número de
  CBFIs del balance. `market.shares_outstanding` queda en 3,838.823784 mn.
- No se suma el flujo generado después del 30-sep ni los movimientos de deuda posteriores (sección 15). Las
  distribuciones y recompras de Fibra NEXT frente a sus propios tenedores están en la sección 5; no entran en el
  puente.

Beta estadística al corte: archivo `beta_FUNO11_MX.json` (salida de `python -m tools.beta FUNO11.MX` del 2026-12-21).
Trae tres regresiones de rendimientos semanales, cada una con beta sin ajustar, beta con ajuste de Blume (2/3 x beta
+ 1/3), error estándar, R² y número de semanas: contra el IPC a 2 años (`ipc_2y`), contra el IPC a 5 años (`ipc_5y`)
y, como referencia, contra EEM en dólares a 2 años (`referencia_eem_usd_2y`). Son estadísticas observadas; el archivo
no trae ninguna beta elegida ni regla de combinación. Qué beta usar, o si fijar el Ke de otra forma, es tu juicio.

## 2. Convenciones (las mismas del encabezado de `modelo_base.yaml`)

- **Ingresos totales:** rentas, mantenimiento, dividendos de derechos fiduciarios, ingresos de activos financieros
  de propiedades y comisiones.
- **NOI (definición de FUNO):** ingresos totales - gastos corporativos y de administración - mantenimiento - predial
  - seguros. Es después del gasto corporativo y antes de honorarios del asesor. No es el NOI a nivel propiedad
  (3T26: 6,876.2 a nivel propiedad contra 6,374.2 reportado).
- **EBITDA:** "utilidad antes de gastos e ingresos por intereses" = NOI - honorarios del asesor (2021-2025). Desde
  el 1-ene-2026 no hay honorarios del asesor (internalización) y NOI = EBITDA.
- **FFO reportado ("consistente con AMEFIBRA"):** EBITDA - gastos por intereses + ingresos por intereses -
  participación no controladora. Excluye resultado cambiario, valuación de derivados, ajuste a valor razonable,
  provisión del plan de compensación en CBFIs y amortización de comisiones bancarias.
- **AFFO reportado por FUNO:** FFO + utilidad en venta de propiedades; desde 2026 además resta el "ajuste NEXT capex
  de mantenimiento y comisión mercantil". El glosario de los suplementos dice que el AFFO resta el "CAPEX de
  mantenimiento", pero las conciliaciones publicadas **no** restan capex del resto del portafolio.
- **AFFO del motor:** FFO atribuible - capex de mantenimiento x (1 - minoritario). `historical.maintenance_capex`
  es la "inversión en portafolio operativo" de los suplementos (expansiones y mejoras), la serie reportada más
  cercana; por eso el AFFO histórico que imprime el motor no coincide con el AFFO reportado de la sección 3.
- **Propiedades de inversión a valor razonable** (valuador independiente una vez al año, ajuste interno trimestral;
  desarrollos y reservas territoriales a costo). El patrimonio contable ya está a valor razonable.
- **Distribución por CBFI de un año:** la devengada por sus cuatro trimestres (la del 4T se paga en febrero del año
  siguiente).
- **Deuda:** `total_debt` = préstamos de corto y largo plazo del balance, a costo amortizado (netos de costos de
  transacción); la deuda en dólares va al tipo de cambio del balance.
- **Deuda neta de `market`:** la reportada al 30-sep-2026 más la distribución del 3T26 pagada el 9-nov-2026 (el
  precio del corte ya es ex-derecho). No incluye el flujo generado después del balance. En el motor fibra este campo
  solo entra al cap rate implícito a precio actual.
- **Por CBFI:** FUNO reporta FFO y AFFO por CBFI sobre el promedio de CBFIs del trimestre; las cifras anuales y de
  nueve meses de este paquete son la suma de los trimestres.
- **Base de `rent_growth` en el motor** [D]: ingresos 2025 / (promedio del ABR de cierre 2024 y 2025 x promedio de
  la ocupación de cierre 2024 y 2025) = 30,508.8 / (11,847.55 x 95.55%) = 2,695.0 MXN por m² ocupado al año. El ABR
  de cierre de 2025 (12,558.6) es 12.8% mayor que el de 2024 (11,136.5); Fibra NEXT, con el portafolio que aportó,
  se consolida desde nov-2025 (sección 8), y el 1-ene-2026 salieron 259.9 mil m² por la internalización (sección 9).
- **Null y renglones borrados:** el motor rellena algunos sin avisar (cero o la razón de 2025); la lista completa
  está en el encabezado de `modelo_base.yaml`. `market.dividends_ntm_per_share` debe ser un número.
- **Mecánica del motor fibra** (identidades de balance, participación no controladora, base del cap rate, base de
  `payout_affo`, peso del valor terminal y `valuation.net_debt_adjustment`): sección 16.

## 3. Resultados anuales 2021-2025, como los reporta FUNO

| MXN mn | 2021 | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|---|
| Ingresos totales (`total_revenue`) | 21,868.7 | 23,900.7 | 26,057.3 | 28,324.7 | 30,508.8 |
| NOI (`noi`) | 17,421.7 | 18,819.8 | 20,165.2 | 21,296.1 | 22,889.4 |
| Margen NOI / ingresos totales [D] | 79.7% | 78.7% | 77.4% | 75.2% | 75.0% |
| Honorarios del asesor (NOI - EBITDA) | 882.1 | 920.2 | 1,013.9 | 982.6 | 1,056.2 |
| Honorarios / ingresos totales [D] | 4.03% | 3.85% | 3.89% | 3.47% | 3.46% |
| EBITDA (`ebitda`) | 16,539.6 | 17,899.6 | 19,151.3 | 20,313.5 | 21,833.2 |
| Gastos por intereses | 7,439.4 | 8,575.1 | 9,975.7 | 11,078.7 | 12,176.5 |
| Ingresos por intereses | 154.0 | 280.5 | 254.0 | 276.4 | 328.9 |
| Interés neto (`net_interest_expense`) [D] | 7,285.4 | 8,294.6 | 9,721.7 | 10,802.3 | 11,847.6 |
| Participación no controladora en el FFO (`minority_ffo`) | 254.7 | 353.6 | 511.4 | 306.4 | 315.7 |
| Minoritario / (EBITDA - interés neto) [D] | 2.75% | 3.68% | 5.42% | 3.22% | 3.16% |
| **FFO reportado** | 8,999.4 | 9,251.4 | 8,918.2 | 9,204.9 | 9,669.9 |
| **AFFO reportado (definición de FUNO)** | 9,142.7 | 10,221.6 | 8,918.2 | 9,204.9 | 9,722.2 |
| FFO por CBFI | 2.3615 | 2.4458 | 2.3493 | 2.4149 | 2.5398 |
| AFFO por CBFI (definición de FUNO) | 2.3992 | 2.7025 | 2.3493 | 2.4149 | 2.5536 |
| Distribución por CBFI devengada (`distribution_per_cbfi`) | 1.7123 | 2.7012 | 2.2455 | 1.9983 | 2.4000 |
| Distribución / AFFO de FUNO, por CBFI [D] | 71.4% | 100.0% | 95.6% | 82.7% | 94.0% |
| Inversión en portafolio operativo (`maintenance_capex`) | n.d. | 967.0 (*) | 2,586.3 | 1,492.9 | 2,025.1 |
| Inversión en portafolio operativo / NOI [D] | n.d. | 5.1% (*) | 12.8% | 7.0% | 8.8% |
| Interés neto / deuda al cierre del año previo [D] | n.d. | 6.10% | 6.97% | 8.40% | 7.97% |

- Fuentes [P]: S4T21, S4T22, S4T23, S4T24 y S4T25 (estado de resultados, indicadores y conciliación de FFO).
  FFO y AFFO por CBFI anuales: suma de los cuatro trimestres reportados [D].
- Puente a `historical`: EBITDA - interés neto - minoritario reproduce el FFO reportado en los cinco años (diferencia
  máxima de 0.1 por redondeo) [D].
- 2023: los gastos por intereses excluyen 168.9 de liquidación anticipada de instrumentos, que FUNO tampoco incluye
  en su FFO. NOI 2023: la suma de trimestres da 20,165.1; EBITDA + honorarios da 20,165.2.
- (*) **Dato dudoso, 2022 (se deja como está en la fuente):** el S4T22 es el primero que publica la tabla de
  inversión en portafolio operativo y rotula la columna "Inversión 4T22" (comercial 440.6; industrial 234.5; oficinas
  56.8; otros 235.1; total 967.0), sin decir si es acumulada. Los suplementos 1T22-3T22 no traen la tabla. El 1T23
  rotula "Inversión 1T23" (1,233.5, un solo trimestre); desde el 2T23 el rótulo es "Inversión acumulada al" trimestre:
  1,700.9 (2T23), 2,090.9 (3T23) y 2,586.3 (4T23); 2024 y 2025 también son acumulados del año. **No se pudo confirmar
  con fuente si 967.0 es el año 2022 completo o solo el cuarto trimestre** (revisados el 21-dic-2026 los suplementos
  1T22 a 1T23). Si fuera solo el trimestre, la cifra anual de 2022 sería mayor y no está publicada. 2021: FUNO no
  publicó la serie.
- Inversión en portafolio operativo 2025 por segmento: comercial 785.1; industrial 1,065.3; oficinas 163.4; otros
  11.3. [P] S4T25.
- AFFO - FFO [P] conciliaciones: 2021, 143.4 de utilidad en venta de propiedades; 2022, 873.0 de utilidad en venta
  y 97.2 de utilidad en compra de propiedades (970.2); 2023 y 2024, cero; 2025, 52.3 [D: 9,722.2 - 9,669.9].
- 2025: Fibra NEXT se consolida desde noviembre de 2025 (sección 8).
- Honorarios del asesor de 2020: 860.8. [P] S4T21.

Operativos al cierre de cada año [P] suplementos del 4T:

| | 2021 | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|---|
| ABR total, miles de m² (`gla_m2`) | 10,881.1 | 10,987.3 | 11,063.6 | 11,136.5 | 12,558.6 |
| Ocupación total (`occupancy`) | 92.2% | 93.7% | 95.0% | 95.6% | 95.5% |
| Ocupación comercial | 89.4% | 90.0% | 91.8% | 93.7% | 93.7% |
| Ocupación industrial | 95.7% | 98.0% | 98.5% | 98.2% | 97.7% |
| Ocupación oficinas | 75.4% | 76.8% | 81.7% | 83.7% | 82.9% |
| Ocupación otros | 99.4% | 99.1% | 99.2% | 99.2% | 99.3% |

ABR por segmento al 4T25: comercial 2,984.3; oficinas 1,161.6; otros 869.7; industrial 7,543.0.

## 4. Nueve meses y tercer trimestre de 2026 (lo más reciente reportado), en la misma convención

| MXN mn | 9M25 | 9M26 | Var. | 3T25 | 2T26 | 3T26 | 4T25 |
|---|---|---|---|---|---|---|---|
| Ingresos totales | 22,635.4 | 24,325.7 | +7.5% | 7,525.3 | 7,921.5 | 8,397.0 | 7,873.5 |
| NOI (definición de FUNO) | 16,809.7 | 18,202.6 | +8.3% | 5,581.4 | 5,902.6 | 6,374.2 | 6,079.7 |
| Margen NOI [D] | 74.3% | 74.8% | | 74.2% | 74.5% | 75.9% | 77.2% |
| Honorarios del asesor | 755.3 | 0.0 | | 258.5 | 0.0 | 0.0 | 300.9 |
| EBITDA | 16,054.4 | 18,202.6 | +13.4% | 5,322.9 | 5,902.6 | 6,374.2 | 5,778.8 |
| Gastos por intereses | 9,076.6 | 8,800.9 | | 2,951.7 | n.d. | 2,952.5 | n.d. |
| Ingresos por intereses | 196.5 | 566.3 | | 36.2 | n.d. | 115.1 | n.d. |
| Interés neto [D] | 8,880.2 | 8,234.6 | -7.3% | 2,915.5 | n.d. | 2,837.3 | n.d. |
| Participación no controladora en el FFO | 53.2 | 2,039.3 | | 15.9 | 670.1 | 748.3 | n.d. |
| **FFO reportado** | 7,121.1 | 7,928.7 | +11.3% | 2,391.5 | 2,559.6 | 2,788.6 | 2,548.8 |
| Ajuste NEXT capex de mantenimiento y comisión mercantil | 0.0 | -298.7 | | 0.0 | n.d. | -114.5 | 0.0 |
| Utilidad en venta de propiedades | 44.1 | 82.5 | | 44.1 | 0.0 | 0.0 | 8.2 |
| **AFFO reportado (definición de FUNO)** | 7,165.2 | 7,712.5 | +7.6% | 2,435.6 | 2,477.6 | 2,674.1 | 2,557.0 |
| FFO por CBFI | 1.8708 | 2.0746 | +10.9% | 0.6285 | n.d. | 0.7264 | 0.6690 |
| AFFO por CBFI (definición de FUNO) | 1.8824 | 2.0181 | +7.2% | 0.6400 | n.d. | 0.6966 | 0.6712 |
| Distribución por CBFI devengada | 1.7300 | 1.9398 | +12.1% | 0.6050 | 0.6398 | 0.6800 | 0.6700 |
| Inversión en portafolio operativo | 1,145.4 | 585.8 | | 297.9 | n.d. | 266.3 | n.d. |

- Fuente [P]: S3T26 (indicadores, conciliación de FFO, estado de resultados); S4T25 para el 4T25. Honorarios 3T25 y
  4T25 [D] = NOI - EBITDA. Ajuste NEXT del 3T26 [D] = 2,674.1 - 2,788.6. Inversión del 3T26 [D] = acumulado 9M26 -
  acumulado 6M26.
- Puente 9M26 [D]: 18,202.6 - 8,234.6 - 2,039.3 = 7,928.7. La participación no controladora fue 20.46% del FFO
  consolidado de 9M26 (9,968.0) y 21.16% en el 3T26 [D].
- 1T26: ingresos 8,007.2; NOI 5,925.8; FFO 2,580.5 (reexpresado en el S3T26; el S1T26 publicó 2,478.3); AFFO
  publicado en el S1T26 2,560.8; distribución 0.6200 (92.3% del AFFO del trimestre según FUNO). 2T26: el S2T26
  publicó FFO de 2,572.1 (reexpresado a 2,559.6); distribución 0.6398 (98.6% del AFFO).
- 3T26: distribución de 0.6800 por CBFI (2,610.4 mn; 97.6% del AFFO del trimestre), 70% resultado fiscal y 30%
  reembolso de capital, pagada el 9-nov-2026. Distribución de 9M26 / AFFO de 9M26 por CBFI: 96.1% [D].
- Inversión en portafolio operativo 9M26 por segmento: comercial 238.8; industrial 298.6; oficinas 31.5; otros 16.8
  (3.2% del NOI de 9M26 [D]).
- Otros renglones 9M26: utilidad neta consolidada 15,120.8 (controladora 11,666.2; no controladora 3,454.6); ajuste
  a valor razonable de propiedades de inversión e inversiones 5,344.8; provisión del plan de compensación 342.9;
  amortización de comisiones bancarias 167.5. [P] EF3T26.
- Ingresos por rentas del 3T26 por segmento: comercial 2,964.3; industrial 2,922.5; oficinas 777.5; otros 831.1;
  total 7,495.4. Ingresos de propiedades 9M26: 22,008.7 (9M25: 20,467.1). [P] S3T26.
- Mismas propiedades, 3T26 contra 3T25: ingresos +10.2% (comercial +7.3%, industrial +7.7%, oficinas +4.0%, otros
  +42.4% por rentas variables); renta por m² +9.4% (total 208.1 a 227.8); ocupación 95.1% a 95.0%. [P] S3T26.
- Últimos doce meses al 30-sep-2026 (4T25 + 9M26) [D]: ingresos 32,199.2; NOI 24,282.3; EBITDA 23,981.4; FFO
  10,477.5; AFFO de FUNO 10,269.5; FFO por CBFI 2.7436; AFFO por CBFI 2.6893. El 4T25 todavía trae honorarios del
  asesor (300.9).
- Próximo reporte (4T26): tentativamente 25-feb-2027. [P] S3T26.

## 5. Balance y flujo de efectivo

| MXN mn | dic-21 | dic-22 | dic-23 | dic-24 | dic-25 | sep-26 |
|---|---|---|---|---|---|---|
| Propiedades de inversión (`investment_properties`) | 286,470.3 | 300,989.6 | 312,270.9 | 327,172.6 | 373,117.0 (a) | 386,765.7 |
| Efectivo (`cash`) | 6,739.5 | 6,887.1 | 2,826.6 | 4,518.6 | 13,721.8 | 4,365.5 |
| Préstamos CP + LP (`total_debt`) | 136,026.2 | 139,439.1 | 128,555.6 | 148,657.3 | 150,862.5 (b) | 155,073.1 |
| Patrimonio de la controladora (`equity`) | 165,630.3 | 179,927.9 | 188,037.4 | 186,345.2 | 202,423.0 | 195,031.7 |
| Participación no controladora (`minority_equity`) | 5,309.5 | 6,223.1 | 6,725.2 | 1,433.8 | 47,084.9 | 53,576.3 |
| CBFIs en circulación, mn (`cbfis`) | 3,800.0 | 3,779.0 | 3,807.3 | 3,809.0 | 3,810.65 | 3,838.82 |
| Patrimonio de la controladora por CBFI [D] | 43.59 | 47.61 | 49.39 | 48.92 | 53.12 | 50.81 |

- (a) 360,758.4 de propiedades de inversión + 12,358.7 de "activo disponible para la venta" (Samara, Midtown Jalisco
  y Montes Urales 620, entregados el 1-ene-2026 como pago de la internalización, sin efectivo).
  (b) Préstamos 10,091.5 (CP) + 138,914.6 (LP) + 1,856.4 de pasivos relacionados con ese activo.
- Fuentes [P]: balances de S4T21-S4T25 y EF3T26.
- Balance al 30-sep-2026 [P] EF3T26: efectivo 4,365.5 y efectivo restringido 153.6; propiedades de inversión
  386,765.7 (inversión terminada 374,543.9; en construcción 7,539.0; reservas territoriales 1,504.9; derechos de
  arrendamiento operativo 3,177.9); activos financieros de propiedades 255.4 (CP) + 1,812.7 (LP); inversiones en
  asociadas 11,560.3 (Torre Mayor 70%: 5,494.2; Torre Diana 50%: 3,335.6; Antea 40%: 2,626.0; otras 104.5); total
  activo 418,611.5; préstamos CP 11,257.4 + LP 143,815.7; derivados: activo 50.7 + 4.7, pasivo 3,847.8;
  contraprestación Helios por pagar 444.5; cuentas por pagar por adquisición de propiedades 683.1; total pasivo
  170,003.6; patrimonio total 248,607.9.
- **Deuda neta reportada al 30-sep-2026:** 11,257.4 + 143,815.7 - 4,365.5 = **150,707.6** [D]. No incluye el
  efectivo restringido, los derivados (pasivo neto de 3,792.4), la contraprestación Helios ni las cuentas por pagar
  por adquisiciones. Con saldos insolutos (sin restar costos de transacción por 1,309.2) la deuda es 156,382.2.
- **Puente a `market.net_debt` (hechos entre el 30-sep y el corte del 18-dic-2026):**

| Concepto | MXN mn | Fuente |
|---|---|---|
| Préstamos de corto y largo plazo al 30-sep-2026 | 155,073.1 | [P] EF3T26 |
| - Efectivo al 30-sep-2026 | -4,365.5 | [P] EF3T26 |
| = Deuda neta reportada al 30-sep-2026 | 150,707.6 | [D] |
| + Distribución del 3T26 a tenedores de FUNO, pagada el 9-nov-2026 (0.6800 x 3,838,823,784) | 2,610.4 | [P] AD3T26, S3T26 |
| + Recompras de CBFIs de FUNO del 1-oct al 18-dic-2026 | 0.0 | [P] BMV: sin avisos de recompra de FUNO desde el 14-feb-2025 |
| **= `market.net_debt`** | **153,318.0** | [D] |

  La deuda en dólares sigue al tipo de cambio del balance (17.8413; sección 6). El puente no incluye el flujo de
  operación, las inversiones ni los movimientos de deuda posteriores al 30-sep (no reportados), ni lo siguiente.
- **Fibra NEXT frente a sus propios tenedores, del 1-oct al 18-dic-2026 (no está en el puente):** distribución del
  3T26 de 1.6500 por CBFI sobre 405,283,482 CBFIs = 668.7 mn, pagada el 9-nov-2026 ([P] aviso de derechos BMV
  `fibderec_1601914`); recompras de CBFIs de NEXT: el remanente de su fondo pasó de 1,999.2 mn (aviso del 30-sep) a
  1,960.3 mn (aviso del 18-dic), 38.9 mn de uso neto [D] ([P] avisos BMV `recofib_1592406` y `recofib_1613561`). Son
  pagos a tenedores de Fibra NEXT, que en el balance de FUNO son participación no controladora (53,576.3 en libros
  al 30-sep, que tampoco se ajusta); el paquete no tiene cuánto de esos pagos, si algo, recibió FUNO.
- **Fibra NEXT, patrimonio al 30-sep-2026** [P] SN3T26 (balance y lámina de estructura): patrimonio de la
  controladora de Fibra NEXT (Fid. 7401) 49,131.3; patrimonio total 120,190.6 (el de NEXT Properties, Fid. 2401, que
  Fibra NEXT consolida). Estructura según ese documento: FUNO alrededor de 60% de NEXT Properties y Fibra NEXT
  alrededor de 40%; "Participación no controladora en el balance de Fibra NEXT (Participación de FUNO en NEXT
  Properties): Ps. $71 mil millones (~60% del patrimonio total de Ps. $120 mil millones)"; "e-Group mantiene ~61% de
  los CBFIs de Fibra NEXT". En el balance consolidado de FUNO la participación no controladora es 53,576.3; FUNO no
  publica su composición (sección 15).
- Movimiento de propiedades de inversión en 9M26 [P] EF3T26: adquisiciones Atlas 2,487.6, Saturno 9,680.6, Calopark
  745.0 y Triple Home Run 3,065.2; construcción y mejoras 4,685.3; ajuste a valor razonable 5,763.7.
- Flujo de efectivo 9M26 [P] EF3T26: flujo de operación 16,770.4; inversión en desarrollo 3,891.3; anticipos y
  adquisiciones 7,455.9; venta de propiedades 352.0; pago Helios 249.1; préstamos obtenidos 26,060.0 y pagados
  23,116.2; intereses pagados 8,400.7; distribuciones pagadas 9,354.0 (a tenedores de FUNO 7,371.7: 2,553.1 el
  9-feb, 2,362.6 el 11-may y 2,456.0 el 10-ago; el resto a la participación no controladora); recompra de CBFIs
  30.3 (de Fibra NEXT sobre sus propios CBFIs: está en la columna de participación no controladora del estado de
  cambios en el patrimonio y en el flujo de efectivo de NEXT, [P] EF3T26, SN3T26; FUNO no recompró CBFIs propios en
  9M26). Operaciones sin efectivo: propiedades 3,822.2, préstamos 1,887.9, patrimonio -5,710.1.
- CBFIs: en el 2T26 se liberaron 28,173,932 del plan de compensación; sin recompras ni liberaciones en 1T26 y 3T26.
  Reserva de recompra: 52,071,884 CBFIs (1,521.0 mn). [P] S2T26, S3T26, EF3T26. Después del 30-sep-2026: sin avisos
  de recompra en la BMV; 3,838,823,784 CBFIs en el aviso de derechos del 29-oct-2026 [P] AD3T26. El paquete no tiene
  un conteo de CBFIs posterior al 6-nov-2026.
- "Otros activos netos" del motor (patrimonio + minoritario + deuda - propiedades - efectivo) [D]: 13,531.6 al
  cierre de 2025 (el motor lo mantiene constante); 12,549.9 al 30-sep-2026.

## 6. Deuda: moneda, tasa, vencimientos, coberturas y apalancamiento

**Por moneda (saldos insolutos al 30-sep-2026, antes de coberturas)** [P] EF3T26, nota de préstamos:

| | Moneda original | MXN mn al tipo del balance (17.8413) | MXN mn al FIX del corte (20.0927) [D] |
|---|---|---|---|
| Deuda en pesos (incluye UDI) | MXN 74,467.7 mn | 74,467.7 (47.6%) | 74,467.7 |
| Deuda en dólares | USD 4,591.3 mn | 81,914.5 (52.4%) | 92,251.3 |
| Total, saldos insolutos | | 156,382.2 | 166,719.0 |
| Costos de transacción | | -1,309.2 | |
| Préstamos en balance | | 155,073.1 | |

- La deuda en dólares vale 10,336.8 más al FIX del corte que en el balance [D: 4,591.285 x (20.0927 - 17.8413)].
  Los swaps de moneda cubren USD 1,075 mn de principal; sin ese tramo, USD 3,516.3 mn x 2.2514 = 7,916.6 [D].
- Después de coberturas, según FUNO: 60% pesos / 40% dólares; 65% tasa fija / 35% variable; 91% no garantizada / 9%
  garantizada; vida promedio 7.1 años; costo promedio ponderado 7.93% (con coberturas). [P] S3T26.
- Ingresos: 79.7% en pesos / 20.3% en dólares; en el segmento industrial (Fibra NEXT) 34% de los ingresos es en
  dólares. [P] S3T26, FD26.

**Emisiones y créditos (saldo insoluto al 30-sep-2026; miles de la moneda original)** [P] EF3T26, nota de préstamos
(la tabla es una imagen en el PDF; las sumas por moneda se verificaron):

| Emisor / instrumento | Tasa | Vencimiento | Saldo |
|---|---|---|---|
| FUNO, bono USD | 4.87% | ene-2030 | USD 380,503 |
| FUNO, bono USD | 7.70% | ene-2032 | USD 346,001 |
| FUNO, bono USD | 7.38% | feb-2034 | USD 300,100 |
| FUNO, bono USD | 8.25% | ene-2037 | USD 54,026 |
| FUNO, bono USD | 6.95% | ene-2044 | USD 338,800 |
| FUNO, bono USD | 6.39% | ene-2050 | USD 380,139 |
| NEXT, bono USD | 4.87% | ene-2030 | USD 387,497 |
| NEXT, bono USD | 7.70% | ene-2032 | USD 409,781 |
| NEXT, bono USD | 7.38% | feb-2034 | USD 299,900 |
| NEXT, bono USD | 6.95% | ene-2044 | USD 350,000 |
| NEXT, bono USD | 6.39% | ene-2050 | USD 437,500 |
| NEXT, Citi | SOFR + 0.80% | dic-2026 | USD 145,000 |
| NEXT, BBVA Titán | SOFR + 1.95% | sep-2029 | USD 750,000 |
| NEXT, BBVA Atizapán II | SOFR + 2.35% | may-2029 | USD 12,038 |
| FUNO 17 | 9.20% | nov-2027 | MXN 4,799,600 |
| FUNO 25L | TIIE de fondeo + 1.25% | may-2028 | MXN 3,700,000 |
| FUNO 21X | 8.98% | oct-2028 | MXN 2,900,000 |
| FUNO 13U (UDI) | 5.09% real | nov-2028 | MXN 3,760,674 |
| FUNO 26V | TIIE de fondeo + 0.85% | ago-2029 | MXN 3,200,000 |
| FUNO 25-2L | 11.36% | may-2032 | MXN 9,000,000 |
| FUNO 23L | 11.30% | feb-2033 | MXN 4,970,000 |
| FUNO 26-2V | 10.81% | jul-2036 | MXN 5,800,000 |
| FUNO, Inbursa (hipotecario Portal Norte) | TIIE + 2.60% | jun-2030 | MXN 1,500,000 |
| FUNO, BBVA (hipotecario Mitikah, Fid. 2584) | TIIE de fondeo + 1.99% | ago-2030 | MXN 7,897,230 |
| FUNO, BBVA I y II (quirografarios) | TIIE de fondeo + 0.80% | oct-2026 | MXN 100,000 y 1,950,000 |
| FUNO, Santander I (quirografario) | TIIE de fondeo + 0.75% | nov-2026 | MXN 2,800,000 |
| FUNO, Banorte I (quirografario) | TIIE de fondeo + 0.78% | dic-2026 | MXN 350,000 |
| FUNO, crédito Apolo | TIIE de fondeo + 1.95% | sep-2030 | MXN 10,000,000 |
| NEXT, Metlife (Doña Rosa) | 11.58% | dic-2028 | MXN 729,390 |
| NEXT, BBVA Atizapán I | TIIE + 1.85% | may-2029 | MXN 963,000 |
| NEXT, BBVA Tultepark II | TIIE + 1.85% | may-2029 | MXN 722,250 |
| NEXT, BBVA Tultipark V | TIIE de fondeo + 2.20% | ago-2030 | MXN 3,000,000 |
| NEXT, Bancomext (Júpiter) | TIIE + 1.35% | feb-2031 | MXN 1,817,024 |
| NEXT, Banorte Santín I / III / II | variable (con swaps de tasa; sobretasa n.d. en el paquete) | mar-2031 / ago-2036 / jun-2037 | MXN 481,120 / 298,909 / 498,545 |
| NEXT, BBVA I (quirografario) | n.d. en el paquete | oct-2026 | MXN 1,450,000 |
| NEXT, Santander I (quirografario) | n.d. en el paquete | nov-2026 | MXN 1,780,000 |

Subtotales: bonos USD de FUNO 1,799.6 mn; bonos USD de NEXT 1,884.7 mn; créditos USD de NEXT 907.0 mn. Corto plazo
bruto 11,507.5; largo plazo bruto 144,874.8. Los quirografarios con vencimiento oct-dic 2026 suman MXN 8,430.0 mn
y USD 145 mn [D]; el paquete no tiene su pago o refinanciamiento (sección 15).

**Perfil de vencimientos, % de la deuda con coberturas** [P] S3T26:

| Plazo | Pesos | Dólares | Tasa fija | Tasa variable |
|---|---|---|---|---|
| Corto plazo (0-12 meses) | 5.6% | 1.6% | 0.2% | 7.1% |
| 13-24 meses | 6.0% | 0.0% | 3.3% | 2.7% |
| 25-36 meses | 8.1% | 8.6% | 15.3% | 1.4% |
| 37-48 meses | 10.5% | 5.6% | 9.2% | 6.9% |
| 49 meses o más | 30.1% | 23.9% | 37.0% | 17.0% |

**Coberturas** [P] EF3T26, nota de instrumentos financieros derivados:

- Swaps de moneda (principal): nocional USD 1,075 mn (MXN 20,899.0 mn pactados). USD 275 mn del bono 2030 a 20.6700;
  bono 2050: USD 200 mn a 19.9900, USD 200 mn a 17.1500, USD 100 mn a 16.8675 y USD 300 mn a 20.3339 promedio.
  Valor razonable: -3,767.9.
- Swaps de tasa: nocional MXN 17,805.8 mn. Titán: USD 720 mn a fija de 5.98% y USD 30 mn a 5.55% (vencen sep-2027);
  Mitikah: MXN 3,000 mn a 8.81% / 8.29% más sobretasa (nov-2028); Atizapán: MXN 1,000 mn a 9.12% / 8.55% más
  sobretasa; Santín: MXN 1,308 mn a 7.69% / 7.87% / 8.30% más sobretasa. Valor razonable: -24.5.

**Apalancamiento y liquidez reportados** [P] suplementos:

| | 2021 | 2022 | 2023 | 2024 | 2025 | 1T26 | 2T26 | 3T26 | Límite |
|---|---|---|---|---|---|---|---|---|---|
| LTV regulatorio (CNBV) | 43.1% | 41.5% | 38.2% | 42.1% | 36.6% | n.d. | n.d. | 37.4% | <= 50% |
| Índice de cobertura de servicio de deuda (CNBV) | 3.0x | 1.2x | 1.11x | 1.2x | 2.6x | n.d. | n.d. | 2.21x | >= 1.0x |
| LTV de los bonos (covenant) | 43.5% | 43.1% | 40.1% | 42.5% | 37.8% | 38.7% | 38.1% | 38.7% | <= 60% |
| Deuda total del suplemento (saldos insolutos) | n.d. | 140,419.2 | 129,469.1 | 149,279.8 | 152,011.3 | 151,657.9 | 148,876.2 | 156,382.2 | |

- 3T26, otros covenants: deuda garantizada 3.5% (<= 40%); cobertura de servicio de deuda 2.03x (>= 1.5x); activos
  no gravados 251.4% (>= 150%). Componentes del índice CNBV: activos líquidos 9,289.9; utilidad de operación
  16,691.1; líneas de crédito disponibles 39,965.3; servicio de deuda 23,517.7; capex 6,339.4.
- Líneas revolventes comprometidas: FUNO, renovada el 11-may-2026, MXN 11,500 mn + USD 300 mn a may-2031; NEXT,
  USD 700 mn a may-2031. [P] S2T26, S3T26.
- Calificaciones: Moody's Baa3 (estable) y Fitch BBB- (estable) en escala global; AAA(mex) de Fitch y HR AAA en
  escala nacional. [P] FD26.
- FD26, pro forma del canje de notas de NEXT de oct-2026: vida promedio 7.9 años y costo 7.95% (contra 7.1 años y
  7.93% del S3T26); vencimientos: menos de 1 año 6.0%, 2 años 16.8%, 3 años 16.1%, 4 años 1.2%, 5-10 años 35.6%,
  10-30 años 17.0%.

## 7. Portafolio al 30-sep-2026

Total [P] S3T26: ABR 12,945.2 mil m² (2T26: 12,499.1; 3T25: 11,156.4), 616 propiedades (637 operaciones), ocupación
95.6%, plazo promedio remanente 3.6 años, renta promedio MXN 211.9 por m² al mes (2T26: 205.0).

| Segmento | ABR (miles m²) | % de la renta fija anualizada | Ocupación | Plazo (años) |
|---|---|---|---|---|
| Comercial | 2,905.5 | 35.9% | 94.1% | 4.2 |
| Industrial (Fibra NEXT) | 8,195.6 | 43.3% | 97.8% | 3.4 |
| Oficinas | 1,035.5 | 13.5% | 79.7% | 3.4 |
| Otros | 808.6 | 7.3% | 99.3% | 4.5 |

- Industrial incluye 184.3 mil m² "in service" (60.8% ocupados). La ocupación de oficinas bajó por la salida de un
  banco en Polanco (82.9% al 4T25).

| Subsegmento (tabla de NOI a nivel propiedad) | ABR (miles m²) | Ocupación | Renta MXN/m²/mes | NOI propiedad 3T26 | NOI propiedad 2T26 |
|---|---|---|---|---|---|
| Fashion mall | 715.0 | 93.3% | 500.9 | 910.0 | 905.2 |
| Regional center | 2,007.8 | 94.1% | 317.8 | 1,724.3 | 1,668.1 |
| Stand alone | 161.4 | 99.5% | 164.3 | 71.9 | 70.6 |
| Oficinas | 1,056.8 | 79.5% | 415.1 | 760.0 | 762.2 |
| Otros | 808.6 | 99.3% | 350.9 | 624.5 | 475.7 |
| Industrial | 8,011.3 | 97.8% | 126.7 | 2,785.6 | 2,571.6 |
| Total | 12,760.9 | 95.6% | 211.9 | 6,876.2 | 6,453.4 |

- Peso en el NOI a nivel propiedad del 3T26 [D]: comercial 39.3%; industrial 40.5%; oficinas 11.1%; otros 9.1%.
  Esta tabla excluye los 184.3 mil m² "in service" y clasifica 21.3 mil m² en oficinas que la tabla por segmento
  pone en comercial (por eso el ABR difiere) [D].
- **Diferenciales de renovación (nominales; entre paréntesis, sobre inflación)** [P] S1T26, S2T26, S3T26:

| | 1T26 | 2T26 | 3T26 |
|---|---|---|---|
| Industrial, contratos en MXN | +11.4% (+8.2 pp) | +12.2% (+8.4 pp) | +17.7% (+14.0 pp) |
| Comercial, MXN | +7.2% (+4.0 pp) | +4.7% (+0.9 pp) | +9.6% (+5.9 pp) |
| Oficinas, MXN | +23.7% (+20.5 pp) | +5.9% (+2.1 pp) | +10.6% (+6.8 pp) |
| Otros, MXN | +5.3% (+2.2 pp) | +7.3% (+3.5 pp) | n.d. |
| Industrial, USD | +14.7% (+11.5 pp) | +5.1% (+2.2 pp) | sin renovaciones |
| Comercial, USD | +1.2% (-2.0 pp) | +15.6% (+12.7 pp) | +6.5% (+3.5 pp) |
| Oficinas, USD | -10.5% (-13.7 pp) | +2.6% (-0.3 pp) | sin renovaciones |

- Vencimientos de contratos, % de la renta fija anualizada: 2026 5.1%; 2027 15.6%; 2028 14.3%; 2029 17.0%; 2030 en
  adelante 39.0%; estatutarios 9.0%. [P] S3T26.
- Geografía: 79% de los ingresos viene de Estado de México (33%), Ciudad de México (25%), Jalisco, Nuevo León y
  Quintana Roo. [P] S3T26.
- Fibra NEXT al 30-sep-2026 [P] FD26: 8.2 mn m² (8.7 mn con desarrollos); 79% logística / 21% manufactura; renta
  promedio MXN 126.71 por m² contra MXN 171.66 de mercado según CBRE (citado por la emisora); 53% de las rentas vence
  de aquí a 2029; retención 91%; EBITDA anualizado USD 598 mn; margen EBITDA 85.6%.

## 8. Desarrollos y transacciones (hechos con fecha)

- **Desarrollos** [P] S3T26, EF3T26: propiedades en construcción 7,539.0 y reservas territoriales 1,504.9 en
  balance. ABR en desarrollo propio de FUNO: 0; Mitikah fase 2 sin fecha. Propiedades "in service" (entregadas, en
  estabilización): El Salto III, Los Reyes, Cancún Park II, Querétaro Park VI y Tultipark V. Fibra NEXT: alrededor de
  550 mil m² en desarrollo con entregas del 4T26 al 1T28 (FD26).
- **Nov-2025, Fibra NEXT:** FUNO aportó su portafolio industrial (182 propiedades, alrededor de MXN 116 mil mn) a
  cambio de 60.7% de NEXT Properties (Fid. 2401); Fibra NEXT (Fid. 7401) aportó el portafolio Júpiter (18 inmuebles,
  alrededor de MXN 32 mil mn) y recursos por 39.3%. FUNO controla y consolida Fibra NEXT por acuerdos contractuales.
  Se traspasó deuda (bonos por USD 1,885 mn; crédito Titán por USD 750 mn). [P] EF2025, EF3T26.
- **1-ene-2026, internalización:** ver sección 9.
- **1T26:** venta de 8 propiedades (portafolio Memorial, 19,312 m²) por MXN 454.0 mn, 1.22 veces su valor en libros.
  Compra de Calopark (alrededor de MXN 710 mn, unos 50,000 m², ocupado al 100%). [P] S1T26.
- **18-mar y 27-abr-2026:** Fibra NEXT anunció una oferta pública de adquisición por Fibra Macquarie (0.420 CBFIs de
  NEXT o MXN 42.00 por certificado) y la mejoró a 0.475 o MXN 47.50 (efectivo máximo MXN 13,255.3 mn). El 29-may-2026
  Fibra Mty concluyó su propia oferta con 80.69% de Fibra Macquarie (81.38% al 30-sep-2026). [P] BMV
  `eventfid_1542056_7401_1`, `eventfid_1551577_7401_1`, `eventfid_1600478_2157_1`.
- **26-jun-2026, Triple Home Run:** 395,843 m² (143,163 estabilizados por MXN 2,891 mn; 252,679 en desarrollo);
  anticipos de obra por 3,107 al 30-sep-2026. [P] S2T26, EF3T26.
- **16-jul-2026, Atlas:** 15 propiedades, 183,461 m², ocupación 99.6%, MXN 2,409 mn, NOI de USD 12.1 mn. [P] S3T26.
- **Ago-sep-2026, deuda:** el 7-ago se colocaron FUNO 26-2V (MXN 4,300 mn, M Bono + 170 pb = 10.81%, jul-2036) y
  FUNO 26V (MXN 3,200 mn, TIIE de fondeo + 85 pb, ago-2029); el 27-ago se prepagaron FUNO 23-3L (1,500), 23-2L (1,700)
  y 16U (4,033.1); el 18-sep se reabrió FUNO 26-2V por MXN 1,500 mn. Prepago parcial del crédito Mitikah: MXN 1,508 mn
  según el S3T26 y MXN 1,470 mn según las notas del EF3T26. [P]
- **30-sep-2026, Saturno (Tultepark II y Tultipark V):** unos 207,000 m² arrendados y 293,000 por desarrollar; valor
  MXN 9,445 mn (1,584 en efectivo; 4,139 en CBFIs de NEXT; 3,722 de deuda asumida); NOI estabilizado de alrededor de
  MXN 1,035 mn (cerca de 9.0% sobre la inversión, cifra de la emisora); MXN 2,100 mn adicionales para Tultipark V.
  Consolida ingresos desde el 4T26. [P] S3T26, EF3T26.
- **26-oct-2026 (posterior al balance):** canje de notas de NEXT por USD 1.1 mil mn (USD 572.7 mn al 6.793% con
  vencimiento 2036; USD 544.4 mn al 7.731% con vencimiento 2056), sin deuda nueva. [P] S3T26, FD26.
- **Ventas anunciadas, sin cierre reportado:** segmento Otros por 1,633.5 (prevista para el 4T26) y comercial por
  1,900.0 (1T27). [P] S3T26.
- Cifras de la emisora sobre las adquisiciones de NEXT en 2026 [P] FD26: USD 1.26-1.3 mil mn a un cap rate combinado
  de 9.16% (Calopark 11.27%; Atlas 8.94%; Triple Home Run 9.32%; Saturno 9.00%).
- **9-nov-2026 (posterior al balance), asamblea de tenedores de Fibra NEXT:** aprobó adquirir los portafolios
  denominados Aquiles, Ulises y Perseo (pagaderos en efectivo, CBFIs de NEXT o deuda asumida), continuar las
  negociaciones para adquirir el Portafolio Áyax, y emitir 500,000,000 de CBFIs de NEXT para suscripción preferente,
  colocaciones o pago de adquisiciones. El resumen de acuerdos no trae montos ni ABR, y NEXT informó el 30-oct-2026
  que difería la declaración de información por no tener aún los datos de la operación. No hay cierre reportado al
  corte. [P] BMV `acuerdot_1603202`, `eventfid_1600681_7401_1`.
- Eventos relevantes en la BMV (consulta del 21-dic-2026): de FUNO, el más reciente es el reporte del 3T26
  (28-oct-2026); de Fibra NEXT, el aviso del 30-oct-2026 sobre el material de su asamblea. No hay ninguno posterior.

## 9. Asesor: comisiones históricas e internalización

- Hasta 2025 FUNO pagaba al asesor 0.5% anual del patrimonio y 3% del valor de las adquisiciones, y a F2 Services
  2% de las rentas cobradas. Los honorarios del asesor en resultados están en la sección 3 (2021-2025) y en la 4
  (9M25, 3T25, 4T25). [P] INT25, EF2025.
- La internalización se acordó en junio de 2025 y surtió efectos el 1-ene-2026. Pago en especie: Samara, Midtown
  Jalisco y Montes Urales 620 (259,936 m²; 60% oficinas, 34% comercial, 6% hoteles); valor bruto 12,358.7, deuda de
  Samara 1,890.7, neto 10,467.9. [P] INT25, EF3T26.
- Cifras de la presentación de junio de 2025 (estimados de la emisora para 2025): honorarios eliminados 1,466.0;
  ahorro de intereses 219.1; NOI cedido -902.2 (cap rate implícito de la contraprestación 7.3%); gasto
  administrativo adicional -360.0; efecto neto +422.9. [P] INT25. En el FD26 la administración cita ahorros netos
  de alrededor de MXN 500 mn anuales.
- En 9M26 el estado de resultados no trae honorarios del asesor (NOI = EBITDA). La nota de partes relacionadas
  registra 60.0 + 49.0 = 109.0 de honorarios en el 1S26 por "servicios sujetos al proceso de internalización en
  curso" y cero en el 3T26. [P] EF3T26.

## 10. Distribuciones por CBFI (devengadas por trimestre)

| MXN | 1T | 2T | 3T | 4T | Año |
|---|---|---|---|---|---|
| 2021 | 0.3283 | 0.3311 | 0.3700 | 0.6829 | 1.7123 |
| 2022 | 0.5049 | 0.5236 | 0.5659 | 1.1068 | 2.7012 |
| 2023 | 0.3891 | 0.5713 | 0.5823 | 0.7028 | 2.2455 |
| 2024 | 0.4030 | 0.5190 | 0.5250 | 0.5513 | 1.9983 |
| 2025 | 0.5550 | 0.5700 | 0.6050 | 0.6700 | 2.4000 |
| 2026 | 0.6200 | 0.6398 | 0.6800 | no declarada | 1.9398 (9M) |

- [P] S3T26 (tabla histórica de distribuciones) y suplementos de cada trimestre.
- Pagadas en los 12 meses previos al corte [P] Yahoo (eventos de dividendo) y suplementos: 0.6700 (6-feb-2026) +
  0.6200 (8-may) + 0.6398 (7-ago) + 0.6800 (6-nov) = 2.6098 [D]. Las fechas son ex-derecho; los pagos fueron el
  9-feb, 11-may, 10-ago y 9-nov-2026. La del 9-nov (3T26; 2,610.4 mn, [P] AD3T26) es la única pagada entre el
  balance y el corte y ya está sumada en `market.net_debt` (sección 5).
- Composición fiscal: 4T25, 0.3440 resultado fiscal y 0.3260 reembolso de capital; 1T26 y 2T26, 100% resultado
  fiscal; 3T26, 70% / 30%. Una FIBRA debe distribuir al menos 95% de su resultado fiscal una vez al año.

## 11. NAV y cap rate que reporta FUNO (no son cálculos de este paquete)

| | 2021 | 2022 | 2023 | 2024 | 2025 | 1T26 | 2T26 | 3T26 |
|---|---|---|---|---|---|---|---|---|
| NAV por CBFI reportado (MXN) | 44.88 | 49.26 | 51.16 | 49.23 | 53.12 | 50.04 | 50.20 | 50.81 |
| Cap rate reportado | 6.8% | 6.9% | 7.3% | 7.4% | 6.8% | 7.2% | 7.0% | 7.1% |

- [P] suplementos de cada periodo (página de NAV y cap rate).
- NAV: hasta el 4T24 FUNO lo calculaba con el patrimonio total (incluida la participación no controladora); desde el
  4T25, solo con el patrimonio de la controladora ("Patrimonio FUNO"). El patrimonio de la controladora por CBFI de
  toda la serie está en la sección 5.
- Cap rate reportado = NOI a nivel propiedad del último trimestre x 4 / propiedades operativas a valor de avalúo.
  3T26: 27,505 / 389,282 (inversión terminada 374,544 + asociadas 11,560 + derechos de arrendamiento 3,178).
  1T26: 26,441 / 366,472. 2T26: 26,119 / 371,106, cifras publicadas en el S2T26, cuya tabla de NOI a nivel propiedad
  traía 6,529.6 para el 2T26 (x 4 = 26,118.4 [D]); el S3T26 muestra 6,453.4 para ese mismo trimestre (sección 7;
  x 4 = 25,813.6 [D]) y no explica la diferencia. Es el cap rate implícito en los avalúos, no el que implica el
  precio del CBFI.
- El motor aplica `valuation.cap_rate` al NOI que proyecta (ingresos x `noi_margin`) para los doce meses siguientes
  a la fecha objetivo; no distingue definiciones de NOI. La historia del paquete (`historical.noi`) y la definición
  de `noi_margin` del modelo base usan el NOI reportado, después del gasto corporativo, no el NOI a nivel propiedad.
  Las dos bases y la razón entre ellas están en la sección 16.3.
- Componentes para quien calcule el cap rate implícito en el precio (el paquete no lo calcula): capitalización
  134,627.6; deuda neta de `market` 153,318.0 (150,707.6 reportada al 30-sep más 2,610.4 de la distribución pagada
  el 9-nov; sección 5); participación no controladora en libros 53,576.3; asociadas 11,560.3; propiedades
  en construcción y reservas 9,043.9; NOI reportado de los últimos doce meses 24,282.3; NOI a nivel propiedad del
  3T26 anualizado 27,505 (incluye la parte de la participación no controladora).

## 12. Estimados y cifras ilustrativas de la administración (FUNO Day, 12-nov-2026)

Son cifras de la emisora, presentadas el 12-nov-2026 y rotuladas como ella las rotuló. Se incluyen como hecho (lo que
dijo la administración y cuándo; convención 4 de la ronda). No son un estimado del organizador ni tienen por qué ser
el tuyo. [P] FD26. Nota común al final de la presentación: "Las cifras ilustrativas, los rangos y los objetivos no
constituyen una proyección o guía de resultados".

**(a) Estimados 2026 de la administración** (FD26, páginas 5, 8 y 13; estas láminas no llevan el rótulo de "cifras
ilustrativas"):

| FUNO consolidado | 2026E | Texto de la presentación |
|---|---|---|
| Ingresos totales | alrededor de MXN 33 mil mn | "~Ps. $33 mil millones Ingresos Totales 2026E" (pág. 8) |
| FFO por CBFI (MXN) | alrededor de 2.9 | "~Ps. $2.9 FFO por CBFI 2026E" (pág. 8) |
| Distribución por CBFI (MXN) | alrededor de 2.70 | "~Ps. $2.7 Distribución por CBFI 2026E" (pág. 8); "Se proyecta una distribución récord de Ps. $2.70 por CBFI para 2026" y nota "Distribución anual estimada por CBFI para 2026" (pág. 13); "Incluye una distribución anual estimada de Ps. $2.70 por CBFI para 2026" (pág. 5) |

- Una distribución de 2.70 en 2026 implicaría 0.7602 en el 4T26 [D: 2.70 - 1.9398]; la del 4T26 no está declarada
  al corte (sección 10).
- Reportado en 9M26 (secciones 4 y 10): ingresos totales 24,325.7; distribuciones devengadas 1.9398 por CBFI.

**(b) Cifras ilustrativas 2027E y 2030E** (FD26, páginas 59 y 60, que la emisora rotula: "Cifras ilustrativas; no
constituyen una proyección o guía de resultados"):

| | 2027E | 2030E |
|---|---|---|
| FUNO: ABR (mn m²) | 13.6 | alrededor de 18 |
| FUNO: propiedades (MXN mil mn) | 429.9 | alrededor de 600 |
| FUNO: NOI (MXN mil mn) | 28.5 | alrededor de 42 |
| FUNO: FFO por CBFI (MXN) | 3.05 - 3.20 | alrededor de 4.0 - 4.5 |
| NEXT: ABR (mn m²) | 8.8 | alrededor de 15 |
| NEXT: propiedades (MXN mil mn) | 193.3 | alrededor de 340 |
| NEXT: NOI (MXN mil mn) | 12.8 | alrededor de 25 |
| NEXT: FFO por CBFI (MXN) | 6.5 - 7.0 | alrededor de 9 - 10 |

- Objetivos declarados: deuda / activos de 35% en FUNO; en NEXT, LTV cercano a 35% y deuda neta / EBITDA de 4.5 a
  5.5 veces; rendimiento sobre costo objetivo de 10% en desarrollos.
- NEXT: cartera de adquisiciones en análisis de unos 6.2 mn m² (USD 6.3 mil mn; cap rate objetivo 7.5%-8.5% o más;
  12 cartas de intención); reserva territorial en exclusiva de 24 mn m² (12 mn m² de ABR potencial).

## 13. Múltiplos observados (referencia)

**Todos son sobre cifras ya reportadas (último año o últimos doce meses), ninguno sobre los próximos doce meses.**
El motor aplica `affo_yield_target` y `cap_rate` a cifras de los doce meses siguientes a la fecha objetivo, y con
el AFFO del motor, no con el de FUNO (sección 2). Base de `cap_rate` y de `payout_affo` en el motor: secciones 16.3
y 16.4.

FUNO, base último año: precio de cierre de diciembre / cifras reportadas de ese año [D]:

| | 2021 | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|---|
| Precio / FFO por CBFI | 9.2x | 9.4x | 13.0x | 8.6x | 10.7x |
| AFFO por CBFI (definición de FUNO) / precio | 11.1% | 11.8% | 7.7% | 11.7% | 9.4% |
| Distribución devengada / precio | 7.9% | 11.7% | 7.4% | 9.7% | 8.9% |
| Precio / NAV reportado | 0.48x | 0.47x | 0.60x | 0.42x | 0.51x |
| Precio / patrimonio de la controladora por CBFI | 0.50x | 0.48x | 0.62x | 0.42x | 0.51x |

FUNO al corte (35.07) [D]:

| | Base | Valor |
|---|---|---|
| Precio / FFO por CBFI | últimos doce meses (4T25 + 9M26 = 2.7436) | 12.8x |
| Precio / FFO por CBFI | 3T26 x 4 (2.9056) | 12.1x |
| AFFO por CBFI (definición de FUNO) / precio | últimos doce meses (2.6893) | 7.7% |
| AFFO por CBFI (definición de FUNO) / precio | 3T26 x 4 (2.7864) | 7.9% |
| Distribución / precio | pagada en los últimos doce meses (2.6098) | 7.4% |
| Distribución / precio | 3T26 x 4 (2.72) | 7.8% |
| Precio / NAV reportado | 30-sep-2026 (50.81) | 0.69x |

Pares, con precios de cierre del 2026-12-18 ([P] Yahoo Finance chart API) y cifras de sus reportes del 3T26 ([P] BMV):

| Par | Precio | Dato reportado y base | Múltiplo [D] |
|---|---|---|---|
| Fibra Prologis (FIBRAPL14) | MXN 86.80 (USD 4.32 al FIX) | FFO por CBFI, últimos doce meses: USD 0.2372 | 18.2x |
| | | AFFO por CBFI, últimos doce meses: USD 0.1821 | 4.2% |
| | | Distribuciones pagadas en doce meses: MXN 2.9108 | 3.4% |
| | | Guía 2026 de la emisora: FFO USD 0.24-0.25; distribución USD 0.17 | 3.9% (distribución) |
| Fibra Macquarie (FIBRAMQ12) | MXN 44.00 | FFO por certificado 3T26 x 4: 0.8046 x 4 | 13.7x |
| | | AFFO por certificado, últimos doce meses: 2.5796 | 5.9% |
| | | Guía de distribución 2026: MXN 2.45 | 5.6% |
| Fibra Mty (FMTY14) | MXN 16.58 | FFO por CBFI 3T26 x 4: 0.245 x 4 | 16.9x |
| | | AFFO por CBFI 3T26 x 4: 0.214 x 4 | 5.2% |
| | | Distribuciones pagadas en doce meses: MXN 1.0167 | 6.1% |
| | | Valor en libros por CBFI: 13.57 | 1.22x |
| | | Cap rate implícito que reporta la emisora (3T26) | 7.1% en libros / 6.8% a valor de empresa |
| Fibra Danhos (DANHOS13) | MXN 28.38 | AFFO por CBFI, últimos doce meses: 3.04 | 10.7% |
| | | Distribución: 0.45 por trimestre (1.80 anual; 62% del AFFO) | 6.3% |
| Fibra NEXT (NEXT25) | MXN 97.43 | Distribuciones 4T25-3T26: 1.3128 + 1.4183 + 1.5455 + 1.6500 = 5.9266 | 6.1% |

- Fuentes de pares [P]: `https://www.bmv.com.mx/docs-pub/eventfid/` + `eventfid_1596886_1721_1.pdf` (Fibra Prologis),
  `eventfid_1597256_1622_1.pdf` y `eventfid_1597247_1622_1.pdf` (Fibra Macquarie), `eventfid_1600478_2157_1.pdf`
  (Fibra Mty), `eventfid_1597214_17416-3_1.pdf` (Fibra Danhos); Fibra NEXT: FD26.
- Cada emisora define su AFFO a su manera; los rendimientos de AFFO no son estrictamente comparables entre sí ni
  con el AFFO del motor. Fibra Macquarie cotiza con 81.38% en manos de Fibra Mty (poco flotante).
- Fibra NEXT, CBFIs en circulación: 405.9 mn al 30-sep-2026 ([P] SN3T26); 405,283,482 con derecho a la distribución
  del 9-nov-2026 ([P] `fibderec_1601914`); 429,045,420 en los avisos de recompra del 23-nov al 18-dic-2026 ([P]
  `recofib_1613561`). El SN3T26 prevé emitir 41.4 mn de CBFIs como parte del pago de Saturno (21 mn en el 4T26 y 20 mn
  antes del 4T27; 447.3 mn pro forma). Con 429.045 mn la capitalización al corte es 41,801.9 [D: 97.43 x 429.045420].

## 14. Referencias sectoriales de terceros

- Damodaran, enero de 2026 (actualización del 5-ene-2026), industria "R.E.I.T." [P] `betaemerg.xls` y
  `betaGlobal.xls` (pages.stern.nyu.edu/~adamodar): emergentes, 208 empresas, beta 0.448, deuda/capital 57.3%, beta
  desapalancada 0.313, corregida por caja 0.322; global, 643 empresas, beta 0.565, deuda/capital 80.1%, desapalancada
  0.354, corregida por caja 0.362.
- Tasa libre de riesgo, primas de riesgo y M Bono: `rondas/A1/supuestos_macro.yaml` y `rondas/A1/mercado_al_corte.md`.

## 15. Lo que el paquete NO tiene

`[DATO PENDIENTE]`:

1. **Fibra NEXT:** su suplemento del 3T26 (SN3T26) solo se usó para el número de CBFIs, el patrimonio y la
   estructura (sección 5). Faltan la participación exacta de FUNO al corte, si FUNO posee CBFIs de Fibra NEXT, el
   detalle de desarrollos por proyecto y los montos de las adquisiciones aprobadas el 9-nov-2026 (sección 8).
2. **Composición de la participación no controladora** de FUNO (53,576.3 en libros) según la propia FUNO, y su saldo
   después de las distribuciones y recompras de Fibra NEXT de oct-dic 2026 (sección 5).
3. **CBFIs de FUNO al corte:** no hay avisos de recompra y el aviso de derechos del 29-oct-2026 trae el mismo número
   del balance; no hay un conteo publicado posterior al 6-nov-2026 (liberaciones del plan de compensación incluidas).
4. **Deuda y caja posteriores al 30-sep-2026:** pago o refinanciamiento de los quirografarios que vencían de octubre
   a diciembre de 2026, uso de líneas revolventes y saldos después del canje de notas de NEXT.
5. **Cierre de las ventas anunciadas** (Otros por 1,633.5 en el 4T26; comercial por 1,900.0 en el 1T27).
6. **Inversión en portafolio operativo de 2021** y confirmación de si los 967.0 de 2022 son el año completo o solo
   el 4T22 (dato dudoso; sección 3 y encabezado del modelo base).
7. **Capex de mantenimiento como lo definiría FUNO para todo el portafolio:** solo se reporta el ajuste de NEXT
   (298.7 en 9M26, junto con la comisión mercantil); tampoco hay desglose entre mantenimiento, mejoras a inquilinos
   y comisiones de arrendamiento.
8. **NOI y rentas por moneda y por segmento:** solo se conoce la mezcla total (79.7% pesos / 20.3% dólares) y que
   34% de los ingresos industriales es en dólares.
9. **Datos de mercado inmobiliario de terceros:** absorción, vacancia y rentas por mercado industrial; cap rates de
   transacciones comparables (CBRE, JLL, AMEFIBRA). El paquete solo trae los cap rates que la emisora y sus pares
   reportan.
10. **Resultados del 4T26** (tentativamente el 25-feb-2027) y **distribución del 4T26** (no declarada al corte).
11. **Costo marginal de la deuda al corte** (la última colocación observada es la de ago-sep-2026, sección 8).
12. **Pares:** NAV por CBFI de Fibra Prologis, Fibra Macquarie y Fibra Danhos; FFO y AFFO de los últimos doce meses
    de Fibra Mty (solo 3T26 anualizado); ningún múltiplo sobre próximos doce meses.
13. **Avalúo independiente:** el informe del valuador y sus supuestos (tasas de descuento y de capitalización por
    segmento) no son públicos; solo el cap rate agregado de la sección 11.

## 16. Mecánica del motor fibra (hechos del código, comprobados)

Todo lo de esta sección describe cómo calcula `tools/modelo/fibra.py`. Se comprobó el 2026-12-22 corriendo copias de
`modelo_base.yaml` llenas con valores de prueba (fuera del repositorio) y moviendo un campo a la vez; las cifras de
esta sección que no dependen de los valores de prueba llevan [D]. No hay aquí ningún valor de juicio: los valores de
prueba no se publican.

### 16.1 Identidades de cada año proyectado

Saldos de cierre; "inicial" = cierre del año anterior (el primero, 2026E, parte de `historical` 2025); m =
`minority_pct_ffo` del año.

- Interés neto = `cost_of_debt` x deuda inicial - `cash_yield` x caja inicial.
- FFO consolidado = EBITDA - interés neto. FFO atribuible = FFO consolidado x (1 - m).
- Capex de mantenimiento = NOI x `maintenance_capex_pct_noi`.
- AFFO = (FFO consolidado - capex de mantenimiento) x (1 - m).
- Distribución a tenedores = AFFO x `payout_affo` (cero si el AFFO es negativo). Distribución a la participación no
  controladora = (FFO consolidado - capex de mantenimiento) x m x `payout_affo` (cero si es negativa).
- Propiedades = inicial x (1 + `property_revaluation`) + `development_capex` + capex de mantenimiento.
- Caja = inicial + FFO consolidado - capex de mantenimiento - `development_capex` - distribución a tenedores
  - distribución a la participación no controladora + `debt_change` + `equity_issuance`.
- Deuda = inicial + `debt_change`.
- Patrimonio de la controladora = inicial + FFO atribuible + revaluación x (1 - m) - distribución a tenedores
  + `equity_issuance`.
- Participación no controladora = inicial + FFO consolidado x m + revaluación x m - su distribución.
- CBFIs = inicial + `cbfi_change`.
- "Otros activos netos" = patrimonio + participación no controladora + deuda - propiedades - efectivo del cierre de
  2025 = 13,531.6 [D]; el motor lo deja igual todos los años. El motor comprueba cada año que propiedades + caja +
  otros activos netos = deuda + patrimonio + participación no controladora, y se detiene si no cuadra.
- Si la caja de un año queda negativa el motor no se detiene: emite la alerta "Caja negativa en <año>".

Efecto de cada campo en el año en que se captura (cambio contra la misma corrida sin ese monto; un monto negativo
hace lo inverso). "=" significa sin cambio.

| Campo (valor capturado) | Propiedades | Caja | Deuda | Patrimonio controladora | Participación no controladora | CBFIs |
|---|---|---|---|---|---|---|
| `development_capex` (monto X) | + X | - X | = | = | = | = |
| `debt_change` (monto X) | = | + X | + X | = | = | = |
| `equity_issuance` (monto X) | = | + X | = | + X | = | = |
| `cbfi_change` (número N, millones) | = | = | = | = | = | + N |
| `property_revaluation` (porcentaje r) | + r x propiedades iniciales | = | = | + (1 - m) x esa cifra | + m x esa cifra | = |
| `minority_pct_ffo` (cambio de m) | = | = | = | - la cifra de la columna siguiente | + cambio de m x [FFO consolidado + revaluación del año - (FFO consolidado - capex de mantenimiento) x `payout_affo`] | = |

Comprobado con X = +1,000 y -1,000 en 2026E, N = +100, r = 1% (373,117.0 x 1% = 3,731.2 de propiedades [D]) y un
cambio de m de 10 puntos en 2026E, este último con `property_revaluation` de 2026E en 0 y en 2% (con 2% la cifra
sube en 10% x 373,117.0 x 2% = 746.2 [D]). La fila de `minority_pct_ffo` vale con FFO consolidado - capex de
mantenimiento mayor o igual a cero; revaluación del año = propiedades iniciales x `property_revaluation`. Otros
hechos comprobados en las mismas corridas:

- `development_capex` no mueve el ABR, los ingresos ni el NOI de ningún año: esos salen solo de `gla_growth`,
  `occupancy`, `rent_growth` y `noi_margin`. Un monto negativo baja las propiedades y sube la caja en el mismo importe.
- `equity_issuance` no mueve los CBFIs y `cbfi_change` no mueve la caja ni el patrimonio: son campos separados que el
  motor no concilia entre sí. Todo el monto de `equity_issuance` va al patrimonio de la controladora, con cualquier m.
- FFO, AFFO y distribución por CBFI de un año proyectado se dividen entre el promedio de los CBFIs iniciales y finales
  del año; el "NAV contable por CBFI", entre los CBFIs de cierre. En los años históricos el motor divide entre los
  CBFIs de cierre (por eso imprime FFO por CBFI 2025 de 2.5376 contra 2.5398 reportado, sección 3 [D]).
- `property_revaluation` no mueve caja, NOI, FFO, AFFO ni distribuciones; no mueve el PO del DDM ni el del método de
  rendimiento AFFO. El método NAV no lee las propiedades del balance (16.3): la revaluación solo le llega por la
  parte m que suma a la participación no controladora, que el NAV resta; con m = 0 no lo mueve.
- `debt_change`, `development_capex` y `equity_issuance` no mueven el interés neto ni el FFO del año en que se
  capturan; desde el año siguiente sí, porque el interés se calcula sobre la deuda y la caja iniciales.
- Con m = 0 en todos los años la participación no controladora queda en 47,084.9 de 2026E a 2031E, con o sin
  revaluación.

### 16.2 Límite: participación no controladora

- El motor no tiene un campo que aumente la participación no controladora por una emisión de CBFIs o de capital de
  la subsidiaria, ni un campo para valuarla distinto de su valor en libros. Su saldo proyectado solo se mueve por
  `minority_pct_ffo` (parte del FFO consolidado y de la revaluación) y por su distribución (16.1).
- El método NAV resta la participación no controladora EN LIBROS proyectada a la fecha objetivo (interpolada entre
  los cierres de 2026E y 2027E), que parte de 47,084.9 (`historical.minority_equity` 2025). `market.minority_interest`
  (53,576.3, balance del 3T26) no entra al NAV: solo al "cap rate implícito a precio actual" (comprobado: al cambiarlo
  solo cambia ese renglón).
- El DDM y el método de rendimiento AFFO no leen el saldo de la participación no controladora; les llega solo por m,
  que reduce el FFO y el AFFO atribuibles.
- Saldos reportados (sección 5): 47,084.9 al cierre de 2025 y 53,576.3 al 30-sep-2026.

### 16.3 Base del cap rate: NOI del motor contra NOI de los cap rates observados

**Lo que hace el motor** (comprobado reproduciendo a mano el NAV de la corrida de prueba):

NAV por CBFI a la fecha objetivo = (NOI siguiente / `cap_rate` - deuda neta - `net_debt_adjustment` + otros activos
netos - participación no controladora) / CBFIs.

- Fecha objetivo = fecha del precio + 365 días = 2027-12-18.
- NOI siguiente = NOI proyectado por el motor para los doce meses posteriores a la fecha objetivo = 13/365 del NOI
  2027E + 352/365 del NOI 2028E. El NOI proyectado es ingresos x `noi_margin`, consolidado al 100% (incluye la parte
  de la participación no controladora). El motor no distingue definiciones de NOI: los ingresos parten del ingreso
  por m² ocupado de 2025 y el NOI es esos ingresos x el `noi_margin` que capture cada casa. `historical.noi` se
  imprime como historia y solo entra a la proyección si `noi_margin` o `admin_pct_revenue` quedan sin capturar
  (comprobado: con los dos capturados, cambiar `historical.noi` no movió el NOI proyectado, el cap rate implícito ni
  ningún PO). La serie `historical.noi` del paquete y la definición de `noi_margin` del modelo base usan el NOI que
  reporta FUNO, después de gastos corporativos y de administración (sección 2). El motor no tiene una serie de NOI a
  nivel propiedad.
- Deuda neta, participación no controladora y CBFIs: saldos proyectados, interpolados linealmente entre el cierre de
  2026E (peso 13/365) y el de 2027E (peso 352/365). Otros activos netos: 13,531.6 (16.1).
- El valor NOI siguiente / `cap_rate` ocupa el lugar de todo el renglón `investment_properties`, que en el balance
  incluye propiedades en construcción y reservas territoriales a costo (9,043.9 al 30-sep-2026) y derechos de
  arrendamiento operativo (3,177.9). Las inversiones en asociadas (11,560.3 al 30-sep-2026) no están en ese renglón:
  quedan dentro de "otros activos netos", que se suma aparte a su saldo neto del cierre de 2025.
- "Cap rate implícito a precio actual" que imprime el motor = NOI de los doce meses posteriores al corte (13/365 del
  NOI 2026E + 352/365 del NOI 2027E, proyectados por tu modelo) / (capitalización + `market.net_debt` +
  `market.minority_interest`) = NOI / 341,521.9 [D: 134,627.6 + 153,318.0 + 53,576.3]. Usa el mismo NOI
  proyectado (ingresos x `noi_margin`) que el método NAV.

**Sobre qué NOI están medidos los cap rates que trae el paquete:**

| Cap rate observado | Sección | NOI con el que está medido | Denominador |
|---|---|---|---|
| Cap rate que reporta FUNO (avalúos): 7.1% al 3T26 | 11 | NOI a nivel propiedad del último trimestre x 4 (27,505) | inversión terminada + asociadas + derechos de arrendamiento a valor de avalúo (389,282); sin construcción ni reservas |
| Adquisiciones de NEXT en 2026 (9.16% combinado; por operación en la sección 8) | 8 | cifras de la emisora; el paquete no trae la definición del NOI. Saturno: "NOI estabilizado" de alrededor de 1,035; Atlas: NOI de USD 12.1 mn | precio o inversión de cada operación |
| Contraprestación de la internalización: 7.3% | 9 | "NOI cedido" estimado por la emisora para 2025 (902.2); el paquete no trae su definición | valor bruto 12,358.7 (902.2 / 12,358.7 = 7.30% [D]) |
| Fibra Mty: 7.1% en libros / 6.8% a valor de empresa | 13 | lo reporta esa emisora; el paquete no trae la definición de su NOI | libros / valor de empresa, según esa emisora |
| Cartera en análisis de NEXT: objetivo 7.5%-8.5% o más | 12 | cifra de la emisora; el paquete no trae la definición del NOI | n.d. |

**Las dos cifras de NOI de FUNO, mismo periodo** ([P] S3T26; razones [D]):

| MXN mn | NOI reportado (definición de la serie `historical.noi` del paquete) | NOI a nivel propiedad (base del cap rate de FUNO) | Reportado / propiedad | Propiedad / reportado |
|---|---|---|---|---|
| 3T26 | 6,374.2 | 6,876.2 | 0.927 | 1.079 |
| 3T26 x 4 | 25,496.8 | 27,504.8 (FUNO publica 27,505) | 0.927 | 1.079 |
| 2T26 (propiedad según el S3T26) | 5,902.6 | 6,453.4 | 0.915 | 1.093 |

- Diferencia del 3T26: 502.0 [D]. El paquete no trae la conciliación renglón por renglón entre los dos NOI; la
  definición del reportado está en la sección 2 y la tabla de NOI a nivel propiedad, con lo que excluye, en la 7.
- Otra base reportada del NOI de FUNO (sección 4): últimos doce meses al 30-sep-2026, 24,282.3.
- Diferencia de periodo: los cap rates observados usan NOI ya reportado o estimado por la emisora a la fecha de cada
  operación; el motor usa el NOI proyectado de dic-2027 a dic-2028.

### 16.4 Base de `payout_affo` y relación con `market.dividends_ntm_per_share`

- Distribución por CBFI proyectada de un año = AFFO del motor de ese año x `payout_affo` / promedio de CBFIs
  iniciales y finales. El AFFO del motor resta el capex de mantenimiento de todo el portafolio (NOI x
  `maintenance_capex_pct_noi`); el AFFO que reporta FUNO no lo resta (sección 2). El motor acepta `payout_affo` mayor
  que 1 (comprobado con 1.2; la única alerta fue la de caja negativa en los años en que se agotó).
- AFFO histórico que imprime el motor = FFO reportado - `historical.maintenance_capex` completo (en la historia no
  aplica el factor 1 - m al capex), entre CBFIs de cierre. Las dos bases, con la misma distribución devengada:

| | 2022 (*) | 2023 | 2024 | 2025 |
|---|---|---|---|---|
| AFFO reportado por FUNO | 10,221.6 | 8,918.2 | 9,204.9 | 9,722.2 |
| AFFO que imprime el motor [D] | 8,284.4 | 6,331.9 | 7,711.9 | 7,644.8 |
| AFFO por CBFI, definición de FUNO | 2.7025 | 2.3493 | 2.4149 | 2.5536 |
| AFFO por CBFI que imprime el motor [D] | 2.1922 | 1.6631 | 2.0247 | 2.0062 |
| Distribución devengada por CBFI | 2.7012 | 2.2455 | 1.9983 | 2.4000 |
| Distribución / AFFO de FUNO, por CBFI [D] | 100.0% | 95.6% | 82.7% | 94.0% |
| Distribución / AFFO del motor, por CBFI [D] | 123.2% | 135.0% | 98.7% | 119.6% |

  (*) 2022 usa el dato dudoso de inversión en portafolio operativo (967.0; sección 3). 2021: sin serie. La base
  proyectada depende del `maintenance_capex_pct_noi` que capture cada casa; la histórica, de la "inversión en
  portafolio operativo" (expansiones y mejoras), que FUNO no resta en su AFFO.
- `market.dividends_ntm_per_share` es un campo aparte: el motor no lo deriva de `payout_affo` ni comprueba que sean
  congruentes. No cambia las distribuciones proyectadas ni el valor por CBFI hoy del DDM. Entra en dos lugares
  (comprobado subiéndolo en 1.00): (a) PO del método DDM = valor por CBFI hoy x (1 + Ke) - `dividends_ntm_per_share`
  (el PO del DDM bajó 1.00); (b) rendimiento por distribución = `dividends_ntm_per_share` / precio, que se suma al
  potencial para dar el rendimiento total esperado (subió 1.00 / 35.07 = 2.85 puntos [D]). No entra al NAV ni al
  método de rendimiento AFFO.
- Si queda en null, el motor usa 13/365 de la distribución por CBFI 2026E + 352/365 de la de 2027E de tu modelo
  (comprobado a mano); `verificar` lo rechaza (convención 8 de la ronda).
- El DDM cuenta de la distribución 2026E solo 13/365 (los días del 18 al 31-dic-2026) y completas las de 2027E a
  2031E. La distribución de un año proyectado es la devengada por ese año (sección 2).

### 16.5 Peso del valor terminal del DDM

- `output/resumen.md` trae el renglón "Peso del valor terminal en el método de flujos". En el motor fibra = VP del
  valor terminal / valor por CBFI hoy del DDM (VP de las distribuciones 2026E-2031E + VP del valor terminal). El
  mismo número sale en `output/resumen.json` como `terminal_value_weight`; los dos componentes ("VP distribuciones"
  y "VP valor terminal") están en la hoja «Valuacion» del Excel.
- Valor terminal = distribución por CBFI 2031E x (1 + `terminal_growth`) / (Ke - `terminal_growth`), descontado con
  el mismo periodo que la distribución de 2031E: 4.54 años con `mid_year: true` y 5.04 con false [D].
- Es el peso dentro del DDM, no dentro del precio objetivo ponderado.
- El motor fibra no emite alerta por ese peso (comprobado con corridas de prueba en que salió 86% y 90%: ninguna
  alerta sobre el peso).

### 16.6 `valuation.net_debt_adjustment` (convención 12(d) de la ronda)

- Es opcional: el modelo base no trae el renglón. Sin el renglón vale 0 (comprobado: mismo resultado que con 0).
- En el motor fibra se lee solo dentro del método NAV: un monto positivo baja el NAV por CBFI en monto / CBFIs a la
  fecha objetivo y uno negativo lo sube (comprobado con +1,000 y -1,000). No mueve el DDM ni el método de rendimiento
  AFFO, ni el "cap rate implícito a precio actual".
- En null el motor se detiene ("Falta el dato 'valuation.net_debt_adjustment'"); con un texto o un booleano también
  ("'valuation.net_debt_adjustment' debe ser numérico").
- Si `cap_rate` está en null (sin método NAV) el motor no lee el campo: corre igual con null o con cualquier monto.
