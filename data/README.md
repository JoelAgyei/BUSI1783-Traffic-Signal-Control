# Dataset Information

This directory contains the secondary datasets used in the
research project, **AI-Assisted Traffic Signal Control for
Congestion Mitigation in UK Urban Networks**.

The study uses Department for Transport (DfT) traffic
statistics and OpenStreetMap (OSM) road geometry to
construct simulated traffic environments for Birmingham
and Manchester.

## 1. Department for Transport (DfT)

### Dataset description

Four CSV files provide raw traffic counts and count-point
metadata for the two study cities.

| City | Local authority ID | Selected corridor |
|---|---:|---|
| Birmingham | 141 | Bristol Road (A38) |
| Manchester | 85 | Princess Road (A5103) |

### Original sources

- [Birmingham traffic statistics](https://roadtraffic.dft.gov.uk/local-authorities/E08000025)
- [Manchester traffic statistics](https://roadtraffic.dft.gov.uk/local-authorities/E08000003)
- [DfT traffic data downloads](https://roadtraffic.dft.gov.uk/downloads)

**Download date:** 5 October 2026  
**Original data coverage:** 2000–2025  
**Study period:** 2020–2025 inclusive

The original traffic count datasets were filtered to
retain observations within the selected study period.
Temporal coverage was assessed separately for each
count point because observations were not available
for every location in every study year.

### Purpose

The DfT datasets supported:

- Traffic data quality assessment and screening.
- Identification and selection of suitable urban corridors.
- Spatial matching of traffic observations to road networks.
- Traffic demand estimation and scenario development.
- Vehicle composition and directional demand assessment.

### Licence and attribution

Source: Department for Transport, Road Traffic Statistics.

Contains public sector information licensed under the
[Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

## 2. OpenStreetMap (OSM) Road Geometry

### Dataset description

Two OpenStreetMap extracts provided the geographical
and structural information required to construct the
SUMO road networks.

| Filename | Extract coverage |
|---|---|
| `birmingham_candidate.osm` | Bristol Road, Priory Road and Pershore Road |
| `manchester_candidate.osm` | Princess Road, Mauldeth Road West and Barlow Moor Road |

**Source:** [OpenStreetMap](https://www.openstreetmap.org/)  
**Download date:** 5 October 2026

### Purpose

The road network extracts supported:

- Road network construction and conversion into SUMO.
- Junction identification and connectivity assessment.
- Traffic signal identification and controller selection.
- Route construction and validation.
- Spatial correspondence between DfT count points and
  simulated road networks.

### Temporal limitations

The OpenStreetMap extracts represent contemporary
road geometry available at the time of download in
October 2026.

They do not represent verified historical road layouts
for each year of the 2020–2025 study period. This
distinction limits the interpretation of the simulated
networks as historical reconstructions.

### Licence and attribution

© OpenStreetMap contributors.

Available under the Open Database Licence (ODbL).

[OpenStreetMap copyright and licence information](https://www.openstreetmap.org/copyright)

## 3. Secondary Data and Simulation Outputs

The research used existing DfT traffic counts and
OpenStreetMap road geometry as its secondary data
inputs.

No primary data were collected through surveys,
interviews or independent roadside traffic measurements.

Eclipse SUMO generated synthetic vehicle trajectories
using the secondary datasets and documented modelling
assumptions.

Generated outputs include:

- Simulated traffic movements.
- Fixed-time signal control performance.
- Q-learning training and evaluation records.
- Vehicle insertion and journey completion measures.
- Travel time, waiting time and accumulated system time.
- Statistical and sensitivity assessment results.

These outputs represent simulated traffic conditions
rather than directly observed real-world traffic
performance.

The original secondary datasets are maintained
separately from the [generated outputs](../outputs/).

## 4. Data Verification and Reproducibility

The original input filenames, file sizes and SHA-256
checksums are recorded in the
[input inventory](../docs/input-manifest.csv).

Selected analytical outputs and their corresponding
checksums are documented in the
[output inventory](../docs/output-manifest.csv).

Subsequent downloads from the original data providers
may differ from the datasets used in this research.

The complete data preparation, simulation and analytical
procedures are available in the
[research notebook](../notebooks/BUSI1783_Traffic_Signal_Control.ipynb).

For the overall research methodology, findings and
execution instructions, refer to the
[main README](../README.md).
