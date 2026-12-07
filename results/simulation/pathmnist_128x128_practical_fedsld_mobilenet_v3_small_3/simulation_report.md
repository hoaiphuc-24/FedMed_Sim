# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 19:54:06  
**Run Name:** `pathmnist_128x128_practical_fedsld_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **FEDSLD** = **78.16%** (R65 / R65) | **Server Global:** **FEDSLD** = **78.13%** (R65 / R65)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSLD** | `practical` | **78.16%** | R65 / R65 | 0.7493 / 0.7395 / 0.7167 | **73.53%** | R65 / R65 | 0.7642 | **78.13%** | R65 / R65 | 0.7488 / 0.7391 / 0.7163 | 0.7642 | 3512.2s |