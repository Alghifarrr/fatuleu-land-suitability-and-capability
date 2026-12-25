# Land Suitability and Land Capability Analysis – Fatuleu

A geospatial analysis project focused on evaluating land suitability and land capability in Kecamatan Fatuleu, Kabupaten Kupang, East Nusa Tenggara, Indonesia.

## Project Overview

This project aims to assess the physical and environmental characteristics of land in **Kecamatan Fatuleu, Kabupaten Kupang, Nusa Tenggara Timur (NTT), Indonesia** through geospatial analysis.

The analysis focuses on two main aspects:

- **Land Suitability:** Evaluating the suitability of land based on selected environmental and physical characteristics, classified into S1 (Highly Suitable), S2 (Moderately Suitable), S3 (Marginally Suitable), and N (Not Suitable).
- **Land Capability:** Assessing the capability of land for utilization based on its physical limitations, classified into eight classes (I–VIII).

The project integrates elevation, terrain, rainfall, land cover, and soil-related datasets to support spatial assessment and land-use planning.

## Study Area

**Location:** Kecamatan Fatuleu, Kabupaten Kupang, Nusa Tenggara Timur, Indonesia.

The study area is located in the Kupang Regency of East Nusa Tenggara. The analysis uses the Kecamatan Fatuleu administrative boundary as the Area of Interest (AOI).

## Project Objectives

1. Analyze the physical and environmental characteristics of Kecamatan Fatuleu.
2. Evaluate land suitability using relevant land characteristics and assessment criteria.
3. Identify land capability classes based on physical land limitations.
4. Examine the spatial distribution of land potential and constraints.
5. Produce thematic maps to support agricultural planning and sustainable land management.

## Data Sources

This project uses publicly available geospatial datasets from several data providers.

| Dataset | Data Source | Purpose |
|---|---|---|
| Digital Elevation Model (DEMNAS) | [Badan Informasi Geospasial (BIG)](https://tanahair.indonesia.go.id/demnas/) | Elevation and terrain analysis |
| Rainfall 2025 | [CHIRPS](https://www.chc.ucsb.edu/data/chirps) | Rainfall characteristics and precipitation assessment |
| Land Cover 2021 | [ESA WorldCover](https://esa-worldcover.org/) | Land cover classification |
| Soil Properties | [SoilGrids – ISRIC](https://soilgrids.org/) | Soil texture and physical and chemical properties |
| Soil Erodibility (K-Factor) | EPIC / Williams Method | Estimation of soil erodibility based on soil properties |

### Soil Data Parameters

SoilGrids data were used at a depth of 0–5 cm, including:

- Sand
- Silt
- Clay
- Soil Organic Carbon (SOC)
- Soil pH
- Cation Exchange Capacity (CEC)
- Bulk Density

The soil erodibility factor (K) was estimated using the EPIC/Williams method based on soil properties, including sand, silt, clay, and organic carbon.

## Methodology

The project follows a geospatial processing and land evaluation workflow.

### 1. Study Area Preparation

- Define Kecamatan Fatuleu as the Area of Interest (AOI).
- Prepare the administrative boundary.
- Use the boundary to define the spatial extent of the analysis.

### 2. Geospatial Data Collection and Processing

Collect and process the required datasets from their respective sources.

The processing includes:

- Merging and clipping DEMNAS tiles to the study area.
- Extracting elevation and deriving terrain characteristics.
- Preparing CHIRPS rainfall data for 2025.
- Processing ESA WorldCover land cover data.
- Preparing SoilGrids soil property datasets.
- Estimating the soil erodibility factor using the EPIC/Williams method.
- Aligning spatial datasets based on their coordinate reference systems, resolution, and spatial extent.

### 3. Land Suitability Assessment

Evaluate land characteristics against the selected land suitability criteria.

The assessment identifies areas based on their suitability levels:

| Class | Description |
|---|---|
| S1 | Highly Suitable |
| S2 | Moderately Suitable |
| S3 | Marginally Suitable |
| N | Not Suitable |

The resulting classification provides an overview of the spatial distribution of land suitability across Kecamatan Fatuleu.

### 4. Land Capability Assessment

Evaluate land capability by considering physical characteristics and potential land limitations.

The classification follows eight capability classes:

| Class | General Description |
|---|---|
| I | Very few limitations |
| II | Some limitations |
| III | Moderate limitations |
| IV | Severe limitations |
| V | Limitations that restrict certain uses |
| VI | Severe limitations for cultivation |
| VII | Very severe limitations |
| VIII | Primarily suitable for conservation or protection |

The classification provides information about land-use constraints and the level of land capability across the study area.

### 5. Map Production

The final results are presented as two thematic maps:

- Land Suitability Map
- Land Capability Map

These maps illustrate the spatial distribution of the respective classification results across Kecamatan Fatuleu.

## Final Maps

### 1. Land Suitability Map

The land suitability map illustrates the distribution of suitability classes (S1, S2, S3, and N) across Kecamatan Fatuleu.

<img width="2351" height="1878" alt="Peta_Kesesuaian_Jagung_Interpolasi_Visual" src="https://github.com/user-attachments/assets/a5706c6b-3b5c-4b07-88c5-ec53dfd40e3a" />

### 2. Land Capability Map

The land capability map presents the spatial distribution of land capability classes (I–VIII), highlighting differences in land-use potential and physical limitations.

<img width="2351" height="1901" alt="Peta_Kemampuan_Lahan_Fatuleu_Halus" src="https://github.com/user-attachments/assets/c44be928-4584-48b3-86d7-514aed43505d" />

## Tools & Technologies

- **Python** – Geospatial data processing and analysis.
- **Jupyter Notebook** – Data exploration and analytical workflow.
- **Rasterio** – Raster data processing.
- **GeoPandas** – Vector data processing.
- **NumPy** – Numerical and raster calculations.
- **Matplotlib** – Map visualization and cartographic output.
- **QGIS** – Geospatial data inspection and visualization.

## Project Outcomes

This project produces two primary spatial outputs:

1. **Land Suitability Map** – Provides an overview of land suitability classes across Kecamatan Fatuleu.
2. **Land Capability Map** – Identifies different land capability classes and physical limitations that influence land utilization.

The results provide spatial information that can support agricultural land evaluation, land-use planning, and sustainable resource management.

## Limitations

- The analysis depends on the spatial resolution, availability, and accuracy of the input datasets.
- SoilGrids and other global datasets may not fully represent local soil conditions.
- The classifications depend on the selected evaluation criteria and methodology.
- Further field surveys and local validation are recommended before using the results for detailed land-use decisions.

## Author

**Alghifarrr**

[GitHub Profile](https://github.com/Alghifarrr)
