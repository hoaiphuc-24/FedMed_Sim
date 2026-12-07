# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 22:08:54  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_fedsld_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSLD** = **57.10%** (R67 / R67) | **Server Global:** **FEDSLD** = **57.09%** (R67 / R67)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSLD** | `dirichlet_0.1` | **57.10%** | R67 / R67 | 0.3871 / 0.4721 / 0.4070 | **50.54%** | R43 / R59 | 1.2673 | **57.09%** | R67 / R67 | 0.3870 / 0.4720 / 0.4068 | 1.2676 | 4029.8s |