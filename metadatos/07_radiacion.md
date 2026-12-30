# 07 · Radiación Solar Incidente (Onda Corta) (`radiacion`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Radiación Solar Incidente (Onda Corta) |
| **Categoría** | Monitoreo Diario |
| **Módulo / Visor** | Monitoreo Diario |
| **Unidad** | MJ/m²/día |
| **Fuentes de datos** | ECMWF IFS (shortwave_radiation) + DEM 20 m (IGN) |
| **Sensor / Reanálisis** | Modelo global ECMWF IFS Open Data (radiación de onda corta en superficie) |
| **Resolución nativa** | 0.25° (~27 km) |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB) |
| **Temporalidad** | Diaria (integración 24 h) · Actualización 2×/día |
| **Período de referencia** | Operativo diario continuo |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de Radiación Solar Incidente (Onda Corta) expresado en MJ/m²/día; píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Energía solar de onda corta acumulada durante 24 horas incidente sobre superficie horizontal, motor principal de la fotosíntesis forestal y la evapotranspiración.

## Fórmula / Expresión matemática

Rs_cal(x,y) = Rs_IFS(x,y) × [1 + 2×10⁻⁵ × (Z_DEM(x,y) − Z_IFS(x,y))] / 0.75_ref

## Variables de la fórmula

Rs_IFS: radiación solar acumulada diaria (MJ/m²/d); coeficiente altitudinal de transmitancia atmosférica de cielo despejado FAO-56 (0.75 + 2×10⁻⁵ × Z).

## Metodología de procesamiento

1) Ingesta automatizada 2×/día de la radiación solar incidente de onda corta acumulada en 24 horas (shortwave_radiation, en MJ/m²/día) desde ECMWF IFS Open Data (0.25°), con respaldo físico FAO-56 de radiación extraterrestre (Ra) atenuada por nubosidad acoplada a la precipitación diaria cuando el campo satelital/sinóptico no está disponible. 2) Remuestreo bilineal sobre la malla maestra nacional de 250 m (1840×1840 px) y corrección altitudinal de transmitancia atmosférica de cielo despejado según Allen et al. (1998, FAO-56) mediante la razón (0.75 + 2×10⁻⁵·Z_DEM) / (0.75 + 2×10⁻⁵·Z_IFS) sobre el DEM 20 m (IGN). 3) Recorte al rango físico operativo (4–32 MJ/m²/día) y exportación como GeoTIFF Float32, PNG visual y matriz numérica u16.

## Uso forestal y umbrales

< 10 MJ/m²/d: alta nubosidad (baja demanda evaporativa); 14–20 MJ/m²/d: insolación típica tropical; > 23 MJ/m²/d: alta radiación (máxima demanda evaporativa y calentamiento superficial en áreas abiertas o viveros).

## Limitaciones técnicas

No incorpora sombreado topográfico horario por paredes de cañones ni interceptación específica por arquitectura de copa.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Radiación Solar Incidente de Onda Corta (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala. Fuentes primarias: ECMWF IFS Open Data, ajuste de transmitancia altitudinal FAO-56 (Allen et al., 1998) y DEM 20 m (IGN).
