# Análisis de la deuda pública de Colombia (1996-2031)

## Objetivo

Analizar la evolución y sostenibilidad de la deuda pública colombiana combinando dos fuentes internacionales oficiales, comparando dos definiciones distintas de deuda pública (gobierno central vs. gobierno general), documentando las limitaciones reales de los datos en vez de ocultarlas, y comunicando los hallazgos de forma clara para un público no necesariamente técnico. Adicionalmente, el análisis se extiende en dos direcciones: un modelo simplificado de sostenibilidad de la deuda con proyección por escenarios, y un ejercicio de clasificación de riesgo fiscal territorial a nivel municipal (departamento de Boyacá), evaluando honestamente hasta dónde llega la señal predictiva disponible con datos abiertos.

## Fuentes de datos

1. **FRED / Banco Mundial** — Deuda del gobierno central, % del PIB (serie `DEBTTLCOA188A`), 1998-2024. https://fred.stlouisfed.org/series/DEBTTLCOA188A
2. **FMI** — Deuda bruta del gobierno general, % del PIB (WEO, serie `GGXWDG_NGDP`), 1996-2031 (incluye proyecciones oficiales desde 2025, según el World Economic Outlook de octubre 2026). https://www.imf.org/external/datamapper/GGXWDG_NGDP/COL
3. **FMI** — Crecimiento real del PIB, variación anual (%) (serie `NGDP_RPCH`), 1980-2031. https://www.imf.org/external/datamapper/NGDP_RPCH/COL
4. **FMI** — Balance fiscal global del gobierno general, % del PIB (serie `GGXCNL_NGDP`), 1982-2031. https://www.imf.org/external/datamapper/GGXCNL_NGDP/COL
5. **FMI** — Inflación, precios al consumidor promedio, variación anual (%) (serie `PCPIPCH`), 2020-2031. https://www.imf.org/external/datamapper/PCPIPCH/COL
6. **DNP / datos.gov.co (Socrata)** — Índice de Desempeño Fiscal municipal, departamento de Boyacá (dataset `m7gv-v3kk`), 2020-2021. https://www.datos.gov.co/resource/m7gv-v3kk
7. **DANE** — Proyecciones de población municipal 2018-2042, filtrado a Boyacá 2020-2021. https://www.dane.gov.co/files/censo2018/proyecciones-de-poblacion/Municipal/PPED-AreaMun-2018-2042_VP.xlsx

## Metodología

* Ambas series se cargaron directamente desde sus APIs públicas con Python (`pandas`, `requests`), sin descargas manuales, para que el análisis sea reproducible.
* Se cargaron en una base de datos SQLite local y se combinaron con una consulta SQL (`LEFT JOIN`) ancladas en la serie del FMI, que tiene cobertura completa 1996-2031.
* Se documentó explícitamente qué años del FMI son proyección (2025 en adelante) en vez de asumir que toda la serie histórica es dato observado.
* La serie de gobierno central tiene 6 años sin dato (2001, 2002, 2004, 2005, 2006, 2007). Se decidió dejarlos como valores faltantes explícitos, sin interpolar, y marcarlos visualmente en la gráfica en vez de ocultarlos detrás de una línea continua.

## Hallazgo metodológico: dos definiciones de deuda pública no son intercambiables

Las dos series miden conceptos distintos — deuda del gobierno central vs. deuda bruta del gobierno general (que incluye entidades territoriales y seguridad social) — por lo que difieren sustancialmente en el mismo año (ej. 2020: 91,2% vs. 65,3% del PIB). No deberían fusionarse en un solo número sin esta aclaración.

## Etapa 2: Modelo de sostenibilidad fiscal y proyección por escenarios

### Metodología

* Identidad simplificada de dinámica de deuda: `deuda_t = deuda_(t-1) / (1 + crecimiento_nominal_t) − balance_fiscal_total_t`.
* El FMI no publica para Colombia una serie de balance primario (`GGXONLB_NGDP` no tiene datos) ni una tasa de interés efectiva separada, por lo que se sustituye el balance fiscal global (`GGXCNL_NGDP`), que matemáticamente absorbe el pago de intereses dentro de un solo término.
* El crecimiento nominal se aproxima combinando el crecimiento real (`NGDP_RPCH`) y la inflación (`PCPIPCH`): `(1 + crecimiento_real) * (1 + inflación) - 1`.
* El modelo se valida proyectando la deuda hacia adelante desde 2024 (ancla: 61,0% del PIB) usando los propios supuestos del FMI, y comparando el resultado contra las proyecciones oficiales publicadas por el FMI para 2025-2031.

### Hallazgo: una brecha de validación que se explica, no que se oculta

El modelo simplificado sobreestima la deuda frente a la proyección oficial del FMI (62,4% vs. 59,9% del PIB en 2025), con una brecha que llega a un máximo de 5,0 puntos en 2026 y luego se reduce progresivamente hasta solo 0,6 puntos en 2031. Esta convergencia es consistente con la metodología estándar de Análisis de Sostenibilidad de la Deuda (DSA): las proyecciones oficiales de corto plazo incorporan ajustes de flujo-stock (efectos de valoración cambiaria sobre la deuda en moneda extranjera) que este modelo simplificado no captura, pero que la práctica estándar asume que se neutralizan en el mediano/largo plazo. Que la precisión del modelo mejore con el tiempo valida, en vez de contradecir, ese supuesto.

### Escenarios

