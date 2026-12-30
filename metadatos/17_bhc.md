# 17 · Balance Hídrico Climático Mensual (BHC) (`bhc`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Balance Hídrico Climático Mensual (BHC) |
| **Categoría** | Climatología Forestal |
| **Módulo / Visor** | Climatología Forestal |
| **Unidad** | mm/mes |
| **Fuentes de datos** | CHIRPS v3.0 / Copernicus ERA5-Land (ET0 FAO-56 Penman-Monteith) |
| **Sensor / Reanálisis** | Reanálisis ERA5-Land + precipitación observada CHIRPS v3.0 |
| **Resolución nativa** | ~5 km (cálculo nativo) |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB) |
| **Temporalidad** | Mensual · Actualización quincenal |
| **Período de referencia** | Último mes cerrado + series interactivas de 24m / 36m / 5 años |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de Balance Hídrico Climático Mensual (BHC) expresado en mm/mes; píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Diferencia mensual entre oferta de agua (precipitación) y demanda evaporativa atmosférica (ET0 FAO-56), indicando superávit (> 0) o déficit (< 0) hídrico climático.

## Fórmula / Expresión matemática

BHC = P_mensual − ET0_FAO56_mensual

## Variables de la fórmula

P_mensual: precipitación acumulada del mes (mm); ET0_FAO56_mensual: evapotranspiración potencial mensual Penman-Monteith (mm).

## Metodología de procesamiento

1) Construcción mensual sobre malla climática nativa (~5 km) de la serie histórica 1981–presente combinando precipitación mensual CHIRPS v3.0 / ERA5-Land y evapotranspiración potencial mensual ET0 FAO-56 Penman-Monteith (Allen et al., 1998) derivada de ERA5-Land. 2) Cálculo físico del balance hídrico climático mensual D = P_mensual − ET0_FAO56 a resolución nativa (~5 km), empleado simultáneamente como serie base para los índices SPEI-3, SPEI-6 y SPEI-12. 3) Desagregación cartográfica a 250 m (1840×1840 px) aplicando sobre el DEM 20 m (IGN) el factor orográfico de precipitación (clip(1 + 0.00020·ΔZ, 0.80, 1.30)) y el gradiente altitudinal de evapotranspiración (−0.014·ΔZ mm/mes), obteniendo BHC_250m = clip(P_250m − ET0_250m, −300, +900 mm).

## Uso forestal y umbrales

< −80 mm: déficit hídrico fuerte (estrés sostenido); −25 a +25 mm: equilibrio hídrico; > +100 mm: superávit hídrico favorable para recarga de acuíferos y crecimiento forestal.

## Limitaciones técnicas

Es un balance climático (atmósfera-superficie); no modela almacenamiento ni escurrimiento subterráneo específico de cada cuenca.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Balance Hídrico Climático Mensual FAO-56 (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Módulo de Climatología Forestal de Guatemala. Fuentes primarias: CHIRPS v3.0 (UCSB), reanálisis Copernicus C3S ERA5-Land, ecuación FAO-56 Penman-Monteith (Allen et al., 1998) y DEM 20 m (IGN).
