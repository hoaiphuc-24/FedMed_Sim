# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 18:47:22  
**Run Name:** `organamnist_128x128_practical_fedbns_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = practical:** **Client BTA:** **FEDBNS** = **96.36%** (R52 / R77) | **Server Global:** **FEDBNS** = **92.45%** (R26 / R63)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDBNS** | `practical` | **96.36%** | R52 / R77 | 0.9652 / 0.9550 / 0.9595 | **94.00%** | R58 / R77 | 0.1616 | **92.45%** | R26 / R63 | 0.9303 / 0.9176 / 0.9232 | 0.6690 | 3271.2s |