# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 22:21:48  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedbn_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBN** = **98.16%** (R51 / R56) | **Server Global:** **FEDBN** = **79.39%** (R20 / R24)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.1` | **98.16%** | R51 / R56 | 0.9790 / 0.9771 / 0.9779 | **97.88%** | R53 / R56 | 0.0687 | **79.39%** | R20 / R24 | 0.8874 / 0.7545 / 0.7792 | 1.5887 | 1010.1s |