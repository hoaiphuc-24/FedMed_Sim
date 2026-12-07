# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 00:11:46  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_fedsld_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSLD** = **88.61%** (R63 / R63) | **Server Global:** **FEDSLD** = **88.61%** (R63 / R63)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSLD** | `dirichlet_0.3` | **88.61%** | R63 / R63 | 0.8474 / 0.8410 / 0.8337 | **87.37%** | R63 / R63 | 0.3802 | **88.61%** | R63 / R63 | 0.8471 / 0.8410 / 0.8336 | 0.3804 | 3318.2s |