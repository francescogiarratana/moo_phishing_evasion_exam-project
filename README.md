# Multi-Objective Black-Box Adversarial Attacks on Phishing Detectors

Exam project for the **Optimization for Artificial Intelligence** course (University of Trieste).

## Overview
This project formulates black-box phishing evasion as a **Multi-Objective Optimization (MOO)** problem. Starting from a realistic phishing seed email, we evolve adversarial variants against a hybrid detector combining a **Random Forest** text classifier (65%, TF-IDF with top 5,000 features) and **header-based heuristics** (35%, including IDNA Punycode decoding, typosquatting detection, Reply-To alignment, and SPF/DKIM checks).

Using `Platypus-Opt` with an **18-gene discrete integer encoding**, we simultaneously minimize three conflicting objectives:
- **$f_1$ (Evasion):** Hybrid phishing probability assigned by the target Random Forest detector (bypass threshold `< 0.50`).
- **$f_2$ (Perturbation Budget):** Number of active modifications applied to the seed email.
- **$f_3$ (Credibility Loss):** Penalty for SPF/DKIM spoofing and domain dissimilarity from the impersonated brand (`acmecorp.com`).

We benchmark **NSGA-II** against **NSGA-III** under an equal budget of 2,000 evaluations using the normalized **Hypervolume** indicator, and evaluate **transferability** of the evolved attacks against an unseen **Multinomial Naive Bayes** detector.

## Key Results
- **Baseline Seed Email:** `0.915` (Random Forest) | `0.871` (Naive Bayes)
- **NSGA-II:** `28` unique Pareto solutions | Best $f_1$: `0.275` overall, `0.398` realistic (no SPF/DKIM spoofing) | Normalized HV: `0.4447`
- **NSGA-III:** `29` unique Pareto solutions | Best $f_1$: `0.269` overall, `0.391` realistic | Normalized HV: `0.4206`
- **Transferability (Unseen Naive Bayes):** `0.296` (best overall) and `0.460` (best realistic) — both bypass the `0.50` threshold.

## Setup & Usage
1. Clone the repository and create a virtual environment:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
2. **Dataset:** Download `phishing_email.csv` (~102 MB) from the [Kaggle Phishing Email Dataset](https://www.kaggle.com/datasets/naserabdullahalam/phishing-email-dataset/data?select=phishing_email.csv) and place it in `Data/phishing_email.csv` before running the notebook from scratch (excluded from Git due to GitHub's 100 MB limit; all outputs and plots are already saved in the notebook).
3. Launch Jupyter and open `moo_phishing_evasion.ipynb`:
   ```bash
   jupyter notebook moo_phishing_evasion.ipynb
   ```

## Author
Francesco Giarratana — Optimization for Artificial Intelligence, University of Trieste