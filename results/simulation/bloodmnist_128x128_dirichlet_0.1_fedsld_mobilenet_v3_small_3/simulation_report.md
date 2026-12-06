# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 00:01:17  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedsld_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSLD** = **67.00%** (R33 / R33) | **Server Global:** **FEDSLD** = **66.97%** (R33 / R33)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSLD** | `dirichlet_0.1` | **67.00%** | R33 / R33 | 0.6821 / 0.6811 / 0.6229 | **68.66%** | R31 / R31 | 0.8926 | **66.97%** | R33 / R33 | 0.6820 / 0.6806 / 0.6227 | 0.8929 | 925.9s |