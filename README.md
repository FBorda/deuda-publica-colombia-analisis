# Análisis de la deuda pública de Colombia (1996-2031)

## Objetivo
Analizar la evolución y sostenibilidad de la deuda pública colombiana combinando dos fuentes
internacionales oficiales, comparando dos definiciones distintas de deuda pública (gobierno
central vs. gobierno general), documentando las limitaciones reales de los datos en vez de
ocultarlas, y comunicando los hallazgos de forma clara para un público no necesariamente técnico.

## Fuentes de datos
1. **FRED / Banco Mundial** — Deuda del gobierno central, % del PIB (serie `DEBTTLCOA188A`),
   1998-2024. https://fred.stlouisfed.org/series/DEBTTLCOA188A
2. **FMI** — Deuda bruta del gobierno general, % del PIB (WEO, serie `GGXWDG_NGDP`), 1996-2031
   (incluye proyecciones oficiales desde 2025, según el World Economic Outlook de octubre 2026).
   https://www.imf.org/external/datamapper/GGXWDG_NGDP/COL

## Metodología
- Ambas series se cargaron directamente desde sus APIs públicas con Python (`pandas`, `requests`),
  sin descargas manuales, para que el análisis sea reproducible.
- Se cargaron en una base de datos SQLite local y se combinaron con una consulta SQL (`LEFT JOIN`)
  ancladas en la serie del FMI, que tiene cobertura completa 1996-2031.
- Se documentó explícitamente qué años del FMI son proyección (2025 en adelante) en vez de asumir
  que toda la serie histórica es dato observado.
- La serie de gobierno central tiene 6 años sin dato (2001, 2002, 2004, 2005, 2006, 2007). Se
  decidió dejarlos como valores faltantes explícitos, sin interpolar, y marcarlos visualmente en
  la gráfica en vez de ocultarlos detrás de una línea continua.

## Hallazgo metodológico: dos definiciones de deuda pública no son intercambiables
Las dos series miden conceptos distintos — deuda del gobierno central vs. deuda bruta del
gobierno general (que incluye entidades territoriales y seguridad social) — por lo que difieren
sustancialmente en el mismo año (ej. 2020: 91,2% vs. 65,3% del PIB). No deberían fusionarse en
un solo número sin esta aclaración.

## Principales hallazgos
- Pico histórico de deuda en 2020 por la pandemia (91,2% del PIB, gobierno central).
- Posible efecto rezagado de la crisis financiera de 2008, visible entre 2008 y 2010 en la serie
  del FMI (de 32,4% a 36,5% del PIB), con un retroceso posterior hacia 2012.
- Tendencia de reducción post-pandemia hasta 2023-2024, con proyecciones oficiales del FMI que
  anticipan una nueva fase de incremento hacia 2027-2029.

## Limitaciones conocidas
- 6 años sin dato en la serie de gobierno central (ver gráfica y zona sombreada).
- Las cifras de 2025 en adelante son proyecciones del FMI, no datos observados.

## Herramientas
Python (pandas, requests, matplotlib), SQL (SQLite), Google Colab.

## Autor
Fabián Borda — Economista, Magíster en Economía.
