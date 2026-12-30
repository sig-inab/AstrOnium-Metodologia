# 12 · Susceptibilidad a Sequía Forestal (CDI) (`suscSequia`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Susceptibilidad a Sequía Forestal (CDI) |
| **Categoría** | Susceptibilidad y Riesgo |
| **Módulo / Visor** | Monitoreo Diario |
| **Unidad** | índice compuesto (0.0 a 1.0) |
| **Fuentes de datos** | CHIRPS v3.0 (30 días) / ECMWF IFS (suelo radicular) / Copernicus Sentinel-3 OLCI (NDVI) |
| **Sensor / Reanálisis** | Índice Combinado de Sequía (Combined Drought Indicator) multi-fuente |
| **Resolución nativa** | Multi-escala: 300 m (NDVI) + 5 km (CHIRPS) + 27 km (suelo) integrados a 250 m/pix |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB) |
| **Temporalidad** | Diaria (con ventana móvil de lluvia 30 días y NDVI decadal 10 días) · Actualización 2×/día |
| **Período de referencia** | Operativo diario continuo |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, DEFLATE): Índice Combinado de Sequía CDI continuo [0.05–0.95] (<0.30 baja, 0.30–0.55 media, 0.55–0.75 alta, >0.75 crítica; NoData = −9999.0). |

## Descripción

Índice Combinado de Sequía (CDI) que sintetiza en un solo mapa el déficit pluviométrico de los últimos 30 días, la sequedad radicular y la respuesta real del dosel vegetal.

## Fórmula / Expresión matemática

CDI = clip( 0.40 × D_suelo + 0.35 × D_lluvia30d + 0.25 × D_NDVI, 0.05, 0.95 )

## Variables de la fórmula

D_suelo = clip((40 − S_prom)/24, 0, 1): déficit de humedad edáfica promedio 0–28 cm (ECMWF IFS ajustado con DEM); D_lluvia30d = clip(1 − P_30d/180, 0, 1): déficit de precipitación acumulada móvil de 30 días (CHIRPS v3.0 con factor orográfico); D_NDVI = clip((0.68 − NDVI)/0.45, 0, 1): déficit de vigor vegetal satelital (Copernicus Sentinel-3 OLCI).

## Metodología de procesamiento

1) Adquisición diaria de tres compartimentos independientes: precipitación acumulada de los últimos 30 días de CHIRPS v3.0 (~5 km por descarga HTTP directa desde UCSB, con respaldo automático ECMWF IFS si el servidor no responde), humedad del suelo 0–28 cm de ECMWF IFS (0.25°) y vigor vegetal NDVI decadal de Copernicus Sentinel-3 OLCI (300 m v3). 2) Remuestreo de todos los insumos a la malla nacional de 250 m (1840×1840 px), aplicando sobre la lluvia el factor orográfico del DEM 20 m (IGN) (clip(1 + 0.00025·ΔZ + 0.004·pendiente, 0.72, 1.48)) y el ajuste topográfico de relieve/pendiente sobre el suelo. 3) Normalización biofísica [0–1] de cada déficit y suma ponderada (40% suelo + 35% lluvia 30d + 25% NDVI) recortada al rango operativo [0.05, 0.95].

## Uso forestal y umbrales

< 0.30: susceptibilidad baja; 0.30–0.55: susceptibilidad media (monitoreo preventivo); 0.55–0.75: alta (activar protocolos de protección contra incendios y reprogramar siembras); > 0.75: crítica.

## Limitaciones técnicas

En época seca normal (febrero–abril) el índice refleja aridez estacional natural; para distinguir anomalía climática extraordinaria debe complementarse con SPEI-3/6 en Climatología Forestal.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Susceptibilidad a Sequía Forestal — Índice Combinado de Sequía CDI (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala. Fuentes primarias: precipitación 30 días CHIRPS v3.0 (UCSB), humedad edáfica ECMWF IFS (HTESSEL), NDVI Copernicus Sentinel-3 OLCI (CLMS) y DEM 20 m (IGN).
