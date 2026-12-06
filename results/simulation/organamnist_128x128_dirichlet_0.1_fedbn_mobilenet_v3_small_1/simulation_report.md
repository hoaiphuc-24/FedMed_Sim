# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 03:12:08  
**Run Name:** `organamnist_128x128_dirichlet_0.1_fedbn_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBN** = **96.78%** (R65 / R69) | **Server Global:** **FEDBN** = **88.75%** (R39 / R60)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.1` | **96.78%** | R65 / R69 | 0.9696 / 0.9581 / 0.9631 | **96.00%** | R67 / R69 | 0.1360 | **88.75%** | R39 / R60 | 0.8982 / 0.8637 / 0.8740 | 1.1877 | 3079.0s |