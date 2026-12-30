# 14 · Susceptibilidad a Deslizamientos Forestales (`suscDeslizamiento`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Susceptibilidad a Deslizamientos Forestales |
| **Categoría** | Susceptibilidad y Riesgo |
| **Módulo / Visor** | Monitoreo Diario |
| **Unidad** | índice compuesto (0.0 a 1.0) |
| **Fuentes de datos** | DEM 20 m (IGN) / CHIRPS v3.0 (30 días) / ECMWF IFS (suelo) / Copernicus Sentinel-3 OLCI (NDVI) |
| **Sensor / Reanálisis** | Modelo heurístico-físico ponderado con pendiente real en UTM 15N + lluvia + saturación + cobertura |
| **Resolución nativa** | Pendiente nativa 20 m (DEM) + 300 m (NDVI) + 5 km (CHIRPS) integrados a 250 m/pix |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB) |
| **Temporalidad** | Diaria · Actualización 2×/día |
| **Período de referencia** | Operativo diario continuo |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, DEFLATE): índice continuo de Susceptibilidad a Deslizamientos [0.05–0.95] (<0.30 baja, 0.30–0.55 media, 0.55–0.75 alta, >0.75 crítica; NoData = −9999.0). |

## Descripción

Índice espacial de susceptibilidad dinámica a movimientos de ladera en áreas forestales considerando pendiente del terreno, saturación edáfica, lluvia acumulada de 30 días y anclaje radicular.

## Fórmula / Expresión matemática

S_desl = clip( [0.45·F_pend + 0.30·F_sat + 0.25·F_lluvia30d] × clip(1.20 − 0.40·NDVI, 0.70, 1.20), 0.05, 0.95 )

## Variables de la fórmula

F_pend = clip(pendiente/35°, 0, 1): pendiente normalizada derivada del DEM 20 m (IGN) en proyección métrica UTM 15N; F_sat = clip((s1_m3 − 0.20)/0.28, 0, 1): saturación superficial del suelo 0–7 cm (ECMWF IFS ajustado por relieve); F_lluvia30d = clip(P_30d/300, 0, 1): lluvia acumulada de 30 días (CHIRPS v3.0 con factor orográfico); clip(1.20 − 0.40·NDVI, 0.70, 1.20): factor de amortiguamiento radicular por cobertura boscosa (Sentinel-3 OLCI).

## Metodología de procesamiento

1) Derivación de la pendiente real del terreno en grados a partir del DEM 20 m (IGN) en proyección métrica UTM 15N, normalizada al umbral de 35° sobre la malla maestra de 250 m (1840×1840 px). 2) Integración de los detonantes hidrometeorológicos diarios remuestreados a 250 m: saturación superficial del suelo (0–7 cm de ECMWF IFS con ajuste topográfico de altitud y pendiente) y precipitación acumulada móvil de 30 días (CHIRPS v3.0 ajustada por factor orográfico). 3) Suma ponderada (45% pendiente + 30% saturación + 25% lluvia 30d) modulada multiplicativamente por el factor de protección del dosel vegetal (NDVI Sentinel-3 OLCI, entre 0.70 en bosque denso y 1.20 en suelo descubierto) y recortada al rango [0.05, 0.95].

## Uso forestal y umbrales

< 0.30: baja; 0.30–0.55: media; 0.55–0.75: alta (precaución en caminos forestales y extracción maderera); > 0.75: crítica (priorizar protección de cobertura y vigilancia en laderas inestables).

## Limitaciones técnicas

No incorpora litología, fallas geológicas locales ni cortes artificiales de carreteras; constituye un índice hidrometeorológico-topográfico de referencia.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Susceptibilidad a Deslizamientos Forestales (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala. Fuentes primarias: pendiente topográfica DEM 20 m (IGN), precipitación 30 días CHIRPS v3.0 (UCSB), saturación del suelo ECMWF IFS (HTESSEL) y cobertura vegetal NDVI Copernicus Sentinel-3 OLCI (CLMS).
