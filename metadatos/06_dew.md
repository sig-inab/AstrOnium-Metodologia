# 06 · Punto de Rocío (2 m) (`dew`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Punto de Rocío (2 m) |
| **Categoría** | Monitoreo Diario |
| **Módulo / Visor** | Monitoreo Diario |
| **Unidad** | °C |
| **Fuentes de datos** | ECMWF IFS 0.25° (d2m) + DEM 20 m (IGN) |
| **Sensor / Reanálisis** | Modelo atmosférico global ECMWF IFS Open Data |
| **Resolución nativa** | 0.25° (~27 km) |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB) |
| **Temporalidad** | Diaria · Actualización 2×/día |
| **Período de referencia** | Operativo diario continuo |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de Punto de Rocío (2 m) expresado en °C; píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Temperatura a la cual el aire alcanza la saturación de vapor de agua; determina la humedad atmosférica absoluta, formación de niebla/rocío y déficit de presión de vapor (VPD).

## Fórmula / Expresión matemática

Td_cal(x,y) = min[ T_cal(x,y), Td_IFS(x,y) − 0.0045 × (Z_DEM(x,y) − Z_IFS(x,y)) ]

## Variables de la fórmula

Td_IFS: punto de rocío a 2 m (°C); −0.0045 °C/m: gradiente vertical estándar de punto de rocío; restricción física Td ≤ T_cal.

## Metodología de procesamiento

1) Ingesta automatizada 2×/día de la temperatura del punto de rocío a 2 m (d2m, media de pasos 0–24 h) del modelo atmosférico global ECMWF IFS Open Data (0.25°). 2) Remuestreo bilineal sobre la malla maestra nacional de 250 m (1840×1840 px) y desagregación vertical sobre el DEM 20 m (IGN) aplicando el gradiente vertical estándar de punto de rocío (−0.0045 °C/m sobre ΔZ = Z_DEM − Z_IFS). 3) Cálculo acoplado de la presión real de vapor (ea, con restricción termodinámica de saturación ea ≤ 0.99·es respecto a la temperatura calibrada) empleada en el déficit de presión de vapor (VPD) y el balance radiativo de onda larga de la ecuación ET0 FAO-56, exportando GeoTIFF Float32, PNG visual y matriz numérica u16.

## Uso forestal y umbrales

Diferencia (T − Td) < 2 °C: alta humedad relativa / formación de neblina (bosques nubosos); (T − Td) > 12 °C: aire muy seco que dispara la demanda evaporativa y sequedad de combustible forestal.

## Limitaciones técnicas

Microclimas húmedos bajo dosel cerrado pueden presentar puntos de rocío ligeramente superiores al aire libre.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Punto de Rocío Superficial a 2 m (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala. Fuentes primarias: modelo atmosférico ECMWF IFS Open Data y desagregación vertical con DEM 20 m (IGN).
