# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 07:14:51  
**Run Name:** `organamnist_128x128_dirichlet_0.1_scaffold_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **SCAFFOLD** = **89.23%** (R75 / R65) | **Server Global:** **SCAFFOLD** = **89.23%** (R75 / R65)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **SCAFFOLD** | `dirichlet_0.1` | **89.23%** | R75 / R65 | 0.8984 / 0.8834 / 0.8869 | **88.73%** | R80 / R65 | 0.3353 | **89.23%** | R75 / R65 | 0.8984 / 0.8834 / 0.8868 | 0.3353 | 2741.1s |