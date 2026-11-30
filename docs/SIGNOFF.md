# RTL-to-GDSII Signoff Checklist — `tt_um_yappingnoises_TCPU16`

> **Run Reference:** `src/runs/RUN_2026-11-26_23-01-41`  
> **Git Commit:** `62de764`  
> **Date:** 2026-11-27  
> **Status:** ⚠️ **Draft / Pre-Signoff** (Setup & DRV violations present at `CLOCK_PERIOD = 20 ns`; see Timing & DRV sections)

---

## 1. Design & Tapeout Metadata

| Parameter | Value | Source |
| :--- | :--- | :--- |
| **Project Title** | Tiny General-Purpose Tapeout Targeting Open Silicon (TGTTOS) | `info.yaml` |
| **Top Module** | `tt_um_yappingnoises_TCPU16` | `info.yaml` |
| **RTL Sources** | `tt_um_yappingnoises_TCPU16.v`, `toy_cpu16.v`, `ALU.v`, `IR.v`, `PC.v`, `prog_loader.v`, `prog_mem.v` | `info.yaml` |
| **PDK / Tech** | `gf180mcuD` (`gf180mcu_fd_sc_mcu7t5v0`, 3.3 V nominal) | `src/config_merged.json` |
| **Tile / Die Area** | `1x1` (`0 0 346.64 160.72` µm, `55,712` µm²) | `info.yaml`, `metrics.json` |
| **Core Area** | `3.36 3.92 343.28 156.8` µm (`51,967` µm²) | `metrics.json` |
| **Max Routing Layer** | `Metal4` | `src/config_merged.json` |
| **Target Clock (`info.yaml`)** | `10,000,000 Hz` (`100 ns` in `src/config.json`) | `info.yaml`, `src/config.json` |
| **Run Clock (`config_merged.json`)** | `CLOCK_PERIOD = 20 ns` (`50 MHz`), `CLOCK_PORT = clk` | `src/config_merged.json` |
| **SDC Files** | `PNR_SDC_FILE = null`, `SIGNOFF_SDC_FILE = null` (using LibreLane `FALLBACK_SDC`) | `10-openroad-checksdcfiles` |

**Comments:**
- 

---

## 2. RTL & Functional Verification

| Check | Status | Value / Evidence | Notes / Comments |
| :--- | :---: | :--- | :--- |
| **Verilator Lint Errors** | ✅ PASS | `0` (`design__lint_error__count`) | |
| **Verilator Lint Warnings** | ✅ PASS | `0` (`design__lint_warning__count`) | |
| **Lint Timing Constructs** | ✅ PASS | `0` (`design__lint_timing_construct__count`) | |
| **RTL Simulation (cocotb)** | ⬜ VERIFY | `test/results.xml`, `test/Makefile` | Confirm latest RTL run date & test cases |
| **Pinout vs `info.yaml`** | ⬜ VERIFY | `ui[7:0]`, `uo[7:0]`, `uio[2:0]` used; `uio[7:3]` unused | Confirm unused `uio_oe` / `uio_out` tied to `0` |

---

## 3. Synthesis (`06-yosys-synthesis` – `09-checker-*`)

| Check | Status | Value / Evidence | Notes / Comments |
| :--- | :---: | :--- | :--- |
| **Unmapped Cells** | ✅ PASS | `0` (`design__instance_unmapped__count`) | |
| **Synthesis Check Errors** | ✅ PASS | `0` (`synthesis__check_error__count`) | |
| **Inferred Latches** | ✅ PASS | `0` (`design__inferred_latch__count`) | |
| **Stdcell Count / Area** | ℹ️ INFO | `1,028` stdcells / `21,502` µm² | Sequential: `97`, Multi-input comb: `381`, Inv: `21`, Tie: `16` |
| **Total Instances (incl. fill/tap)** | ℹ️ INFO | `2,272` instances | Tap: `348`, Endcap: `78`, Fill: `1,244`, Clkbuf: `32`, Repair buf: `55` |

