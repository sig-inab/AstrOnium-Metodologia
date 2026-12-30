# 25 · Índice de Aridez De Martonne (`martonne`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Índice de Aridez De Martonne |
| **Categoría** | Climatología Forestal |
| **Módulo / Visor** | Climatología Forestal |
| **Unidad** | adimensional |
| **Fuentes de datos** | CHIRPS v3.0 / Copernicus ERA5-Land |
| **Sensor / Reanálisis** | Precipitación mensual CHIRPS v3.0 + temperatura media ERA5-Land |
| **Resolución nativa** | ~5 km |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB) |
| **Temporalidad** | Mensual · Actualización quincenal |
| **Período de referencia** | Último mes cerrado + series 24m / 36m / 5 años |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de Índice de Aridez De Martonne expresado en adimensional; píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Clasificación bioclimática mensual del grado de aridez o humedad, útil para zonificación de especies forestales y análisis comparativo de ecosistemas secos (Corredor Seco) vs. húmedos.

## Fórmula / Expresión matemática

I_m = (12 × P_mensual) / (T_media_mensual + 10)

## Variables de la fórmula

P_mensual: lluvia total del mes (mm); T_media_mensual: temperatura media mensual (°C); factor 12 para homologar a la escala anual de De Martonne (1926).

## Metodología de procesamiento

1) Extracción en la malla climática nativa (~5 km) del último mes calendario cerrado para la precipitación acumulada mensual (CHIRPS v3.0 / ERA5-Land) y la temperatura media mensual (ERA5-Land). 2) Cálculo directo del índice bioclimático mensual de De Martonne (I_m = 12·P_mensual / max(T_media + 10, 1.0)) a resolución nativa (~5 km) para homologar el grado de aridez a la escala anual clásica (De Martonne, 1926). 3) Remuestreo bilineal a la malla nacional de 250 m (1840×1840 px) con modulación orográfica derivada del DEM 20 m (IGN) (clip(1 + 0.00020·ΔZ, 0.80, 1.30)), acotado a 0–350 y exportado a GeoTIFF Float32.

## Uso forestal y umbrales

< 15: árido; 15–30: semiárido (Corredor Seco); 30–60: subhúmedo a húmedo; > 60: muy húmedo / perhúmedo (bosques lluviosos y nubosos).

## Limitaciones técnicas

Índice empírico bioclimático; no incluye viento ni radiación solar.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Índice de Aridez Mensual De Martonne (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Módulo de Climatología Forestal de Guatemala. Fuentes primarias: CHIRPS v3.0 (UCSB), reanálisis Copernicus C3S ERA5-Land y DEM 20 m (IGN); índice bioclimático de De Martonne (1926).
