# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 23:28:39  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedsld_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSLD** = **88.13%** (R50 / R57) | **Server Global:** **FEDSLD** = **88.10%** (R50 / R57)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSLD** | `dirichlet_0.1` | **88.13%** | R50 / R57 | 0.9113 / 0.8527 / 0.8484 | **86.81%** | R39 / R39 | 0.3415 | **88.10%** | R50 / R57 | 0.9112 / 0.8522 / 0.8476 | 0.3416 | 910.0s |