---

## 4. Floorplan, Placement & Routing (`13` – `53`)

| Check | Status | Value / Evidence | Notes / Comments |
| :--- | :---: | :--- | :--- |
| **Stdcell Utilization** | ✅ PASS | `41.38%` (`0.413763`) | |
| **Placement Violations** | ✅ PASS | `0` (`design__violations`) | Max displacement `6.16 µm`, mean `0.039 µm` |
| **Power Grid Violations** | ✅ PASS | `0` (`VPWR`: `0`, `VGND`: `0`) | |
| **Critical Disconnected Pins** | ✅ PASS | `0` (`design__critical_disconnected_pin__count`) | `6` non-critical disconnected pins (`design__disconnected_pin__count`) |
| **Detailed Route DRC** | ✅ PASS | `0` (`route__drc_errors`) | Converged in 3 iterations (`104 → 22 → 20 → 0`) |
| **Total Wirelength / Vias** | ℹ️ INFO | `23,343` µm / `3,901` vias (max net `348.77` µm) | `606` routed nets |
| **Antenna Violations** | ✅ PASS | `0` nets, `0` pins (`antenna_diodes_count = 0`) | |

---

## 5. Signoff Static Timing Analysis (`55-openroad-rcx` & `56-openroad-stapostpnr`)

> **Summary:** Hold passes across all 9 corners (`+0.1756 ns` worst slack). Setup **fails** at `20 ns` (`50 MHz`) in all `ss_125C_3v00` corners (worst slack **`-6.6131 ns`** at `max_ss_125C_3v00`, implying a minimum period of **`26.61 ns` / `~37.6 MHz`**).

| Corner | Hold WS (ns) | Hold Vio | Setup WS (ns) | Setup TNS (ns) | Setup Vio | Max Cap Vio | Max Slew Vio | Status |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `nom_tt_025C_3v30` | `+0.5278` | `0` | `+6.8608` | `0.0000` | `0` | `1` | `0` | ⚠️ Cap |
| `nom_ss_125C_3v00` | `+1.3522` | `0` | `-6.0564` | `-63.8416` | `16` | `1` | `25` | ❌ FAIL |
| `nom_ff_n40C_3v60` | `+0.1764` | `0` | `+9.5505` | `0.0000` | `0` | `1` | `0` | ⚠️ Cap |
| `min_tt_025C_3v30` | `+0.5262` | `0` | `+7.1025` | `0.0000` | `0` | `1` | `0` | ⚠️ Cap |
| `min_ss_125C_3v00` | `+1.3486` | `0` | `-5.5993` | `-57.4746` | `16` | `1` | `9` | ❌ FAIL |
| `min_ff_n40C_3v60` | `+0.1756` | `0` | `+9.5742` | `0.0000` | `0` | `1` | `0` | ⚠️ Cap |
| `max_tt_025C_3v30` | `+0.5300` | `0` | `+6.5684` | `0.0000` | `0` | `1` | `0` | ⚠️ Cap |
| `max_ss_125C_3v00` | `+1.3569` | `0` | `-6.6131` | `-71.5692` | `16` | `1` | `45` | ❌ FAIL |
| `max_ff_n40C_3v60` | `+0.1774` | `0` | `+9.5220` | `0.0000` | `0` | `1` | `0` | ⚠️ Cap |

| Timing / DRV Check | Status | Value / Evidence | Notes / Comments |
| :--- | :---: | :--- | :--- |
| **Overall Hold Timing** | ✅ PASS | Worst slack `+0.1756 ns` (`min_ff_n40C_3v60`), `0` violations | |
| **Overall Setup Timing** | ❌ FAIL | Worst slack `-6.6131 ns` (`max_ss_125C_3v00`), `48` total corner violations | Critical path: `_864_` → `_877_` (`27.724 ns` arrival vs `21.111 ns` required) |
| **Clock Skew (Worst)** | ℹ️ INFO | Setup: `0.299 ns`–`0.425 ns`; Hold: `-0.381 ns`–`-0.684 ns` | |
| **Max Fanout Violations** | ⚠️ WARN | `1` (`design__max_fanout_violation__count`) | |
| **Max Cap Violations** | ⚠️ WARN | `1` (`design__max_cap_violation__count`) | |
| **Max Slew Violations** | ❌ FAIL | `45` worst-corner (`max_ss_125C_3v00`) | |
| **Unannotated Nets (Filtered)** | ✅ PASS | `0` (`timing__unannotated_net_filtered__count`) | `21` total unannotated (filtered to `0` non-exempt) |

