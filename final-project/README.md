# Flood Damage Assessment Using Sentinel-1 PolSAR and InSAR

## Case Study: Lugo, Italy — May 2023

**Author:** Youssef Rafik  
**Course:** Satellite Remote Sensing Applications and Lab  
**Course ID:** 366206  
**Date:** December 2026

## 1. Project Overview

This project investigates the flooding that affected
Lugo, Emilia-Romagna, northern Italy, in May 2023.

The objective is to identify potential newly flooded
areas by combining dual-polarization Sentinel-1 SAR
backscatter changes with interferometric coherence.

The workflow integrates Google Earth Engine (GEE),
Google Colab, and the Alaska Satellite Facility
(ASF) HyP3 processing service.

## 2. Study Area

- Location: Lugo, Ravenna, Emilia-Romagna, Italy
- Latitude: 44.420° N
- Longitude: 11.910° E
- Study area: 225.28 km²
- Approximate dimensions: 15 × 15 km

![Study Area](Images/study_area.png)

## 3. Satellite Data

### Sentinel-1

| Parameter | Pre-event | Post-event |
|---|---|---|
| Satellite | Sentinel-1A | Sentinel-1A |
| Date | 2023-05-10 | 2023-05-22 |
| Acquisition mode | IW | IW |
| Polarization | VV/VH | VV/VH |
| Orbit direction | Descending | Descending |
| Relative orbit | 95 | 95 |
| Absolute orbit | 48467 | 48642 |

- Temporal baseline: 12 days
- Estimated perpendicular baseline: 82 m
- AOI footprint coverage: 100%

### GRD Product IDs

Pre-event:

    S1A_IW_GRDH_1SDV_20230510T051945_20230510T052010_048467_05D488_5F72

Post-event:

    S1A_IW_GRDH_1SDV_20230522T051946_20230522T052011_048642_05D9B6_2DB9

### SLC Product IDs

Pre-event:

    S1A_IW_SLC__1SDV_20230510T051944_20230510T052011_048467_05D488_8436

Post-event:

    S1A_IW_SLC__1SDV_20230522T051944_20230522T052011_048642_05D9B6_6ED9

### Google Earth Engine Collections

| Dataset | GEE Collection ID |
|---|---|
| Sentinel-1 GRD | COPERNICUS/S1_GRD_FLOAT |
| Permanent surface water | JRC/GSW1_4/GlobalSurfaceWater |
| Sentinel-2 Level-1C | COPERNICUS/S2_HARMONIZED |
| Sentinel-2 Level-2A | COPERNICUS/S2_SR_HARMONIZED |
| Cloud Score+ | GOOGLE/CLOUD_SCORE_PLUS/V1/S2_HARMONIZED |

## 4. Methodology

### 4.1. Dual-Polarization SAR Analysis

- Sentinel-1 GRD image selection
- VV and VH polarization extraction
- Speckle reduction using neighborhood averaging
- Conversion from linear intensity to decibels
- RGB false-color composite generation
- Pre-event and post-event comparison

![PolSAR Comparison](Images/polsar_comparison.png)

### 4.2. InSAR Processing

The Sentinel-1 SLC pair was processed using ASF HyP3.

The following products were extracted:

- Wrapped interferometric phase
- Interferometric coherence

Processing parameters:

- Polarization: VV
- Multilooking: 10 × 2
- Pixel spacing: 40 m
- Phase filter parameter: 0.6
- Native InSAR projection: EPSG:32633

The resulting GeoTIFF files were clipped to the
study area and imported into Google Earth Engine.

![InSAR Results](Images/insar_comparison.png)

### 4.3. Combined Flood Detection

Backscatter changes were calculated as the
difference between post-event and pre-event
backscatter values in decibels.

The GRD backscatter and InSAR coherence products
were aligned on a common 40 m analysis grid.

The selected flood detection criteria were:

- Delta VV < -3 dB
- Delta VH < -3 dB
- Interferometric coherence < 0.30
- Exclusion of permanent water bodies

Permanent water was identified using the JRC
Global Surface Water seasonality dataset.

![Combined Analysis](Images/combined_analysis.png)

### 4.4. Threshold Sensitivity Analysis

Three classification scenarios were evaluated.

| Scenario | Delta VV | Delta VH | Coherence | Area (km²) |
|---|---:|---:|---:|---:|
| Less restrictive | -2.5 dB | -2.5 dB | 0.40 | 2.023 |
| Selected | -3.0 dB | -3.0 dB | 0.30 | 1.028 |
| More restrictive | -4.0 dB | -4.0 dB | 0.25 | 0.515 |

