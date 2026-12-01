# Phase 1: Problem Understanding & Hand Estimate
**Case:** 1U Compute Node CPU Heatsink Thermal Simulation  
**Author:** [Your Name]  
**Date:** December 1, 2026  

---

## 1. Problem Summary (In My Own Words)
We are evaluating the thermal performance of a single-socket 1U rack server ($430 \times 420 \times 43\text{ mm}$) operating at worst-case ambient conditions ($35\text{ }^\circ\text{C}$ inlet air at $100\text{ kPa}$, full fan speed). The system dissipates a total of $460\text{ W}$ across all components, with the CPU die contributing $250\text{ W}$ into a shrouded, 28-fin aluminum heatsink. Six $40\text{ mm}$ fans mounted in a bulkhead drive airflow from the front grille to the rear vents.

Using a steady-state Conjugate Heat Transfer (CHT) simulation (`chtMultiRegionSimpleFoam`), we must determine whether the CPU die stays at or below $100.0\text{ }^\circ\text{C}$ (`PR-01`) and verify whether all secondary components, airflow rates, and heatsink mass meet design requirements (`PR-02` through `PR-10`).

---

## 2. Boundary Conditions & Material Properties

### Air Properties (at $T_{\text{in}} = 35\text{ }^\circ\text{C}$, $P = 100\text{ kPa}$)
* **Density ($\rho$):** $\frac{P}{R \cdot T} = \frac{100,000}{287.06 \times 308.15} \approx 1.131\text{ kg/m}^3$
* **Specific Heat ($c_p$):** $1007\text{ J/(kg}\cdot\text{K)}$ *(given)*
* **Dynamic Viscosity ($\mu$):** $1.91 \times 10^{-5}\text{ Pa}\cdot\text{s}$ *(standard air at $\sim 40\text{ }^\circ\text{C}$)*
* **Thermal Conductivity ($k_{\text{air}}$):** $0.0271\text{ W/(m}\cdot\text{K)}$ *(standard air at $\sim 40\text{ }^\circ\text{C}$)*
* **Prandtl Number ($\text{Pr}$):** $\frac{\mu c_p}{k_{\text{air}}} \approx 0.71$

### Solid Material Properties (Given)
* **Silicon (CPU Die):** $k = 130\text{ W/(m}\cdot\text{K)}$
* **Copper C1100 (CPU Lid):** $k = 391\text{ W/(m}\cdot\text{K)}$
* **Thermal Grease (TIM):** $t = 0.10\text{ mm}$, $k = 4.0\text{ W/(m}\cdot\text{K)}$
* **Al 6063-T5 (Heatsink Base & Fins):** $k = 201\text{ W/(m}\cdot\text{K)}$, $\rho = 2700\text{ kg/m}^3$
* **SAC305 Solder (Fin-to-Base Joint):** $t = 0.10\text{ mm}$, $k = 58\text{ W/(m}\cdot\text{K)}$

---

## 3. Heatsink Mass Check (`PR-10`)
* **Base Volume:** $0.096\text{ m} \times 0.100\text{ m} \times 0.004\text{ m} = 3.84 \times 10^{-5}\text{ m}^3$
* **Fins Volume (28 fins):** $28 \times (0.0005\text{ m} \times 0.023\text{ m} \times 0.100\text{ m}) = 3.22 \times 10^{-5}\text{ m}^3$
* **Total Mass:** $(3.84 + 3.22) \times 10^{-5}\text{ m}^3 \times 2700\text{ kg/m}^3 = \mathbf{190.6\text{ g}}$ *(Passes `PR-10` limit of $\le 700\text{ g}$)*

---

## 4. Fan Curve & Airflow Estimate
Each of the 6 fans follows the linear curve:
$$\Delta p = 640 \left(1 - \frac{Q_{\text{fan}}}{0.01133}\right)\text{ Pa}$$

