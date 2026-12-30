# 01 · Precipitación Diaria (Observada + Pronóstico 0–72 h) (`precip`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Precipitación Diaria (Observada + Pronóstico 0–72 h) |
| **Categoría** | Monitoreo Diario |
| **Módulo / Visor** | Monitoreo Diario |
| **Unidad** | mm |
| **Fuentes de datos** | CHIRPS v3.0 (UCSB Climate Hazards Center) / ECMWF IFS 0.25° + DEM 20 m (IGN) |
| **Sensor / Reanálisis** | CHIRPS v3.0 (satélite IR + estaciones pluviométricas) con respaldo continuo y pronóstico ECMWF IFS Open Data |
| **Resolución nativa** | 0.05° (~5 km CHIRPS v3.0) / 0.25° (~27 km ECMWF IFS) |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB) |
| **Temporalidad** | Diaria (acumulado 24 h) · Horizontes Hoy, +24 h, +48 h y +72 h · Actualización 2×/día |
| **Período de referencia** | Operativo diario continuo (último observado CHIRPS v3.0 + ciclo IFS 00/12 UTC) |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de Precipitación Diaria (Observada + Pronóstico 0–72 h) expresado en mm; píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Precipitación total acumulada en 24 horas desagregada topoclimáticamente con factor orográfico sobre la malla nacional de 250 m/pix.

## Fórmula / Expresión matemática

P_cal(x,y) = P_base(x,y) × [1 + α_oro × (Z_DEM(x,y) − Z_base(x,y)) / 1000]

## Variables de la fórmula

P_base: precipitación observada CHIRPS v3.0 o pronosticada ECMWF IFS (mm); Z_DEM: elevación del DEM 20 m (IGN) (m); Z_base: elevación suavizada del modelo base (m); α_oro: factor de amplificación orográfica calibrado por pendiente y exposición.

## Metodología de procesamiento

1) Adquisición diaria con guardia estricta de fecha: utiliza CHIRPS v3.0 HTTP directo cuando su rezago es ≤2 días respecto a la corrida; ante mayor latencia satelital utiliza ECMWF IFS 24 h del día en curso (conservando CHIRPS v3.0 para el acumulado de 30 días). 2) Remuestreo bilineal al dominio nacional de 250 m (1840×1840 px) y ajuste orográfico derivado del DEM (20 m). 3) Calibración diaria en tierra mediante Regresión-Kriging adaptativa (σ = 0.18° ≈ 20 km, ganancia β ∈ [0, 1] y control suave de intermitencia seco/húmedo) frente a estaciones limpias ANACAFE + ICC filtradas estrictamente a la misma fecha (±1 día) bajo validación cruzada LOOCV.

## Uso forestal y umbrales

< 1 mm/d: día seco (evalúa racha seca CDD); 10–30 mm/d: lluvia moderada benéfica para recarga y plantaciones; ≥ 50 mm/24–48 h: lluvia intensa con incremento de escorrentía y alerta preventiva por saturación en laderas.

## Limitaciones técnicas

Los productos satelitales de ~5 km pueden subestimar eventos convectivos muy localizados (< 3 km). CHIRPS v3.0 tiene un rezago operativo habitual de 1–2 días cubierto automáticamente con ECMWF IFS.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Precipitación Diaria Calibrada (250 m/pix) [Conjunto de datos geoespaciales]. Sistema de Monitoreo Climático Forestal de Guatemala (AstrOnium). Fuentes primarias: CHIRPS v3.0 (UCSB) y ECMWF IFS; calibración in situ con registros meteorológicos de la Asociación Nacional del Café (ANACAFE) y del Instituto Privado de Investigación sobre Cambio Climático (ICC).
