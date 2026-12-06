# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 17:52:17  
**Run Name:** `bloodmnist_128x128_practical_fedbns_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = practical:** **Client BTA:** **FEDBNS** = **97.11%** (R65 / R80) | **Server Global:** **FEDBNS** = **93.42%** (R79 / R77)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDBNS** | `practical` | **97.11%** | R65 / R80 | 0.9664 / 0.9703 / 0.9677 | **93.74%** | R79 / R79 | 0.1261 | **93.42%** | R79 / R77 | 0.9360 / 0.9245 / 0.9297 | 0.7050 | 1145.2s |