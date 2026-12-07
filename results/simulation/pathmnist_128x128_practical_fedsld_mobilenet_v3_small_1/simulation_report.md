# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 17:55:40  
**Run Name:** `pathmnist_128x128_practical_fedsld_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **FEDSLD** = **81.45%** (R67 / R71) | **Server Global:** **FEDSLD** = **81.46%** (R67 / R71)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSLD** | `practical` | **81.45%** | R67 / R71 | 0.7829 / 0.7676 / 0.7582 | **78.62%** | R67 / R71 | 0.5744 | **81.46%** | R67 / R71 | 0.7830 / 0.7677 / 0.7582 | 0.5740 | 4232.9s |