# Fichas de Metadatos ISO 19115 — Plataforma AstrOnium (SIG-INAB)

Catálogo estructurado de **34 capas geoespaciales** en formato Markdown liviano y JSON (`layer_docs.json`).

| # | Capa | Identificador | Módulo / Visor | Categoría |
|---|---|---|---|---|
| 01 | [Precipitación Diaria (Observada + Pronóstico 0–72 h)](01_precip.md) | `precip` | Monitoreo Diario | Monitoreo Diario |
| 02 | [Temperatura (a 2 m altura)](02_temp.md) | `temp` | Monitoreo Diario | Monitoreo Diario |
| 03 | [Velocidad y Vectores de Viento (10 m)](03_wind.md) | `wind` | Monitoreo Diario | Monitoreo Diario |
| 04 | [Humedad del Suelo Superficial (0–7 cm)](04_soil.md) | `soil` | Monitoreo Diario | Monitoreo Diario |
| 05 | [Humedad del Suelo Radicular (7–28 cm)](05_soilRoot.md) | `soilRoot` | Monitoreo Diario | Monitoreo Diario |
| 06 | [Punto de Rocío (2 m)](06_dew.md) | `dew` | Monitoreo Diario | Monitoreo Diario |
| 07 | [Radiación Solar Incidente (Onda Corta)](07_radiacion.md) | `radiacion` | Monitoreo Diario | Monitoreo Diario |
| 08 | [Evapotranspiración Potencial de Referencia (ET0 FAO-56)](08_etPot.md) | `etPot` | Monitoreo Diario | Monitoreo Diario |
| 09 | [Evapotranspiración Real (ETa)](09_etReal.md) | `etReal` | Monitoreo Diario | Monitoreo Diario |
| 10 | [Índice de Vegetación de Diferencia Normalizada (NDVI)](10_ndvi.md) | `ndvi` | Monitoreo Diario | Monitoreo Diario |
| 11 | [Estrés Hídrico Foliar](11_estres.md) | `estres` | Monitoreo Diario | Susceptibilidad y Riesgo |
| 12 | [Susceptibilidad a Sequía Forestal (CDI)](12_suscSequia.md) | `suscSequia` | Monitoreo Diario | Susceptibilidad y Riesgo |
| 13 | [Susceptibilidad a Heladas (Temperatura Mínima Diaria)](13_suscHelada.md) | `suscHelada` | Monitoreo Diario | Susceptibilidad y Riesgo |
| 14 | [Susceptibilidad a Deslizamientos Forestales](14_suscDeslizamiento.md) | `suscDeslizamiento` | Monitoreo Diario | Susceptibilidad y Riesgo |
| 15 | [Calidad del Aire — Material Particulado Fino (PM2.5)](15_calidadAire.md) | `calidadAire` | Monitoreo Diario | Susceptibilidad y Riesgo |
| 16 | [Precipitación Acumulada Mensual (30 días)](16_precipMensual.md) | `precipMensual` | Climatología Forestal | Climatología Forestal |
| 17 | [Balance Hídrico Climático Mensual (BHC)](17_bhc.md) | `bhc` | Climatología Forestal | Climatología Forestal |
| 18 | [Balance Ombrotérmico de Gaussen](18_gaussen.md) | `gaussen` | Climatología Forestal | Climatología Forestal |
| 19 | [SPEI-3 (Sequía de Corto Plazo, 3 meses)](19_spei3.md) | `spei3` | Climatología Forestal | Climatología Forestal |
| 20 | [SPEI-6 (Sequía Forestal de Mediano Plazo, 6 meses)](20_spei6.md) | `spei6` | Climatología Forestal | Climatología Forestal |
| 21 | [SPEI-12 (Sequía Hidrológica y Forestal Anual, 12 meses)](21_spei12.md) | `spei12` | Climatología Forestal | Climatología Forestal |
| 22 | [SPI-3 (Índice Estandarizado de Precipitación, 3 meses)](22_spi3.md) | `spi3` | Climatología Forestal | Climatología Forestal |
| 23 | [SPI-12 (Índice Estandarizado de Precipitación, 12 meses)](23_spi12.md) | `spi12` | Climatología Forestal | Climatología Forestal |
| 24 | [Días Secos Consecutivos (CDD)](24_cdd.md) | `cdd` | Climatología Forestal | Climatología Forestal |
| 25 | [Índice de Aridez De Martonne](25_martonne.md) | `martonne` | Climatología Forestal | Climatología Forestal |
| 26 | [Anomalía Térmica Superficial del Mar (SSTA NOAA)](26_ensoGlobal.md) | `ensoGlobal` | Climatología Forestal | Climatología Forestal |
| 27 | [Anomalía Térmica Terrestre (LST ΔT)](27_anomaliaLst.md) | `anomaliaLst` | Climatología Forestal | Climatología Forestal |
| 28 | [Series Temporales Climáticas por Regiones REDD+ (1981–presente)](28_pulsoRedd.md) | `pulsoRedd` | Series Temporales REDD+ (AstrOnium) | Series Históricas REDD+ |
| 29 | [Índice Integrado Multi-Amenaza Forestal (IAF — WRF INSIVUMEH)](29_suscIntegradaWrf.md) | `suscIntegradaWrf` | Susceptibilidad Climática Forestal (ArcGIS Experience Builder · Portal SIG-INAB) | Susceptibilidad Quincenal (WRF Oficial) |
| 30 | [Susceptibilidad a Incendios Forestales (SPPIF / WRF INSIVUMEH)](30_suscIncendiosSppif.md) | `suscIncendiosSppif` | Susceptibilidad Climática Forestal (ArcGIS Experience Builder · Portal SIG-INAB) | Susceptibilidad Quincenal (WRF Oficial) |
| 31 | [Susceptibilidad a Sequía Forestal (CDI-WRF + SPEI-3)](31_suscSequiaWrf.md) | `suscSequiaWrf` | Susceptibilidad Climática Forestal (ArcGIS Experience Builder · Portal SIG-INAB) | Susceptibilidad Quincenal (WRF Oficial) |
| 32 | [Susceptibilidad a Deslizamientos en Zonas Forestales (WRF + DEM 20 m)](32_suscDeslizamientoWrf.md) | `suscDeslizamientoWrf` | Susceptibilidad Climática Forestal (ArcGIS Experience Builder · Portal SIG-INAB) | Susceptibilidad Quincenal (WRF Oficial) |
| 33 | [Susceptibilidad a Heladas Forestales (WRF + DEM 20 m + ANACAFE / ICC)](33_suscHeladasWrf.md) | `suscHeladasWrf` | Susceptibilidad Climática Forestal (ArcGIS Experience Builder · Portal SIG-INAB) | Susceptibilidad Quincenal (WRF Oficial) |
| 34 | [Perfil de Humedad del Suelo (Profundidad 40–100 cm vs. Superficie)](34_perfilHumedadSueloWrf.md) | `perfilHumedadSueloWrf` | Susceptibilidad Climática Forestal (ArcGIS Experience Builder · Portal SIG-INAB) | Susceptibilidad Quincenal (WRF Oficial) |
