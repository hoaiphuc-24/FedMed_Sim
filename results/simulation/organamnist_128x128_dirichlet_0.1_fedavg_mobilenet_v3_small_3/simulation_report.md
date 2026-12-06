# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 02:20:19  
**Run Name:** `organamnist_128x128_dirichlet_0.1_fedavg_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDAVG** = **86.97%** (R70 / R70) | **Server Global:** **FEDAVG** = **86.99%** (R70 / R70)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.1` | **86.97%** | R70 / R70 | 0.8927 / 0.8596 / 0.8703 | **86.40%** | R80 / R70 | 0.3973 | **86.99%** | R70 / R70 | 0.8930 / 0.8598 / 0.8705 | 0.3971 | 2621.6s |