* **Minimum System Requirement (`PR-08`):** $Q_{\text{total}} \ge 0.0217\text{ m}^3\text{/s}$ ($0.00362\text{ m}^3\text{/s}$ per fan).
* **Estimated Operating Point:** A typical dense 1U server operates near $40\%$ of free-delivery flow due to chassis, DIMM, and heatsink impedance.
  * $Q_{\text{fan, est}} \approx 0.0045\text{ m}^3\text{/s}$ ($\Delta p \approx 386\text{ Pa}$)
  * $Q_{\text{total, est}} = 6 \times 0.0045 = \mathbf{0.0270\text{ m}^3\text{/s}}$
* **Heatsink Bypass & Flow Split:** Because the fin tips touch the air shroud at $y = 41\text{ mm}$, top bypass is zero. Accounting for parallel flow paths over the DIMMs, VRM, PCH, and NIC, we estimate **50% of total airflow** passes through the CPU heatsink shroud:
  * $Q_{\text{hs}} \approx 0.50 \times 0.0270 = \mathbf{0.0135\text{ m}^3\text{/s}}$ ($\dot{m}_{\text{hs}} = \rho Q_{\text{hs}} \approx 0.0153\text{ kg/s}$)

---

## 5. Convection & Fin Efficiency Calculations
* **Flow Area ($A_{\text{flow}}$):** Assuming 28 effective channels of $3.0\text{ mm} \times 23.0\text{ mm}$:
  $$A_{\text{flow}} = 28 \times 0.003 \times 0.023 = 0.001932\text{ m}^2$$
* **Channel Velocity ($V_{\text{gap}}$):**
  $$V_{\text{gap}} = \frac{0.0135}{0.001932} \approx \mathbf{6.99\text{ m/s}}$$
* **Hydraulic Diameter ($D_h$):**
  $$D_h = \frac{2 \cdot s \cdot H}{s + H} = \frac{2 (0.003)(0.023)}{0.003 + 0.023} = \mathbf{5.31\text{ mm}}$$
* **Reynolds Number ($\text{Re}_{D_h}$):**
  $$\text{Re}_{D_h} = \frac{1.131 \times 6.99 \times 0.00531}{1.91 \times 10^{-5}} \approx \mathbf{2195}\quad (\text{Developing Laminar / Transitional})$$
* **Nusselt Number ($\text{Nu}$) & Heat Transfer Coefficient ($h$):** Using the Muzychka / Shah-London correlation for developing laminar flow between parallel plates ($L = 0.100\text{ m}$):
  $$\text{Nu} \approx 9.44 \implies h = \frac{\text{Nu} \cdot k_{\text{air}}}{D_h} = \frac{9.44 \times 0.0271}{0.00531} \approx \mathbf{48.2\text{ W/(m}^2\cdot\text{K)}}$$
* **Fin Efficiency ($\eta_{\text{fin}}$):**
  $$m = \sqrt{\frac{2h}{k_{\text{Al}} t_{\text{fin}}}} = \sqrt{\frac{2 \times 48.2}{201 \times 0.0005}} \approx 30.97\text{ m}^{-1}$$
  $$\eta_{\text{fin}} = \frac{\tanh(m H)}{m H} = \frac{\tanh(30.97 \times 0.023)}{30.97 \times 0.023} \approx \mathbf{0.859}\quad (85.9\%)$$
* **Effective Heat Transfer Area ($A_{\text{eff}}$):**
  * Fin surface area: $A_{\text{fins}} = 28 \times 2 \times 0.023 \times 0.100 = 0.1288\text{ m}^2$
  * Unfinned base area: $A_{\text{base, unfin}} = (0.096 \times 0.100) - (28 \times 0.0005 \times 0.100) = 0.0082\text{ m}^2$
  * $A_{\text{eff}} = 0.0082 + 0.859(0.1288) = \mathbf{0.1189\text{ m}^2}$

---

## 6. Thermal Resistance Chain (Die to Air)

