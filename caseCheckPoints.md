# 1U CPU Heatsink Thermal Case — Execution Checklist

## Pre-Flight: Server & Environment Setup (`curlscape-server`)
- [ ] Follow `docs/curlscape-server-access.md` to connect via Tailscale and SSH.
- [ ] Check server load before starting any job: run `htop` and `docker ps`.
- [ ] Launch OpenFOAM v2312 container labeled with your name:
      `docker run -it --name <yourname>-of2312 -v $HOME:/work -w /work opencfd/openfoam-default:2312 bash`
- [ ] Inspect `1U-Compute-Node.stp` in FreeCAD (`conda activate freecad`) to measure exact CPU die and copper lid dimensions.
- [ ] Start your **Setup Log** (`setup_log.md`) to record every modeling choice, reason, error, and fix.

---

## Checkpoint 1: Understand the Problem & 1D Hand Estimate
- [ ] **Problem summary:** Write a short explanation of the 1U node physics, 460 W heat loads, and PR-01 to PR-10 limits in your own words.
- [ ] **Airflow estimate:** Combine the 6 parallel fan curves ($\Delta p = 640 \times [1 - Q / 0.01133]$ per fan) with estimated pressure drops to find heatsink airflow $Q_{\text{hs}}$.
- [ ] **Resistance chain ($R_{\text{total}}$):** Calculate 1D + spreading resistances for:
  - [ ] Silicon die ($k = 130\text{ W/m}\cdot\text{K}$)
  - [ ] Copper lid ($k = 391\text{ W/m}\cdot\text{K}$)
  - [ ] Thermal grease ($0.10\text{ mm}$, $k = 4.0\text{ W/m}\cdot\text{K}$)
  - [ ] Al 6063-T5 heatsink base ($4\text{ mm}$, $k = 201\text{ W/m}\cdot\text{K}$) + justify whether to include/omit the $0.10\text{ mm}$ SAC305 solder joint ($k = 58\text{ W/m}\cdot\text{K}$)
  - [ ] 28 fins ($0.5\text{ mm}$ thick, $23\text{ mm}$ tall, $3.0\text{ mm}$ gap) + air convection & caloric temperature rise
- [ ] **Expected $T_{\text{die}}$:** Compute expected CPU die maximum temperature on a clean 1-page document.
- [ ] **Mentor Review #1:** Present problem explanation and 1-page hand estimate before meshing.

---

## Checkpoint 2: Isolated Heatsink-in-Duct Test Case
- [ ] Export closed STL surfaces for CPU die, copper lid, and CPU heatsink (keep top shroud clearance = 0 mm so no air bypasses over fin tips).
- [ ] Build a straight-duct mesh (`blockMesh` + `snappyHexMesh` + `splitMeshRegions -cellZones -overwrite`) with several cells across each $3.0\text{ mm}$ fin gap.
- [ ] Manually write dictionaries (`regionProperties`, `thermophysicalProperties`, `0/<region>/T`, `fvOptions`) adapted from `multiRegionHeater`:
  - [ ] Apply $250\text{ W}$ volumetric heat load to CPU die.
  - [ ] Apply $0.10\text{ mm}$ grease resistance (`thicknessLayers`/`kappaLayers`) on **one side** of the lid-to-heatsink interface.
  - [ ] Set inlet flow to your Checkpoint 1 estimated $Q_{\text{hs}}$ at $35\text{ }^\circ\text{C}$ ($308.15\text{ K}$), $100\text{ kPa}$.
- [ ] Run `chtMultiRegionSimpleFoam` (max 8 cores) until converged.
- [ ] **Verify & Mentor Review #2:** Check fin gap mesh resolution, heat balance ($250\text{ W}$ within 2%), $y^+$ on fins, and compare $T_{\text{die}}$ with your hand estimate.

---

