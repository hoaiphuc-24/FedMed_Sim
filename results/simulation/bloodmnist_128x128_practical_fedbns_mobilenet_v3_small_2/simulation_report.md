# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 17:32:49  
**Run Name:** `bloodmnist_128x128_practical_fedbns_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = practical:** **Client BTA:** **FEDBNS** = **97.57%** (R58 / R79) | **Server Global:** **FEDBNS** = **92.28%** (R66 / R79)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDBNS** | `practical` | **97.57%** | R58 / R79 | 0.9736 / 0.9713 / 0.9724 | **93.66%** | R71 / R74 | 0.1010 | **92.28%** | R66 / R79 | 0.9258 / 0.9044 / 0.9140 | 0.6974 | 1099.9s |