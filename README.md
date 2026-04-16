# Delphi Disease Trajectory Modeling — Reproduction & Simulation

This repository reproduces and experiments with the **Delphi Transformer model** for longitudinal disease trajectory modeling using synthetic UK Biobank–style medical data.

The project demonstrates how transformers can learn **disease progression dynamics over time** and generate realistic future health trajectories.

---

## Overview

Electronic health records contain **temporal sequences of diagnoses** across a patient's lifetime.  
Delphi models these sequences using a transformer that predicts:

- Next disease event
- Time until the next event

Formally the model learns:

P(next disease | patient history)  
P(time to next event | patient history)

Once trained, the model can:

- Predict future disease risks
- Simulate entire patient health trajectories
- Generate synthetic medical datasets

---

## Features

- Transformer-based disease trajectory modeling
- Synthetic UK Biobank-style dataset
- Disease prediction using age-conditioned sequences
- Age-stratified AUC evaluation
- Generative patient trajectory simulation
- SHAP-style disease influence analysis
- Population-level epidemiological validation

---


## Data Format

Each medical event is stored as:

```
patient_id | age_in_days | disease_token
```

Example trajectory:

```
0y   Female
23y  Asthma
45y  Hypertension
61y  Diabetes
72y  Stroke
```

Patients are represented as **time-ordered sequences of medical events**.

---

## Model Architecture

The Delphi model is a transformer trained on disease sequences.

Configuration used in this notebook:

```
Layers: 12
Heads: 12
Embedding dimension: 120
Context length: 48
Vocabulary size: 1270
Parameters: ~2.24M
```

The model predicts:

- Disease logits
- Time-to-event hazard rates

Total training loss:

```
Loss = CrossEntropy(disease prediction)
     + WaitingTimeLoss(time prediction)
```

---

## Training

Training procedure:

1. Load patient trajectories
2. Construct input sequences
3. Predict next disease token
4. Predict time to next event
5. Optimize combined loss

Training statistics example:

```
Best validation loss: ~12.19
Train CE decreasing steadily
Time prediction loss stable
```

---

## Evaluation

Performance is evaluated using **age-stratified disease prediction AUC**.

Example results:

```
Mean AUC: 0.6558
Median AUC: 0.6672
Diseases with AUC > 0.5: 129 / 138
```

This confirms the model learns meaningful disease progression patterns.

---

## Generative Trajectory Simulation

After training, the model can simulate future patient histories.

Procedure:

1. Input patient history up to age 60
2. Predict hazard rates for all diseases
3. Sample next disease
4. Sample time to next event
5. Repeat until end-of-life

Population validation example:

```
Simulated vs Observed disease rates
Pearson correlation r ≈ 0.67
```

This shows simulated trajectories reproduce **population epidemiology**.

---

## Interpretability

A SHAP-style influence analysis measures how past diseases change predicted future risks.

Example findings:

- Hypertension increases heart disease risk
- Diabetes increases kidney disease risk
- Respiratory disorders increase lung disease probability

---



## Outputs

The notebook generates:

- Training loss curves
- Disease prediction AUC tables
- Simulated patient trajectories
- Population incidence comparisons
- Disease influence analysis

---

## Applications

- Disease risk forecasting
- Healthcare simulation
- Synthetic medical data generation
- Epidemiological research
- Clinical decision support research

---

## Reference

Gerstung et al.  
**Learning the Natural History of Human Disease with Generative Transformers**  
Nature

---
