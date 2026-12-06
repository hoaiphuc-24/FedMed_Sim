# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 17:14:07  
**Run Name:** `bloodmnist_128x128_practical_fedbns_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = practical:** **Client BTA:** **FEDBNS** = **98.28%** (R54 / R72) | **Server Global:** **FEDBNS** = **94.24%** (R54 / R77)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDBNS** | `practical` | **98.28%** | R54 / R72 | 0.9790 / 0.9813 / 0.9801 | **96.16%** | R68 / R72 | 0.0715 | **94.24%** | R54 / R77 | 0.9395 / 0.9347 / 0.9365 | 0.5895 | 1132.2s |