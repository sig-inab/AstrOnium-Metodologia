# 11 · Estrés Hídrico Foliar (`estres`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Estrés Hídrico Foliar |
| **Categoría** | Susceptibilidad y Riesgo |
| **Módulo / Visor** | Monitoreo Diario |
| **Unidad** | índice continuo (0 a 8) |
| **Fuentes de datos** | ECMWF IFS (Humedad Superficial 0–7 cm y Radicular 7–28 cm) / Metodología INAB |
| **Sensor / Reanálisis** | Derivado del perfil edáfico ECMWF IFS HTESSEL desagregado con DEM 20 m |
| **Resolución nativa** | 0.25° desagregado topográficamente a 250 m/pix |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB) |
| **Temporalidad** | Diaria · Actualización 2×/día |
| **Período de referencia** | Operativo diario continuo |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, DEFLATE): índice continuo de Estrés Hídrico Foliar [0.0–8.0] (0–2 saludable, 2–4 leve, 4–6 moderado, 6–8 severo; NoData = −9999.0). |

## Descripción

Indicador operativo de déficit hídrico aprovechable en el perfil de suelo forestal, diseñado para detectar estrés temprano en doseles y plantaciones PINPEP / PROBOSQUE.

## Fórmula / Expresión matemática

E_foliar = clip( (42.0 − S_prom) × 0.45, 0, 8 )  ;  S_prom = 0.5·(S_0_7cm + S_7_28cm)

## Variables de la fórmula

S_0_7cm y S_7_28cm: humedad volumétrica del suelo (%) en capa superficial (0–7 cm) y radicular (7–28 cm) derivadas de ECMWF IFS 0.25° con ajuste topográfico por altitud (ΔZ) y pendiente del DEM 20 m (IGN) (acotadas al rango físico 10%–52%); S_prom: promedio volumétrico del perfil 0–28 cm.

## Metodología de procesamiento

1) Ingesta automatizada 2×/día de humedad volumétrica superficial (0–7 cm) y radicular (7–28 cm) del modelo ECMWF IFS (0.25°). 2) Remuestreo bilineal a la malla maestra nacional de 250 m (1840×1840 px) y ajuste topográfico por diferencia altitudinal respecto a la orografía del modelo y pendiente en grados del DEM 20 m (IGN) (ΔS = 0.00006·ΔZ − 0.0022·pendiente; atenuación de 0.85 en capa radicular y recorte físico a 0.10–0.52 m³/m³). 3) Promedio del perfil (0–28 cm) y transformación lineal al índice continuo 0–8 (0 sin déficit en ≥42% de humedad hasta 8 en estrés hídrico severo), enmascarado al límite oficial de Guatemala y exportado como PNG visual, PNG numérico de 16 bits y GeoTIFF.

## Uso forestal y umbrales

0–2: saludable (sin estrés); 2–4: estrés leve; 4–6: estrés moderado (vigilancia en plantaciones y viveros); 6–8: estrés severo (alto riesgo de mortalidad en establecimiento y predisposición a plagas como gorgojo del pino e incendios).

## Limitaciones técnicas

No incorpora edad del rodal ni profundidad de raíces pivotantes de árboles maduros (> 1 m).

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Índice de Estrés Hídrico Foliar (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala. Fuentes primarias: humedad edáfica superficial (0–7 cm) y radicular (7–28 cm) de ECMWF IFS (HTESSEL) y ajuste topográfico con DEM 20 m (IGN).
