# ECG Arrhythmia — Mini (placeholder)
**Goal:** Set up a signal-processing pipeline you can later replace with real ECG data.  
**Data:** `data/ecg_synthetic.csv` (synthetic placeholder, 5 seconds @ 250 Hz).  
**Stack:** Python (pandas, matplotlib).

## 1) Problem
Demonstrate a minimal pipeline for ECG reading and plotting.

## 2) Data
Currently synthetic; replace later with a small PhysioNet subset (with citation).

## 3) Approach
- Load CSV
- Plot signal
- (Later) Add filtering, feature extraction (HRV), baseline classifier

## 4) Reproducibility
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```
Open `notebooks/01-ecg-demo.ipynb` and run.

## 5) Next steps
- Add bandpass filtering
- Extract RR intervals and HRV features
- Train a simple classifier on a tiny labeled subset
