# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 23:13:07  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_scaffold_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **SCAFFOLD** = **64.19%** (R13 / R13) | **Server Global:** **SCAFFOLD** = **64.22%** (R13 / R13)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **SCAFFOLD** | `dirichlet_0.1` | **64.19%** | R13 / R13 | 0.7335 / 0.6438 / 0.5794 | **69.94%** | R13 / R13 | 1.0668 | **64.22%** | R13 / R13 | 0.7340 / 0.6444 / 0.5799 | 1.0668 | 986.9s |