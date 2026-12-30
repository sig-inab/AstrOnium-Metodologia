# 32 · Susceptibilidad a Deslizamientos en Zonas Forestales (WRF + DEM 20 m) (`suscDeslizamientoWrf`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Susceptibilidad a Deslizamientos en Zonas Forestales (WRF + DEM 20 m) |
| **Categoría** | Susceptibilidad Quincenal (WRF Oficial) |
| **Módulo / Visor** | Susceptibilidad Climática Forestal (ArcGIS Experience Builder · Portal SIG-INAB) |
| **Unidad** | índice 0–100 (Muy Baja a Muy Alta) |
| **Fuentes de datos** | DEM 20 m (IGN) + INSIVUMEH WRF (pp72h, ppd, soilw40_100cm_3d, soilw100_200cm_3d) + Red ANACAFE + Red Privada REDMET ICC (~189 estaciones, QC OMM-488) + Sentinel-3 OLCI NDVI (250 m) |
| **Sensor / Reanálisis** | DEM 20 m + WRF INSIVUMEH 4 km + Sentinel-3 OLCI |
| **Resolución nativa** | DEM 20 m (pendiente @ 250 m) + WRF 4 km |
| **Resolución de despliegue** | 250 m/pix (GeoTIFF en GTM oficial IGN · Despliegue web en Web-Mercator EPSG:3857) |
| **Temporalidad** | Quincenal (Diagnóstico 15 días + Perspectiva 15 días) |
| **Período de referencia** | Lluvia detonante 72 h + acumulado 15 días + saturación del perfil 40–200 cm |
| **Sistema de referencia espacial** | GTM (Guatemala Transverse Mercator, oficial IGN) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, DEFLATE, GTM): índice continuo de Susceptibilidad a Deslizamientos WRF-DEM [0–100] (5 clases oficiales Muy Baja a Muy Alta; NoData = −9999.0). |

## Descripción

Evalúa la predisposición a movimientos en masa en tierras forestales combinando pendiente topográfica, saturación hídrica del suelo en profundidad, lluvia detonante (72 h y quincenal) y grado de protección del dosel vegetal (NDVI 250 m).

## Fórmula / Expresión matemática

Desl = 100·(0.36·Pendiente + 0.30·Lluvia(72h,15d) + 0.22·Saturacion_Suelo + 0.12·(1−NDVI)) · M_pendiente

## Variables de la fórmula

Pendiente: grados derivados del DEM 20 m; Lluvia: pp72h y acumulado 15d WRF; Saturacion_Suelo: soilw40_100cm_3d y soilw100_200cm_3d (o ASMU/ASML si disponibles); M_pendiente: atenuador en zonas planas.

## Metodología de procesamiento

1) Derivación de la pendiente real en grados desde el DEM 20 m (IGN) en proyección métrica (normalizada entre 5° y 32°) sobre la malla de 250 m. 2) Integración de la lluvia detonante WRF calibrada por Regresión-Kriging adaptativa (σ ≈ 20 km sobre ANACAFE + ICC: 60% acumulado reciente pp72h [10–120 mm] + 40% acumulado 15d [25–260 mm]), saturación edáfica profunda (65% soilw40_100cm_3d + 35% soilw100_200cm_3d [22–48%], con soporte automático para capas ASMU/ASML de INSIVUMEH cuando estén activas) y exposición del suelo (0.75 − NDVI Sentinel-3 OLCI). 3) Suma ponderada (36% pendiente + 30% lluvia + 22% saturación + 12% falta de dosel) atenuada físicamente en zonas planas mediante el factor clip(0.35 + 0.85·F_pend, 0.20, 1.0) y escalada de 0 a 100.

## Uso forestal y umbrales

≥ 60 (Alta) y ≥ 80 (Muy Alta) identifican cuencas y laderas de alta pendiente bajo saturación hídrica intensa.

## Limitaciones técnicas

No incorpora litología detallada ni estabilidad geotécnica puntual de taludes de carreteras.

## Cita sugerida

> Instituto Nacional de Bosques (INAB) & INSIVUMEH. (2026). Susceptibilidad a Deslizamientos Forestales WRF-DEM (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — INAB. Fuentes primarias: WRF INSIVUMEH, DEM 20 m (IGN) y Copernicus Sentinel-3 OLCI; calibración in situ con registros de la Asociación Nacional del Café (ANACAFE) y del Instituto Privado de Investigación sobre Cambio Climático (ICC).
