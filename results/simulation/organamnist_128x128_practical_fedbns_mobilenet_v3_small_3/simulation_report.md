# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 20:33:55  
**Run Name:** `organamnist_128x128_practical_fedbns_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = practical:** **Client BTA:** **FEDBNS** = **96.02%** (R60 / R76) | **Server Global:** **FEDBNS** = **93.64%** (R31 / R76)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDBNS** | `practical` | **96.02%** | R60 / R76 | 0.9623 / 0.9520 / 0.9561 | **94.47%** | R66 / R76 | 0.1954 | **93.64%** | R31 / R76 | 0.9393 / 0.9284 / 0.9330 | 0.6245 | 3108.4s |