# 02 · Temperatura (a 2 m altura) (`temp`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Temperatura (a 2 m altura) |
| **Categoría** | Monitoreo Diario |
| **Módulo / Visor** | Monitoreo Diario |
| **Unidad** | °C |
| **Fuentes de datos** | ECMWF IFS 0.25° + Red Meteorológica ANACAFE y Red Privada REDMET ICC (~189 estaciones con QC OMM-488) + DEM 20 m (IGN) |
| **Sensor / Reanálisis** | Modelo atmosférico global ECMWF IFS Open Data calibrado con estaciones automáticas ANACAFE e ICC (uso privado en memoria, sin publicación de registros ICC) |
| **Resolución nativa** | 0.25° (~27 km) + observaciones puntuales in-situ depuradas por OMM-488 + Buddy Check |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB) |
| **Temporalidad** | Diaria (media 24 h) · Horizontes Hoy, +24 h, +48 h y +72 h · Actualización 2×/día |
| **Período de referencia** | Operativo diario continuo (ciclos 00/12 UTC) |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de Temperatura (a 2 m altura) expresado en °C; píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Temperatura media diaria del aire a 2 metros sobre el suelo, desagregada por gradiente térmico adiabático y corregida con ~189 estaciones meteorológicas locales depuradas por control de calidad OMM-488.

## Fórmula / Expresión matemática

T_cal(x,y) = T_IFS(x,y) + Γ × (Z_DEM(x,y) − Z_IFS(x,y)) + ε_IDW(x,y)

## Variables de la fórmula

T_IFS: temperatura a 2 m de ECMWF IFS (°C); Γ = −0.0065 °C/m (gradiente adiabático estándar OMM); Z_DEM − Z_IFS: diferencia altitudinal (m); ε_IDW: campo suavizado de residuales observados (T_estaciones_limpias − T_fisica, integrando ANACAFE + ICC privado) interpolado y evaluado mediante validación cruzada LOOCV.

## Metodología de procesamiento

1) Ingesta automatizada 2×/día de la temperatura superficial del aire a 2 m (t2m) del modelo global ECMWF IFS Open Data (0.25°) para cuatro horizontes operativos: Hoy (media 0–24 h), +24 h, +48 h y +72 h. 2) Remuestreo bilineal sobre la malla maestra nacional de 250 m (1840×1840 px) y desagregación topoclimática física aplicando el gradiente térmico adiabático estándar OMM (−0.0065 °C/m) sobre el diferencial altitudinal ΔZ = Z_DEM − Z_IFS derivado del DEM 20 m (IGN). 3) Calibración híbrida diaria de residuales (T_estación − T_física) mediante interpolación IDW acotada (±3.5 °C, estándar OMM-1090) frente a ~189 estaciones automáticas depuradas bajo control de calidad OMM-488 + Buddy Check (Red ANACAFE + Red Privada REDMET ICC en memoria privada, filtradas a la misma fecha ±1 día), con cálculo y publicación automática de R², RMSE, MAE, PBIAS, NSE e Índice de Moran mediante validación cruzada LOOCV.

## Uso forestal y umbrales

< 10 °C: ambiente frío de alta montaña; 18–28 °C: rango óptimo para la mayoría de especies forestales tropicales y subtropicales; > 34 °C: estrés térmico agudo y alto riesgo de propagación de incendios forestales.

## Limitaciones técnicas

La densidad de estaciones ANACAFE + ICC cubre con alta precisión la franja cafetalera, Altiplano y Costa Sur, siendo menor en tierras bajas de Petén donde predomina el campo físico desagregado de ECMWF IFS.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Temperatura a 2 m altura Calibrada (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala. Fuentes primarias: modelo atmosférico ECMWF IFS Open Data y DEM 20 m (IGN); calibración in situ con registros meteorológicos de la Asociación Nacional del Café (ANACAFE) y del Instituto Privado de Investigación sobre Cambio Climático (ICC).
