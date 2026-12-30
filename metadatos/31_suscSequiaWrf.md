# 31 · Susceptibilidad a Sequía Forestal (CDI-WRF + SPEI-3) (`suscSequiaWrf`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Susceptibilidad a Sequía Forestal (CDI-WRF + SPEI-3) |
| **Categoría** | Susceptibilidad Quincenal (WRF Oficial) |
| **Módulo / Visor** | Susceptibilidad Climática Forestal (ArcGIS Experience Builder · Portal SIG-INAB) |
| **Unidad** | índice 0–100 (Muy Baja a Muy Alta) |
| **Fuentes de datos** | INSIVUMEH WRF (ppd, soilw40_100cm, soilw100_200cm, Tmax, Tmin, RH, veldmax) + DEM 20 m (IGN) + Red ANACAFE + Red Privada REDMET ICC (~189 estaciones, QC OMM-488) + CHIRPS v3.0 + Sentinel-3 OLCI NDVI (250 m) + SPEI-3 (CHIRPS v3.0 / ERA5-Land) |
| **Sensor / Reanálisis** | WRF INSIVUMEH 4 km + DEM 20 m + Sentinel-3 OLCI + serie multimes SPEI-3 |
| **Resolución nativa** | WRF 4 km + Sentinel-3 300 m + SPEI-3 ~5 km |
| **Resolución de despliegue** | 250 m/pix (GeoTIFF en GTM oficial IGN · Despliegue web en Web-Mercator EPSG:3857) |
| **Temporalidad** | Quincenal (Diagnóstico 15 días + Perspectiva 15 días) |
| **Período de referencia** | Quincena actual + memoria hídrica acumulada de 3 meses (SPEI-3) |
| **Sistema de referencia espacial** | GTM (Guatemala Transverse Mercator, oficial IGN) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, DEFLATE, GTM): índice continuo de Susceptibilidad a Sequía CDI-WRF [0–100] (5 clases oficiales Muy Baja a Muy Alta; NoData = −9999.0). |

## Descripción

Índice Compuesto de Sequía Forestal que integra el déficit de lluvia quincenal, la humedad profunda del suelo WRF (40–200 cm), el calor y la demanda evaporativa física (ET0 FAO-56 Penman-Monteith con Tmax, Tmin, RH, viento 10 m y DEM), el estrés foliar (NDVI 250 m) y la memoria hídrica trimestral (SPEI-3).

## Fórmula / Expresión matemática

CDI_WRF = 100·(0.24·DefP_15d + 0.26·DefSuelo_40_200 + 0.20·Calor_ET0_FAO56 + 0.15·Estres_NDVI + 0.15·Estres_SPEI3)

## Variables de la fórmula

DefP_15d: déficit de precipitación calibrada 15d; DefSuelo_40_200: déficit en capas soilw40_100cm y soilw100_200cm; Calor_ET0_FAO56: combinación de Tmax y balance ET0(FAO-56 Penman-Monteith)−P; Estres_NDVI: anomalía de verdor 250 m; Estres_SPEI3: sequía trimestral GLO.

## Metodología de procesamiento

1) Consolidación quincenal sobre la malla de 250 m (1840×1840 px) de lluvia acumulada 15d calibrada por Regresión-Kriging adaptativa (WRF + ANACAFE/ICC con σ = 0.18° ≈ 20 km y control de intermitencia + fusión CHIRPS v3.0 en zonas sin estaciones), humedad profunda del suelo WRF (65% capa 40–100 cm + 35% capa 100–200 cm), demanda evaporativa ET₀ FAO-56 Penman-Monteith a 15 días, Tmax calibrada, NDVI Sentinel-3 OLCI y memoria de sequía trimestral SPEI-3. 2) Normalización lineal [0–1] de los 5 componentes (déficit de lluvia 0–75 mm, déficit de suelo 14–42%, calor/déficit ET₀−P, estrés NDVI y −SPEI-3) y suma ponderada (24% lluvia + 26% suelo profundo + 20% calor/ET₀ + 15% NDVI + 15% SPEI-3) escalada de 0 a 100 para Diagnóstico y Perspectiva 15d.

## Uso forestal y umbrales

≥ 60 (Alta) y ≥ 80 (Muy Alta) señalan estrés hídrico y térmico combinado en plantaciones jóvenes y ecosistemas del Corredor Seco y Tierras Bajas.

## Limitaciones técnicas

La humedad del suelo WRF modela el perfil genérico del suelo a 4 km y no captura micro-variaciones locales de compactación o pedregosidad.

## Cita sugerida

> Instituto Nacional de Bosques (INAB) & INSIVUMEH. (2026). Susceptibilidad a Sequía Forestal CDI-WRF (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — INAB. Fuentes primarias: WRF INSIVUMEH, CHIRPS v3.0 y Copernicus Sentinel-3 OLCI; calibración in situ con registros de la Asociación Nacional del Café (ANACAFE) y del Instituto Privado de Investigación sobre Cambio Climático (ICC).
