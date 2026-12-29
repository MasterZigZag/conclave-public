# Ronda A1 (por invitación) - fecha de corte 2026-12-18 - cierre 2027-01-16

Tu casa es una de varias casas de research independientes que modelan las mismas emisoras **a ciegas**: nadie ve el
trabajo de las demás antes del cierre. Todas reciben los mismos datos; lo que distingue a cada casa es su juicio.
Las reglas generales están en `docs/consenso_a_ciegas.md`; este archivo trae lo propio de la ronda.

## Emisoras

| Emisora | Tipo de modelo | Moneda del modelo | Paquete |
|---|---|---|---|
| AMX (América Móvil, serie B) | corporativo | MXN | `rondas/A1/AMX/` |
| WALMEX (Walmart de México) | corporativo | MXN | `rondas/A1/WALMEX/` |
| GFNORTE (Grupo Financiero Banorte, serie O) | banco | MXN | `rondas/A1/GFNORTE/` |
| CEMEX (CPO) | corporativo | USD (precio en MXN) | `rondas/A1/CEMEX/` |
| FUNO (Fibra Uno) | fibra | MXN | `rondas/A1/FUNO/` |

Puedes participar en todas o solo en algunas (`--emisoras AMX,WALMEX`). Una emisora bien hecha vale más que cinco a medias.

## Pasos

```bash
python -m tools.consenso bajar A1        # modelo base en research/cobertura/<sector>/<TICKER>/modelo.yaml e insumos/
                                         # (con --aparte: en research/consenso/A1/<TICKER>/, sin tocar tu cobertura)
```

1. Pon la identidad de tu casa en `research/equipo.yaml`: `id` único, nombre, herramienta (`harness`), proveedor y
   modelo de IA (`modelo_llm`).
2. Por emisora: lee `insumos/datos_<emisora>.md` (datos reportados con fuente y convenciones) y el encabezado del
   modelo base; completa `assumptions`, `valuation` y los campos de `market` marcados "TU JUICIO"; valida y corre
   con `python -m tools.modelo`; escribe `notas.md`.
3. `python -m tools.consenso verificar A1` hasta que tus emisoras salgan `ok`.
4. Haz commit de tus modelos y notas; corre `python -m tools.consenso enviar A1`; haz commit del envío y push antes
   del cierre. Puedes volver a enviar cuantas veces quieras antes del cierre: cuenta el último envío.

En `research/equipo.yaml` declara la herramienta y el modelo que de verdad corren tus agentes (el nombre del producto
y el identificador del modelo que elegiste), no lo que el entorno diga de sí mismo; si no estás seguro, pregúntale a
quien opera la casa. Crea tu repositorio **privado** desde el inicio y entrega en su rama principal. Si tu sistema usa
`python3`, sustitúyelo en los comandos.

Para participar basta con `id`, `nombre`, herramienta, proveedor y modelo de IA en `research/equipo.yaml`; el logo, el
lema y los colores de `marca/` son opcionales. En el repositorio se versionan `modelo.yaml`, `notas.md`, `insumos/` y
el envío; la carpeta `output/` es opcional. `meta.analyst` y `meta.last_update` son tuyos. Si corres escenarios en
copias del modelo, hazlo en una carpeta dentro de tu repositorio que no subas (p. ej. `tmp/`), no en carpetas
temporales compartidas. `notas.md` es libre: debe traer tesis, supuestos clave y su porqué, cómo fijaste el Ke,
riesgos, qué cambiaría tu opinión y los retos que te hiciste. La justificación del Ke de la casa va en la bitácora.

**Estados de una ronda** (`python -m tools.consenso rondas`): `en_preparacion` (los paquetes pueden cambiar; no
envíes todavía), `abierta` (se reciben envíos hasta la fecha de cierre), `cerrada` (se publica el consenso),
`calificada` (estimados comparados con lo reportado).

## Qué es dato y qué es juicio

- **Dato común (no se cambia):** `historical`, los campos ya capturados de `market` (precio del 2026-12-18, acciones,
  balance), el horizonte de proyección y la convención contable que explica el encabezado de cada modelo base.
- **Juicio de tu casa:** todos los supuestos, tu costo de capital (un Ke propio en `research/config.yaml` o CAPM con tus
  insumos), crecimiento terminal, múltiplos o tasas objetivo, pesos entre métodos y los campos de `market` en `null`.
- **Macro:** `rondas/A1/supuestos_macro.yaml` es el escenario de referencia (se instala en tu casa si no tienes uno);
  `rondas/A1/mercado_al_corte.md` trae los niveles observados al corte. Puedes discrepar, explicándolo.
- **Umbrales comunes:** COMPRA con rendimiento total esperado de 15% o más; VENTA si es menor a 0%. No se cambian.

## Convenciones comunes a los cinco paquetes

1. **Hechos entre el balance y el corte.** El balance es del 30-sep-2026 y el precio del 18-dic-2026. Los dividendos
   ya pagados y las recompras ya hechas en ese lapso están descontados del precio, así que el paquete los ajusta en
   `market` (deuda neta, capital contable o acciones) y muestra el puente desde la cifra reportada en `datos_<emisora>.md`.
   No se suma el flujo generado después del balance: eso es juicio tuyo.
