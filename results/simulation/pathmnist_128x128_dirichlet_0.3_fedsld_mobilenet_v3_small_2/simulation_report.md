# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 01:12:21  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_fedsld_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSLD** = **90.07%** (R39 / R42) | **Server Global:** **FEDSLD** = **90.08%** (R39 / R42)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSLD** | `dirichlet_0.3` | **90.07%** | R39 / R42 | 0.8744 / 0.8670 / 0.8668 | **89.91%** | R34 / R39 | 0.3697 | **90.08%** | R39 / R42 | 0.8745 / 0.8672 / 0.8669 | 0.3695 | 3613.8s |