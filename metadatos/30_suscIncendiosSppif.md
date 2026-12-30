# 30 · Susceptibilidad a Incendios Forestales (SPPIF / WRF INSIVUMEH) (`suscIncendiosSppif`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Susceptibilidad a Incendios Forestales (SPPIF / WRF INSIVUMEH) |
| **Categoría** | Susceptibilidad Quincenal (WRF Oficial) |
| **Módulo / Visor** | Susceptibilidad Climática Forestal (ArcGIS Experience Builder · Portal SIG-INAB) |
| **Unidad** | índice 0–100 (Muy Baja a Muy Alta) |
| **Fuentes de datos** | INSIVUMEH WRF (Tmax, RH, ppd, veldmax, p_incendios_exp) + Copernicus Sentinel-3 OLCI NDVI (reesampleado a 250 m) + Red ANACAFE + Red Privada REDMET ICC (~189 estaciones, QC OMM-488) + TipoEcosistemasGuatemala_Geo |
| **Sensor / Reanálisis** | WRF INSIVUMEH 4 km + Sentinel-3 OLCI 300 m → 250 m |
| **Resolución nativa** | WRF 4 km + Sentinel-3 OLCI 300 m |
| **Resolución de despliegue** | 250 m/pix (GeoTIFF en GTM oficial IGN · Despliegue web en Web-Mercator EPSG:3857) |
| **Temporalidad** | Quincenal (Diagnóstico 15 días + Perspectiva 15 días) |
| **Período de referencia** | Ventana quincenal oficial WRF + compuesto NDVI Sentinel-3 |
| **Sistema de referencia espacial** | GTM (Guatemala Transverse Mercator, oficial IGN) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, DEFLATE, GTM): índice continuo de Susceptibilidad a Incendios SPPIF-WRF [0–100] (5 clases oficiales Muy Baja a Muy Alta; NoData = −9999.0). |

## Descripción

Susceptibilidad biofísica y meteorológica a incendios forestales basada en la adaptación nacional de la metodología del Sistema de Predicción de Peligro de Incendios Forestales (SPPIF — CONAFOR México), combinando el Índice de Sequedad del Combustible (ISC: combustible muerto WRF + combustible vivo NDVI 250 m) con el índice exponencial oficial p_incendios_exp de INSIVUMEH, viento máximo y tipo de ecosistema, agregado por subregiones, regiones INAB, municipios y departamentos.

## Fórmula / Expresión matemática

ISC = 100·(0.68·CombMuerto(Tmax, 100−RH, CDD, P_15d) + 0.32·CombVivo(NDVI_250m))  ;  S_inc = 0.42·ISC + 0.33·p_inc_exp + 0.15·Vmax + 0.10·F_eco

## Variables de la fórmula

Tmax (°C) calibrada con Red ANACAFE + Red Privada REDMET ICC (QC OMM-488); RH (%); CDD (días secos); NDVI_250m (Sentinel-3 OLCI); p_inc_exp (INSIVUMEH WRF); Vmax (veldmax km/h); F_eco (factor de combustible del ecosistema).

## Metodología de procesamiento

1) Ingesta oficial WRF INSIVUMEH (4 km): para el Diagnóstico (últimos 15 días) descarga diaria de los GeoTIFF t_tmax1.tif, rh1.tif, ppd1.tif, veldmax1.tif y p_incendios_exp1.tif de las corridas 00Z (ecmwf_bmj_4km); para la Perspectiva (próximos 15 días) integra los 15 días de pronóstico oficial desde WRF/regional/translated (ppd, rh, veldmax, p_incendios_exp) y WRF/gfsd1/translated (tmax). 2) Desagregación topoclimática y calibración en tierra a 250 m (1840×1840 px): remuestreo bilineal de cada GeoTIFF, ajuste térmico adiabático (−0.0065 °C/m) y factor orográfico de lluvia (clip(1 + 0.00022·ΔZ, 0.78, 1.32)) sobre el DEM 20 m (IGN); en Diagnóstico se calibran diariamente frente a ~189 estaciones depuradas OMM-488 (ANACAFE + ICC privado, validación LOOCV): Tmax mediante corrección residual gaussiana (σ = 0.35° ≈ 38 km) y precipitación mediante Regresión-Kriging adaptativa (σ = 0.18° ≈ 20 km, ganancia diaria β ∈ [0, 1] y control suave de intermitencia seco/húmedo; validación dual diaria y acumulada 15d), obteniendo días secos consecutivos (CDD <1 mm) y lluvia acumulada de 15 días. 3) Cálculo jerárquico SPPIF (CONAFOR) + INSIVUMEH: el Índice de Sequedad del Combustible (ISC, 0–100) combina 68% combustible muerto (30% Tmax [22–38 °C], 30% sequedad 100−RH [12–62%], 25% CDD [2–14 días] y 15% déficit de lluvia 15d [0–60 mm]) + 32% combustible vivo (déficit de verdor 0.78 − NDVI Sentinel-3 OLCI a 250 m, atenuado en agua/urbano <0.18). El índice final de susceptibilidad integra 42% ISC + 33% p_incendios_exp normalizado [15–145] + 15% viento máximo [10–48 km/h] + 10% factor de combustible por ecosistema (0.90 Bosque Seco, 0.72 Tierras Bajas del Norte, 0.62 Coníferas/Mixto, 0.35 Bosque Nuboso), clasificado en 5 niveles (0–100) y exportado a GeoTIFF 250 m (WGS84 y GTM) y estadísticas territoriales por subregiones INAB, incentivos y obligaciones de repoblación.

## Uso forestal y umbrales

Muy Baja (<20), Baja (20–40), Media (40–60), Alta (60–80), Muy Alta (≥80). Permite focalizar áreas bajo incentivos PINPEP/PROBOSQUE y bosques secos/coníferas.

## Limitaciones técnicas

Evalúa susceptibilidad física del combustible y atmósfera; no predice la ignición antrópica puntual.

## Cita sugerida

> Instituto Nacional de Bosques (INAB) & INSIVUMEH. (2026). Susceptibilidad a Incendios Forestales SPPIF-WRF (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala. Adaptación metodológica de CONAFOR México (SPPIF) con WRF INSIVUMEH y Copernicus Sentinel-3 OLCI; calibración in situ con registros meteorológicos de la Asociación Nacional del Café (ANACAFE) y del Instituto Privado de Investigación sobre Cambio Climático (ICC).
