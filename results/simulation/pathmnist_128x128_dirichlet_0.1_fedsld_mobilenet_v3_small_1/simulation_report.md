# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 21:01:23  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_fedsld_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSLD** = **75.18%** (R39 / R72) | **Server Global:** **FEDSLD** = **75.26%** (R39 / R72)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSLD** | `dirichlet_0.1` | **75.18%** | R39 / R72 | 0.7324 / 0.7319 / 0.7103 | **75.10%** | R43 / R72 | 0.7460 | **75.26%** | R39 / R72 | 0.7329 / 0.7323 / 0.7109 | 0.7450 | 4006.4s |