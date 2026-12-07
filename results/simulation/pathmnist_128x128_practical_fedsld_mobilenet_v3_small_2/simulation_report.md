# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 18:55:13  
**Run Name:** `pathmnist_128x128_practical_fedsld_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **FEDSLD** = **80.77%** (R77 / R77) | **Server Global:** **FEDSLD** = **80.78%** (R77 / R77)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSLD** | `practical` | **80.77%** | R77 / R77 | 0.7853 / 0.7797 / 0.7576 | **79.76%** | R77 / R77 | 0.6206 | **80.78%** | R77 / R77 | 0.7854 / 0.7798 / 0.7577 | 0.6205 | 3552.2s |