## Checkpoint 3: Full Node on a Coarse Mesh
- [ ] **Geometry prep:** Group/export closed surfaces for all 124 parts (45 types) from `1U-Compute-Node.stp`; document and justify every grouping or omission in your setup log.
- [ ] **Mesh full chassis:** Generate coarse multi-region mesh (including external inlet/outlet plenums) and pass `checkMesh`.
- [ ] **Assign properties & sources:**
  - [ ] Set material properties for all solid regions (Copper, Al 6063-T5, Al 6061-T6, Silicon, SGCC steel, FR-4, Gap pad, PSU, Epoxy, Plastics).
  - [ ] Add $0.10\text{ mm}$ grease resistance under CPU, PCH, and NIC heatsinks.
  - [ ] Apply all 9 heat loads totaling **460 W** (manually verify one DIMM/VRM/SSD first, then script repeats).
  - [ ] Configure all six $40 \times 40 \times 28\text{ mm}$ bulkhead fans with $\Delta p = 640 \times (1 - Q / 0.01133)$.
- [ ] Run coarse simulation (`decomposePar` with $\le 8$ cores) end-to-end.
- [ ] **Verify & Mentor Review #3:** Confirm solver finishes cleanly, total energy balance closes within 2% of 460 W, all 6 fans sit on their curve, and no major outlet backflow occurs.

---

## Checkpoint 4: Full Node Converged + Mesh Study
- [ ] Run **at least 3 mesh refinement levels** (coarse, medium, fine) and record die temperature sensitivity across levels.
- [ ] Verify strict convergence on final mesh: max $T_{\text{die}}$ changes by **$< 0.1\text{ K}$ over the last 200 iterations** and residuals flatten.
- [ ] Clean disk space immediately: run `reconstructPar`, delete `processor*` folders, and keep **only `0/` and the final time folder**.
- [ ] Post-process and fill out the **PR-01 to PR-10 Results Table**:
  - [ ] **PR-01:** CPU die max temp $\le 100.0\text{ }^\circ\text{C}$
  - [ ] **PR-02:** DRAM package max temp (each DIMM) $\le 85.0\text{ }^\circ\text{C}$
  - [ ] **PR-03:** SSD housing max temp (each drive) $\le 70.0\text{ }^\circ\text{C}$
  - [ ] **PR-04:** PCH package max temp $\le 95.0\text{ }^\circ\text{C}$
  - [ ] **PR-05:** VRM power stage max temp (each stage) $\le 110.0\text{ }^\circ\text{C}$
  - [ ] **PR-06:** NIC controller max temp $\le 105.0\text{ }^\circ\text{C}$
  - [ ] **PR-07:** Mean exhaust air temp (flow-weighted) $\le 60.0\text{ }^\circ\text{C}$
  - [ ] **PR-08:** Total node airflow $\ge 0.0217\text{ m}^3/\text{s}$
  - [ ] **PR-09:** Per-fan airflow (all 6 fans) $\ge 0.0034\text{ m}^3/\text{s}$
  - [ ] **PR-10:** CPU heatsink mass $\le 700\text{ g}$
- [ ] **Mentor Review #4:** Present PR-01–PR-10 table and 3-level mesh independence study.

---

## Checkpoint 5: Runbook Handover & Final Deliverables
- [ ] Write **Task 2 Runbook** (`runbook.md` inside case folder) covering all 9 required stages in order, with copy-pasteable commands, input/output files, and runtimes for every step.
- [ ] **Peer Reproduction Test (Mentor Review #5):** Have a teammate follow `runbook.md` on `curlscape-server` with zero help from you and reproduce your exact CPU die temperature.
- [ ] Write **Short Report** (3–5 pages): setup, mesh study, PR-01–PR-10 results, comparison vs. hand estimate, and recommended heatsink design changes.
- [ ] Final check that all **6 deliverables** are complete in your home folder on `curlscape-server`:
  1. [ ] 1-page Hand Estimate
  2. [ ] Clean Case Folder (`0/`, final time folder, solver logs)
  3. [ ] Setup Log
  4. [ ] Task 2 Markdown Runbook
  5. [ ] PR-01 to PR-10 Results Table
  6. [ ] 3–5 Page Short Report
