# Research Documentation and Reproducibility

This directory contains supporting documentation for
the research project, **AI-Assisted Traffic Signal
Control for Congestion Mitigation in UK Urban Networks**.

## 1. Input Data Inventory

[Input manifest](input-manifest.csv)

The input inventory documents the six original
secondary data files used in the research:

- Four Department for Transport (DfT) CSV files.
- Two OpenStreetMap (OSM) road network extracts.

The inventory records the original filenames, file
sizes in bytes and SHA-256 checksums to support
data integrity verification.

## 2. Analytical Output Inventory

[Output manifest](output-manifest.csv)

The output inventory documents 395 selected research
output files generated throughout the analytical
workflow, including:

- Data preparation and quality assessment.
- Corridor selection and connectivity assessment.
- SUMO network construction and validation.
- Traffic demand modelling.
- Fixed-time baseline simulation.
- Q-learning controller development and training.
- Comparative experimental evaluation.
- Statistical hypothesis testing.
- Robustness and sensitivity assessments.

The inventory records repository file paths, file
sizes and SHA-256 checksums.

## 3. Reproducibility

The complete computational workflow is provided in
the [research notebook](../notebooks/BUSI1783_Traffic_Signal_Control.ipynb).

The comparative evaluation comprises 360 simulations,
organised into 180 matched experimental pairs across
Birmingham and Manchester.

The final comparative results are maintained under
[experiment_v2](../outputs/comparative_experiments/experiment_v2/).

Selected analytical outputs are provided to support
verification and interpretation of the research findings.

Raw simulation runs, temporary files and execution
checkpoints are excluded from the published reference
outputs to minimise unnecessary storage requirements.

## 4. File Integrity

SHA-256 checksums allow users to verify whether
individual files match the versions recorded in
the corresponding inventories.

A matching checksum confirms file-level consistency
but does not independently establish the validity of
the research methodology or simulation model.

## 5. Related Documentation

- [Project overview and execution instructions](../README.md)
- [Dataset information and attribution](../data/README.md)
- [Source code documentation](../code/README.md)
- [Completed research notebook](../notebooks/BUSI1783_Traffic_Signal_Control.ipynb)
- [Research outputs](../outputs/)
