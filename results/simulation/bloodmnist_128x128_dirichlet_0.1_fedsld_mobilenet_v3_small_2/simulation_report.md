# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 23:45:33  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedsld_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSLD** = **85.15%** (R53 / R53) | **Server Global:** **FEDSLD** = **85.15%** (R53 / R53)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSLD** | `dirichlet_0.1` | **85.15%** | R53 / R53 | 0.8417 / 0.8367 / 0.8299 | **83.43%** | R53 / R62 | 0.5416 | **85.15%** | R53 / R53 | 0.8418 / 0.8365 / 0.8298 | 0.5418 | 996.8s |