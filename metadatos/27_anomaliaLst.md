# 27 · Anomalía Térmica Terrestre (LST ΔT) (`anomaliaLst`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Anomalía Térmica Terrestre (LST ΔT) |
| **Categoría** | Climatología Forestal |
| **Módulo / Visor** | Climatología Forestal |
| **Unidad** | °C (anomalía respecto a Normal OMM 1991–2020) |
| **Fuentes de datos** | NASA POWER Reanalysis (MERRA-2 0.5°×0.625°, 80 nodos, 1981–presente) / Copernicus ERA5-Land + Normal Estándar OMM 1991–2020 |
| **Sensor / Reanálisis** | Reanálisis climático NASA POWER MERRA-2 (1981–presente; respaldo ERA5-Land / TerraClimate) |
| **Resolución nativa** | 0.5°×0.625° (malla espacial 10×8 = 80 nodos NASA POWER MERRA-2, serie 1981–presente) |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB, remuestreo bilineal sin distorsión de anomalía) |
| **Temporalidad** | Mensual · Actualización quincenal |
| **Período de referencia** | Normal Climatológica Estándar OMM 1991–2020 (OMM-N° 1203) |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de Anomalía Térmica Terrestre (LST ΔT) expresado en °C (anomalía respecto a Normal OMM 1991–2020); píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Desviación mensual de la temperatura superficial terrestre respecto al promedio histórico de 30 años (1991–2020), permitiendo cuantificar calentamiento o enfriamiento anómalo por región.

## Fórmula / Expresión matemática

ΔT(x,y,m) = T_mes(x,y,m) − (1/30) Σ_{y=1991}^{2020} T(x,y,m,y)

## Variables de la fórmula

T_mes: temperatura media mensual observada/reanálisis (°C); término de suma: Normal Climatológica Estándar OMM 1991–2020 para el mismo mes calendario m.

## Metodología de procesamiento

1) Construcción de la serie mensual histórica de temperatura media superficial (1981–presente) sobre el territorio de Guatemala a partir del reanálisis real NASA POWER MERRA-2 (malla espacial 10×8 = 80 nodos, respaldo ERA5-Land / TerraClimate), con T_media = 0.5·(Tmax + Tmin) y bloqueo estricto contra almacenamiento en caché de respaldos sintéticos. 2) Cálculo de la Normal Climatológica Estándar OMM 1991–2020 (OMM-N° 1203) para el mismo mes calendario y obtención de la desviación térmica mensual ΔT = clip(T_mes − T_norm_1991_2020, −4.5, +4.5 °C) a resolución nativa. 3) Remuestreo bilineal puro a la malla nacional de 250 m (1840×1840 px) sin multiplicadores altitudinales artificiales (el gradiente térmico estático se cancela físicamente al sustraer la normal local), recortado a −5.0 a +5.0 °C y exportado a GeoTIFF Float32.

## Uso forestal y umbrales

−0.5 a +0.5 °C: rango normal; +0.5 a +1.5 °C: mes cálido (mayor evaporación); > +1.5 °C: anomalía cálida fuerte (alerta de estrés térmico forestal y mayor ignición); < −1.0 °C: mes significativamente más frío de lo normal.

## Limitaciones técnicas

Al derivar de reanálisis (~9 km), suaviza islas de calor urbanas muy puntuales o microclimas de barrancos.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Anomalía Térmica Terrestre Mensual ΔT vs. Normal OMM 1991–2020 (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Módulo de Climatología Forestal de Guatemala. Fuentes primarias: reanálisis NASA POWER MERRA-2 (1981–2026), estándar OMM-N° 1203 y malla nacional INAB.
