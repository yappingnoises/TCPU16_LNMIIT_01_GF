> **Latest Commit:** `ea68db5`
> **Date:** 30-11-2026
> **Author**: Toshi
> **Repository**: [TGTTOS](https://github.com/yappingnoises/TCPU16_LNMIIT_01_GF) , [GDSII](https://yappingnoises.github.io/TCPU16_LNMIIT_01_GF/), [Tiny-Tapeout Tile](https://app.tinytapeout.com/projects/6336)

---

| Parameter             | Value                                                                                                 |
| --------------------- | ----------------------------------------------------------------------------------------------------- |
| **Project Title**     | Tiny General-Purpose Tapeout Targeting Open Silicon (TGTTOS)                                          |
| **Top Module**        | `tt_um_yappingnoises_TCPU16`                                                                          |
| **RTL Sources**       | `tt_um_yappingnoises_TCPU16.v`, `toy_cpu16.v`, `ALU.v`, `IR.v`, `PC.v`, `prog_loader.v`, `prog_mem.v` |
| **PDK**               | gf180mcuD                                                                                             |
| **Target Clock Freq** | 25 MHz                                                                                                |
| **Tile Area**         | `1x1` (`0 0 346.64 160.72` µm, `55,712` µm²)                                                          |
| **Core Area**         | `3.36 3.92 343.28 156.8` µm (`51,967` µm²)                                                            |
| **Utilisation**       | 32.798 %                                                                                              |
| **Wire length**       | 22961 µm                                                                                              |

---

###### Linting was done using Verilator. The RTL design passes all lint tests without any warnings or errors.

# Verification

- All verification was done using testbenches written in cocotb. 
- The verification plan can be read [here](https://docs.google.com/spreadsheets/d/18EyMZNb_ug7T2pfOvC9n4Tc17bt9nMU72qg12lERHq4/edit?usp=sharing). 
- A total of 44 testcases were written to test different features and sub-features and edge-cases. 
- Each independently diagnosable case has its own Cocotb test. An earlier iteration of testbenches grouped F09–F23 in one coroutine, so a failure prevented later checks in that group from reporting. Case-level tests make failure isolation and waveform capture more useful.
- All 44/44 testcases passed. 
- The log for the RTL simulation is presented below: 
```  
	****************************************************************************************
	** TESTS=44 PASS=44 FAIL=0 SKIP=0           14621887.04          10.06    1453310.02  **
	****************************************************************************************
```

### Gate Level Simulation

- When synthesis is run, yosys tends to flatten the design by default in the librelane/tiny tapeout flow. This, as a result, does not preserve the hierarchy of the inner registers of the design, and one cannot reference them in cocotb testbenches. 
- As a result, Gate-level tests use top-level pins because internal hierarchy may not be available after synthesis. RTL additionally checks internal architectural state when it is present.
- The GLS tests were run after the hardening, and all 44/44 of them pass as well. 


# Static Timing Analysis

- Initially the clock frequency was chosen as 50 MHz, but encountered several setup violations. 
- According to calculations, a minimum of ~36 ns of clock period was needed to achieve timing closure. 
- Here, we chose 40ns or 25 MHz as the chosen clock for convenience's sakes. 
- At 25 MHz, all the setup violation warnings were removed completely. Timing reports follow: 
![[Pasted image 20261130120022.png]]

- There were still a lot of max slew and max cap violations. They usually can be waived off, but I chose to fix the slew violations atleast. 
- Slew violations happen when signals take a longer time than usual to do the switching. To fix this, one can add more buffers during placement and routing by changing librelane parameters on how placement and routing works. 
- These arguments when added to `config.json` force a higher number of buffers during PnR, therefore removing slew violations from the slower corners. 
- Increasing `GRT_DESIGN_REPAIR_MAX_SLEW_PCT` and `DESIGN_REPAIR_MAX_SLEW_PCT` to a suitable enough value from their [default 10 and 20 respectively](https://librelane.readthedocs.io/en/stable/reference/step_config_vars.html#repair-design-post-global-placement) forces more buffers. Along with these, including `RUN_POST_GRT_DESIGN_REPAIR` forces the EDA to run post routing repair more aggressively in order to avoid slew violations. 

###### Here the arguments are set the following values: 
  
| Parameter                        | Value |
| -------------------------------- | ----- |
| `GRT_DESIGN_REPAIR_MAX_SLEW_PCT` | 25    |
| `DESIGN_REPAIR_MAX_SLEW_PCT`     | 25    |
| `RUN_POST_GRT_DESIGN_REPAIR`     | 1     |

- The subsequent timing reports come out to be: 
  ![[Pasted image 20261130121230.png]]


---
# Cell Usage

| Category    | Count |
| ----------- | ----- |
| Combo logic | 111   |
| Multiplexer | 106   |
| Flip Flops  | 97    |
| Buffer      | 97    |
| NAND        | 60    |
| NOR         | 60    |
| OR          | 32    |
| Clock       | 18    |
| AND         | 12    |
| Inverter    | 3     |
| **Total**   | **596**   |

---
# Flow Overview

| Flow Stage                            | Key Observations                                                                                                                                                                                                                                                                   | Learnings                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| :------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Linting**                           | Checked RTL sources with Verilator with zero warnings or errors.                                                                                                                                                                                                                   | Following good RTL design habits from the very beginning proved to be beneficial in the longer run with no subtle RTL coding issues arising at the last minute and along with that, you do not encounter unexpected bugs in synthesis or simulation after substantial work and time has been put in alread                                                                                                                                            |
| **Verification & GLS**                | Ran 44/44 cocotb testcases across reset/loading, ALU, control flow, execution, interface, synchronizer, and reference model checks on both RTL and the synthesized netlist.                                                                                                        | Verifiying different testcases and scenarios, along with the edgecases builds confidence in the design, and bugs can be caught very early in the process. This did prove to be very beneficial in catching some substantial bugs with the reset logic quite early on during the verification stage. <br><br>Matching GLS with RTL simulation results builds confidence in the design that synthesis preserves the functional behaviour of the design. |
| **Synthesis & PnR**                   | Built for `gf180mcuD` in a `1x1` tile (`51,967` µm² core area, `32.798%` utilization, `22961` µm wire length, `596` total cells).                                                                                                                                                  | Moderate utilization (~33% in our case) leaves a lot of routing headroom, to try different combinations for the best performance. The cell counts, and the interconnect wire lengths directly impact the timing and the slew behaviour.                                                                                                                                                                                                               |
| **Static Timing Analysis & Slew Fix** | Moved from 50 MHz (setup violations, ~36 ns minimum period needed) to 25 MHz (40 ns) to clear setup violations, then tuned `GRT_DESIGN_REPAIR_MAX_SLEW_PCT=25`, `DESIGN_REPAIR_MAX_SLEW_PCT=25`, and `RUN_POST_GRT_DESIGN_REPAIR=1` in `config.json` to clear max slew violations. | Choosing a realistic clock frequency and adjusting PnR slew-repair adds buffer/repair effort where needed to eliminate slow-corner slew violat                                                                                                                                                                                                                                                                                                        |

--- 
# Warnings and Waivers

- The remaining Max Cap violation count is waived off as it does not timing closure at the 25 MHz target clock, and will be removed by the foundry. 