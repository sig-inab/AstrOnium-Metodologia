# 28 · Series Temporales Climáticas por Regiones REDD+ (1981–presente) (`pulsoRedd`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Series Temporales Climáticas por Regiones REDD+ (1981–presente) |
| **Categoría** | Series Históricas REDD+ |
| **Módulo / Visor** | Series Temporales REDD+ (AstrOnium) |
| **Unidad** | °C (temperatura y anomalía) / mm (lluvia acumulada anual y total mensual) |
| **Fuentes de datos** | Copernicus C3S ERA5-Land (1981–presente) · Regionalización oficial ENREDD+ Guatemala (INAB) |
| **Sensor / Reanálisis** | Reanálisis horario/diario Copernicus ERA5-Land (0.1° ~9 km) |
| **Resolución nativa** | 0.1° (~9 km ERA5-Land) muestreado sobre las 5 Regiones REDD+ oficiales |
| **Resolución de despliegue** | Serie tabular/JSON compacta actualizada diariamente por región REDD+ |
| **Temporalidad** | Escalas seleccionables: Diaria, Semanal (media móvil 7d) y Mensual (1981–presente, rezago ERA5 ~4–5 días) |
| **Período de referencia** | Serie 1981–presente (46 años) · Normal OMM 1991–2020 y percentiles P10–P90 |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Agregación zonal sobre polígonos ENREDD+ Guatemala |
| **Método de referencia espacial** | Tabla de series temporales vinculada a entidades vectoriales regionales (TextTable) |
| **Tipo de geometría** | Polígonos multiparte de agregación zonal (Regiones ENREDD+ Guatemala) |
| **Escala y unidad mínima de mapeo** | Escala macro-regional nacional (5 Regiones REDD+ oficiales + promedio nacional) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Tabla CSV/JSON por región REDD+: campos `region`, `date` / `month`, `tmean_c`, `anom_t_c`, `precip_mm`, `precip_cum_mm`, `norm_1991_2020`, `p10`, `p90`. |

## Descripción

Visualizador histórico (inspirado en Copernicus Climate Pulse) que compara la trayectoria diaria, semanal (7d) y mensual del año en curso contra 45 años de registros para Guatemala y sus 5 Regiones REDD+ (Tierras Bajas del Norte, Sarstún-Motagua, Centro-oriente, Occidente y Costa Sur).

## Fórmula / Expresión matemática

T_7d(d) = (1/7) Σ_{k=d-3}^{d+3} T(k)  ;  T_mes(m) = (1/N_m) Σ_{d∈m} T(d)  ;  ΔT = T − μ_{1991-2020}  ;  P_mes(m) = Σ_{d∈m} P(d)

## Variables de la fórmula

d: día calendario del año (1..365, excluyendo 29 feb para alineación interanual); m: mes calendario (1..12); μ_{1991-2020}: normal OMM diaria o mensual; P10/P90: banda climatológica interdecil.

## Metodología de procesamiento

1) Recopilación automatizada de la serie histórica diaria de temperatura media y precipitación (1981–presente, ~9 km) del reanálisis Copernicus C3S ERA5-Land muestreada sobre las 5 Regiones REDD+ oficiales de Guatemala (Tierras Bajas del Norte, Sarstún-Motagua, Centro-oriente, Occidente y Costa Sur) y el promedio nacional. 2) Alineación interanual de 365 días (excluyendo 29 de febrero) y cálculo en cliente de tres escalas temporales seleccionables —Diaria, Semanal (media móvil centrada de 7 días) y Mensual (promedio térmico o acumulado pluviométrico mensual)— junto con la Normal Estándar OMM 1991–2020, banda interdecil P10–P90, récords históricos y comparación por tramo calendario equivalente cuando el mes en curso está incompleto. 3) Publicación en JSON compacto de carga rápida con exportación directa a CSV UTF-8 (365 filas diarias o 12 filas mensuales).

## Uso forestal y umbrales

Permite detectar en tiempo casi real si el año o mes actual se ubica entre los más cálidos o secos desde 1981 en cada región REDD+, sirviendo de insumo directo para boletines climáticos forestales e informes ENREDD+.

## Limitaciones técnicas

Representa la señal macro-regional ERA5-Land por región REDD+ (no reemplaza mediciones de estaciones individuales dentro de una finca).

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Series Temporales Climáticas Diarias, Semanales y Mensuales por Regiones REDD+ de Guatemala (1981–2026) [Conjunto de datos CSV/JSON]. Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala. Fuentes primarias: reanálisis Copernicus C3S ERA5-Land y regionalización oficial ENREDD+ Guatemala (INAB); estándar climatológico OMM-N° 1203.
