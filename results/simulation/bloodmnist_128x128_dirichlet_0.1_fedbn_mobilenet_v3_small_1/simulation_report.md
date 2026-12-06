# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 21:46:21  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedbn_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBN** = **98.28%** (R49 / R62) | **Server Global:** **FEDBN** = **81.76%** (R61 / R61)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.1` | **98.28%** | R49 / R62 | 0.9790 / 0.9799 / 0.9794 | **97.34%** | R57 / R62 | 0.0758 | **81.76%** | R61 / R61 | 0.8447 / 0.7801 / 0.7706 | 2.1505 | 993.7s |