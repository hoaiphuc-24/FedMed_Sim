# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 22:04:39  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedbn_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBN** = **98.04%** (R58 / R64) | **Server Global:** **FEDBN** = **85.85%** (R72 / R74)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.1` | **98.04%** | R58 / R64 | 0.9791 / 0.9791 / 0.9790 | **89.05%** | R59 / R74 | 0.0810 | **85.85%** | R72 / R74 | 0.8779 / 0.8477 / 0.8441 | 1.5932 | 1078.2s |