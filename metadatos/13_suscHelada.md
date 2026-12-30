# 13 · Susceptibilidad a Heladas (Temperatura Mínima Diaria) (`suscHelada`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Susceptibilidad a Heladas (Temperatura Mínima Diaria) |
| **Categoría** | Susceptibilidad y Riesgo |
| **Módulo / Visor** | Monitoreo Diario |
| **Unidad** | °C (Tmin) |
| **Fuentes de datos** | ECMWF IFS 0.25° (Tmin diaria) + DEM 20 m (IGN) |
| **Sensor / Reanálisis** | Modelo atmosférico global ECMWF IFS Open Data + DEM 20 m |
| **Resolución nativa** | 0.25° desagregado físicamente con DEM 20 m |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB) |
| **Temporalidad** | Diaria (mínima 24 h) · Horizontes Hoy, +24 h, +48 h y +72 h · Actualización 2×/día |
| **Período de referencia** | Operativo diario continuo |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de Susceptibilidad a Heladas (Temperatura Mínima Diaria) expresado en °C (Tmin); píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Temperatura mínima diaria estimada para alerta temprana de heladas meteorológicas y agrometeorológicas en bosques de coníferas, plantaciones jóvenes y viveros forestales del Altiplano.

## Fórmula / Expresión matemática

Tmin_cal(x,y) = Tmin_IFS(x,y) − 0.0065 × (Z_DEM(x,y) − Z_IFS(x,y))

## Variables de la fórmula

Tmin_IFS: temperatura mínima diaria a 2 m (°C); −0.0065 °C/m: gradiente térmico altitudinal sobre el DEM 20 m (IGN).

## Metodología de procesamiento

1) Ingesta 2×/día de temperatura a 2 m del modelo global ECMWF IFS Open Data (0.25° en pasos de 6 h) y extracción del valor mínimo en ventanas de 24 h para cuatro horizontes operativos: Hoy (0–24 h), +24 h, +48 h y +72 h. 2) Generación de la orografía sinóptica del modelo (Z_IFS a partir de geopotencial o suavizado gaussiano σ=65 del DEM) y cálculo del diferencial altitudinal ΔZ = Z_DEM − Z_IFS sobre el DEM 20 m (IGN) remuestreado a 250 m (1840×1840 px). 3) Remuestreo bilineal del campo térmico mínimo a 250 m y aplicación píxel a píxel del gradiente térmico adiabático estándar (−0.0065 °C/m) para resolver descensos nocturnos en mesetas y montañas sobre 1,800 m s. n. m., exportando PNG visual, PNG numérico de 16 bits y GeoTIFF.

## Uso forestal y umbrales

> 8 °C: sin riesgo de helada; 4–8 °C: vigilancia en viveros de especies sensibles; 0–4 °C: alerta preventiva de helada radiativa en hondonadas; ≤ 0 °C: helada severa (proteger viveros y suspender trasplantes).

## Limitaciones técnicas

Las inversiones térmicas locales en fondos de valle despejados y sin viento pueden registrar 1–3 °C menos que el gradiente adiabático promedio.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Susceptibilidad a Heladas Tmin (250 m/pix) [Conjunto de datos geoespaciales]. Sistema de Monitoreo Climático Forestal de Guatemala (AstrOnium). Fuentes primarias: ECMWF IFS y DEM 20 m (IGN); calibración in situ con registros de la Asociación Nacional del Café (ANACAFE) y del Instituto Privado de Investigación sobre Cambio Climático (ICC).
