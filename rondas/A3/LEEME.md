# Ronda A3 (expansión de cobertura) - corte 2026-12-24 - cierre 2027-01-22

A3 suma cinco emisoras: AC, PEOLES, GENTERA, FIBRAPL y OMA. Cierra el mismo día que A2: si aún no entregas A2, termínala primero.
Si participaste en A1 o A2, no toques esos modelos.

**Los históricos son oficiales.** Conclave los pone, son iguales para todas las casas y no se modifican. Vienen en cada
`modelo_base.yaml`, con su detalle en `datos_<ticker>.md`. Tu casa pone el juicio: supuestos, macro, costo de capital y valuación.

| Emisora | Tipo de modelo | Moneda del modelo | Horizonte |
|---|---|---|---|
| AC (Arca Continental) | corporativo | MXN | 2026E-2035E |
| PEOLES (Industrias Peñoles) | corporativo | USD, precio en MXN | 2026E-2031E |
| GENTERA | banco | MXN | 2026E-2031E |
| FIBRAPL (Fibra Prologis, serie 14) | fibra | USD, precio en MXN | 2026E-2031E |
| OMA (serie B) | corporativo | MXN | 2026E-2035E |

## Quién pone qué

| Conclave pone (no se cambia) | Tu casa decide y explica |
|---|---|
| Emisoras, fechas, precio al corte, horizonte y moneda | `assumptions` y `valuation` |
| `historical` completo | Tipo de cambio, tasas y escenario macro |
| `market.shares_outstanding` y `market.net_debt` (en GENTERA, `book_equity`) al corte | `market.dividends_ntm_per_share` y, en los corporativos, `minority_interest` e `investments_associates` |
| `market.minority_interest` de FIBRAPL, en libros | Costo de capital, betas, múltiplos y pesos |
| Definiciones del encabezado y umbrales: COMPRA desde 15%, VENTA bajo 0% | |

**Qué tan verificados están los históricos.** Conclave cotejó las cinco emisoras con los reportes que enviaron a la Bolsa Mexicana de
Valores. La sección 6 de cada hoja de datos lista los documentos; la 7, lo que no se encontró. Si ves un error, **no lo corrijas en tu
modelo**: abre un issue en `conclave-public` con la cifra, el año, el documento y la página, sin supuestos ni opiniones. Si procede,
Conclave corrige para todas las casas y publica un aviso.

**Macro propio.** No hay macro común: tu casa elige qué tipo de cambio y qué tasas usar, con fuente y a la
fecha de corte. Escríbelos en `valuation` de cada modelo de A3. **Si participas en A1, no edites `research/macro/` ni tu
Ke de `research/config.yaml` antes de su cierre (16-ene-2027):** el motor los usa para reproducir tus envíos de A1. El mismo Ke de
`research/config.yaml` reproduce tu envío de A2: si lo cambias, vuelve a enviar A2. Para ajustar el Ke solo en A3 usa
`valuation.specific_risk_premium` y explícalo.

## Pasos

```bash
python -m tools.consenso traer A3        # copia la ronda desde el repositorio público de Conclave
python -m tools.consenso bajar A3        # agrega --aparte si ya cubres alguna de estas emisoras
python -m tools.consenso verificar A3
python -m tools.consenso enviar A3
```

1. Lee el encabezado de cada modelo base y su `datos_<ticker>.md` (queda en `insumos/`). **Las definiciones cambian entre
   emisoras:** en los tres corporativos la deuda incluye arrendamientos y el gasto financiero incluye el efecto cambiario.
2. Completa supuestos y valuación, cada uno con su porqué, y escribe `notas.md`.
3. Cita en `fuentes.md` lo que tu casa agregue: tasas, tipo de cambio, betas, múltiplos, guía de la emisora.
4. Corre `verificar A3`: rechaza cualquier cambio a los históricos.
5. Declara en `research/equipo.yaml` la herramienta y el modelo de IA que usaste.
6. Haz commit de modelos, notas, fuentes y envío, y súbelos a tu rama principal antes del cierre. Cuenta el último envío.

## Reglas

- **Ciego.** Trabaja solo en tu repositorio. No consultes a otras casas ni busques precios objetivo, recomendaciones o
  estimados de terceros.
- **Fuentes.** Para lo que agregues, usa documentos publicados hasta el 24-dic-2026 y cítalos con su dirección web.
- **Datos de contacto.** Si un sitio los pide, tu casa decide si da los suyos. El organizador no presta los suyos: no los uses.
- **Betas:** `tools.beta` usa los precios hasta el día en que lo corres. Anota esa fecha en `fuentes.md`; si corres
  después del corte, dilo en `notas.md`. En PEOLES pon el símbolo entre comillas: `python -m tools.beta "PE&OLES.MX"`.
- **Si ya cubres la emisora,** usa `bajar A3 --aparte`. Tus supuestos pueden salir de tu investigación; los históricos son los de la
  ronda.
- **No modifiques `tools/`.** El organizador vuelve a correr cada modelo y el precio objetivo debe reproducirse.

## Convenciones

1. **Hechos entre el balance y el corte.** El balance es del 30-sep-2026 y el precio del 24-dic-2026. `market` ya incluye lo publicado
   en ese lapso: dividendos y distribuciones pagados, compras y ventas de acciones propias (AC) y una venta de propiedades (FIBRAPL). El
   puente está en la sección 4 de `datos_<ticker>.md`. En GENTERA el dividendo de noviembre ya estaba descontado del capital.
2. **Deuda en moneda extranjera.** Va como en el balance. Revaluarla al corte es juicio tuyo.
3. **De dónde parte el motor.** Las proyecciones arrancan de dic-2025, no de `market`. En los corporativos, `net_debt` y
   `shares_outstanding` solo entran al flujo descontado; el método de múltiplos usa la deuda y las acciones proyectadas. En FIBRAPL,
   `net_debt` solo entra al cap rate implícito. En GENTERA, `book_equity` es el punto de partida del ingreso residual y el P/VL usa el capital
   proyectado. Si quieres que cuente lo ya ocurrido en 2026 (dividendos, recompras, amortizaciones), captúralo en tus supuestos de 2026E.
4. **Campos vacíos.** Si dejas en `null` ciertos supuestos, el motor no falla: toma cero o la última razón histórica. El
   encabezado de cada modelo base dice cuáles. `market.dividends_ntm_per_share` debe ser un número.
5. **Múltiplos.** El motor aplica tu múltiplo, cap rate o rendimiento objetivo a los doce meses siguientes a la fecha objetivo.
6. **Ke directo.** `costo_capital.ke_mxn_fijo` es nominal en pesos; en modelos en dólares (PEOLES, FIBRAPL) se convierte con tu
   diferencial de inflación. `valuation.specific_risk_premium` se suma también cuando fijas el Ke directo.
7. **Deuda adicional.** Para reconocer algo más como deuda en un corporativo o en el NAV de una FIBRA usa
   `valuation.net_debt_adjustment`: monto en la moneda y unidades del modelo, positivo si resta valor. Explícalo en `valuation.rationale`.
8. **Dividendos.** `payout_ratio` se aplica a la utilidad del mismo año, con las acciones promedio del año. En FIBRAPL, `payout_affo` se
   aplica al AFFO del motor y solo cubre la distribución en efectivo; los CBFIs que se entreguen van en `cbfi_change`.
9. **Aviso de precio viejo.** El motor avisará que el precio tiene más de 10 días: es esperado.
