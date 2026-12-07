# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 06:28:44  
**Run Name:** `organamnist_128x128_dirichlet_0.1_scaffold_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **SCAFFOLD** = **88.67%** (R61 / R67) | **Server Global:** **SCAFFOLD** = **88.67%** (R61 / R67)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **SCAFFOLD** | `dirichlet_0.1` | **88.67%** | R61 / R67 | 0.8886 / 0.8759 / 0.8789 | **89.32%** | R63 / R67 | 0.3557 | **88.67%** | R61 / R67 | 0.8886 / 0.8761 / 0.8790 | 0.3556 | 2794.2s |