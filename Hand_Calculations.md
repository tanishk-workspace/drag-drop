# Phase 1: Problem Understanding & Hand Estimate
**Case:** 1U Compute Node CPU Heatsink Thermal Simulation  
**Author:** [Your Name]  
**Date:** December 1, 2026  

---

## 1. Problem Summary (In My Own Words)
We are evaluating the steady-state thermal performance of a single-socket 1U rack server ($430 \times 420 \times 43\text{ mm}$) at worst-case ambient conditions ($35\text{ }^\circ\text{C}$ inlet air, $100\text{ kPa}$, full fan speed). The system dissipates $460\text{ W}$ total, with the CPU die dissipating $250\text{ W}$ through a copper lid, TIM layer, and shrouded 28-fin aluminum heatsink. Six $40\text{ mm}$ bulkhead fans push air from the front bezel ($z = 0$) to the rear panel ($z = 420\text{ mm}$).

Using `chtMultiRegionSimpleFoam`, we must verify whether the CPU die stays at or below $100.0\text{ }^\circ\text{C}$ (`PR-01`) and check all component thermal, airflow, and mass constraints (`PR-02` through `PR-10`).

---

## 2. CAD Geometry & Layout Verification (from `1U-Compute-Node.stp`)
* **CPU Die (`CPU_Die`):** $26.0\text{ mm} \times 30.0\text{ mm} \times 1.0\text{ mm}$ ($A_{\text{die}} = 7.80 \times 10^{-4}\text{ m}^2$)
* **Copper Lid (`CPU_Lid`):** $54.0\text{ mm} \times 72.0\text{ mm} \times 2.4\text{ mm}$ ($A_{\text{lid}} = 3.888 \times 10^{-3}\text{ m}^2$)
* **TIM (`TIM_CPU`):** $54.0\text{ mm} \times 72.0\text{ mm} \times 0.10\text{ mm}$
* **CPU Heatsink:** Base $96.0\text{ mm} \times 100.0\text{ mm} \times 4.0\text{ mm}$; 28 fins ($0.5\text{ mm}$ thick $\times 23.0\text{ mm}$ high $\times 100.0\text{ mm}$ long)
* **Upstream Flow Path:** The 16 DIMMs are split into left ($x = 97.5\text{–}153.5\text{ mm}$) and right ($x = 269\text{–}325\text{ mm}$) banks. The CPU heatsink occupies the clear central lane ($x = 166\text{–}262\text{ mm}$, $z = 250\text{–}350\text{ mm}$) directly downstream of the central bulkhead fans ($x = 176\text{ mm}$ and $228\text{ mm}$), so incoming heatsink air sees negligible preheating ($T_{\text{air, hs-in}} \approx 35.0\text{ }^\circ\text{C}$).

---

## 3. Material & Fluid Properties
* **Air (at $35\text{ }^\circ\text{C}$, $100\text{ kPa}$):**
  * $\rho = \frac{100,000}{287.058 \times 308.15} = 1.1305\text{ kg/m}^3$
  * $c_p = 1007\text{ J/(kg}\cdot\text{K)}$ *(given)*
  * $\mu = 1.91 \times 10^{-5}\text{ Pa}\cdot\text{s}$, $k_{\text{air}} = 0.0271\text{ W/(m}\cdot\text{K)}$, $\text{Pr} = 0.71$
* **Solids (given):**
  * Silicon Die: $k = 130\text{ W/(m}\cdot\text{K)}$
  * Copper C1100 Lid: $k = 391\text{ W/(m}\cdot\text{K)}$
  * Thermal Grease (TIM): $k = 4.0\text{ W/(m}\cdot\text{K)}$
  * Al 6063-T5 Heatsink: $k = 201\text{ W/(m}\cdot\text{K)}$, $\rho = 2700\text{ kg/m}^3$
  * SAC305 Solder: $t = 0.10\text{ mm}$, $k = 58\text{ W/(m}\cdot\text{K)}$

---

## 4. Heatsink Mass Check (`PR-10`)
* **Base Volume:** $0.096 \times 0.100 \times 0.004 = 3.84 \times 10^{-5}\text{ m}^3$
* **28 Fins Volume:** $28 \times (0.0005 \times 0.023 \times 0.100) = 3.22 \times 10^{-5}\text{ m}^3$
* **Total Mass:** $(3.84 + 3.22) \times 10^{-5}\text{ m}^3 \times 2700\text{ kg/m}^3 = \mathbf{190.6\text{ g}}$ *(Passes `PR-10` limit of $\le 700\text{ g}$)*

---

## 5. Airflow, Convection & Fin Efficiency
* **System & Heatsink Flow Estimate:**
  * Six $40\text{ mm}$ fans ($\Delta p_{\max} = 640\text{ Pa}$, $Q_{\max} = 0.01133\text{ m}^3\text{/s}$ each) operating at $\sim 40\%$ free delivery yield $Q_{\text{total}} \approx 6 \times 0.0045 = \mathbf{0.0270\text{ m}^3\text{/s}}$ ($\Delta p \approx 386\text{ Pa}$, exceeding `PR-08` minimum of $0.0217\text{ m}^3\text{/s}$).
  * Because the shroud seals the fin tips at $y = 41\text{ mm}$ (zero tip bypass) and the CPU sits in an unobstructed central lane, we estimate **$\sim 57\%$ of total airflow** enters the CPU heatsink channels:
    $$Q_{\text{hs}} \approx 0.0155\text{ m}^3\text{/s} \implies \dot{m}_{\text{hs}} = \rho Q_{\text{hs}} = 0.01752\text{ kg/s}$$
