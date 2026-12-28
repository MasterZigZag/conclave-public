# Base histórica oficial de Conclave

55 emisoras de la Bolsa Mexicana de Valores: cifras anuales y trimestres reportados desde el 1T24. Un archivo por emisora.

**Es una sola y es igual para todas las casas.** Conclave responde por ella; las casas la usan y no la cambian. Aquí no hay
proyecciones, precios objetivo ni recomendaciones. Si encuentras un error, abre un issue en este repositorio con la cifra, el
año, el documento y la página. No publiques ahí supuestos ni opiniones de tu casa.

## Qué tan verificada está

- **Contra el documento oficial: 5 cotejadas (AC, FIBRAPL, GENTERA, OMA, PEOLES) y 50 pendientes.** Cada archivo trae la lista de documentos de
  los que salió; `verificacion.documento_oficial` dice si Conclave ya repitió el cotejo y qué se corrigió.
- **Contra Yahoo Finance (28-dic-2026):** de 1,685 cifras comparables, 1,384 coinciden a menos de 1% y 301 difieren.
  Otras 2,896 no se compararon: no hay dato ahí, o la cifra se capturó o corrigió después del cruce. Diferir no es error por fuerza: capex, deuda, caja y D&A cambian con la definición
  (arrendamientos, efectivo restringido, altas de derechos de uso). Cada archivo dice qué renglones y años difieren.
- Donde los trimestres no suman el año a menos de 1%, el archivo lo marca en `trimestres_no_suman_el_ano`.

## Cómo leer un archivo

- `anual`: un valor por cada año de `anos`. `null` = no disponible; no lo rellenes con un estimado.
- `notas`: la definición de cada renglón. **Las definiciones no son iguales entre emisoras** (por ejemplo, EBITDA antes o después de
  rentas): léelas antes de comparar. `[R]` = reportado; `[D]` = calculado con cifras reportadas.
- `trimestral`: un valor por cada periodo de `periodos`.
- En una ronda abierta mandan las cifras del modelo base de la ronda.

## Emisoras

Millones de la moneda indicada, año 2025. La columna Yahoo cuenta las cifras que coinciden. La columna Ronda dice dónde ya se cubre;
las demás son candidatas para las siguientes rondas.

