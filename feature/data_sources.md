# Data Sources

This project combines climate reanalysis data and agricultural production statistics to investigate the relationship between atmospheric conditions and tea yield variability in northern Iran.

## 1. ERA5 Climate Reanalysis

**Source:** Copernicus Climate Change Service (C3S)

ERA5 provides historical atmospheric and meteorological data used to characterize weather conditions across the tea-growing regions of northern Iran.

- Data type: Climate reanalysis
- Temporal coverage: 1961–2023 (research period)
- Growing season: April–October
- Geographic focus: Gilan and Mazandaran, Iran

Official data portal:

https://cds.climate.copernicus.eu/

## 2. FAOSTAT Agricultural Statistics

**Source:** Food and Agriculture Organization of the United Nations (FAO)

Agricultural statistics are used to investigate annual tea production and yield variability.

Official database:

https://www.fao.org/faostat/

## Data Processing

Climate data preprocessing and preparation are documented in `process_on_data.ipynb`.

The processed climate data are subsequently used in the main analytical workflow.
