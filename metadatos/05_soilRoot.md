# 05 · Humedad del Suelo Radicular (7–28 cm) (`soilRoot`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Humedad del Suelo Radicular (7–28 cm) |
| **Categoría** | Monitoreo Diario |
| **Módulo / Visor** | Monitoreo Diario |
| **Unidad** | % volumétrico (m³/m³ × 100) |
| **Fuentes de datos** | ECMWF IFS (capa edáfica swvl2) + DEM 20 m (IGN) |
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
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de Humedad del Suelo Radicular (7–28 cm) expresado en % volumétrico (m³/m³ × 100); píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Contenido volumétrico de agua disponible en la zona radicular (7–28 cm), variable crítica para supervivencia de plantaciones jóvenes, sistemas agroforestales y bosques naturales.

## Fórmula / Expresión matemática

θ_rad(x,y) = 100 × swvl2(x,y) × [1 − k_rad × sin(β_DEM(x,y))]

## Variables de la fórmula

swvl2: humedad volumétrica del suelo 7–28 cm (m³/m³); β_DEM: pendiente real en grados del DEM 20 m (IGN); k_rad: factor de drenaje subsuperficial.

## Metodología de procesamiento

1) Ingesta automatizada 2×/día del contenido volumétrico de agua en la zona radicular (swvl2, 7–28 cm, en m³/m³) del modelo de superficie terrestre HTESSEL acoplado a ECMWF IFS Open Data (0.25°). 2) Remuestreo bilineal sobre la malla maestra nacional de 250 m (1840×1840 px) y ajuste topográfico atenuado al 85% respecto a la capa superficial (ΔS_rad = 0.85·[+0.00006·ΔZ − 0.0022·pendiente]) sobre el DEM 20 m (IGN), con recorte físico al rango 0.10–0.52 m³/m³. 3) Conversión a porcentaje volumétrico (× 100) e integración directa como insumo operativo del factor de disponibilidad hídrica Ks en Evapotranspiración Real (ETa), Estrés Hídrico Foliar y Susceptibilidad a Sequía (CDI).

## Uso forestal y umbrales

< 22%: déficit radicular severo (estrés hídrico en árboles y riesgo de mortalidad en plantaciones nuevas); 28–42%: reserva hídrica funcional; > 46%: saturación profunda que reduce cohesión en laderas.

## Limitaciones técnicas

No diferencia variaciones locales de profundidad efectiva de suelo o suelos cársticos/volcánicos a escala parcelaria.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Humedad del Suelo Radicular 7–28 cm (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala. Fuentes primarias: modelo edáfico HTESSEL / ECMWF IFS Open Data y ajuste topográfico con DEM 20 m (IGN).
