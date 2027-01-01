# CA-BB84: Channel-Aware Adaptive Finite-Key Optimization for BB84 QKD

Research implementation accompanying the manuscript **Channel-Aware Adaptive Finite-Key Parameter Optimization for BB84 Quantum Key Distribution**.

## Overview

CA-BB84 is a mathematical and numerical framework for causal resource allocation in asymmetric Bennett-Brassard 1984 (BB84) quantum key distribution (QKD). It jointly selects the parameter-estimation sample size and admissible quantum bit error rate (QBER) tolerance before the current quantum block, using observations from completed blocks.

The optimizer combines an integer finite-key length bound, a precommitted reconciliation leakage cap and exact binomial test acceptance probabilities. A normalized innovation mechanism adjusts the channel estimator gain in response to prediction residuals. The planning procedure remains separate from the cryptographic acceptance test.

The implementation evaluates ideal-source optical key generation under specified channel and security assumptions. It is a numerical research model, not an experimental QKD system or a hardware deployment.

## System Architecture

The closed-loop framework consists of six stages:

1. Finite-key parameter planning.
2. Quantum state preparation and transmission.
3. Detection and basis reconciliation.
4. Parameter estimation and the error-rate test.
5. Error correction, verification and privacy amplification.
6. Channel state update using completed-block observations.

<p align="center">
  <img src="Figures/JPG/Adaptive_QKD_System_Diagram.jpg" alt="CA-BB84 closed-loop system architecture" width="850">
</p>

<p align="center">
  <a href="Figures/PDF/Adaptive_QKD_System_Diagram.pdf">View the system architecture (PDF)</a>
</p>

The predictive controller determines operating parameters, not whether an otherwise failing block is allowed to pass. The associated conditional composition argument requires each executed fixed-parameter protocol instance to satisfy the stated security premises.

## Repository Structure

```text
CA-BB84-QKD/
├── Code/                 # CPU simulation engines and plotting scripts
├── Notebooks/            # Five sequential Google Colab notebooks
├── Configurations/       # Security, calibration and software settings
├── Data/
│   ├── Generated/       # Synthetic channels and figure-level numerical data
│   └── README.md         # Dataset documentation
├── Results/
│   ├── Primary/         # Primary strategy-block and replication results
│   ├── Sensitivity/     # Seven-condition sensitivity-analysis results
│   └── Statistics/      # Comparative summaries and effect sizes
├── Figures/
│   ├── PDF/             # Publication figures
│   └── JPG/             # 300 dpi figure previews
├── Tables/
│   ├── CSV/             # Formatted and full-precision numerical tables
│   ├── PDF/             # Publication-style tables
│   └── LaTeX/           # Manuscript table source
├── Logs/                 # Completion records and numerical audits
├── Checkpoints/          # Scenario-level verification records
├── requirements.txt
├── SHA256_MANIFEST.json
└── README.md
```

## Dataset and Experimental Configuration

No external or experimental dataset is required. All channel trajectories and observations are generated using documented mathematical and statistical models with controlled random seeds. Calibration and test trajectories are separated; the test data are not used to select the deployable causal and optimized static configurations.

### Primary Channel Models

| Scenario | Channel model | QBER configuration | Nominal detection budget |
|:---|:---|:---|---:|
| Stationary | Constant QBER | 3.0% | 200,000 |
| S1 | Piecewise-constant QBER | 2.0%, 5.0%, 2.5%, 6.0%, 3.0%, each for 20 blocks | 200,000 |
| S2 | Markov-modulated QBER | 1.5%, 4.0%, 6.0%; state-change probability 0.03 per block | 200,000 |
| S3 | Loss-coupled stochastic QBER | Budget-dependent QBER with Gaussian perturbations (standard deviation 0.002) | 20,000 to 200,000 |

### Numerical Settings

