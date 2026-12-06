# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 21:29:26  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedavg_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDAVG** = **63.90%** (R10 / R10) | **Server Global:** **FEDAVG** = **63.87%** (R10 / R10)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.1` | **63.90%** | R10 / R10 | 0.7325 / 0.6085 / 0.5676 | **60.51%** | R10 / R10 | 1.0461 | **63.87%** | R10 / R10 | 0.7304 / 0.6085 / 0.5676 | 1.0463 | 933.2s |