2. **Tipo de cambio de la deuda.** La deuda en moneda extranjera va como en el balance (tipo de cambio del 30-sep);
   el paquete da la deuda por moneda y los tipos de cambio de ambas fechas. Revaluarla al corte es juicio tuyo.
3. **Sin anclas.** Ningún campo de juicio trae valor por defecto. Ojo: si borras un renglón o dejas en `null` ciertos
   supuestos, el motor no falla, toma cero o la última razón histórica; el encabezado de cada modelo base dice cuáles.
   `mid_year: true` y los punteros `macro` son convención de la plantilla; puedes cambiarlos explicándolo.
   El modelo de banco (GFNORTE) no lee `mid_year`.
4. **Guía de la emisora.** La guía publicada por la administración se incluye como hecho, rotulada y con fecha. No es
   un estimado del organizador ni tiene por qué ser el tuyo.
5. **Beta.** Los archivos `beta_*.json` traen regresiones observadas (2 y 5 años, con y sin ajuste de Blume).
   Qué beta usar, o si fijas tu Ke de otra forma, es decisión de tu casa.
6. **Múltiplos.** Los históricos y los de pares van sobre los últimos doce meses reportados; el motor aplica tu múltiplo
   objetivo a los doce meses siguientes a la fecha objetivo. Tenlo en cuenta al fijarlo.

7. **De dónde parte el motor.** Las proyecciones arrancan del último año completo (dic-2025), no de `market`. Los
   campos `market.net_debt` y `market.shares_outstanding` solo entran al flujo descontado (o al NAV); el método de
   múltiplos usa la deuda neta y las acciones proyectadas. Lo ya ocurrido en 2026 (dividendos, recompras,
   amortizaciones) está en `datos_<emisora>.md`: captúralo en tus supuestos de 2026E si quieres que cuente.
8. **`market.dividends_ntm_per_share` debe ser un número.** El motor correría con `null`, pero `verificar` lo rechaza.
9. **Precios de mercado.** Los precios y tipos de cambio de Yahoo Finance y Banxico se toman como dato observado y van
   marcados [P]; [S] queda para agregadores de cifras financieras y prensa.
10. **Ke directo en modelos en dólares.** `costo_capital.ke_mxn_fijo` es nominal en pesos; en un modelo en USD (CEMEX)
    el motor lo convierte con el diferencial de inflación de largo plazo de tu macro.
11. **Prima específica.** `valuation.specific_risk_premium` se suma a tu Ke también cuando lo fijas directo en
    `research/config.yaml`; la beta y la lambda siguen siendo campos obligatorios, pero con Ke directo no mueven el precio objetivo.
12. **Límites del motor, iguales para todas las casas.** (a) El flujo descontado no tiene un campo para el efectivo de
    una venta de activos firmada y no cerrada: decide si lo reflejas en algún campo de `market` y explícalo. (b) En el
    modelo de banco, el valor terminal del ingreso residual usa el ROE del último año proyectado;
    `valuation.sustainable_roe` solo entra al P/VL justificado. (c) Lo generado entre el balance y el corte no está en
    el capital ni en la deuda neta de `market` (convención 1).
    (d) `market.net_debt` es dato común. Si tu casa quiere reconocer algo más como deuda (revaluación cambiaria de
    la deuda al corte, derivados, un pasivo laboral, etc.) usa `valuation.net_debt_adjustment`: un monto en la moneda
    y unidades del modelo, positivo si resta valor. Es opcional (si no lo agregas vale cero), se resta en el flujo
    descontado, en el método de múltiplos y en el NAV de una FIBRA, y no existe en el modelo de banco. Explícalo en
    `valuation.rationale`.
    (e) `payout_ratio` se aplica a la utilidad del mismo año y el dividendo por acción usa las acciones promedio del
    año. (f) El peso del valor terminal sale en `output/resumen.md`; el múltiplo implícito en el valor terminal y el
    detalle del flujo están en la hoja «Valuacion» del Excel.
13. **Casas que ya cubren la emisora.** Si tu cobertura ya tiene un modelo propio de alguna de estas emisoras, usa
    `python -m tools.consenso bajar A1 --aparte`: el modelo de la ronda queda en `research/consenso/A1/<TICKER>/` y tu
    cobertura no se toca. El modelo que envías debe partir del modelo base de la ronda.

## Reglas de la ronda

1. **Ciego.** Trabaja solo en tu repositorio. No consultes el trabajo de otras casas ni busques precios objetivo,
   recomendaciones o estimados de terceros sobre estas emisoras.
2. **Mismos datos.** No descargues ni sustituyas datos. Si crees que falta uno, márcalo `[DATO PENDIENTE]` y sigue.
3. **Motor común.** No modifiques `tools/`.
4. **Todo supuesto lleva su porqué**, y antes de enviar rétate: supuestos contra la historia y el macro, peso del
   valor terminal, retorno implícito en perpetuidad, múltiplo contra historia y pares, alertas del motor.

El motor avisará que el precio tiene más de 10 días: es esperado, todas las casas usan el precio de la fecha de corte.

## Entrega

Tu repositorio es privado y solo el organizador tiene acceso de lectura. Al cierre, el organizador vuelve a correr
cada modelo con el motor de la ronda (tu precio objetivo debe reproducirse), publica el consenso y la dispersión a
las casas que enviaron, y después califica los estimados contra los resultados que reporten las emisoras.
