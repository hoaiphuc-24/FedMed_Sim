# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 22:38:26  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_scaffold_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **SCAFFOLD** = **92.55%** (R44 / R44) | **Server Global:** **SCAFFOLD** = **92.55%** (R44 / R44)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **SCAFFOLD** | `dirichlet_0.1` | **92.55%** | R44 / R44 | 0.9257 / 0.9188 / 0.9190 | **92.45%** | R44 / R44 | 0.2486 | **92.55%** | R44 / R44 | 0.9257 / 0.9188 / 0.9190 | 0.2486 | 976.9s |