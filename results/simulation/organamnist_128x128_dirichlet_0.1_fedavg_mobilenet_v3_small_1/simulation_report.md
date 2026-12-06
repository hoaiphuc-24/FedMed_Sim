# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 00:51:05  
**Run Name:** `organamnist_128x128_dirichlet_0.1_fedavg_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDAVG** = **88.57%** (R66 / R80) | **Server Global:** **FEDAVG** = **88.58%** (R66 / R80)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.1` | **88.57%** | R66 / R80 | 0.8905 / 0.8630 / 0.8695 | **85.76%** | R66 / R71 | 0.3668 | **88.58%** | R66 / R80 | 0.8905 / 0.8631 / 0.8696 | 0.3669 | 2683.5s |