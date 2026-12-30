# 04 · Humedad del Suelo Superficial (0–7 cm) (`soil`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Humedad del Suelo Superficial (0–7 cm) |
| **Categoría** | Monitoreo Diario |
| **Módulo / Visor** | Monitoreo Diario |
| **Unidad** | % volumétrico (m³/m³ × 100) |
| **Fuentes de datos** | ECMWF IFS (capa edáfica swvl1) + DEM 20 m (IGN) |
| **Sensor / Reanálisis** | Modelo de superficie terrestre HTESSEL acoplado a ECMWF IFS |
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
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de Humedad del Suelo Superficial (0–7 cm) expresado en % volumétrico (m³/m³ × 100); píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Contenido volumétrico de agua en los primeros 7 cm del perfil del suelo, indicador directo de humedad de combustibles finos y germinación/establecimiento de plántulas.

## Fórmula / Expresión matemática

θ_sup(x,y) = 100 × swvl1(x,y) × [1 − k_dren × sin(β_DEM(x,y))]

## Variables de la fórmula

swvl1: humedad volumétrica del suelo 0–7 cm (m³/m³); β_DEM: pendiente del terreno derivada del DEM 20 m (IGN); k_dren: coeficiente de drenaje lateral por pendiente.

## Metodología de procesamiento

1) Ingesta automatizada 2×/día del contenido volumétrico de agua en la capa superficial del suelo (swvl1, 0–7 cm, en m³/m³) del modelo de superficie terrestre HTESSEL acoplado a ECMWF IFS Open Data (0.25°). 2) Remuestreo bilineal sobre la malla maestra nacional de 250 m (1840×1840 px) y ajuste topográfico físico usando el diferencial altitudinal y la pendiente real en grados del DEM 20 m (IGN) (ΔS = +0.00006·ΔZ − 0.0022·pendiente) para representar la mayor retención hídrica en zonas planas frente al drenaje lateral acelerado en laderas escarpadas, recortando el campo al rango físico 0.10–0.52 m³/m³. 3) Conversión a porcentaje volumétrico (× 100), enmascarado al límite nacional de Guatemala y exportación en GeoTIFF Float32, PNG visual y matriz numérica u16.

## Uso forestal y umbrales

< 22%: suelo seco (alta ignición de hojarasca y estrés en plántulas recién establecidas); 28–40%: humedad adecuada para plantaciones; > 45%: suelo cercano a saturación (riesgo de escorrentía superficial).

## Limitaciones técnicas

Refleja el modelo edáfico global HTESSEL sin mapa local de texturas/profundidad de suelo a escala de finca.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Humedad del Suelo Superficial 0–7 cm (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala. Fuentes primarias: modelo edáfico HTESSEL / ECMWF IFS Open Data y ajuste topográfico con DEM 20 m (IGN).
