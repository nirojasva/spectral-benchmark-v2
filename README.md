# Benchmark for Anomaly Detection on Spectral Datastreams with Online Bootstrapping K-Nearest Neighbor (OBKNN)

This repository contains the official code for the comparative benchmark V2 of multivariate online anomaly detection methods, including the Online Bootstrapping K-Nearest Neighbor (OBKNN) algorithm.

You can find the original benchmark and the supplementary materials here:
* **Original Comparative Benchmark Code:** [Access the original comparative code](https://github.com/nirojasva/spectral-benchmark.git)
* **Raw Data BV3:** [Download supplementary data BV3](https://drive.uca.fr/d/70aec2976f0e45438eb7/)


## Installation

- Step 1: System-Wide Prerequisites
Before installing the Python packages, please ensure you have the following system-level tools installed:

    - Python 3.11.2

    - C++ Build Tools: Required to compile dependencies in dSalmon.

        - On Ubuntu: sudo apt-get install build-essential

        - On Windows: Install "C++ build tools".

    - Java (JDK): Required to run the capymoa package (openjdk version "1.8.0_422").

- Step 2: Evaluation Environment (env_spectra)
This environment is for running the runned experiments.

```bash

# create and activate venv
python3.11 -m venv env_spectra
source env_spectra/bin/activate

# upgrade tooling
python -m pip install --upgrade pip "setuptools<68.0.0" wheel

# install numpy <2.0 and Cython first (headers needed for dSalmon build)
pip install "numpy<2.0" Cython

# build and install dSalmon
pip install dSalmon --no-build-isolation

# install remaining requirements (excluding dSalmon if listed)
grep -iv '^dSalmon' requirements.txt > /tmp/req_no_dsalmon.txt
pip install -r /tmp/req_no_dsalmon.txt

```

- Step 3: Analysis Environment (env_analysis)
This separate environment is only for analysing result-generation scripts.

```bash
python3.11 -m venv env_analysis
source env_analysis/bin/activate

python -m pip install --upgrade pip "setuptools<68.0.0" wheel

pip install "numpy<2.0" Cython  

pip install dSalmon --no-build-isolation

pip install vus==0.0.6 autorank==1.3.0 capymoa==0.9.0 openpyxl==3.1.5

grep -iv '^dSalmon' requirements.txt > /tmp/req_no_dsalmon.txt
pip install -r /tmp/req_no_dsalmon.txt

# install jupyter and register the environment
pip install jupyter ipykernel
python -m ipykernel install --user --name=env_analysis --display-name "Python (env_analysis)"

```

## Datasets Files

[Link to Raw Datasets](datasets/raw)

## Datasets description 
- The last column in each dataset file refers to the anomaly label (1: anomaly, 0:normal).
- The first colum in each dataset file correspond to the timestamp of the recorded spectral instances.
- The rest of columns in each dataset are associated with different wavelenths of the spectral instances.

## How to run Experiments and Summarize Results
### Script for Generating Anomaly Scores

```bash
# Navigate to your project directory for convenience
cd ~/spectral_anomaly_detector

# Activate the environment for experiments (tuning and evaluation) 
source env_spectra/bin/activate

# Run the sota_pv tuning, saving its logs to 'sota_pv_tuning.log'
nohup python scripts/run_experiments_online_ad_tuning.py --mode sota_pv > sota_pv_tuning.log 2>&1 &

# Run the sota_pds tuning, saving its logs to 'sota_pds_tuning.log'
nohup python scripts/run_experiments_online_ad_tuning.py --mode sota_pds > sota_pds_tuning.log 2>&1 &

# Run the sota_pv evaluation, saving its logs to 'sota_pv_eval.log'
nohup python scripts/run_experiments_online_ad_eval.py --mode sota_pv > sota_pv_eval.log 2>&1 &

# Run the sota_pds evaluation, saving its logs to 'sota_pds_eval.log'
nohup python scripts/run_experiments_online_ad_eval.py --mode sota_pds > sota_pds_eval.log 2>&1 &
```

### Script for Summarizing Results

```bash
# Activate the environment for analysis of results
source env_analysis/bin/activate

...

```

## How to run OnlineBootKNN
### Parameters

- chunk_size: size of the chunks (default: 240)
- ensemble_size: size of the ensemble of chunks (default: 240)
- dmetric: distance metric used to compute differences among instances one of ["cityblock", "minkowski"] (default: "cityblock")
- transf: type of data tranformation, one of ["NONE", "ZNORM"] where "NONE" for raw data and "ZNORM" for z-normalization (default: "ZNORM")
- alpha: Level of Significance for One-Tailed Z-Tests (default: 0.05)

### Script
```
source env_analysis/bin/activate
python3 scripts/model/model_OnlineBootKNN.py
```

## Example of Real-Time Anomaly Detection

[Link to Real-Time Anomaly Explanation (PDF)](notebooks/img_anomalies/A1_transf_ZNORM_anomaly_explanation.pdf)

## Example of Detected Anomaly

[Link to Detected Anomaly Visualization (PDF)](notebooks/img_monitoring_score/A1_transf_ZNORM_z_scores_and_p.pdf)

## Summary of Results

[Link to Summary of Results (Excel)](datasets/summaries/summary_results_online_detectors_pv_ds.xlsx)