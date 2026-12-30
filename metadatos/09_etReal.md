# 09 · Evapotranspiración Real (ETa) (`etReal`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Evapotranspiración Real (ETa) |
| **Categoría** | Monitoreo Diario |
| **Módulo / Visor** | Monitoreo Diario |
| **Unidad** | mm/día |
| **Fuentes de datos** | FAO-56 Penman-Monteith / ECMWF IFS / Copernicus Sentinel-3 OLCI (NDVI 300 m) |
| **Sensor / Reanálisis** | Modelo biofísico acoplado: ET0 (ECMWF+DEM) × Kc (Sentinel-3 OLCI) × Ks (humedad radicular) |
| **Resolución nativa** | 300 m (NDVI Sentinel-3 OLCI) + 250 m/pix (ET0 y suelo desagregado) |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB) |
| **Temporalidad** | Diaria (24 h) con NDVI actualizado cada 10 días · Actualización 2×/día |
| **Período de referencia** | Operativo diario continuo |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de Evapotranspiración Real (ETa) expresado en mm/día; píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Pérdida efectiva de agua desde el suelo y el dosel forestal hacia la atmósfera, modulada simultáneamente por la densidad vegetal real (NDVI) y el agua disponible en raíces.

## Fórmula / Expresión matemática

ETa = ET0 × Kc(NDVI) × Ks(θ_rad)  ;  Kc = 0.25 + 1.05·NDVI  ;  Ks = clip((θ_rad − θ_pmp)/(θ_cc − θ_pmp), 0.15, 1.0)

## Variables de la fórmula

ET0: evapotranspiración potencial FAO-56 (mm/d); Kc: coeficiente de cobertura vegetal derivado del NDVI Sentinel-3 OLCI; Ks: coeficiente de estrés hídrico edáfico según humedad radicular θ_rad.

## Metodología de procesamiento

1) Integración diaria sobre la malla maestra de 250 m (1840×1840 px) de tres capas biofísicas: Evapotranspiración Potencial diaria ET0 (FAO-56 Penman-Monteith con temperatura calibrada ANACAFE + ICC), vigor fotosintético del dosel NDVI (Copernicus Sentinel-3 OLCI 300 m v3 remuestreado a 250 m) y humedad volumétrica radicular swvl2 (7–28 cm de ECMWF IFS ajustada con DEM 20 m (IGN)). 2) Cálculo píxel a píxel del coeficiente de cobertura vegetal Kc = clip(0.25 + 1.05·NDVI, 0.30, 1.15) y del coeficiente de disponibilidad hídrica edáfica Ks = clip((swvl2 − 0.12) / 0.24, 0.25, 1.0). 3) Multiplicación acoplada ETa = clip(ET0 × Kc × Ks, 0.3, 10.0 mm/día), enmascarado al territorio nacional y exportación a GeoTIFF Float32, PNG visual y matriz u16.

## Uso forestal y umbrales

Permite evaluar el consumo hídrico real de cuencas forestales; una caída marcada en la razón ETa/ET0 (< 0.55) señala cierre estomático y estrés hídrico activo del bosque.

## Limitaciones técnicas

La parametrización lineal de Kc(NDVI) es general a nivel nacional y no distingue conductancia estomática específica por especie (coníferas vs. latifoliadas).

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Evapotranspiración Real Diaria ETa (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala. Fuentes primarias: ECMWF IFS Open Data, Copernicus Sentinel-3 OLCI (CLMS), DEM 20 m (IGN) y estándar FAO-56; calibración térmica in situ con registros meteorológicos de la Asociación Nacional del Café (ANACAFE) y del Instituto Privado de Investigación sobre Cambio Climático (ICC).