![Threshold Selection](Images/damage_histograms.png)

## 5. Results

| Indicator | Result |
|---|---:|
| Total study area | 225.28 km² |
| Backscatter-based candidates | 3.17 km² |
| Combined SAR and InSAR candidates | 1.03 km² |
| Backscatter-only exclusive candidates | Approximately 2.14 km² |
| Combined detected fraction | 0.46% |

The additional coherence criterion reduced the
backscatter-based candidate area by approximately
67.6%.

This reduction demonstrates the complementary
nature of backscatter and coherence observations,
but does not independently establish an improvement
in classification accuracy.

![Final Flood Map](Images/final_flood_map.png)

### Map Legend

- Cyan: Combined flood candidates
- Orange: Backscatter-only exclusive candidates
- Blue: Permanent water
- Gray: No valid optical background

The detected areas represent potential flood-related
surface changes rather than confirmed flood damage.

## 6. Optical Validation

Three agricultural validation sites were selected:

- Site A: Northwest — combined detection
- Site B: North — combined detection
- Site C: Southeast — predominantly backscatter detection

Each validation site was defined using a circular
area with a radius of 300 m.

The pre-event optical reference was generated using
24 available Sentinel-2 Level-1C acquisitions
from March and April 2023.

Cloud Score+ was applied using a quality threshold
of 0.60.

The post-event optical observation was acquired
on May 23, 2023, using Sentinel-2 Level-2A.

Both optical references provided 100% valid
coverage over the three validation sites after
the applied masking procedures.

![Optical Validation](Images/optical_validation.png)

The optical comparison did not conclusively
confirm standing floodwater at the selected sites.

The validation therefore remains qualitative.

## 7. Reproducibility

### Processing Environment

- Python
- Google Colab
- Google Earth Engine Python API
- Geemap
- ASF HyP3
- NumPy
- Matplotlib
- Pandas
- Rasterio

### Prerequisites

- A Google Earth Engine account
- An Earth Engine-enabled Google Cloud project
- A NASA Earthdata Login account
- Access to ASF HyP3
- Access to the required GEE image assets

### Google Earth Engine Assets

The interferometric products used in this project
are stored under the following asset IDs:

    projects/sar-processing-517206/assets/lugo_wrapped_phase

    projects/sar-processing-517206/assets/lugo_coherence

Access to these assets depends on their configured
Earth Engine sharing permissions.

### Execution Instructions

1. Open the Jupyter notebook in Google Colab.
2. Install the required Python dependencies.
3. Authenticate with Google Earth Engine.
4. Initialize your Earth Engine-enabled Cloud project.
5. Execute the satellite data selection and SAR
   preprocessing cells.
6. Authenticate with ASF HyP3.
7. Submit or retrieve the Sentinel-1 InSAR processing job.
8. Download and clip the interferometric products.
9. Upload the wrapped phase and coherence GeoTIFFs
   to Google Earth Engine if the existing assets
   are unavailable.
10. Update the asset IDs when using your own assets.
11. Execute the combined flood detection analysis.
12. Generate the final maps and optical validation figures.

External processing and asset ingestion must be
completed before executing the dependent analysis cells.

Raw satellite products and authentication credentials
are not included in this repository.

## 8. Limitations

- Temporal decorrelation in agricultural areas
- Sensitivity to classification thresholds
- Possible omission of urban and vegetated flooding
- Limited spatial resolution of InSAR products
- Differences between optical processing levels
  and acquisition dates
- Limited qualitative optical validation
- No independent pre-event coherence reference
- Acquisition dates do not capture peak flooding

The pre-event SAR acquisition follows the first
May flooding episode. The post-event acquisition
was obtained six days after the second major
flooding event.

Therefore, the estimated detected area should not
be interpreted as the maximum flood extent.

## 9. Conclusion

The integration of Sentinel-1 backscatter changes
and interferometric coherence provides complementary
information for flood-related surface change detection.

The selected methodology identified approximately
1.03 km² of combined flood candidates within the
225.28 km² study area.

However, independent validation is required to
confirm the detected areas and establish
classification accuracy.

## 10. Data Sources and Documentation

- Copernicus Emergency Management Service:
  https://mapping.emergency.copernicus.eu/activations/EMSN154/

- Google Earth Engine:
  https://earthengine.google.com/

- Alaska Satellite Facility:
  https://asf.alaska.edu/

- ASF HyP3:
  https://hyp3-docs.asf.alaska.edu/

- JRC Global Surface Water:
  https://global-surface-water.appspot.com/

- Copernicus Sentinel Data:
  https://dataspace.copernicus.eu/
