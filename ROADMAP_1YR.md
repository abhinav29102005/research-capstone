# 1-Year Master R&D, Publication, Patent & ₹20,000 INR Build Roadmap

> **Mission:** Take ONE chosen Top-5 mobility domain from **Month 1 Day 1 (`₹0` Simulation)** to a **peer-reviewed Q1 journal submission, filed provisional patent, open-source Indian benchmark release, and TRL-4/5 validated hardware prototype under ₹20,000 INR** within 12 months.

---

## 1. Strategic Architecture of the Year-1 Journey

Most student and early-career projects stop at a 60-day fragile demo—great for a hackathon slide deck, too thin for a Q1 IEEE/Elsevier journal or defensible patent. A true **1-Year (`Q1`–`Q4`) Trajectory** splits cleanly into **two compounding scientific waves**:

* **Wave 1 (Months 1–4): Foundation + Verified Core Novelty + Baseline Hardware HIL (`<= ₹16.5k–₹18.7k`)**
  * Reproduce 3–4 published 2021–2026 baselines cleanly in isolated `uv` Python environments.
  * Prove your primary cross-domain innovation in simulation first (`₹0`), then wire and calibrate your physical `<= ₹20,000 INR` bench/pod (`Gate 2` hardware check).
  * Submit an initial workshop/conference prototype paper or benchmark short paper in late `Q2` (*after* internal IP triage).
* **Wave 2 (Months 5–9): "Something New" — Frontier Second-Horizon Breakthrough (Zero or Low-Cost Upgrade Within ₹20k Cap)**
  * Inject a **genuinely new 2nd-order scientific mechanism** (detailed in Section 3 below and inside each `ideas/01.md`–`05.md`)—for example: active PRBS impedance spectroscopy via MCU PWM (`01`), shallow-water physics-PINN flood nowcasting over LoRa (`02`), cable-ringing + inverter-harmonic physical CAN PUF authentication (`03`), ESP32-S3 802.11mc Wi-Fi FTM opportunistic RAIM fusion (`04`), or 3DGS Indian wet-puddle counterfactuals + $`\alpha,\beta`$-CROWN formal verification (`05`).
  * **Patent Gate (Month 6–7 — Mandatory Ordering!):** File an **Indian Provisional Patent Application** via your university IP cell / TISC *prior* to pushing full code publicly or submitting non-embargoed camera-ready proceedings.
* **Wave 3 (Months 10–12): Real-World Field Shadowing, Q1 Journal Revision, Open Dataset & Spinout Transition**
  * Collect multi-week field shadow traces (passive non-invasive rides/campus loops or historical flood/monsoon event expansion).
  * Release an open reproducible benchmark dataset + cleanly licensed code (`MIT`/`BSD`/`Apache-2.0`—free of `AGPL`/`GPL` static links).
  * Complete Q1 journal review responses (`IEEE T-ITS`, `TTE`, `T-IFS`, `T-IV`, `RSE`, `Applied Energy`) and evaluate PCT filing (12-month priority deadline from provisional) or TRL-5 startup/industry licensing.

---

## 2. Month-by-Month Master Execution Calendar (All 4 Quarters)

