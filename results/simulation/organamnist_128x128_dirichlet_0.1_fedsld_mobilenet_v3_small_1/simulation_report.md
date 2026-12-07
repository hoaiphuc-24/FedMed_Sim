# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 07:59:43  
**Run Name:** `organamnist_128x128_dirichlet_0.1_fedsld_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSLD** = **85.64%** (R80 / R80) | **Server Global:** **FEDSLD** = **85.63%** (R80 / R80)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDSLD** | `dirichlet_0.1` | **85.64%** | R80 / R80 | 0.8721 / 0.8308 / 0.8359 | **81.88%** | R80 / R80 | 0.4539 | **85.63%** | R80 / R80 | 0.8718 / 0.8309 / 0.8359 | 0.4536 | 2665.6s |