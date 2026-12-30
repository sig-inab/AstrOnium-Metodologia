# 08 · Evapotranspiración Potencial de Referencia (ET0 FAO-56) (`etPot`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Evapotranspiración Potencial de Referencia (ET0 FAO-56) |
| **Categoría** | Monitoreo Diario |
| **Módulo / Visor** | Monitoreo Diario |
| **Unidad** | mm/día |
| **Fuentes de datos** | ECMWF IFS + DEM 20 m (IGN) · Ecuación FAO-56 Penman-Monteith |
| **Sensor / Reanálisis** | Derivada físicamente desde T_cal, Td_cal, Rs_cal, u2 y presión barométrica del DEM |
| **Resolución nativa** | Combinación física a 250 m/pix sobre insumos ECMWF IFS + DEM 20 m |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB) |
| **Temporalidad** | Diaria (24 h) · Actualización 2×/día |
| **Período de referencia** | Operativo diario continuo |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de Evapotranspiración Potencial de Referencia (ET0 FAO-56) expresado en mm/día; píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Demanda evaporativa máxima atmosférica diaria sobre una superficie vegetal de referencia bien regada, calculada con el estándar internacional FAO-56 Penman-Monteith.

## Fórmula / Expresión matemática

ET0 = [0.408·Δ·(Rn − G) + γ·(900/(T+273))·u2·(es − ea)] / [Δ + γ·(1 + 0.34·u2)]

## Variables de la fórmula

Rn: radiación neta (MJ/m²/d); G ≈ 0 (diario); T: temperatura media (°C); u2: viento a 2 m (m/s); (es − ea): déficit de presión de vapor (kPa); Δ: pendiente de curva de vapor; γ = 0.000665·P_atm(Z): constante psicrométrica.

## Metodología de procesamiento

1) Preparación diaria sobre la malla maestra de 250 m (1840×1840 px) de todos los insumos físicos calibrados: temperatura media a 2 m calibrada con Red ANACAFE + Red Privada REDMET ICC (~189 estaciones con QC OMM-488 y validación LOOCV), temperatura mínima desagregada, punto de rocío (d2m), viento escalado a 2 m (u2 = 0.748·u10_m/s), radiación extraterrestre (Ra) por latitud y día del año, y presión atmosférica altitudinal derivada del DEM 20 m (IGN). 2) Cálculo píxel a píxel de la radiación solar neta (Rn = Rns − Rnl), la pendiente de la curva de presión de vapor (Δ), la constante psicrométrica (γ = 0.000665·P_atm) y el déficit de presión de vapor (VPD = es − ea). 3) Evaluación completa de la ecuación estándar FAO-56 Penman-Monteith (Allen et al., 1998), acotada al rango operativo 0.8–12.0 mm/día y exportada a GeoTIFF Float32 y capas web.

## Uso forestal y umbrales

< 2.5 mm/d: baja demanda evaporativa (zonas nubosas/frías); 3.5–5.5 mm/d: demanda moderada a alta; > 6.0 mm/d: demanda atmosférica severa (alta pérdida de agua en viveros y plantaciones recién establecidas).

## Limitaciones técnicas

Representa la demanda atmosférica potencial de referencia (no descuenta limitaciones de agua en el suelo; para consumo real ver ETa).

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Evapotranspiración Potencial Diaria de Referencia ET0 FAO-56 (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala. Fuentes primarias: ECMWF IFS Open Data, DEM 20 m (IGN) y estándar FAO-56 Penman-Monteith; calibración térmica in situ con registros meteorológicos de la Asociación Nacional del Café (ANACAFE) y del Instituto Privado de Investigación sobre Cambio Climático (ICC).
