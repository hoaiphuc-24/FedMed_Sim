# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 05:41:44  
**Run Name:** `organamnist_128x128_dirichlet_0.1_scaffold_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **SCAFFOLD** = **89.58%** (R79 / R80) | **Server Global:** **SCAFFOLD** = **89.58%** (R79 / R80)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **SCAFFOLD** | `dirichlet_0.1` | **89.58%** | R79 / R80 | 0.9001 / 0.8725 / 0.8789 | **87.16%** | R79 / R73 | 0.3711 | **89.58%** | R79 / R80 | 0.9001 / 0.8724 / 0.8788 | 0.3713 | 2792.9s |