| Quarter | Months | Software & AI Milestones (`₹0`) | Hardware & Bench Milestones (`<= ₹20k`) | Publication, Benchmark & IP Milestones |
|---|---|---|---|---|
| **Q1: Core Engine & Lab Setup** | **M1–M3** | Dual `uv` envs (`Python 3.11` & `3.12+`); reproduce 3 baselines; implement core cross-domain math formulation; pass synthetic Gate 1 (`>15%` gain) | Procure Core BOM (`₹8,900`–`₹18,650` from Robu/Evelta); verify sensors (`INA226`, `DS18B20`, `NavIC`, `MCP2515`, `JSN-SR04T`, `ToF`); wire safe enclosures (`KSD9700` fuse / UBEC rails) | Complete thorough prior-art diff chart against cited `US`/`WO`/`EP`/`CN` patents; draft core experiment tables & 30-day demo video |
| **Q2: Closed-Loop HIL & Wave-2 Novelty** | **M4–M6** | Implement **Year-1 Frontier Upgrade ("Something New")**; expand to multi-city/multi-climate datasets; run 5-seed statistical ablations (`6` ablation experiments total) | Closed-loop hardware-in-the-loop (HIL) validation under physical stress (45°C thermal chamber, water basins, `2–6 g` bump shakes, multipath canyons, moving RC blockers); spend optional `<= ₹3.5k` Wave-2 add-on keeping **cumulative 1-yr total <= ₹20k** | **Milestone:** Draft Invention Disclosure; **File Provisional Patent (M6)**; submit first Workshop / Conference Paper (*ICRA* / *CVPRW* / *AutoSec* / *ION ITM* / *VPPC*) |
| **Q3: Field Shadowing & Q1 Submission** | **M7–M9** | Run out-of-distribution generalization & adversarial stress suites; clean commercial licensing (`YOLOX`/`OSQP`/`OSMnx` Apache/MIT audit); freeze benchmark artifacts | Passive road/field shadow campaigns (mount pod non-invasively on e-scooter/car/campus rover over real Indian summer/monsoon stretches); verify drift/thermal/FPR margins in the wild | **Submit flagship Q1 Journal Manuscript** (*IEEE TTE* / *RSE* / *T-IFS* / *T-ITS* / *T-IV*); open-source modular SDK + public anonymized **Indian Mobility Benchmark Dataset** |
| **Q4: Peer Review & TRL-5 Scale-Up** | **M10–M12** | Execute reviewer-requested baselines/ablations; package Docker/One-Click `uv` reproducibility repo + pretrained weights | Package hardened PCB/enclosure revision using leftover BOM buffer; live industry/academic jury showcase or fleet shadow pilot (2–5 partner vehicles) | Address Q1 Major/Minor Revisions; decide **PCT International / Full Complete Specification** prior to 12-month provisional clock; pitch NITI/DST/incubators (`NIDHI-PRAYAS` / `iDEX` / OEMs) |

---

## 3. What's Truly New in Year-1? (Beyond the 90-Day Scope)

| Idea File | Baseline 90-Day Innovation | **Year-1 Frontier "Something New" Addition** | Extra HW Cost | Total 1-Yr HW Cost |
|---|---|---|---:|---:|
| **[`01.md`](./ideas/01.md) (`THERMO-ROUTE-PINN`)** | Arrhenius-PINN eco-routing + `STM32` `acados` MPC on 4S LFP chamber (`₹14,850`) | **Zero-Cost PRBS Active Impedance (`EIS-Lite`)** via MOSFET/PWM pulse interrogation + **Federated Climate-Clustered SOH (`P22`)** + **Sentinel-2 Canopy/Solar Shadow Ray-Cast (`P19`)** | **₹0** *(firmware/software!)* | **₹14,850** |
| **[`02.md`](./ideas/02.md) (`SAR-FLOOD-GAUGE`)** | Ray-traced SAR shadow mask $`M_{\text{vis}}`$ + `VFG` Hydro-MRF (`₹8,900`) | **Multi-Pod `LoRa SX1262` Off-Grid VDTN Swarm** + **Physics-Constrained 2D Shallow-Water PDE Flood Nowcaster** ($`\partial h/\partial t + \nabla\cdot(h\mathbf{v}) = R`$) + **L-Band (`NISAR`-ready) Canopy Penetration Transfer** | **₹5,500** *(`2× SX1262` + backup ESP32 node)* | **₹14,400** |
| **[`03.md`](./ideas/03.md) (`CAN-PULSE-TWIN`)** | $`V_t I_{\text{batt}}`$ power conservation + pothole-gated $`a_z`$ CAN IDS (`₹9,800`) | **Analog Cable-Ringing & Inverter-Harmonic PUF Fingerprinting** via `STM32` ADC oversampling + **802.11mc Wi-Fi FTM Keyless Proximity Check** blocking pre-unlock relay theft (`P20`-class) | **₹3,000** *(high-speed op-amp tap + 2nd `ESP32-S3` key fob)* | **₹12,800** |
| **[`04.md`](./ideas/04.md) (`NAVIC-GUARD`)** | NavIC `L1+L5` $`\Delta C/N_0`$ + Optical-Flow VIO vs. Wheel 3-way GLRT (`₹16,400`) | **Opportunistic `ESP32-S3` 802.11mc Wi-Fi FTM Tunnel Ranging (`arXiv:2402.03449`)** + **Equatorial Ionospheric Scintillation vs. Cyber Spoof Separator** across multi-elevation NavIC L1/L5 SVs | **₹2,300** *(extra `ESP32-S3` AP FTM Responder)* | **₹18,700** |
| **[`05.md`](./ideas/05.md) (`UNSTRUCT-SHIELD`)** | Conformal monocular uncertainty `DTCBF-QP` in `MetaDrive` + 4WD rover (`₹18,650`) | **Closed-Loop `DriveStudio`/`SplatAD` 3DGS Wet-Puddle Counterfactual Twin (`P15`)** + **Formal $`\alpha,\beta`$-CROWN ReLU Barrier Verification (`arXiv:2605.26577`, `P10`)** before deploying weights to rover | **₹0** *(Colab T4 + software)* | **₹18,650** |

