# 29 · Índice Integrado Multi-Amenaza Forestal (IAF — WRF INSIVUMEH) (`suscIntegradaWrf`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Índice Integrado Multi-Amenaza Forestal (IAF — WRF INSIVUMEH) |
| **Categoría** | Susceptibilidad Quincenal (WRF Oficial) |
| **Módulo / Visor** | Susceptibilidad Climática Forestal (ArcGIS Experience Builder · Portal SIG-INAB) |
| **Unidad** | índice 0–100 (5 clases oficiales: Muy Baja a Muy Alta) |
| **Fuentes de datos** | INSIVUMEH (WRF ecmwf_bmj_4km / regional / gfsd1) + Red ANACAFE + Red Privada REDMET ICC (~189 estaciones, QC OMM-488) + CHIRPS v3.0 + DEM 20 m (IGN) + Copernicus Sentinel-3 OLCI NDVI (250 m) + SPEI-3 |
| **Sensor / Reanálisis** | Modelo numérico mesoescala WRF INSIVUMEH (4 km) calibrado diariamente con estaciones limpias ANACAFE + ICC (LOOCV), fusión multiplicativa CHIRPS v3.0 y Sentinel-3 OLCI |
| **Resolución nativa** | WRF 4 km + Sentinel-3 OLCI 300 m + DEM 20 m |
| **Resolución de despliegue** | 250 m/pix (GeoTIFF en GTM oficial IGN · Despliegue web en Web-Mercator EPSG:3857) |
| **Temporalidad** | Quincenal (días 1 y 16) · Doble horizonte: Diagnóstico (últimos 15 días) y Perspectiva (próximos 15 días) |
| **Período de referencia** | Ventana móvil oficial de 15 días (corridas 00Z INSIVUMEH) |
| **Sistema de referencia espacial** | GTM (Guatemala Transverse Mercator, oficial IGN) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, DEFLATE, GTM): Índice Integrado Multi-Amenaza IAF continuo [0–100] (5 clases oficiales: 0–20 Muy Baja, 20–40 Baja, 40–60 Moderada, 60–80 Alta, 80–100 Muy Alta; NoData = −9999.0). |

## Descripción

Envolvente sintética multi-amenaza (0–100) que integra Incendios Forestales (SPPIF), Sequía (CDI-WRF), Deslizamientos y Heladas, cuantificando hectáreas exactas en GTM por subregiones, regiones INAB, municipios, departamentos, regiones REDD+, PINPEP, PROBOSQUE, Obligaciones de Repoblación y Ecosistemas Estratégicos, con sincronización automática quincenal hacia los FeatureServers alojados del Portal SIG-INAB.

## Fórmula / Expresión matemática

IAF = 0.55 · max(S_inc, S_seq, S_des, S_hel) + 0.45 · promedio(2 amenazas principales)

## Variables de la fórmula

S_inc, S_seq, S_des, S_hel: puntajes continuos (0–100) de Incendios (SPPIF), Sequía (CDI-WRF), Deslizamientos y Heladas a 250 m/pix.

## Metodología de procesamiento

1) Ingesta quincenal (días 1 y 16) de las corridas WRF 4 km de INSIVUMEH en doble horizonte: Diagnóstico (últimos 15 días reales de ecmwf_bmj_4km) y Perspectiva (próximos 15 días de regional + gfsd1). 2) Desagregación topoclimática a 250 m (1840×1840 px) con DEM 20 m (IGN) (−0.0065 °C/m en temperatura y factor orográfico en lluvia), calibración diaria con ~189 estaciones limpias OMM-488 (ANACAFE + ICC privado, validación LOOCV: residual gaussiano σ ≈ 38 km en temperatura y Regresión-Kriging adaptativa σ ≈ 20 km con control de intermitencia en lluvia, validada en escala diaria y acumulada 15d) y fusión multiplicativa CHIRPS v3.0 en regiones sin estaciones. 3) Cálculo de las 4 amenazas (Incendios SPPIF, Sequía CDI-WRF, Deslizamientos y Heladas) y consolidación de la envolvente integrada IAF (55% amenaza máxima + 45% promedio de las 2 amenazas dominantes). 4) Cruce zonal sin PII en hectáreas GTM sobre 343 unidades Municipio × Subregión INAB, 10 regiones INAB, 5 regiones REDD+, ecosistemas, Incentivos Forestales y Obligaciones de Repoblación, con sincronización a ArcGIS Enterprise y ownCloud.

## Uso forestal y umbrales

0–20 Muy Baja; 20–40 Baja; 40–60 Moderada; 60–80 Alta; 80–100 Muy Alta. Insumo directo para boletines climáticos forestales quincenales.

## Limitaciones técnicas

Los datos del horizonte Perspectiva (próximos 15 días) reflejan pronóstico dinámico WRF oficial sujeto a incertidumbre sinóptica propia de plazos medios.

## Cita sugerida

> Instituto Nacional de Bosques (INAB) & INSIVUMEH. (2026). Índice Integrado Multi-Amenaza Forestal IAF a 250 m [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Monitoreo Climático Forestal de Guatemala. Fuentes primarias: WRF INSIVUMEH, CHIRPS v3.0 y Copernicus Sentinel-3 OLCI; calibración in situ con registros meteorológicos de la Asociación Nacional del Café (ANACAFE) y del Instituto Privado de Investigación sobre Cambio Climático (ICC).
