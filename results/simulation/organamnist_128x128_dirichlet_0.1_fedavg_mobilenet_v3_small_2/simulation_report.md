# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 01:36:16  
**Run Name:** `organamnist_128x128_dirichlet_0.1_fedavg_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDAVG** = **87.97%** (R60 / R67) | **Server Global:** **FEDAVG** = **87.97%** (R76 / R67)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.1` | **87.97%** | R60 / R67 | 0.8900 / 0.8702 / 0.8756 | **87.41%** | R60 / R67 | 0.3699 | **87.97%** | R76 / R67 | 0.8902 / 0.8702 / 0.8756 | 0.3699 | 2689.4s |