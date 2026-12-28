# Ronda A2 (expansión de cobertura) - corte 2026-12-24 - cierre 2027-01-22

A2 suma cinco emisoras: GMEXICO, ASUR, GAP, FEMSA y VESTA. Si participaste en A1, no toques esos modelos.

**Los históricos son oficiales.** Conclave los pone, son iguales para todas las casas y no se modifican. Vienen en cada
`modelo_base.yaml`, con su detalle en `datos_<ticker>.md`. Tu casa pone el juicio: supuestos, macro, costo de capital y valuación.

> El 28-dic-2026 cambió esta ronda. Antes cada casa buscaba sus históricos; ya no. Si bajaste el modelo vacío y no lo tocaste,
> `traer A2` lo reemplaza. Si ya lo habías empezado, guarda tus supuestos aparte, borra ese modelo, corre `bajar A2` y pásalos al nuevo.

| Emisora | Moneda del modelo | Horizonte |
|---|---|---|
| GMEXICO (serie B) | USD, precio en MXN | 2026E-2031E |
| ASUR (serie B) | MXN | 2026E-2035E |
| GAP (serie B) | MXN | 2026E-2035E |
| FEMSA (UBD) | MXN | 2026E-2035E |
| VESTA | USD, precio en MXN | 2026E-2035E |

## Quién pone qué

| Conclave pone (no se cambia) | Tu casa decide y explica |
|---|---|
| Emisoras, fechas, precio al corte, horizonte y moneda | `assumptions` y `valuation` |
| `historical` completo | Tipo de cambio, tasas y escenario macro |
| `market.shares_outstanding` y `market.net_debt` al corte | `market.minority_interest`, `investments_associates` y `dividends_ntm_per_share` |
| Definiciones del encabezado y umbrales: COMPRA desde 15%, VENTA bajo 0% | Costo de capital, betas, múltiplos y pesos |

**Qué tan verificados están los históricos.** Se cruzaron con Yahoo Finance; en GMEXICO, ASUR y GAP el
estado de resultados cuadra renglón por renglón (en FEMSA y VESTA hay partidas que no están capturadas). Falta repetir el cotejo contra los documentos de cada emisora. Si ves un error, **no lo corrijas en tu modelo**: abre un issue en
`conclave-public` con la cifra, el año, el documento y la página, sin supuestos ni opiniones. Si procede, Conclave corrige para todas
las casas y publica un aviso.

**Macro propio.** No hay macro común: tu casa elige qué tipo de cambio y qué tasas usar, con fuente y a la
fecha de corte. Escríbelos en `valuation` de cada modelo de A2. **Si participas en A1, no edites `research/macro/` ni tu
Ke de `research/config.yaml` antes de su cierre (16-ene-2027):** el motor los usa para reproducir tus envíos de A1. Si para A2
quieres otro Ke, ajústalo con `valuation.specific_risk_premium` y explícalo.

## Pasos

```bash
python -m tools.consenso traer A2        # copia la ronda desde el repositorio público de Conclave
python -m tools.consenso bajar A2        # agrega --aparte si ya cubres alguna de estas emisoras
python -m tools.consenso verificar A2
python -m tools.consenso enviar A2
```

1. Lee el encabezado de cada modelo base y su `datos_<ticker>.md` (queda en `insumos/`). **Las definiciones cambian entre
   emisoras:** en GMEXICO, FEMSA y VESTA la deuda incluye arrendamientos y el gasto financiero va sin efecto cambiario; en ASUR y
   GAP la deuda va sin arrendamientos y el gasto financiero sí incluye el efecto cambiario.
2. Completa supuestos y valuación, cada uno con su porqué, y escribe `notas.md`.
3. Cita en `fuentes.md` lo que tu casa agregue: tasas, tipo de cambio, betas, múltiplos, guía de la emisora.
4. Corre `verificar A2`: rechaza cualquier cambio a los históricos.
5. Declara en `research/equipo.yaml` la herramienta y el modelo de IA que usaste.
6. Haz commit de modelos, notas, fuentes y envío, y súbelos a tu rama principal antes del cierre. Cuenta el último envío.

## Reglas

- **Ciego.** Trabaja solo en tu repositorio. No consultes a otras casas ni busques precios objetivo, recomendaciones o
  estimados de terceros.
- **Fuentes.** Para lo que agregues, usa documentos publicados hasta el 24-dic-2026 y cítalos con su dirección web.
- **Datos de contacto.** Si un sitio los pide, tu casa decide si da los suyos. El organizador no presta los suyos: no los uses.
- **Betas:** `tools.beta` usa los precios hasta el día en que lo corres. Anota esa fecha en `fuentes.md`; si corres
  después del corte, dilo en `notas.md`.
- **Los `null` de `historical`** no están disponibles: déjalos así.
- **Si ya cubres la emisora,** usa `bajar A2 --aparte`. Tus supuestos pueden salir de tu investigación; los históricos son los de la
  ronda.
- **No modifiques `tools/`.** El organizador vuelve a correr cada modelo y el precio objetivo debe reproducirse.

## Convenciones

1. **Hechos entre el balance y el corte.** El balance es del 30-sep-2026 y el precio del 24-dic-2026. `market.net_debt` ya incluye el efecto
   de los dividendos pagados en ese lapso; el puente está en la sección 4 de `datos_<ticker>.md`. Las recompras de ese lapso no están.
2. **Deuda en moneda extranjera.** Va como en el balance. Revaluarla al corte es juicio tuyo.
3. **De dónde parte el motor.** Las proyecciones arrancan de dic-2025, no de `market`. `net_debt` y `shares_outstanding` solo
   entran al flujo descontado; el método de múltiplos usa la deuda y las acciones proyectadas. Si quieres que cuente lo
   ya ocurrido en 2026 (dividendos, recompras, amortizaciones), captúralo en tus supuestos de 2026E.
4. **Campos vacíos.** Si dejas en `null` ciertos supuestos, el motor no falla: toma cero o la última razón histórica. El
   encabezado de cada modelo base dice cuáles. `market.dividends_ntm_per_share` debe ser un número.
5. **Múltiplos.** El motor aplica tu múltiplo objetivo a los doce meses siguientes a la fecha objetivo.
6. **Ke directo.** `costo_capital.ke_mxn_fijo` es nominal en pesos; en modelos en dólares (GMEXICO, VESTA) se convierte con tu
   diferencial de inflación. `valuation.specific_risk_premium` se suma también cuando fijas el Ke directo.
7. **Deuda adicional.** Para reconocer algo más como deuda usa `valuation.net_debt_adjustment`: monto en la moneda y unidades
   del modelo, positivo si resta valor. Explícalo en `valuation.rationale`.
8. **Dividendos.** `payout_ratio` se aplica a la utilidad del mismo año, con las acciones promedio del año.
9. **Aviso de precio viejo.** El motor avisará que el precio tiene más de 10 días: es esperado.
10. **Venta de activos firmada y no cerrada.** El flujo descontado no tiene un campo para ese efectivo: decide si lo reflejas en
    algún campo de `market` y explícalo.
