# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 20:56:30  
**Run Name:** `bloodmnist_128x128_dirichlet_0.1_fedavg_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDAVG** = **91.44%** (R27 / R27) | **Server Global:** **FEDAVG** = **91.41%** (R27 / R27)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.1` | **91.44%** | R27 / R27 | 0.9203 / 0.8957 / 0.9028 | **91.28%** | R27 / R27 | 0.3538 | **91.41%** | R27 / R27 | 0.9201 / 0.8954 / 0.9025 | 0.3537 | 926.5s |