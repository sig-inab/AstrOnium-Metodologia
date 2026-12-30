# 24 · Días Secos Consecutivos (CDD) (`cdd`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Días Secos Consecutivos (CDD) |
| **Categoría** | Climatología Forestal |
| **Módulo / Visor** | Climatología Forestal |
| **Unidad** | días consecutivos |
| **Fuentes de datos** | CHIRPS v3.0 diario (UCSB) · Definición ETCCDI / OMM |
| **Sensor / Reanálisis** | CHIRPS v3.0 diario observado (0.05°) |
| **Resolución nativa** | 0.05° (~5 km) |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB) |
| **Temporalidad** | Ventana móvil de los últimos 90 días · Actualización quincenal |
| **Período de referencia** | Últimos 90 días calendario |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de Días Secos Consecutivos (CDD) expresado en días consecutivos; píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Duración máxima (en días seguidos) de la racha seca sin precipitación significativa (< 1.0 mm/día) dentro de los últimos 90 días; indicador clave de canícula y peligro de incendios.

## Fórmula / Expresión matemática

CDD_90d = max { k : P(d) < 1.0 mm ∀ d ∈ [t_0, t_0 + k − 1] } en los últimos 90 días

## Variables de la fórmula

P(d): precipitación diaria observada CHIRPS v3.0 (mm); umbral estándar ETCCDI de día seco < 1.0 mm/día.

## Metodología de procesamiento

1) Descarga HTTP directa de los últimos 90 GeoTIFF diarios observados de precipitación CHIRPS v3.0 (0.05° ~5 km, UCSB Climate Hazards Center) sobre el dominio de Guatemala. 2) Barrido secuencial diario píxel a píxel evaluando el umbral estándar ETCCDI / OMM de día seco (< 1.0 mm/día) para contabilizar la racha ininterrumpida máxima de días secos consecutivos en la ventana móvil de 90 días (con estimador físico exponencial de respaldo únicamente si el servidor diario no responde). 3) Cálculo estadístico nativo a ~5 km y remuestreo bilineal para exportación a la malla nacional de 250 m (1840×1840 px) en formato GeoTIFF Float32 y capas web.

## Uso forestal y umbrales

< 10 días: racha normal; 15–25 días: canícula moderada a prolongada (vigilancia en plantaciones recién instaladas); > 30–45 días: racha seca severa (crítico en temporada de incendios forestales).

## Limitaciones técnicas

Una llovizna aislada de 1.2 mm reinicia el contador aunque no recargue significativamente la humedad del suelo.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Días Secos Consecutivos CDD — Ventana Móvil 90 Días (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Módulo de Climatología Forestal de Guatemala. Fuentes primarias: precipitación diaria observada CHIRPS v3.0 (UCSB Climate Hazards Center); definición de índice extremo ETCCDI / OMM.