* **Channel Geometry & Velocity:**
  * Average channel gap (28 effective channels across $96\text{ mm}$ base): $s = \frac{96 - 28(0.5)}{28} = 2.929\text{ mm}$
  * Flow area: $A_{\text{flow}} = 28 \times 0.002929 \times 0.023 = 0.001886\text{ m}^2$
  * Channel velocity: $V_{\text{gap}} = \frac{0.0155}{0.001886} = \mathbf{8.22\text{ m/s}}$
  * Hydraulic diameter: $D_h = \frac{2 \cdot s \cdot H}{s + H} = \frac{2(0.002929)(0.023)}{0.002929 + 0.023} = \mathbf{5.20\text{ mm}}$
* **Convection Coefficient ($h$) & Fin Efficiency ($\eta_{\text{fin}}$):**
  * Reynolds number: $\text{Re}_{D_h} = \frac{1.1305 \times 8.22 \times 0.00520}{1.91 \times 10^{-5}} = \mathbf{2527}$ *(Transitional / Developing Duct Flow)*
  * Developing flow Nusselt number (Muzychka / Shah-London, $L = 0.100\text{ m}$): $\text{Nu} \approx 10.03$
  * Heat transfer coefficient: $h = \frac{10.03 \times 0.0271}{0.00520} = \mathbf{52.3\text{ W/(m}^2\cdot\text{K)}}$
  * Fin efficiency:
    $$m = \sqrt{\frac{2(52.34)}{201 \times 0.0005}} = 32.26\text{ m}^{-1} \implies \eta_{\text{fin}} = \frac{\tanh(32.26 \times 0.023)}{32.26 \times 0.023} = \mathbf{0.849}\quad (84.9\%)$$
  * Effective surface area:
    $$A_{\text{eff}} = \left[(0.096 \times 0.100) - 28(0.0005 \times 0.100)\right] + 0.849 \left[28 \times 2 \times 0.023 \times 0.100\right] = 0.0082 + 0.1094 = \mathbf{0.1176\text{ m}^2}$$

---

## 6. Thermal Resistance Network (Die to Inlet Air)

| Thermal Path Component | Formula | Exact CAD Inputs | Resistance ($\text{K/W}$) |
| :--- | :--- | :--- | :---: |
| **1. Silicon Die (1D)** | $\frac{t_{\text{die}}}{k_{\text{Si}} A_{\text{die}}}$ | $t = 1.0\text{ mm}$, $A = 26 \times 30\text{ mm}$ | $0.0099$ |
| **2. Copper Lid (1D)** | $\frac{t_{\text{lid}}}{k_{\text{Cu}} A_{\text{lid}}}$ | $t = 2.4\text{ mm}$, $A = 54 \times 72\text{ mm}$ | $0.0016$ |
| **3. Thermal Grease (TIM)** | $\frac{t_{\text{tim}}}{k_{\text{tim}} A_{\text{lid}}}$ | $t = 0.10\text{ mm}$, $A = 54 \times 72\text{ mm}$ | $0.0064$ |
| **4. Base Conduction (1D)** | $\frac{t_{\text{base}}}{k_{\text{Al}} A_{\text{base}}}$ | $t = 4.0\text{ mm}$, $A = 96 \times 100\text{ mm}$ | $0.0021$ |
| **5. Base Spreading** | Song-Lee-Yovanovich | Lid ($54 \times 72\text{ mm}$) $\to$ Base ($96 \times 100\text{ mm}$) | $0.0541$ |
| **6. Solder Joint** | $\frac{t_{\text{solder}}}{k_{\text{solder}} A_{\text{contact}}}$ | $t = 0.10\text{ mm}$, $k = 58\text{ W/mK}$ ($0.0012\text{ K/W}$) | *(Negligible)* |
| **7. Fin Convection** | $\frac{1}{h \cdot A_{\text{eff}}}$ | $h = 52.34\text{ W/m}^2\text{K}$, $A_{\text{eff}} = 0.1176\text{ m}^2$ | $0.1625$ |
| **8. Caloric (Air Rise)** | $\frac{1}{2 \dot{m}_{\text{hs}} c_p}$ | $\dot{m}_{\text{hs}} = 0.01752\text{ kg/s}$ | $0.0283$ |
| **Total Resistance ($R_{\text{total}}$)** | $\sum R_i$ | — | **$0.2649\text{ K/W}$** |

---

## 7. Expected CPU Die Temperature (`PR-01`)
$$T_{\text{die}} = T_{\text{air, hs-in}} + Q_{\text{CPU}} \cdot R_{\text{total}}$$
$$T_{\text{die}} = 35.0 + (250 \times 0.2649) = 35.0 + 66.2 = \mathbf{101.2\text{ }^\circ\text{C}}$$

### Initial Engineering Assessment
* **Borderline Result:** With the larger $54 \times 72\text{ mm}$ copper lid and unobstructed central airflow path confirmed from the STEP model, the hand estimate drops to **$101.2\text{ }^\circ\text{C}$**—sitting right on the **`PR-01` threshold ($\le 100.0\text{ }^\circ\text{C}$)**.
* **Primary Sensitivities:** Fin convection ($61\%$ of total resistance) and base spreading ($20\%$ of total resistance) dominate the thermal budget. A full 3D CHT simulation is essential because entrance-region turbulence from the upstream fan hubs (`Fan_Hub`) and exact flow partitioning between the CPU lane and DIMM banks will determine whether the actual die temperature lands just below or just above $100.0\text{ }^\circ\text{C}$.
