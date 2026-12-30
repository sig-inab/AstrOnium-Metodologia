# 16 · Precipitación Acumulada Mensual (30 días) (`precipMensual`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Precipitación Acumulada Mensual (30 días) |
| **Categoría** | Climatología Forestal |
| **Módulo / Visor** | Climatología Forestal |
| **Unidad** | mm |
| **Fuentes de datos** | CHIRPS v3.0 (UCSB) / Copernicus ERA5-Land + DEM 20 m (IGN) |
| **Sensor / Reanálisis** | CHIRPS v3.0 mensual + reanálisis ERA5-Land (1981–presente) |
| **Resolución nativa** | 0.05° (~5 km cálculo nativo) |
| **Resolución de despliegue** | 250 m/pix (despliegue cartográfico con DEM 20 m) |
| **Temporalidad** | Mensual (30 días) · Actualización quincenal (días 3 y 18) |
| **Período de referencia** | Último mes cerrado respecto a serie histórica 1981–presente |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de Precipitación Acumulada Mensual (30 días) expresado en mm; píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Precipitación total acumulada del mes de referencia sobre Guatemala, base para balances hídricos mensuales y evaluación de regímenes de lluvia.

## Fórmula / Expresión matemática

P_mes(x,y) = Σ_{d=1}^{N} P_diaria(x,y,d)

## Variables de la fórmula

P_diaria: precipitación observada diaria (mm) acumulada sobre los N días del mes calendario (o ventana de 30 días).

## Metodología de procesamiento

1) Ensamblaje de la serie histórica mensual continua (1981–presente) sobre la malla climática nativa de Guatemala (~5 km) a partir del reanálisis Copernicus ERA5-Land / TerraClimate, sobrescribiendo los últimos 24 meses con descargas HTTP directas de precipitación mensual observada CHIRPS v3.0 (0.05° ~5 km, UCSB). 2) Cálculo estadístico nativo a ~5 km (trazabilidad científica OMM) y extracción del último mes calendario cerrado para exportación a 250 m. 3) Desagregación cartográfica a la malla nacional de 250 m (1840×1840 px) mediante interpolación bilineal modulada por el factor orográfico del DEM 20 m (IGN) (oro_mod = clip(1 + 0.00020·ΔZ, 0.80, 1.30)), recortada a 0–1500 mm y exportada a GeoTIFF Float32 y capas web.

## Uso forestal y umbrales

< 50 mm/mes: mes seco; 100–250 mm/mes: régimen lluvioso normal; > 350 mm/mes: lluvias muy abundantes (alta recarga hídrica y potencial saturación en cuencas).

## Limitaciones técnicas

La resolución de despliegue (250 m/pix) refina el relieve pero la señal pluviométrica independiente proviene de la malla nativa de ~5 km.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Precipitación Acumulada Mensual (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Módulo de Climatología Forestal de Guatemala. Fuentes primarias: CHIRPS v3.0 (UCSB Climate Hazards Center), reanálisis Copernicus C3S ERA5-Land y desagregación orográfica con DEM 20 m (IGN).
