# 18 · Balance Ombrotérmico de Gaussen (`gaussen`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Balance Ombrotérmico de Gaussen |
| **Categoría** | Climatología Forestal |
| **Módulo / Visor** | Climatología Forestal |
| **Unidad** | mm (índice ombrotérmico) |
| **Fuentes de datos** | CHIRPS v3.0 / Copernicus ERA5-Land |
| **Sensor / Reanálisis** | Reanálisis ERA5-Land + precipitación CHIRPS v3.0 |
| **Resolución nativa** | ~5 km (cálculo nativo) |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB) |
| **Temporalidad** | Mensual · Actualización quincenal |
| **Período de referencia** | Último mes cerrado + series de 24m / 36m / 5 años |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de Balance Ombrotérmico de Gaussen expresado en mm (índice ombrotérmico); píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Índice clásico bioclimático de Bagnouls y Gaussen que identifica meses ecológicamente secos (cuando la lluvia en mm es menor al doble de la temperatura media en °C).

## Fórmula / Expresión matemática

I_Gaussen = P_mensual − (2 × T_media_mensual)

## Variables de la fórmula

P_mensual: lluvia acumulada del mes (mm); T_media_mensual: temperatura media mensual (°C).

## Metodología de procesamiento

1) Extracción del último mes cerrado en la malla climática nativa (~5 km) de la precipitación mensual acumulada (CHIRPS v3.0 / ERA5-Land) y la temperatura media mensual T_media = 0.5·(Tmax + Tmin) proveniente del cubo histórico ERA5-Land (1981–presente). 2) Evaluación del índice ombrotérmico clásico de Bagnouls y Gaussen (I_Gaussen = P_mensual − 2·T_media) a resolución nativa (~5 km) para identificar meses ecológicamente secos (< 0) frente a meses húmedos (> 0). 3) Remuestreo bilineal a 250 m (1840×1840 px) con refinamiento altitudinal acoplado al DEM 20 m (IGN) (+0.013·ΔZ, coherente con el descenso térmico altitudinal de −2×(−0.0065 °C/m)), acotado a −150 a +900 mm y exportado a GeoTIFF Float32.

## Uso forestal y umbrales

< 0 (P < 2T): mes ecológicamente seco (limitación hídrica para vegetación natural); = 0: umbral ombrotérmico; > 0 (P ≥ 2T): mes húmedo.

## Limitaciones técnicas

Es un índice empírico basado únicamente en lluvia y temperatura; para balances energéticos completos utilizar BHC (FAO-56).

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Balance Ombrotérmico de Gaussen (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Módulo de Climatología Forestal de Guatemala. Fuentes primarias: CHIRPS v3.0 (UCSB), reanálisis Copernicus C3S ERA5-Land y DEM 20 m (IGN); formulación bioclimática de Bagnouls y Gaussen (1953).