| Characteristic | Value |
|:---|:---|
| Primary calibration realizations | 6 per channel |
| Primary test realizations | 20 per channel |
| Blocks per primary realization | 200 |
| Sensitivity calibration and test realizations | 6 and 20 per condition |
| Blocks per sensitivity realization | 100 |
| Candidate test-allocation fractions | 36 values from 0.002 to 0.45 |
| Candidate error tolerances | 47 values from 0.005 to 0.12 |
| Candidate configurations per optimization | 1,692 |
| Primary per-block secrecy parameter | 1 × 10⁻¹⁰ |
| Primary per-block correctness parameter | 1 × 10⁻¹⁵ |
| Reconciliation efficiency factor | 1.16 |
| Initial channel estimate and variance | 0.03 and 0 |
| Predictive integration | Five-point Gauss-Hermite quadrature |
| Bootstrap resamples per contrast | 10,000 |
| Hardware accelerator | None; CPU only |

### Synthetic Dataset Coverage

| Dataset | Calibration records | Test records | Total |
|:---|---:|---:|---:|
| Primary channels | 4,800 | 16,000 | 20,800 |
| Sensitivity channels | 4,200 | 14,000 | 18,200 |
| **Total** | **9,000** | **30,000** | **39,000** |

The two principal generated datasets are available directly:

- [Primary_Channel_Data.csv](Data/Generated/Primary_Channel_Data.csv)
- [Sensitivity_Channel_Data.csv](Data/Generated/Sensitivity_Channel_Data.csv)
- [Dataset documentation](Data/README.md)

The output dataset contains 198,000 strategy-block records: 112,000 primary fixed-length strategy records, 16,000 current-block finite-menu records and 70,000 sensitivity-analysis records. The corresponding experiment-level summaries contain 1,340 strategy replications. These are simulated records, not independent human observations or measured quantum transmissions.

## Methodology

1. Generate synthetic channel trajectories and shared random inputs for calibration and held-out testing.
2. Evaluate the finite-key bound for each candidate test allocation and error tolerance using the integer leakage and key-length conventions.
3. Optimize pre-block expected nominal key yield using the estimated channel state and exact binomial acceptance model.
4. Update the causal estimator using valid disclosed test observations from completed blocks, including informative rejected blocks.
5. Calibrate the fixed-gain and innovation-adaptive estimators and the full-grid static baseline on separate calibration trajectories.
6. Evaluate eight primary comparison strategies on matched held-out trajectories.
7. Compute paired absolute yield differences, percentile-bootstrap 95% confidence intervals and Wilcoxon signed-rank p-values, with Holm correction across 28 contrasts.
8. Assess sensitivity to channel transition probability, detection budget and session secrecy allocation under seven one-factor conditions.
9. Reproduce the manuscript's numerical tables and figures and verify the regenerated results against saved reference records.

### Comparative Strategies

| Strategy | Description |
|:---|:---|
| Static full grid | Joint optimization of one fixed parameter pair on calibration trajectories |
| Fixed default | Causal reoptimization with fixed estimator gain 0.20 |
| Fixed tuned | Causal reoptimization with calibration-selected gain |
| Memoryless | Causal reoptimization using the most recent valid observation |
| Innovation adaptive | Proposed residual-dependent gain and causal reoptimization |
| Static hindsight | Retrospective static benchmark using the test channel distribution |
| Current-block menu | Current-outcome finite-menu reference with separate security allocation |
| Oracle | Channel-informed reference using the latent current QBER |

The hindsight and oracle references use information unavailable to the deployable causal controller. The finite-menu reference operates under a different disclosure rule and is not an implementation of a published variable-length QKD protocol.

## Implementation Notebooks

