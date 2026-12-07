# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 09:28:34  
**Run Name:** `organamnist_128x128_dirichlet_0.1_fedsld_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSLD** = **85.12%** (R79 / R79) | **Server Global:** **FEDSLD** = **85.12%** (R79 / R79)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDSLD** | `dirichlet_0.1` | **85.12%** | R79 / R79 | 0.8743 / 0.8399 / 0.8485 | **84.61%** | R79 / R79 | 0.4419 | **85.12%** | R79 / R79 | 0.8744 / 0.8399 / 0.8485 | 0.4421 | 2599.9s |