---

## 4. Power Strategy: The ₹16,100 Dual-Track "Two-Papers-One-Rig" Option
If you have a full 1-year runway, **`01.md` (`THERMO-ROUTE-PINN`)** and **`03.md` (`CAN-PULSE-TWIN`)** physically share almost the **exact same electronics core**: `STM32 Nucleo` + `ESP32-S3` + `2× MCP2515 CAN` + `INA226` + `4S LFP pack` + `motor/electronic load`.
* Adding one `MPU6050` (`₹200`) + geared encoder load motor (`₹1,050` net delta over passive MOSFET load) lets **one ₹16,100 hardware rig** validate *both* Q1 Research Stream #1 (Tropical PINN Battery Twin + Eco-MPC, *IEEE TTE*) and Q1 Research Stream #2 (Cyber-Physical CAN-Power Conservation Anti-Theft IDS, *IEEE T-IFS*) across Months 1–12!

---

## 5. Free Cloud Compute & Commercial Safety Guardrails (Months 1–12)
* **Cloud Compute (`₹0`):** Stay within free `Google Colab T4` / `Kaggle T4×2` for deep surrogate / `DriveStudio` 3DGS fitting, and free **Copernicus CDSE (12 TB/30d)** + **USGS Landsat Public Domain** for EO archives (do *not* rely on `GEE` non-commercial quotas for commercial startup pilots in Q4).
* **Open-Source Hygiene:** Use `YOLOX-Nano`/`RT-DETR` (`Apache-2.0`), `OSQP` (`Apache-2.0`), `PyBaMM` (`BSD-3`), `acados` (`BSD-2`), `OSMnx`/`Valhalla` (`MIT`), `SUMO` (`EPL-2.0`). Avoid shipping `AGPL` or `GPL` dependencies statically inside startup-commercialized firmware.
* **Indian Hardware Regulatory Compliance:** Never transmit RF signals on public GPS/NavIC (`1575.42` / `1176.45 MHz`) frequencies during `04.md` testing—all GNSS spoofing evaluation uses controlled UART software injection/playback alongside genuine outdoor multipath & wheel-slip captures. High-current battery bench work (`01.md`/`03.md`) MUST include a **hardware `60°C KSD9700` series thermal cutoff** + isolated LFP/fire-safe containment.
