# 03 · Velocidad y Vectores de Viento (10 m) (`wind`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Velocidad y Vectores de Viento (10 m) |
| **Categoría** | Monitoreo Diario |
| **Módulo / Visor** | Monitoreo Diario |
| **Unidad** | kt (nudos) |
| **Fuentes de datos** | ECMWF IFS 0.25° (componentes u10, v10) + DEM 20 m (IGN) |
| **Sensor / Reanálisis** | Modelo global ECMWF IFS Open Data (campos vectoriales U/V a 10 m) |
| **Resolución nativa** | 0.25° (~27 km) |
| **Resolución de despliegue** | 250 m/pix (ráster) + malla vectorial animada continua (wind_gt.json) |
| **Temporalidad** | Diaria · Actualización 2×/día |
| **Período de referencia** | Operativo diario continuo |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, DEFLATE): velocidad del viento a 10 m en nudos (0–85 kt; NoData = −9999.0); complemento vectorial JSON (`wind_gt.json`) con componentes U/V (m/s). |

## Descripción

Magnitud de la velocidad del viento superficial a 10 m en nudos (1 kt = 1.852 km/h) ajustada por exposición topográfica, complementada con partículas animadas de dirección.

## Fórmula / Expresión matemática

V_kt(x,y) = 1.94384 × √(u10² + v10²) × F_topo(pendiente, altitud)

## Variables de la fórmula

u10, v10: componentes zonal y meridional del viento a 10 m (m/s); 1.94384: factor de conversión m/s → nudos; F_topo: factor de aceleración en crestas/altiplanos y fricción en valles.

## Metodología de procesamiento

1) Ingesta automatizada 2×/día de las componentes vectoriales zonal (u10) y meridional (v10) del viento a 10 m (m/s) del modelo global ECMWF IFS Open Data (0.25°), calculando la magnitud vectorial √(u10² + v10²) y convirtiéndola a nudos (× 1.94384). 2) Remuestreo bilineal sobre la malla maestra nacional de 250 m (1840×1840 px) y modulación orográfica a partir del diferencial altitudinal (+0.003·ΔZ) y la pendiente real en grados (+0.08·pendiente) derivados del DEM 20 m (IGN), acotando el campo resultante al rango físico operativo 0–85 kt. 3) Exportación paralela del campo vectorial U/V en formato estándar leaflet-velocity (wind_gt.json) para partículas animadas, junto con PNG visual, matriz u16 y GeoTIFF Float32.

## Uso forestal y umbrales

< 10 kt (18 km/h): brisa ligera; 15–25 kt (28–46 km/h): viento moderado a fuerte que acelera propagación de fuego y secado foliar; > 30 kt (> 55 km/h): riesgo de caída de árboles, quiebre de fustes y vientos acelerados por frentes fríos o ciclones.

## Limitaciones técnicas

No captura ráfagas microescalares por canalización en cañones estrechos ni turbulencia inducida por bordes de rodales.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Velocidad y Vectores de Viento Superficial a 10 m (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala. Fuentes primarias: modelo atmosférico ECMWF IFS Open Data (componentes u10/v10) y desagregación orográfica con DEM 20 m (IGN).
