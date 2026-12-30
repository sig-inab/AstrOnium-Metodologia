# 10 · Índice de Vegetación de Diferencia Normalizada (NDVI) (`ndvi`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Índice de Vegetación de Diferencia Normalizada (NDVI) |
| **Categoría** | Monitoreo Diario |
| **Módulo / Visor** | Monitoreo Diario |
| **Unidad** | adimensional (0.0 a 1.0) |
| **Fuentes de datos** | Copernicus Land Monitoring Service (CLMS) — Sentinel-3 OLCI NDVI 300 m v3 (vía CDSE OData/S3) |
| **Sensor / Reanálisis** | Constelación satelital Sentinel-3A/3B OLCI (Agencia Espacial Europea — ESA / UE) |
| **Resolución nativa** | 300 m nativos (compuesto decadal global COG v3) |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB Web-Mercator) |
| **Temporalidad** | Compuesto decadal (cada 10 días) con continuidad operativa garantizada más allá de 2030 |
| **Período de referencia** | Último compuesto decadal disponible (fusión de hasta 3 décadas consecutivas para eliminar nubes) |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, DEFLATE): Índice NDVI adimensional en rango [0.0, 1.0] (NoData = −9999.0; banderas de nubes/agua DN > 250 enmascaradas antes del remuestreo). |

## Descripción

Indicador óptico satelital directo del vigor fotosintético, actividad clorofílica y densidad de cobertura forestal sobre todo el territorio nacional.

## Fórmula / Expresión matemática

NDVI = (ρ_NIR − ρ_RED) / (ρ_NIR + ρ_RED)  ;  Escala CLMS v3: NDVI = DN × 0.004 − 0.08  (DN ∈ [0..250])

## Variables de la fórmula

ρ_NIR, ρ_RED: reflectancias en infrarrojo cercano y rojo del sensor OLCI; DN: valor digital uint8 del COG CLMS (valores 251–255 corresponden a nubes, agua, nieve o sin dato y son enmascarados previo a reproyectar).

## Metodología de procesamiento

1) Consulta automatizada al catálogo oficial CDSE OData del Copernicus Land Monitoring Service (CLMS) para localizar los compuestos decadales más recientes (10 días) de Sentinel-3A/3B OLCI NDVI 300 m v3 (`c_gls_NDVI300*_cog`). 2) Lectura por ventana geoespacial sobre Guatemala vía S3 (`/vsis3/`), enmascaramiento estricto previo a cualquier interpolación de las banderas no válidas (`DN > 250`: nubes, agua, nieve o sin dato) y conversión física a reflectancia normalizada mediante NDVI = DN × 0.004 − 0.08. 3) Fusión temporal (mosaico) de hasta 3 décadas consecutivas priorizando el píxel más reciente libre de nubosidad, remuestreo bilineal a la malla maestra de 250 m (1840×1840 px) y respaldo biofísico únicamente sobre vacíos persistentes por nubosidad extrema.

## Uso forestal y umbrales

< 0.25: suelo desnudo, urbano o área quemada/deforestada; 0.30–0.55: matorral, agricultura o bosque ralo/estresado; 0.60–0.85+: bosque denso y vigoroso (coníferas, latifoliadas, selva de Petén y bosques nubosos).

## Limitaciones técnicas

En época lluviosa con nubosidad persistente (> 30 días), los píxeles residuales cubiertos se rellenan con respaldo biofísico; la resolución nativa de 300 m (~9 ha/píxel) es óptima para monitoreo regional y cuencas, no para tala individual de árboles.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Índice de Vegetación de Diferencia Normalizada NDVI Sentinel-3 OLCI (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala. Fuentes primarias: Copernicus Land Monitoring Service (CLMS) — Sentinel-3A/3B OLCI 300 m v3 vía CDSE (ESA / Unión Europea).
