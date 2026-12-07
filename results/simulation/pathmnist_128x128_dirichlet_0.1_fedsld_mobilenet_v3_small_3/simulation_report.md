# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 23:16:04  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_fedsld_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSLD** = **76.34%** (R49 / R49) | **Server Global:** **FEDSLD** = **76.38%** (R49 / R49)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSLD** | `dirichlet_0.1` | **76.34%** | R49 / R49 | 0.7246 / 0.7024 / 0.6871 | **76.42%** | R49 / R49 | 0.7544 | **76.38%** | R49 / R49 | 0.7258 / 0.7030 / 0.6876 | 0.7542 | 4008.8s |