| Notebook | Purpose |
|:---|:---|
| [01-Environment_Setup.ipynb](Notebooks/01-Environment_Setup.ipynb) | Environment setup, finite-key formulation and estimator audits |
| [02-Channel_Data_Generation.ipynb](Notebooks/02-Channel_Data_Generation.ipynb) | Regenerate channels, the worked example and Figure 2 |
| [03-Primary_Comparative_Simulation.ipynb](Notebooks/03-Primary_Comparative_Simulation.ipynb) | Calibration, primary simulations, paired tests, Tables 2 and 3, Figures 3 and 4 |
| [04-Sensitivity_Analysis.ipynb](Notebooks/04-Sensitivity_Analysis.ipynb) | Sensitivity calibration, simulations, Table 4 and Figure 5 |
| [05-Final_Audit_and_GitHub.ipynb](Notebooks/05-Final_Audit_and_GitHub.ipynb) | Final numerical audit and repository preparation |

The [Code](Code/) directory contains six Python simulation and plotting scripts. The [Configurations](Configurations/) directory documents the experiment settings and seed-dependent calibrations.

## Experimental Results

### Comparative Nominal Key Yield

Mean ± sample standard deviation over 20 paired test realizations per primary channel. Key yield is expressed as conditional secret key bits per nominal detected-signal budget.

| Strategy | Stationary | S1 | S2 | S3 |
|:---|---:|---:|---:|---:|
| Static full grid | 0.1921 ± 0.0015 | 0.1203 ± 0.0015 | 0.1165 ± 0.0615 | 0.1358 ± 0.0054 |
| Fixed default | 0.1919 ± 0.0016 | 0.1272 ± 0.0014 | 0.1493 ± 0.0480 | 0.1506 ± 0.0067 |
| Fixed tuned | 0.1919 ± 0.0016 | 0.1484 ± 0.0018 | 0.1619 ± 0.0495 | 0.1623 ± 0.0068 |
| Memoryless | 0.1874 ± 0.0028 | 0.1525 ± 0.0025 | 0.1632 ± 0.0499 | 0.1640 ± 0.0077 |
| Innovation adaptive | 0.1881 ± 0.0018 | 0.1442 ± 0.0028 | 0.1598 ± 0.0511 | 0.1628 ± 0.0050 |
| Current-block menu | 0.2059 ± 0.0009 | 0.1720 ± 0.0011 | 0.1779 ± 0.0521 | 0.1951 ± 0.0066 |
| Oracle | 0.1921 ± 0.0015 | 0.1638 ± 0.0027 | 0.1741 ± 0.0510 | 0.1909 ± 0.0069 |

The hindsight static strategy selects the same design as the calibration-optimized static strategy in all four primary scenarios.

### Relative Improvement over Optimized Static Selection

| Channel | Relative mean yield change | Paired mean difference | Bootstrap 95% CI |
|:---|---:|---:|:---|
| Stationary | −2.1% | −0.00403 | [−0.00482, −0.00325] |
| S1 | +19.9% | +0.02392 | [+0.02259, +0.02529] |
| S2 | +37.1% | +0.04327 | [+0.03520, +0.05180] |
| S3 | +19.9% | +0.02700 | [+0.02443, +0.02929] |

The positive paired differences in S1, S2 and S3 have Holm-adjusted p-values of 5.34 × 10⁻⁵. Relative changes are calculated from the ratio of group means, rather than averaging per-realization ratios.

The estimator ablation indicates that causal reoptimization is the principal source of improvement. The innovation-adaptive gain does not uniformly outperform the fixed-tuned or memoryless estimators, and the current-block menu achieves higher yields under its different information and disclosure conditions.

<p align="center">
  <img src="Figures/JPG/QKD_Validation_Comparative_Results.jpg" alt="Comparative nominal yield, abort performance, QBER prediction error and paired yield differences" width="900">
</p>

<p align="center">
  <a href="Figures/PDF/QKD_Validation_Comparative_Results.pdf">View comparative results (PDF)</a>
</p>

### Sensitivity Analysis

Mean ± sample standard deviation of nominal key yield across 20 test realizations per setting, each containing 100 blocks. The following table compares the innovation-adaptive strategy against the full-grid static strategy.

