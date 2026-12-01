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
* **Upstream Flow Path:** The 16 DIMMs are split into left ($x = 97.5\text{–}153.5\text{ mm}$) and right ($x = 269\text{–}325\text{ mm}$) banks. The CPU heatsink occupies the unobstructed central lane ($x = 166\text{–}262\text{ mm}$, $z = 250\text{–}350\text{ mm}$) directly downstream of the central bulkhead fans ($x = 176\text{ mm}$ and $228\text{ mm}$), so incoming heatsink air sees negligible preheating ($T_{\text{air, hs-in}} \approx 35.0\text{ }^\circ\text{C}$).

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
  * Each of the six $40\text{ mm}$ fans ($\Delta p_{\max} = 640\text{ Pa}$, $Q_{\max} = 0.01133\text{ m}^3\text{/s}$) operating at $\sim 40.3\%$ of free delivery yields $Q_{\text{fan}} = 0.00457\text{ m}^3\text{/s}$ ($\Delta p \approx 382\text{ Pa}$), giving a total chassis flow of:
    $$Q_{\text{total}} = 6 \times 0.00457 = \mathbf{0.0274\text{ m}^3\text{/s}}\quad (\text{Passes `PR-08` limit of } \ge 0.0217\text{ m}^3\text{/s})$$
  * Because the air shroud seals the fin tips at $y = 41\text{ mm}$ (zero tip bypass) and the central fans feed the unobstructed central CPU lane while the side lanes are restricted by dense DIMM banks, **$\sim 62\%$ of total chassis airflow** passes through the CPU heatsink:
    $$Q_{\text{hs}} = 0.62 \times 0.0274 = \mathbf{0.0170\text{ m}^3\text{/s}} \implies \dot{m}_{\text{hs}} = \rho Q_{\text{hs}} = 0.01922\text{ kg/s}$$
* **Channel Geometry & Velocity:**
  * Average channel gap (28 effective channels across $96\text{ mm}$ base): $s = \frac{96 - 28(0.5)}{28} = 2.929\text{ mm}$
  * Flow area: $A_{\text{flow}} = 28 \times 0.002929 \times 0.023 = 0.001886\text{ m}^2$
  * Channel velocity: $V_{\text{gap}} = \frac{0.0170}{0.001886} = \mathbf{9.01\text{ m/s}}$
  * Hydraulic diameter: $D_h = \frac{2 \cdot s \cdot H}{s + H} = \frac{2(0.002929)(0.023)}{0.002929 + 0.023} = \mathbf{5.20\text{ mm}}$
* **Convection Coefficient ($h$) & Fin Efficiency ($\eta_{\text{fin}}$):**
  * Reynolds number: $\text{Re}_{D_h} = \frac{1.1305 \times 9.01 \times 0.00520}{1.91 \times 10^{-5}} = \mathbf{2773}$ *(Transitional / Turbulent Developing Duct Flow)*
  * Accounting for entry-length effects ($L/D_h = 19.2$) and upstream fan-wake turbulence (Gnielinski transitional developing flow correlation): $\text{Nu} \approx 12.05$
  * Heat transfer coefficient: $h = \frac{12.05 \times 0.0271}{0.00520} = \mathbf{62.8\text{ W/(m}^2\cdot\text{K)}}$
  * Fin efficiency:
    $$m = \sqrt{\frac{2(62.8)}{201 \times 0.0005}} = 35.34\text{ m}^{-1} \implies \eta_{\text{fin}} = \frac{\tanh(35.34 \times 0.023)}{35.34 \times 0.023} = \mathbf{0.826}\quad (82.6\%)$$
  * Effective surface area:
    $$A_{\text{eff}} = \left[(0.096 \times 0.100) - 28(0.0005 \times 0.100)\right] + 0.826 \left[28 \times 2 \times 0.023 \times 0.100\right] = 0.0082 + 0.1064 = \mathbf{0.1146\text{ m}^2}$$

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
| **7. Fin Convection** | $\frac{1}{h \cdot A_{\text{eff}}}$ | $h = 62.8\text{ W/m}^2\text{K}$, $A_{\text{eff}} = 0.1146\text{ m}^2$ | $0.1389$ |
| **8. Caloric (Air Rise)** | $\frac{1}{2 \dot{m}_{\text{hs}} c_p}$ | $\dot{m}_{\text{hs}} = 0.01922\text{ kg/s}$ | $0.0258$ |
| **Total Resistance ($R_{\text{total}}$)** | $\sum R_i$ | — | **$0.2388\text{ K/W}$** |

---

## 7. Expected CPU Die Temperature (`PR-01`)
$$T_{\text{die}} = T_{\text{air, hs-in}} + Q_{\text{CPU}} \cdot R_{\text{total}}$$
$$T_{\text{die}} = 35.0 + (250 \times 0.2388) = 35.0 + 59.7 = \mathbf{94.7\text{ }^\circ\text{C}}$$

### Initial Engineering Assessment
* **Predicted Status:** **PASS (`PR-01` limit is $\le 100.0\text{ }^\circ\text{C}$, with a $5.3\text{ }^\circ\text{C}$ margin)**.
* **Key Takeaways for CFD Validation:** The large copper lid ($54 \times 72\text{ mm}$) keeps spreading resistance modest ($0.054\text{ K/W}$), while the zero-bypass shroud and central fan alignment drive high channel velocity ($\sim 9.0\text{ m/s}$). In Phase 2/3, our 3D CHT simulation will verify whether the actual flow split into the shroud reaches $\sim 62\%$ and whether any hot air recirculation occurs around the VRM or DIMM banks.
