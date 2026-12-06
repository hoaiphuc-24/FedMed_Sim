# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 21:13:35  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedavg_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDAVG** = **85.68%** (R60 / R75) | **Server Global:** **FEDAVG** = **85.71%** (R60 / R75)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.1` | **85.68%** | R60 / R75 | 0.8625 / 0.8674 / 0.8477 | **85.78%** | R60 / R60 | 0.4237 | **85.71%** | R60 / R75 | 0.8628 / 0.8678 / 0.8478 | 0.4236 | 1006.7s |