| Condition | Transition probability | Nominal budget | Session secrecy target | Static full grid | Innovation adaptive |
|:---|---:|---:|:---|---:|---:|
| Reference | 0.03 | 200,000 | 10⁻⁸ | 0.1107 ± 0.0304 | 0.1492 ± 0.0492 |
| Slow changes | 0.01 | 200,000 | 10⁻⁸ | 0.0933 ± 0.0568 | 0.1458 ± 0.0778 |
| Fast changes | 0.10 | 200,000 | 10⁻⁸ | 0.1035 ± 0.0198 | 0.1363 ± 0.0299 |
| Short budget | 0.03 | 60,000 | 10⁻⁸ | 0.0617 ± 0.0174 | 0.0884 ± 0.0377 |
| Long budget | 0.03 | 600,000 | 10⁻⁸ | 0.1532 ± 0.0413 | 0.2016 ± 0.0578 |
| Relaxed secrecy | 0.03 | 200,000 | 10⁻⁶ | 0.1178 ± 0.0324 | 0.1582 ± 0.0502 |
| Strict secrecy | 0.03 | 200,000 | 10⁻¹² | 0.0994 ± 0.0271 | 0.1350 ± 0.0466 |

The full five-strategy comparison is available in [Table 4](Tables/CSV/Table_4_Sensitivity_Analysis.csv).

<p align="center">
  <img src="Figures/JPG/QKD_Channel_Security_Sensitivity.jpg" alt="Sensitivity of nominal key yield to channel transition probability, nominal signal budget and session secrecy allocation" width="900">
</p>

## Figures and Tables

| Manuscript figure | Publication PDF |
|:---|:---|
| Figure 1: Closed-loop system architecture | [PDF](Figures/PDF/Adaptive_QKD_System_Diagram.pdf) |
| Figure 2: Finite-key joint parameter optimization | [PDF](Figures/PDF/QKD_Finite_Key_Optimization_Landscape.pdf) |
| Figure 3: Comparative ideal-source BB84 performance | [PDF](Figures/PDF/QKD_Validation_Comparative_Results.pdf) |
| Figure 4: Markov-modulated blockwise dynamics | [PDF](Figures/PDF/QKD_Markov_Blockwise_Trajectory.pdf) |
| Figure 5: Channel and security-budget sensitivity | [PDF](Figures/PDF/QKD_Channel_Security_Sensitivity.pdf) |

| Manuscript table | CSV | PDF | LaTeX |
|:---|:---|:---|:---|
| Table 1: Finite-key worked example | [CSV](Tables/CSV/Table_1_Finite_Key_Example.csv) | [PDF](Tables/PDF/Table_1_Finite_Key_Example.pdf) | [TeX](Tables/LaTeX/Table_1_Finite_Key_Example.tex) |
| Table 2: Comparative nominal yield | [CSV](Tables/CSV/Table_2_Comparative_Nominal_Yield.csv) | [PDF](Tables/PDF/Table_2_Comparative_Nominal_Yield.pdf) | [TeX](Tables/LaTeX/Table_2_Comparative_Nominal_Yield.tex) |
| Table 3: Paired statistical comparisons | [CSV](Tables/CSV/Table_3_Paired_Statistical_Comparisons.csv) | [PDF](Tables/PDF/Table_3_Paired_Statistical_Comparisons.pdf) | [TeX](Tables/LaTeX/Table_3_Paired_Statistical_Comparisons.tex) |
| Table 4: Sensitivity analysis | [CSV](Tables/CSV/Table_4_Sensitivity_Analysis.csv) | [PDF](Tables/PDF/Table_4_Sensitivity_Analysis.pdf) | [TeX](Tables/LaTeX/Table_4_Sensitivity_Analysis.tex) |

The underlying numerical figure data are available in [Data/Generated](Data/Generated/). Figure 1 is the preserved original system illustration. Figures 2 to 5 were regenerated from numerical calculations and simulation results.

## Reproducing the Experiments

### Python workflow

