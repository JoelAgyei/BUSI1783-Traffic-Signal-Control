# AI-Assisted Traffic Signal Control for Congestion Mitigation in UK Urban Networks

**Joel Agyei** · BUSI1783 · MSc Business Analytics · University of Greenwich

[Completed notebook](notebooks/BUSI1783_Traffic_Signal_Control.ipynb) · [Input inventory](docs/input-manifest.csv) · [Selected results](outputs/comparative_experiments/experiment_v2/) · [Hypothesis decisions](outputs/comparative_experiments/experiment_v2/statistical_analysis/consolidated_hypotheses/02_hypothesis_presentation_table.csv)

## Research questions

This study investigates the effectiveness of tabular Q-learning
for traffic signal control in two simulated UK urban corridors:
Bristol Road in Birmingham and Princess Road in Manchester.

The study addresses two research questions:

### RQ1 – Comparative Performance

How does tabular Q-learning compare with fixed-time traffic signal control in reducing congestion and improving vehicle journey performance in the selected UK urban corridors?

### RQ2 – Demand Sensitivity and Distribution of Benefits

How do the performance benefits of tabular Q-learning vary across traffic demand conditions, travel directions and individual routes?

The study uses Eclipse SUMO for microscopic traffic simulation
and Python with TraCI to implement and evaluate the controllers.

## Findings

The primary outcome is accumulated system time per scheduled vehicle, including time waiting to enter the network and time spent inside it up to 5,400 seconds. Savings equal fixed-time minus Q-learning. City estimates weight the nine demand combinations equally.

| Corridor | Mean saving | Relative improvement | 95% bootstrap CI for saving | Holm-adjusted p |
|---|---:|---:|---:|---:|
| Bristol Road, Birmingham | 2.40 s | 0.117% | −0.73 to 5.42 s | 0.1479 |
| Princess Road, Manchester | 137.28 s | 5.642% | 133.40 to 140.00 s | <0.001 |

Only Manchester showed a statistically significant reduction at the 5% level. Its completion rate rose by 5.44 percentage points, but the gap in completion rates between directions widened from 3.64 to 17.39 percentage points. The aggregate gain therefore concealed an increased directional imbalance.

[Matched comparisons](outputs/comparative_experiments/experiment_v2/comparative_analysis/matched_performance_comparisons.csv) · [Incomplete journeys](outputs/comparative_experiments/experiment_v2/robustness_assessment/incomplete_journeys/03_remaining_journey_sensitivity.csv)

## Experimental design

Each city had three main-road demand levels crossed with three side-road levels and ten replications per combination. Each pair shared its demand condition and simulation seed. The 180 pairs comprised 360 evaluation runs, each with 60 minutes of demand generation and 30 minutes of clearance.

Four independently trained controllers each used nine possible states and three actions: maintain baseline timing, prioritise the main road or prioritise the side road. The policies remained frozen during evaluation. Section 14 reports matched comparisons, stratified bootstrap intervals and Holm adjustments within testing families.

## Data and scope

- [Department for Transport](https://roadtraffic.dft.gov.uk/downloads): raw traffic counts and count-point metadata for Birmingham (141) and Manchester (85), screened for 2020–2025. Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
- Road geometry © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), under the Open Database Licence. The October 2026 extracts represent contemporary geometry rather than annual historical networks.

SUMO generated the vehicle trajectories. Evaluation used different seeds but retained the training networks and demand combinations. Only 11 of 36 controller-state combinations were observed. The results do not establish performance in live traffic or under unseen disruptions.

## Reading and reproducing the study

Open the saved notebook in Jupyter or VS Code with the Python and Jupyter extensions. The saved results can be read without executing cells.

| Sections | Content |
|---|---|
| 1–8 | Data audit, screening and corridor selection |
| 9–12 | Network construction, demand, fixed-time baseline and training |
| 13–14 | Matched simulations, statistical tests and directional outcomes |
| 15–16 | Sensitivity, policy behaviour, training coverage and conclusions |

Section 15.4 assigns hypothetical remaining times only after the horizon. Mean savings remained positive in both cities under all three alternatives. These scenarios are illustrative and do not change the original hypothesis decisions.

For a full rerun:

1. Use a fresh checkout and verify the six files in `data/` against the inventory. Start Jupyter from the repository root.
2. The study used Python 3.11.4. The Python dependencies and their corresponding versions are documented in [requirements.txt](requirements.txt). Install them in a fresh Python environment by running `python -m pip install -r requirements.txt` from the repository root. Eclipse SUMO and netconvert 1.26.0 must be installed separately. Check the MacPorts installation paths `/opt/local/bin` and `/opt/local/share/sumo` before execution. SUMO tool availability is checked in Section 8, while Section 12.3.1 (TraCI Environment and Dependency Verification) verifies the SUMO environment and access to TraCI and sumolib.
3. In Section 13.1, set `experiment_version131` to an unused version such as `"experiment_v3"` before running the notebook in order with a fresh kernel. The published `experiment_v2` directory contains selected reference results, not a resumable checkpoint set. Keep the configuration checks enabled.
4. Allow at least 5 GB of free space for Section 13.2 and several hours for simulation. Compare the new matched results and hypothesis decisions with the reference tables. Section 15.4 checks the original mean savings of 2.4025 and 137.2816 seconds; investigate discrepancies before interpreting the sensitivity results.

## Supporting results

The [output inventory](docs/output-manifest.csv) records paths, sizes and SHA-256 checksums for the selected files. The dated directories correspond to the December 24 run recorded in the notebook.

| Stage | Evidence |
|---|---|
| Input screening | [Data audit](outputs/data_audit/) and [corridor review](outputs/corridor_review/) |
| Network and demand | [SUMO networks](outputs/sumo_networks/) and [traffic demand](outputs/traffic_demand/) |
| Fixed-time control | [Pilot, sensitivity, signal assessment and baseline results](outputs/baseline_simulation/) |
| Q-learning | [Controller design, training, convergence and validation](outputs/ai_signal_control/20261224T124140081643Z/) |
| Evaluation | [Experiment design, frozen policy, comparative results and robustness checks](outputs/comparative_experiments/experiment_v2/) |

Raw simulation directories, episode folders and recovery checkpoints are excluded. Paths recorded in the original run tables describe the study machine. For a fresh run, use a separate working copy with the six inputs and an empty outputs directory so the saved reference files stay separate.