---

## 6. Power & IR Drop (`57-openroad-irdropreport`)

| Check | Status | Value / Evidence | Notes / Comments |
| :--- | :---: | :--- | :--- |
| **Total Power (`nom_tt_025C_3v30`)** | ℹ️ INFO | `9.01 mW` (`0.00901 W`) | Internal: `5.19 mW`, Switching: `3.82 mW`, Leakage: `0.108 µW` |
| **Worst IR Drop (`VPWR`)** | ✅ PASS | `0.197 mV` (`0.000197 V`), min voltage `3.2998 V` | `< 0.01%` of `3.3 V` |
| **Worst IR Drop (`VGND`)** | ✅ PASS | `0.209 mV` (`0.000209 V`), max bounce `0.000209 V` | `< 0.01%` of `3.3 V` |

---

## 7. Physical Verification & Manufacturability (`58` – `73`)

| Check | Status | Value / Evidence | Notes / Comments |
| :--- | :---: | :--- | :--- |
| **Magic DRC** | ✅ PASS | `0` (`magic__drc_error__count`) | |
| **Illegal Overlaps** | ✅ PASS | `0` (`magic__illegal_overlap__count`) | |
| **Netgen LVS** | ✅ PASS | `0` errors (`design__lvs_error__count`) | `0` device, net, pin, or property mismatches |
| **KLayout DRC / XOR** | ⬜ SKIPPED | `RUN_KLAYOUT_DRC = 0`, `RUN_KLAYOUT_XOR = 0` in `src/config.json` | Verified in Tiny Tapeout CI / precheck before submission |

---

## 8. Post-PnR Gate-Level Simulation (GLS)

| Check | Status | Value / Evidence | Notes / Comments |
| :--- | :---: | :--- | :--- |
| **Gate-Level Netlist Sim** | ⬜ VERIFY | `test/gate_level_netlist.v` | Re-run `make -B GATES=yes` in `test/` against final `RUN_2026-11-26_23-01-41` netlist |

---

## 9. Warnings & Waivers

- **`PNR_SDC_FILE` / `SIGNOFF_SDC_FILE` not defined** (`10-openroad-checksdcfiles`): Using LibreLane `FALLBACK_SDC` (`base.sdc`). *Waiver / Comment:* 
- **`RSZ-0020` (`2` floating nets)** / **`design__disconnected_pin__count = 6`**: `0` critical disconnected pins (`design__critical_disconnected_pin__count = 0`). *Waiver / Comment:* 
- **Other warnings in `metrics.json`**: `ODB-0220` (`1`), `ORD-0039` (`1`), `STA-1140` (`6`), `RSZ-0062` (`1`), `RSZ-2021` (`10`), `DRT-0349` (`8`). *Waiver / Comment:* 

---

## 10. Action Items Before Final Tapeout Signoff
1. **Close Setup & DRV timing**: Increase `CLOCK_PERIOD` in `src/config.json` (e.g., to `30 ns`–`100 ns`, matching `info.yaml`'s `10 MHz` / `100 ns` target) or optimize the critical path (`_864_` → `_877_`) so `max_ss_125C_3v00` has `>= 0` setup slack and `0` slew/cap violations.
2. **Re-run Gate-Level Simulation (GLS)** against the final post-PnR netlist after closing timing.
3. **Verify Tiny Tapeout CI / KLayout Precheck** passes with 0 DRC/XOR errors.
