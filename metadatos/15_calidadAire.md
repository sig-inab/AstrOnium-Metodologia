# 15 · Calidad del Aire — Material Particulado Fino (PM2.5) (`calidadAire`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Calidad del Aire — Material Particulado Fino (PM2.5) |
| **Categoría** | Susceptibilidad y Riesgo |
| **Módulo / Visor** | Monitoreo Diario |
| **Unidad** | µg/m³ |
| **Fuentes de datos** | Copernicus Atmosphere Monitoring Service (CAMS Global) + DEM 20 m (IGN) |
| **Sensor / Reanálisis** | Modelo atmosférico químico global Copernicus CAMS (ECMWF / UE) |
| **Resolución nativa** | ~40 km (CAMS Global) desagregado barométricamente a 250 m/pix |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB) |
| **Temporalidad** | Diaria · Actualización 2×/día |
| **Período de referencia** | Operativo diario continuo |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de Calidad del Aire — Material Particulado Fino (PM2.5) expresado en µg/m³; píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Concentración superficial estimada de material particulado fino (≤ 2.5 µm), esencial para vigilancia de plumas de humo generadas por incendios forestales y quemas agrícolas.

## Fórmula / Expresión matemática

PM2.5_cal(x,y) = clip( PM2.5_CAMS(x,y) × clip(exp(−0.5 · Z_DEM(x,y) / 3000), 0.60, 1.25), 3.0, 120.0 )

## Variables de la fórmula

PM2.5_CAMS: concentración superficial (µg/m³) obtenida en malla regular 9×9 del modelo Copernicus CAMS Global (acotada a 2–140 µg/m³); Z_DEM: elevación topográfica (m s. n. m.) del DEM 20 m (IGN); exp(−0.5·Z_DEM/3000): factor de atenuación exponencial por altura de capa límite atmosférica.

## Metodología de procesamiento

1) Consulta automatizada 2×/día vía HTTP de la malla regular de 9×9 (81 nodos sobre Guatemala entre 13.5°–18.0° N y 92.5°–88.0° W) del modelo químico atmosférico Copernicus CAMS Global (dominio cams_global vía API Open-Meteo Air Quality, con recorte a 2–140 µg/m³ y respaldo base regional ante mantenimiento). 2) Remuestreo bilineal del campo de concentración superficial a la malla nacional de 250 m (1840×1840 px). 3) Aplicación del ajuste barométrico/altitudinal exponencial sobre el DEM 20 m (IGN) (clip(exp(−0.5·Z_DEM/3000), 0.60, 1.25)) para representar la menor concentración de aerosoles en cumbres elevadas, recortando la salida final a 3–120 µg/m³.

## Uso forestal y umbrales

Guía OMS / AQI: ≤ 15 µg/m³ (buena); 15–35 µg/m³ (moderada); 35–55 µg/m³ (insalubre para grupos sensibles / presencia de humo regional); > 55 µg/m³ (insalubre / alerta por humo denso de incendios forestales).

## Limitaciones técnicas

Focos de incendio muy recientes o de pequeña extensión (< 10 ha) pueden no reflejarse inmediatamente hasta el siguiente ciclo de asimilación satelital de CAMS.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Calidad del Aire — Material Particulado Fino PM2.5 (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala. Fuentes primarias: modelo químico atmosférico Copernicus Atmosphere Monitoring Service (CAMS Global / ECMWF) y ajuste barométrico altitudinal con DEM 20 m (IGN).