| Layer / Mechanism | Formula | Est. Parameters | Resistance ($\text{K/W}$) |
| :--- | :--- | :--- | :---: |
| **1. Silicon Die** | $\frac{t_{\text{die}}}{k_{\text{Si}} A_{\text{die}}}$ | $t = 0.75\text{ mm}$, $A = 500\text{ mm}^2$ `[VERIFY FROM STEP]` | $0.0115$ |
| **2. Copper Lid** | $\frac{t_{\text{lid}}}{k_{\text{Cu}} A_{\text{lid}}}$ | $t = 3.0\text{ mm}$, $A = 2500\text{ mm}^2$ `[VERIFY FROM STEP]` | $0.0031$ |
| **3. Thermal Grease (TIM)** | $\frac{t_{\text{tim}}}{k_{\text{tim}} A_{\text{lid}}}$ | $t = 0.10\text{ mm}$, $k = 4.0\text{ W/mK}$ | $0.0100$ |
| **4. Base 1D Conduction** | $\frac{t_{\text{base}}}{k_{\text{Al}} A_{\text{base}}}$ | $t = 4.0\text{ mm}$, $A = 9600\text{ mm}^2$ | $0.0021$ |
| **5. Base Spreading** | Song-Lee-Yovanovich | Lid ($50\times 50\text{ mm}$) $\to$ Base ($96\times 100\text{ mm}$) | $0.0914$ |
| **6. Solder Joint (Optional)** | $\frac{t_{\text{solder}}}{k_{\text{solder}} A_{\text{contact}}}$ | $t = 0.10\text{ mm}$, $k = 58\text{ W/mK}$ *(negligible: $0.0012\text{ K/W}$)* | *(Excluded)* |
| **7. Fin Convection** | $\frac{1}{h \cdot A_{\text{eff}}}$ | $h = 48.2\text{ W/m}^2\text{K}$, $A_{\text{eff}} = 0.1189\text{ m}^2$ | $0.1745$ |
| **8. Caloric (Air Temp Rise)** | $\frac{1}{2 \dot{m}_{\text{hs}} c_p}$ | $\dot{m}_{\text{hs}} = 0.0153\text{ kg/s}$ *(mean air rise across sink)* | $0.0325$ |
| **Total Resistance ($R_{\text{total}}$)** | $\sum R_i$ | — | **$0.325\text{ K/W}$** |

---

## 7. Expected CPU Die Temperature (`PR-01`)
1. **Upstream Preheating:** Assuming upstream components (such as DDR5 DIMMs dissipating up to $112\text{ W}$) preheat the incoming $35\text{ }^\circ\text{C}$ air by $\Delta T_{\text{pre}} \approx 4.0\text{ }^\circ\text{C}$ before reaching the CPU shroud:
   $$T_{\text{air, hs-in}} = 35.0 + 4.0 = 39.0\text{ }^\circ\text{C}$$
2. **Die Temperature Calculation ($Q_{\text{CPU}} = 250\text{ W}$):**
   $$T_{\text{die}} = T_{\text{air, hs-in}} + Q_{\text{CPU}} \cdot R_{\text{total}}$$
   $$T_{\text{die}} = 39.0 + (250 \times 0.325) = 39.0 + 81.3 = \mathbf{120.3\text{ }^\circ\text{C}}$$

### Initial Engineering Assessment
* **Predicted Status:** **FAIL (`PR-01` limit is $\le 100.0\text{ }^\circ\text{C}$)**.
* **Key Drivers:** Convection resistance ($0.175\text{ K/W}$) and base spreading resistance ($0.091\text{ K/W}$) dominate the thermal budget. Unless the CFD simulation reveals higher airflow through the heatsink shroud ($Q_{\text{hs}} > 0.018\text{ m}^3\text{/s}$), less upstream air preheating, or a larger CPU lid footprint in the STEP assembly, the current aluminum heatsink design will exceed the $100\text{ }^\circ\text{C}$ threshold.
