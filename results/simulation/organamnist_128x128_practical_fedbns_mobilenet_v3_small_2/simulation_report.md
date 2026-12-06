# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 19:41:37  
**Run Name:** `organamnist_128x128_practical_fedbns_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = practical:** **Client BTA:** **FEDBNS** = **95.91%** (R52 / R67) | **Server Global:** **FEDBNS** = **92.63%** (R32 / R63)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDBNS** | `practical` | **95.91%** | R52 / R67 | 0.9593 / 0.9508 / 0.9544 | **94.23%** | R63 / R78 | 0.1661 | **92.63%** | R32 / R63 | 0.9306 / 0.9194 / 0.9239 | 0.6944 | 3223.9s |