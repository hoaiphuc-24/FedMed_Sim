# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 04:54:44  
**Run Name:** `organamnist_128x128_dirichlet_0.1_fedbn_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBN** = **96.95%** (R59 / R79) | **Server Global:** **FEDBN** = **86.88%** (R76 / R78)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.1` | **96.95%** | R59 / R79 | 0.9712 / 0.9590 / 0.9640 | **95.87%** | R69 / R80 | 0.1581 | **86.88%** | R76 / R78 | 0.8874 / 0.8523 / 0.8652 | 1.4216 | 3013.8s |