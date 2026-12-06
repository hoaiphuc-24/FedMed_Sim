# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 22:56:21  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_scaffold_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **SCAFFOLD** = **85.68%** (R48 / R76) | **Server Global:** **SCAFFOLD** = **85.71%** (R48 / R76)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **SCAFFOLD** | `dirichlet_0.1` | **85.68%** | R48 / R76 | 0.8485 / 0.8449 / 0.8354 | **84.85%** | R37 / R51 | 0.4289 | **85.71%** | R48 / R76 | 0.8486 / 0.8451 / 0.8356 | 0.4292 | 1055.6s |