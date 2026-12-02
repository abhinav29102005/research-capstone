# Autonomous Mobility, Intelligent Transportation & Digital Twins — Top 5 Research Projects

**Goal:** Publication-grade (`Q1` / `A*` IEEE/CVPR/RSE/Applied Energy), patentable AI software + optional **<= ₹20,000 INR** hardware-in-the-loop (HIL) research projects grounded in verified 2021–2026 literature, **complete 1-Year (`Q1–Q4`) execution roadmaps**, and **Year-1 Frontier Second-Horizon Novelty Expansions** ("what's genuinely new beyond a 90-day capstone").

* Master 12-Month Calendar, Patent Timing Rules & Dual-Spoke Strategy: **[`ROADMAP_1YR.md`](./ROADMAP_1YR.md)**
* Full 8-Domain Multidisciplinary Investigation (26 scored ideas, 234 unique verified DOIs, 77 patents verified via Google Patents): conversation artifact `research_report.md`.

## Ranked Top-5 Overview (Year-1 Total Hardware <= ₹20,000 INR)

| File | Rank | Score | Codename | Domains | Core 90-Day Innovation | **Year-1 Frontier Novelty ("What's New")** | Sw Cost | 1-Yr HW BOM |
|---|---:|---:|---|---|---|---|---:|---:|
| [`ideas/01.md`](./ideas/01.md) | **#1** | **93/100** | **`THERMO-ROUTE-PINN`** | B+C+A+H+G | Arrhenius PyBaMM-PINN eco-routing + `STM32` `acados` MPC | Zero-cost **PRBS `EIS-Lite` impedance probing** via MOSFET PWM + **Sentinel-2 canopy shadow** + **climate-clustered Federated SOH** | ₹0 | **₹14,850** |
| [`ideas/02.md`](./ideas/02.md) | **#2** | **90/100** | **`SAR-FLOOD-GAUGE`** | G+H+E+A+F | Geometric SAR shadow masks + Hydro-MRF + ultrasonic `VFG` pod | **2-pod `LoRa SX1262` VDTN flood swarm** + **2D shallow-water PDE flood nowcaster** + **L-band (`NISAR`-ready) vegetation penetration** | ₹0 | **₹14,400** *(₹8.9k M1-3)* |
| [`ideas/03.md`](./ideas/03.md) | **#3** | **89/100** | **`CAN-PULSE-TWIN`** | D+B+C+H | Air-gapped $`V_t I_{\text{batt}}`$ power conservation + $`a_z`$ pothole gating | **Analog cable-ringing & inverter-harmonic PUF** via `STM32` ADC + **802.11mc Wi-Fi FTM keyless relay gate** | ₹0 | **₹12,800** *(₹9.8k M1-3)* |
| [`ideas/04.md`](./ideas/04.md) | **#4** | **88/100** | **`NAVIC-GUARD`** | D+F+G+C | NavIC `L1+L5` $`\Delta C/N_0`$ + Optical-Flow VIO vs. Wheel 3-way GLRT | **Opportunistic `ESP32-S3` 802.11mc Wi-Fi FTM tunnel anchors (`arXiv:2402.03449`)** + **ionospheric scintillation separation** | ₹0 | **₹18,700** *(₹16.4k M1-3)* |
| [`ideas/05.md`](./ideas/05.md) | **#5** | **87/100** | **`UNSTRUCT-SHIELD`** | A+C+D+H | Conformal VRU uncertainty `DTCBF-QP` in `MetaDrive` + 4WD rover | **Closed-loop `DriveStudio`/`SplatAD` 3DGS wet-puddle Indian counterfactuals** + $`\alpha,\beta`$-**CROWN formal barrier certification** | ₹0 | **₹18,650** |

## Scoring Breakdown (`100`-Point Weighted Rubric)

| ID | Novelty (/20) | Impact (/15) | Publication (/15) | Feasibility (/15) | Commercial (/10) | Patent (/10) | Cost (/5) | Demo (/5) | Scalability (/5) | **Total (/100)** |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **01 (`THERMO-ROUTE-PINN`)** | 18 | 14 | 14 | 14 | 9 | 9 | 5 | 5 | 5 | **93** |
| **02 (`SAR-FLOOD-GAUGE`)** | 18 | 14 | 14 | 13 | 8 | 9 | 5 | 4 | 5 | **90** |
| **03 (`CAN-PULSE-TWIN`)** | 17 | 13 | 13 | 14 | 9 | 9 | 5 | 4 | 5 | **89** |
| **04 (`NAVIC-GUARD`)** | 17 | 13 | 14 | 13 | 8 | 9 | 5 | 4 | 5 | **88** |
| **05 (`UNSTRUCT-SHIELD`)** | 18 | 14 | 14 | 12 | 8 | 8 | 4 | 5 | 4 | **87** |

## Quick Domain Choice Guide
- **Highest overall score + cleanest lab repeatability + 2-paper synergy (`01` + `03` on one ₹16.1k bench):** Pick [`ideas/01.md`](./ideas/01.md) (`THERMO-ROUTE-PINN`).
- **Lowest M1–3 spend (`₹8,900`) + cutting-edge NASA/ISRO SAR flood nowcasting:** Pick [`ideas/02.md`](./ideas/02.md) (`SAR-FLOOD-GAUGE`).
- **Instant desktop cyber-physical attack demo + hardware PUF novelty (`₹9.8k–₹12.8k`):** Pick [`ideas/03.md`](./ideas/03.md) (`CAN-PULSE-TWIN`).
- **Indigenous Indian satellite (`NavIC L1+L5`) + Wi-Fi FTM anti-spoof research:** Pick [`ideas/04.md`](./ideas/04.md) (`NAVIC-GUARD`).
- **Full 3DGS + formally verified (`alpha,beta-CROWN`) mobile robot safety:** Pick [`ideas/05.md`](./ideas/05.md) (`UNSTRUCT-SHIELD`).

---

## Execution Status: New vs. Already Executed
* **Are these 5 ideas already executed?** **No.** None of `01.md`–`05.md` have existing end-to-end code, trained weights, or hardware bench logs yet—they are **new, unexecuted cross-domain blueprints** ready for Month 1 implementation.
* **What IS already executed?** Individual component blocks (e.g., `PyBaMM`, `TorchGeo`, `Kuro Siwo`, `ROAD CAN`, `TIAND-SLAM`, `MetaDrive`, `DriveStudio`, `alpha,beta-CROWN`, `ROS 2`, `acados`) exist as open-source tools, datasets, or single-domain papers. Inside each file (`01.md`–`05.md`), Section 9 cleanly separates **Already Executed Prior Work** from **What Is Genuinely New**, and Section 10 provides direct clickable GitHub/dataset/DOI/patent links.