1. Clone or download this repository.
2. Create a Python environment using the version and dependencies documented in [Software_Environment.json](Configurations/Software_Environment.json).
3. From the repository root, install the recorded dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Enter the source directory and run the numerical scripts in order:

   ```bash
   cd Code
   python run_validation.py
   python run_variable_reference.py
   python run_sensitivity.py
   python plot_full_results.py
   python plot_optimization_landscape.py
   python plot_additional_figures.py
   ```

The numerical scripts create fresh outputs in `Code/results/`. The plot scripts create figures in `Code/Figures/`. The archived, verified publication outputs are retained separately in `Results/`, `Figures/` and `Tables/`. The portable scripts have been syntax checked; the complete numerical reproduction and manuscript table generation were verified in the Colab workflow.

### Google Colab workflow

Run the five notebooks in numerical order using a CPU runtime. The original notebook paths assume `MyDrive/CA-BB84/`; configure the workspace accordingly. The full audit also requires the private recovered reference archive. It is intentionally excluded from the public repository candidate because it includes earlier reference material and unpublished manuscript content. The standalone Python simulation workflow does not require that archive.

## Reproducibility and Verification

The completed numerical audit verified all 198,000 strategy-block records against the saved reference, excluding hardware-dependent planning-time measurements. All 28 paired statistical contrasts were reproduced. Numerical tables were regenerated and the five final figure PDFs and JPGs were checked to confirm that they open successfully. Numerical equality does not imply pixel-identical rendering across Matplotlib versions; visual comparison remains a separate check.

- [Final audit report](Logs/STEP_05_01_Final_Audit.json)
- [Final numerical audit](Logs/STEP_05_01_Final_Audit.csv)
- [Primary statistical verification](Logs/STEP_03_04_Statistical_Verification.json)
- [Sensitivity simulation verification](Logs/STEP_04_02_Sensitivity_Simulation.json)
- [SHA-256 file manifest](SHA256_MANIFEST.json)

## Limitations

The model assumes an ideal BB84 source, the prescribed sampling and detection conditions, and successful capped reconciliation and verification after acceptance. It does not simulate physical quantum devices, perform a complete reconciliation or privacy-amplification implementation, include authentication consumption, or measure optical pulse throughput, end-to-end latency or hardware energy usage. The adaptive gain is a predictive heuristic, not a phase-error estimator or a new security theorem. Physical implementation and practical decoy-state security require further device-specific evaluation.

The sensitivity study changes one factor at a time and does not establish interactions between simultaneous changes. Reported gains are specific to the modeled channel distributions and comparators.

## Citation

K. Adi Narayana Reddy, B. Seetharamulu, M. Priyadharshini, V. Murugesh, Satheesh Abimannan, Reyazur Rashid Irshad, Junaid Khan Kakar and Shahid Hussain. **Channel-Aware Adaptive Finite-Key Parameter Optimization for BB84 Quantum Key Distribution.** Research manuscript.

Publication details and DOI will be added when available.

## Authors

- **K. Adi Narayana Reddy**, **B. Seetharamulu** and **M. Priyadharshini**: ICFAI Foundation for Higher Education (ICFAITech), Hyderabad, India.
- **V. Murugesh**: Coventry University Kazakhstan, Astana, Kazakhstan.
- **Satheesh Abimannan**: Euro University of Bahrain, Manama, Bahrain.
- **Reyazur Rashid Irshad**: Najran University, Najran, Saudi Arabia.
- **Junaid Khan Kakar**: Jeonbuk National University, Jeonju, Republic of Korea.
- **Shahid Hussain** (corresponding author): Atlantic Technological University (ATU), Galway, Ireland. Email: shahid.hussain@atu.ie.

## License and Data Availability

No external datasets were used. The repository contains synthetic channel data, simulation outputs and source code generated for this study. The datasets do not contain personal or clinical records.

Licensing terms should be confirmed by the authors and applicable rights holders before public redistribution. No license is asserted in this README until those terms are approved.
