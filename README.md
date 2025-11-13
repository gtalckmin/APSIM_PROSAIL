# Wheat N-Management Spectral Modeling Project

## Overview
This project integrates the APSIM crop growth model with the PROSAIL radiative transfer model to generate synthetic time-series datasets for wheat under varying nitrogen (N) regimes. The goal is to constrain spectral ambiguity in remote sensing retrievals of crop parameters (e.g., LAI, chlorophyll content) and detect N anomalies via machine learning. Outputs enable differentiability analysis (PCA/PLSR) and N status prediction up to key Zadok stages for precision agriculture.

## Project Structure    

wheat-n-spectral-modeling/
├── .gitignore                  # Git ignore file (e.g., exclude .venv, __pycache__, data/raw/)
├── README.md                   # Project overview and development process (as previously outlined)
├── roadmap.md                  # Phased project guide (as summarized earlier)
├── requirements.txt            # Locked dependencies from uv pip freeze
├── pyproject.toml              # Optional: For build tools like uv or poetry (if expanding)
├── .venv/                      # Virtual environment (created via uv venv; ignored in Git)
├── src/                        # Core source code modules
│   ├── __init__.py             # Makes src a package
│   ├── simulate_apsim.py       # Script for APSIM simulations (e.g., N regimes, time-series generation)
│   ├── generate_spectra.py     # Script for PROSAIL spectral simulation from APSIM outputs
│   ├── analyze_data.py         # Script for PCA/PLSR, anomaly detection (XGBoost/LSTM), and visualizations
│   ├── validate.py             # Script for field data comparison and model fine-tuning
│   ├── utils.py                # Helper functions (e.g., parameter mapping, data preprocessing)
│   └── main.py                 # Entry point to run the full pipeline (e.g., chain simulations to analysis)
├── data/                       # Data storage (version small subsets in Git; use .gitignore for large files)
│   ├── raw/                    # Raw inputs (e.g., weather .met files, soil parameters JSON)
│   │   └── weather_2010-2020/  # Decade of weather data (subfolder for organization)
│   ├── processed/              # Processed APSIM outputs (e.g., CSVs with LAI, Zadok)
│   ├── synthetic/              # Full synthetic datatables (e.g., with spectra appended)
│   └── field/                  # Real validation data (e.g., spectrometer CSVs; add later in Phase 4)
├── notebooks/                  # Jupyter notebooks for exploratory data analysis (EDA) and prototyping
│   ├── eda_apsim_outputs.ipynb # Explore APSIM time-series (e.g., LAI curves by N rate)
│   ├── spectral_analysis.ipynb # PCA/PLSR on spectra; differentiability checks
│   └── model_finetuning.ipynb  # Transfer learning experiments
├── tests/                      # Unit and integration tests (use pytest)
│   ├── __init__.py
│   ├── test_simulate_apsim.py  # Tests for APSIM output validity (e.g., LAI ranges)
│   └── test_generate_spectra.py# Tests for PROSAIL reflectance simulation
├── docs/                       # Additional documentation (e.g., for manuscript or API)
│   └── references.md           # Curated list of papers/repositories (as previously compiled)
└── config/                     # Configuration files (e.g., YAML for parameters)
    └── params.yaml             # Model hyperparameters (e.g., N rates, PROSAIL ranges, ML settings)


## Development Process
The process is modular and iterative, following agile principles adapted for scientific computing. Phases are designed for parallel contributions by multiple researchers.

1. **Setup and Environment Configuration**
   - Clone the repository: `git clone <repo-url>`.
   - Create uv virtual environment: `uv venv .venv && source .venv/bin/activate`.
   - Install dependencies: `uv pip install -r requirements.txt`.
   - Verify: Run `python -m unittest discover tests/` (add unit tests early).

2. **Data Generation (APSIM Simulations)**
   - Use `apsimNGpy` to configure and run APSIM-Wheat models.
   - Inputs: Decade of weather data (.met files), N regimes (0-250 kg/ha), soil parameters.
   - Outputs: Daily time-series CSV with Date, N_rate, LAI, GreenLAI, LeafN (protein proxy), Zadok, Chlorophyll (empirical proxy).
   - Script: `src/simulate_apsim.py` – Parameterize scenarios, run ensembles, post-process for PROSAIL compatibility.

3. **Spectral Simulation (PROSAIL Integration)**
   - Feed APSIM outputs into `pypro4sail` for hyperspectral reflectance (400-2500 nm).
   - Parameter mapping: LAI from APSIM, Cab ≈ 10 × LeafN%, etc., with ranges validated against literature.
   - Script: `src/generate_spectra.py` – Batch process to append reflectance columns to datatable.

4. **Analysis and Modeling**
   - Differentiability: PCA/PLSR on spectra using scikit-learn (e.g., `sklearn.decomposition.PCA`, `sklearn.cross_decomposition.PLSRegression`).
   - Anomaly Detection: XGBoost for tabular classification of N status; optional LSTM (torch) for time-series.
   - Evaluation: Metrics like R², RMSE; stage-wise assessment (e.g., up to Zadok GS59).
   - Script: `src/analyze_data.py` – Load datatable, run models, visualize (matplotlib/seaborn).

5. **Validation and Fine-Tuning**
   - Compare synthetic vs. field spectra (e.g., from spectrometer trials).
   - Fine-tune ML models with real data via transfer learning.
   - Script: `src/validate.py` – Compute similarity metrics (e.g., spectral angle mapper).

6. **Documentation and Testing**
   - Add docstrings and comments per PEP 8.
   - Unit tests in `tests/` (e.g., pytest for simulation outputs).
   - Jupyter notebooks in `notebooks/` for exploratory analysis.

7. **Deployment and Scaling**
   - Containerize with Docker for reproducibility.
   - Extend to cloud (e.g., AWS for large simulations).

## Usage
- Run full pipeline: `python main.py`.
- Contribute: Follow Git instructions below; use issues for tasks.

## Contributors
- [Your Name] – Initial setup and modeling.
- Add others via pull requests.

