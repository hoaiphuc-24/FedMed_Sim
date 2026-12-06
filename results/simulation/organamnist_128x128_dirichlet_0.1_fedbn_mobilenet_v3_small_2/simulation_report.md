# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 04:04:04  
**Run Name:** `organamnist_128x128_dirichlet_0.1_fedbn_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDBN** = **97.15%** (R57 / R75) | **Server Global:** **FEDBN** = **85.98%** (R38 / R46)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDBN** | `dirichlet_0.1` | **97.15%** | R57 / R75 | 0.9735 / 0.9582 / 0.9643 | **96.41%** | R68 / R75 | 0.1413 | **85.98%** | R38 / R46 | 0.8821 / 0.8418 / 0.8531 | 1.2952 | 3088.5s |