# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 02:10:26  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_fedsld_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSLD** = **91.39%** (R59 / R77) | **Server Global:** **FEDSLD** = **91.38%** (R59 / R77)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSLD** | `dirichlet_0.3` | **91.39%** | R59 / R77 | 0.8838 / 0.8739 / 0.8756 | **91.02%** | R59 / R77 | 0.3192 | **91.38%** | R59 / R77 | 0.8836 / 0.8737 / 0.8754 | 0.3191 | 3463.4s |