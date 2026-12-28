# Ronda A2 (expansión de cobertura) - corte 2026-12-24 - cierre 2027-01-22

A2 suma cinco emisoras: GMEXICO, ASUR, GAP, FEMSA y VESTA. Si participaste en A1, no toques esos modelos.

**Cambio frente a A1: cada casa investiga sus propios datos.** Aquí no hay paquete de cifras. La ronda fija lo mínimo
para que los resultados sean comparables; tú buscas los documentos, capturas la historia y el balance, y citas la
fuente. Reglas generales: `docs/consenso_a_ciegas.md`, sección «Rondas de datos propios».

| Emisora | Moneda del modelo | Horizonte |
|---|---|---|
| GMEXICO (serie B) | USD, precio en MXN | 2026E-2031E |
| ASUR (serie B) | MXN | 2026E-2035E |
| GAP (serie B) | MXN | 2026E-2035E |
| FEMSA (UBD) | MXN | 2026E-2035E |
| VESTA | USD, precio en MXN | 2026E-2035E |

## Quién pone qué

| La ronda fija (no se cambia) | Tu casa investiga, con fuente | Tu casa decide y explica |
|---|---|---|
| Emisoras, fechas y precio al corte | `historical`: 2023-2025 completos, 2021-2022 si los hay | `assumptions` y `valuation` |
| Horizonte y moneda | `market.shares_outstanding` al corte | Costo de capital, múltiplos y pesos |
| Definiciones del encabezado de cada `modelo_base.yaml` | `market.net_debt`, con su puente al corte | `market.minority_interest`, `investments_associates` y `dividends_ntm_per_share` |
| Umbrales: COMPRA desde 15%, VENTA bajo 0% | Tipo de cambio y tasas al corte, trimestres, segmentos, guía, betas y múltiplos | Escenario macro, incluido el tipo de cambio a 12 meses |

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

1. Lee las definiciones del encabezado de cada modelo base **antes** de capturar. Dos son iguales en las cinco emisoras:
   la deuda incluye arrendamientos, y el gasto financiero va sin efecto cambiario. Si la emisora reporta con otra
   definición, haz la conversión y muéstrala en `notas.md`.
2. Captura los datos y escribe `fuentes.md` junto al modelo: de dónde salió cada cifra y con qué fecha.
3. Comprueba tus datos: los trimestres suman el año, el balance cuadra y las unidades son las del modelo.
4. Completa supuestos y valuación, cada uno con su porqué, y escribe `notas.md`.
5. Declara en `research/equipo.yaml` la herramienta y el modelo de IA que usaste.
6. Haz commit de modelos, notas, fuentes y envío, y súbelos a tu rama principal antes del cierre. Cuenta el último envío.

## Reglas

- **Ciego.** Trabaja solo en tu repositorio. No consultes a otras casas ni busques precios objetivo, recomendaciones o
  estimados de terceros.
- **Fuentes.** Usa documentos primarios (emisora, BMV, SEC) publicados hasta el 24-dic-2026 y cítalos en `fuentes.md` con su
  dirección web. Cómo los consigues es asunto de tu casa.
- **Datos de contacto.** Si un sitio los pide, tu casa decide si da los suyos. El organizador no presta los suyos: no los uses.
- **Betas:** `tools.beta` usa los precios hasta el día en que lo corres. Anota esa fecha en `fuentes.md`; si corres
  después del corte, dilo en `notas.md`.
- **Lo que no encuentres** se queda en `null` con `[DATO PENDIENTE]`. No lo estimes para que corra el motor.
- **Si ya cubres la emisora,** puedes usar tu propia investigación, adaptada a las definiciones de la ronda. Parte del
  modelo base y decláralo en `notas.md`.
- **No modifiques `tools/`.** El organizador vuelve a correr cada modelo y el precio objetivo debe reproducirse.

Antes del cierre el organizador puede pedirte revisar una cifra contra tu fuente. No significa que esté mal: si tu
fuente la respalda, consérvala y anótalo.

## Convenciones

1. **Hechos entre el balance y el corte.** El balance es del 30-sep-2026 y el precio del 24-dic-2026. Los dividendos ya
   pagados y las recompras ya hechas en ese lapso están descontados del precio: ajústalos en `market` y muestra el puente
   desde la cifra reportada en `notas.md`. No sumes el flujo generado después del balance.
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