| Emisora | Nombre | Sector | Tipo | Moneda | Años | Ingresos | Utilidad neta | Yahoo | Ronda |
|---|---|---|---|---|---|---|---|---|---|
| [AC](AC.yaml) | Arca Continental, S.A.B. de C.V. | consumo | corporativo | MXN | 2021-2025 | 247,926 | 19,580 | 35 de 40 | A3 |
| [ALSEA](ALSEA.yaml) | Alsea, S.A.B. de C.V. | consumo | corporativo | MXN | 2021-2025 | 85,356 | 2,232 | 29 de 38 |  |
| [BIMBO](BIMBO.yaml) | Grupo Bimbo, S.A.B. de C.V. | consumo | corporativo | MXN | 2023-2025 | 426,952 | 11,133 | 24 de 30 |  |
| [CHDRAUI](CHDRAUI.yaml) | Grupo Comercial Chedraui, S.A.B. de C.V. | consumo | corporativo | MXN | 2021-2025 | 295,314 | 6,535 | 35 de 39 |  |
| [CUERVO](CUERVO.yaml) | Becle, S.A.B. de C.V. | consumo | corporativo | MXN | 2021-2025 | 43,087 | 8,646 | 34 de 40 |  |
| [FEMSA](FEMSA.yaml) | Fomento Económico Mexicano, S.A.B. de C.V. (FEMSA) | consumo | corporativo | MXN | 2021-2025 | 840,954 | 19,431 | 35 de 39 | A2 |
| [FRAGUA](FRAGUA.yaml) | Corporativo Fragua, S.A.B. de C.V. | consumo | corporativo | MXN | 2016-2025 | 132,118 | 4,687 | 33 de 40 |  |
| [GRUMA](GRUMA.yaml) | Gruma, S.A.B. de C.V. | consumo | corporativo | USD | 2021-2025 | 6,375 | 519 | 29 de 40 |  |
| [HERDEZ](HERDEZ.yaml) | Grupo Herdez, S.A.B. de C.V. | consumo | corporativo | MXN | 2021-2025 | 38,593 | 1,786 | 32 de 40 |  |
| [KIMBER](KIMBER.yaml) | Kimberly-Clark de México, S.A.B. de C.V. | consumo | corporativo | MXN | 2021-2025 | 55,371 | 7,582 | 30 de 40 |  |
| [KOF](KOF.yaml) | Coca-Cola FEMSA, S.A.B. de C.V. | consumo | corporativo | MXN | 2021-2025 | 291,746 | 23,845 | 33 de 40 |  |
| [LAB](LAB.yaml) | Genomma Lab Internacional, S.A.B. de C.V. | consumo | corporativo | MXN | 2021-2025 | 17,541 | 1,614 | 20 de 32 |  |
| [LACOMER](LACOMER.yaml) | La Comer, S.A.B. de C.V. | consumo | corporativo | MXN | 2021-2025 | 47,625 | 2,685 | 24 de 28 |  |
| [LIVEPOL](LIVEPOL.yaml) | El Puerto de Liverpool, S.A.B. de C.V. | consumo | corporativo | MXN | 2020-2025 | 229,137 | 17,150 | 33 de 40 |  |
| [SIGMAF](SIGMAF.yaml) | Sigma Foods, S.A.B. de C.V. | consumo | corporativo | USD | 2023-2025 | 9,273 | 448 | 2 de 3 |  |
| [SORIANA](SORIANA.yaml) | Organización Soriana, S.A.B. de C.V. | consumo | corporativo | MXN | 2021-2025 | 177,515 | 3,307 | 25 de 27 |  |
| [TBBB](TBBB.yaml) | BBB Foods Inc. (Tiendas 3B) | consumo | corporativo | MXN | 2020-2025 | 78,153 | -2,840 | sin cruce |  |
| [WALMEX](WALMEX.yaml) | Wal-Mart de México, S.A.B. de C.V. (Walmart de México y Centroamérica) | consumo | corporativo | MXN | 2021-2025 | 1,011,598 | 49,891 | 37 de 37 | A1 |
| [DANHOS](DANHOS.yaml) | Fibra Danhos (Fideicomiso F/17416-3) | fibras | fibra | MXN | 2021-2025 | 7,576 | n.d. | 8 de 16 |  |
| [FIBRAPL](FIBRAPL.yaml) | FIBRA Prologis (Fideicomiso Irrevocable 1721 Banco Actinver) | fibras | fibra | USD | 2021-2025 | 645 | n.d. | 14 de 16 | A3 |
| [FIHO](FIHO.yaml) | FibraHotel (Fideicomiso F/1596, Banco Multiva) | fibras | fibra | MXN | 2021-2025 | 5,368 | n.d. | 12 de 16 |  |
| [FINN](FINN.yaml) | Fibra Inn (Fideicomiso DB/1616, Banco Multiva) | fibras | fibra | MXN | 2016-2025 | 2,684 | n.d. | 13 de 16 |  |
| [FMTY](FMTY.yaml) | Fibra Mty (Fideicomiso F/2157, Banco Invex) | fibras | fibra | MXN | 2021-2025 | 3,360 | n.d. | 14 de 16 |  |
| [FSHOP](FSHOP.yaml) | Fibra Shop (Fideicomiso F/6206, Banco Actinver) | fibras | fibra | MXN | 2016-2025 | 2,606 | n.d. | 8 de 16 |  |
| [FUNO](FUNO.yaml) | Fibra Uno (Fideicomiso F/1401) | fibras | fibra | MXN | 2021-2025 | 30,509 | n.d. | 11 de 16 | A1 |
| [VESTA](VESTA.yaml) | Corporación Inmobiliaria Vesta, S.A.B. de C.V. | fibras | corporativo | USD | 2021-2025 | 274 | 242 | 28 de 32 | A2 |
| [BBAJIO](BBAJIO.yaml) | Banco del Bajío, S.A., Institución de Banca Múltiple | financiero | banco | MXN | 2021-2025 | 21,529* | 9,079 | 20 de 24 |  |
| [BOLSA](BOLSA.yaml) | Bolsa Mexicana de Valores, S.A.B. de C.V. | financiero | corporativo | MXN | 2021-2025 | 4,470 | 1,602 | 32 de 40 |  |
| [GENTERA](GENTERA.yaml) | Gentera, S.A.B. de C.V. | financiero | banco | MXN | 2021-2025 | 40,489* | 8,215 | 24 de 24 | A3 |
| [GFINBUR](GFINBUR.yaml) | Grupo Financiero Inbursa, S.A.B. de C.V. | financiero | banco | MXN | 2021-2025 | 49,399* | 30,866 | 20 de 24 |  |
| [GFNORTE](GFNORTE.yaml) | Grupo Financiero Banorte, S.A.B. de C.V. | financiero | banco | MXN | 2022-2025 | 146,579* | 52,820 | 19 de 24 | A1 |
| [Q](Q.yaml) | Quálitas Controladora, S.A.B. de C.V. | financiero | banco | MXN | 2021-2025 | 4,450* | 5,082 | 20 de 24 |  |
| [RA](RA.yaml) | Regional, S.A.B. de C.V. (Banregio) | financiero | banco | MXN | 2021-2025 | 15,465* | 6,619 | 22 de 24 |  |
| [AGUA](AGUA.yaml) | Grupo Rotoplas, S.A.B. de C.V. | industriales | corporativo | MXN | 2015-2025 | 10,693 | 13 | 36 de 40 |  |
| [ASUR](ASUR.yaml) | Grupo Aeroportuario del Sureste, S.A.B. de C.V. | industriales | corporativo | MXN | 2021-2025 | 29,887 | 10,489 | 36 de 40 | A2 |
| [FIBRAGAP](FIBRAGAP.yaml) | FIBRA GAP (Fideicomiso F/6597, Banco Actinver fiduciario; administrador: Grupo Aeroportuario del Pacífico) | industriales | corporativo | MXN | 2023-2025 | 966 | 408 | sin cruce |  |
| [GAP](GAP.yaml) | Grupo Aeroportuario del Pacífico, S.A.B. de C.V. | industriales | corporativo | MXN | 2021-2025 | 32,526 | 9,565 | 39 de 40 | A2 |
| [GCARSO](GCARSO.yaml) | Grupo Carso, S.A.B. de C.V. | industriales | corporativo | MXN | 2021-2025 | 184,616 | 8,775 | 34 de 40 |  |
| [NEMAK](NEMAK.yaml) | Nemak, S.A.B. de C.V. | industriales | corporativo | USD | 2021-2025 | 4,931 | -116 | 23 de 35 |  |
| [OMA](OMA.yaml) | Grupo Aeroportuario del Centro Norte, S.A.B. de C.V. | industriales | corporativo | MXN | 2021-2025 | 13,651 | 5,342 | 28 de 38 | A3 |
| [PINFRA](PINFRA.yaml) | Promotora y Operadora de Infraestructura, S.A.B. de C.V. | industriales | corporativo | MXN | 2021-2025 | 15,508 | 14,643 | 30 de 40 |  |
| [TRAXION](TRAXION.yaml) | Grupo Traxión, S.A.B. de C.V. | industriales | corporativo | MXN | 2021-2025 | 33,814 | 535 | 34 de 39 |  |
| [VOLAR](VOLAR.yaml) | Controladora Vuela Compañía de Aviación, S.A.B. de C.V. (Volaris) | industriales | corporativo | USD | 2021-2025 | 3,038 | -104 | 19 de 32 |  |
| [ALPEK](ALPEK.yaml) | Alpek, S.A.B. de C.V. | materiales | corporativo | USD | 2021-2025 | 6,585 | -150 | 3 de 3 |  |
| [CEMEX](CEMEX.yaml) | Cemex, S.A.B. de C.V. | materiales | corporativo | USD | 2021-2025 | 16,132 | 861 | 25 de 40 | A1 |
| [CMOCTEZ](CMOCTEZ.yaml) | Corporación Moctezuma, S.A.B. de C.V. | materiales | corporativo | MXN | 2016-2025 | 20,379 | 6,261 | 35 de 37 |  |
| [GCC](GCC.yaml) | GCC, S.A.B. de C.V. | materiales | corporativo | USD | 2021-2025 | 1,409 | 299 | 38 de 40 |  |
| [GMEXICO](GMEXICO.yaml) | Grupo México, S.A.B. de C.V. | materiales | corporativo | USD | 2021-2025 | 18,177 | 4,923 | 36 de 36 | A2 |
| [ICH](ICH.yaml) | Industrias CH, S.A.B. de C.V. | materiales | corporativo | MXN | 2021-2025 | 32,993 | 867 | 36 de 40 |  |
| [ORBIA](ORBIA.yaml) | Orbia Advance Corporation, S.A.B. de C.V. | materiales | corporativo | USD | 2021-2025 | 7,619 | -457 | 36 de 40 |  |
| [PEOLES](PEOLES.yaml) | Industrias Peñoles, S.A.B. de C.V. | materiales | corporativo | USD | 2021-2025 | 8,647 | 1,373 | 33 de 34 | A3 |
| [AMX](AMX.yaml) | América Móvil, S.A.B. de C.V. | telecom_medios | corporativo | MXN | 2021-2025 | 943,638 | 82,819 | 32 de 40 | A1 |
| [LASITE](LASITE.yaml) | Sitios Latinoamérica, S.A.B. de C.V. (LASITE) | telecom_medios | corporativo | MXN | 2023-2025 | 16,444 | 2,228 | 21 de 30 |  |
| [MEGA](MEGA.yaml) | Megacable Holdings, S.A.B. de C.V. | telecom_medios | corporativo | MXN | 2021-2025 | 35,430 | 2,793 | 32 de 40 |  |
| [TLEVISA](TLEVISA.yaml) | Grupo Televisa, S.A.B. | telecom_medios | corporativo | MXN | 2021-2025 | 58,878 | -9,168 | 23 de 40 |  |

\* Margen financiero (en Q, producto de inversiones).