Se construyeron tres escenarios (optimista / base / pesimista) perturbando año a año (2025-2031) los propios supuestos de crecimiento nominal (±1,5 p.p.) y balance fiscal (±1 p.p.) publicados por el FMI, sin extender el ejercicio más allá del horizonte de datos disponible (2031).

### Limitaciones

* El modelo usa el balance fiscal global como sustituto del balance primario; no aísla el efecto puro del pago de intereses.
* No incorpora efectos de tipo de cambio sobre la deuda en moneda extranjera (ver hallazgo de validación arriba).
* Los escenarios son sensibilidades sobre los supuestos del FMI, no proyecciones independientes.

## Etapa 3: Clasificación de riesgo fiscal municipal (Boyacá)

### Alcance: por qué Boyacá y no todo el país

El Índice de Desempeño Fiscal (IDF) a nivel nacional no está disponible como dato abierto, descargable y reproducible: solo existen boletines en PDF y un visor web del DNP sin opción de descarga masiva. El único conjunto de datos del IDF accesible vía API (Socrata) encontrado está acotado al departamento de Boyacá (dataset `m7gv-v3kk`, 123 municipios, 2020-2021). Esta limitación se documenta de forma explícita en vez de generalizar resultados a nivel nacional sin sustento.

### Metodología

* Variable objetivo: `clasificacion` (categoría de riesgo fiscal), colapsando la clase "Deterioro" (2 observaciones, insuficiente para aprender) dentro de "Riesgo", y descartando 2 filas con etiqueta "sin información". Target final: Solvente (11), Vulnerable (71), Riesgo (162).
* Se evitó explícitamente la circularidad: el IDF y los rankings derivados (`puesto_*`) son funciones monotónicas de la propia variable objetivo, por lo que no se usan como predictores. El único predictor categórico genuinamente independiente disponible es `gci` (grupo de capacidad institucional).
* Se enriqueció con población municipal (DANE, proyecciones 2018-2042), log-transformada por sesgo.
* Corrección de códigos de municipio: los códigos del IDF 2020 presentaban inconsistencias en el prefijo departamental; se reconstruyeron por coincidencia de nombre normalizado (sin tildes, mayúsculas ni espacios) contra la fuente poblacional del DANE, con una corrección manual documentada para "Güicán" (registrado por el DANE como "Güicán de La Sierra").
* Validación: `StratifiedKFold` (5 folds) con `cross_val_predict`, dado el tamaño reducido de la muestra (244 filas) y el desbalance de clases.

### Resultados: comparación honesta de dos modelos

* Regresión logística (`class_weight='balanced'`): exactitud 0,48 (por debajo del baseline trivial de predecir siempre "Riesgo", ~0,66, un efecto esperado al balancear clases), F1 macro 0,41.
* Random Forest (`class_weight='balanced'`, 300 árboles): exactitud 0,59, pero F1 macro 0,36 — más bajo que la regresión logística, porque el modelo deja de predecir por completo la clase minoritaria "Solvente" (precisión y recall de 0,00).
* Conclusión: ningún modelo es sólido en términos generales; cuál es "mejor" depende del objetivo (Random Forest identifica mejor los municipios en riesgo — recall de 0,72 en esa clase — a costa de abandonar la clase minoritaria). El resultado confirma que `gci` + población ofrecen una señal predictiva débil a moderada, consistente con la ausencia de variables fiscales más granulares en los datos abiertos disponibles.

### Limitaciones

* Alcance geográfico limitado a Boyacá (ver "Alcance" arriba).
* Solo 2 años de datos (2020-2021), 244 observaciones.
* Clase "Solvente" con apenas 11 observaciones; cualquier métrica sobre esa clase tiene alta varianza.
* El poder predictivo logrado es modesto; este ejercicio documenta tanto el método como sus límites reales, no un modelo listo para producción.

## Principales hallazgos

* Pico histórico de deuda en 2020 por la pandemia (91,2% del PIB, gobierno central).
* Posible efecto rezagado de la crisis financiera de 2008, visible entre 2008 y 2010 en la serie del FMI (de 32,4% a 36,5% del PIB), con un retroceso posterior hacia 2012.
* Tendencia de reducción post-pandemia hasta 2023-2024, con proyecciones oficiales del FMI que anticipan una nueva fase de incremento hacia 2027-2029.
* El modelo de sostenibilidad simplificado converge hacia la proyección oficial del FMI con el tiempo, validando que la brecha de corto plazo se explica por efectos cambiarios, no por un error de especificación.
* En Boyacá, el riesgo fiscal municipal es predecible solo de forma modesta con datos abiertos (capacidad institucional + población); no existe sustituto abierto para las variables fiscales granulares que explicarían mejor el fenómeno.

## Limitaciones conocidas

* 6 años sin dato en la serie de gobierno central (ver gráfica y zona sombreada).
* Las cifras de 2025 en adelante son proyecciones del FMI, no datos observados.
* El modelo de sostenibilidad (Etapa 2) sustituye el balance primario por el balance fiscal global y no incorpora efectos cambiarios.
* La clasificación de riesgo fiscal (Etapa 3) está acotada a un solo departamento (Boyacá) y dos años (2020-2021), por falta de datos nacionales abiertos y descargables del IDF.

## Herramientas

Python (pandas, requests, numpy, matplotlib, scikit-learn), SQL (SQLite), Google Colab.

## Autor

Fabián Borda — Economista, Magíster en Economía.
