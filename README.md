# Mini-Stereo-Digital-Audio-Processor (MSDAP)

# Introduction

This repository implements the **Mini-Stereo Digital Audio Processor (MSDAP)**, a custom dual-channel ASIC designed to perform real-time FIR filtering on stereo audio input samples. The design was taken from RTL through synthesis, place and route, and physical verification on the ASAP7 7nm predictive PDK. The design accepts serial input data through a **Serial-to-Parallel (S2P)** converter, processes each sample using an **ALU-based FIR filter** built only from add, subtract, and shift operations (no multipliers), and serializes the output through a **Parallel-to-Serial (P2S)** converter.

The operation of the entire chip is orchestrated by a **Data Controller** finite state machine (FSM), which coordinates data flow between all subsystems: memory initialization, coefficient and parameter loading, input sample processing, output serialization, sleep mode, and reset handling.

The MSDAP architecture supports an efficient sleep mode that automatically suspends processing when a sustained sequence of zero-valued input samples is detected, and resumes upon detection of a non-zero input.

## Project Status

| Stage | Tool | Status |
|---|---|---|
| RTL simulation | DSim | Pass, bit-exact against the Python golden reference |
| Linting | SpyGlass | Two passes done, warnings still open in `dataController.v` and the ALU reset |
| Synthesis | Cadence Genus | Done, timing met |
| Logic equivalence | Conformal LEC | Pass, 0 non-equivalent points |
| Clock domain crossing | SpyGlass CDC | **Open:** 37 unsynchronized crossings and 1 reset without a synchronizer |
| Place and route | Cadence Innovus 21.16 | Done, setup and hold met |
| Post-PAR gate-level simulation | ModelSim | Pass, output matches RTL simulation |
| DRC | Innovus `check_drc` | Clean, 0 violations |
| LVS | Calibre | **Open:** layout and source do not match |

See [Known Limitations](#known-limitations) for the open items.

# Block Name: MSDAP

# Revisions

| Date (YYYY-MM-DD) | Version | Description of Changes | Author | Reviewer |
|-------------------|---------|------------------------|--------|----------|
| 2026-04-01 | `0.2.0` | Initial full-design documentation. | Areeb Iqbal, Arham Virendra Dodal | Dr. Alice Wang |
| 2026-12-25 | `0.3.0` | Updated to match the final RTL and project reports: algorithm, port tables, FSM, clocking, resets, memory macros, linting, synthesis, CDC, LEC, place and route, DRC, LVS, and known limitations. | Areeb Iqbal, Arham Virendra Dodal | Pending |

---

## Features

### Integration

- Integrates the **Data Controller FSM**, **S2P**, **P2S**, **ALU**, **coefficient memory**, **Rj memory**, and **x(n) circular buffer** into a single top-level module.
- Fully dual-channel: the left and right channels each have their own ALU path and data memories, and share control and memory enables.
- Interfaces with an external serial data source via `InputL`, `InputR`, `Frame`, and `InReady`.
- Produces serial output via `OutputL` and `OutputR`.
- Supports external reset via the active-low `Reset_n` signal.

### Performance

- FIR filter computation runs **in parallel with input serialization**, reducing idle cycles.
- **Sleep mode** automatically gates the clock to the ALU, P2S, Rj memory, and coefficient memory after 800 consecutive zero-valued input samples on both channels, reducing power consumption.
- Processing resumes automatically upon detection of a non-zero input sample.

### Design

- Datapath on `Sclk` with a separate `Dclk` for serial data input.
- Multiplier-free FIR computation using 40-bit add, subtract, and arithmetic right shift.
- Modular RTL structure with dedicated submodules for control, arithmetic, serialization, and memory.
- FSM-based control ensures deterministic sequencing of all operations.
- Circular buffer architecture for efficient x(n) sample management.

### Debugging

- `$display` statements in the Data Controller and P2S trace FSM state transitions and output words.
- Internal counters and control signals allow step-by-step verification of datapath operations.
- Modular structure facilitates unit-level testing and waveform analysis.

---

# Algorithm

The MSDAP computes FIR convolution using only addition, subtraction, and right shifts. Each output sample is built from 16 partial sums, `u1` to `u16`:

```text
y(n) = 2^-1 ( u16 + 2^-1 ( u15 + ... + 2^-1 ( u2 + 2^-1 u1 ) ) )

uj = sum of ± x(n - addr) over the coefficients in group j
```

- Each of the 512 coefficient entries is 9 bits: 1 sign bit (MSB) and 8 address bits. The sign selects add or subtract, and the address selects which past sample `x(n - addr)` to use.
- Each `Rj` value gives the number of coefficient entries in group `j`. The 16 values add up to 512.
- Samples are sign-extended and placed 16 bits up in the 40-bit accumulator (`{sign, x, 16'h0000}`), so no fraction bits are lost before the shifts.
- The accumulator is shifted right by one bit after each group, so the result is in its final fixed-point position after 16 shifts.

---

# Top-Level Block Diagram

The top-level MSDAP module integrates the following major functional blocks:

The **Data Controller** implements the top-level FSM that manages system initialization, data loading, sample processing, sleep mode, and reset. It generates all control signals for the subsystems and coordinates data flow across clock domains.

The **S2P (Serial-to-Parallel)** block receives serial input bits from `InputL` and `InputR` on the falling edge of `Dclk` and assembles them into 16-bit parallel words, which are presented to the Data Controller and memories on `InputReady`.

The **Rj Memory** stores 16 Rj parameters per channel, 8 bits each, used by the ALU to control the number of accumulation iterations per output sample.

The **Coefficient Memory** stores up to 512 coefficient entries per channel, 9 bits each (sign and sample address), used by the ALU during FIR computation.

The **x(n) Circular Buffer** stores up to 256 input samples per channel in a circular addressing scheme, allowing the ALU to access previous samples required for the FIR filter computation. It also counts consecutive zero-valued writes to detect silence.

The **ALU** performs sign extension, addition/subtraction, and shifted accumulation to compute each output sample. There is one instance per channel (`alu_pathL` and `alu_pathR`). It is documented separately in the ALU subdirectory.

The **P2S (Parallel-to-Serial)** block latches the 40-bit left and right ALU outputs and serializes them MSB first for transmission via `OutputL` and `OutputR`.

## Module Instances

The top level contains 11 module instances.

| Instance | Module | Clock |
|---|---|---|
| `ctrl` | `dataController` | `Sclk` |
| `s2p_in` | `S2P` | `Dclk` (falling edge) |
| `rj_mem_l`, `rj_mem_r` | `R_MEM` | `Sclk_out` (gated) |
| `coeff_mem_l`, `coeff_mem_r` | `CO_MEM` | `Sclk_out` (gated) |
| `x_mem_l`, `x_mem_r` | `X_MEM` | `Sclk` |
| `alu_pathL`, `alu_pathR` | `MSDAP_ALU` | `Sclk_out` (gated) |
| `p2s_out` | `P2S` | `Sclk_out` (gated) |

## Top-Level Glue Logic

| Expression | Purpose |
|---|---|
| `Sclk_out = Sclk & ClockGateEnable` | Gates the clock to the ALU, P2S, Rj memory, and coefficient memory during sleep. The controller and x(n) buffer stay on `Sclk` so they can detect a non-zero sample. |
| `Reset_inALU = Reset_in & Reset_ALU` | Lets the ALU be reset on its own when entering sleep (all signals active low). |
| `done = doneL & doneR` | Waits for both channels to finish before P2S starts. |
| `all_zeros = all_zeros_l & all_zeros_r` | Enters sleep only when both channels are silent. |

## Diagram

![Schematic Diagram](image/msdap_top_schematic.png)

## Source Files

The `include` paths in the RTL expect these files in a `behavioral_sv/` folder, so compile from its parent folder.

| File | Contents |
|---|---|
| `MSDAP.v` | Top level and glue logic |
| `dataController.v` | Main FSM |
| `S2P.v`, `P2S.v` | Serial input and serial output |
| `MSDAP_ALU.v` | ALU datapath, one instance per channel |
| `ALU_Controller.v`, `signExt.v`, `addSub.v`, `oneBitShift.v` | ALU submodules |
| `memory_macros.v` | `R_MEM`, `CO_MEM`, and `X_MEM` wrappers |
| `SRAM2RW16x8.v`, `SRAM1RW128x12.v`, `SRAM1RW256x8.v` | SRAM macro models |
| `RjMem.v`, `CoeffMem.v`, `xMem.v` | Earlier behavioral memories, no longer instantiated |

---

# Configuration

The `MSDAP` top-level module does not expose user-configurable parameters. Behavior is determined by the RTL implementation and the input data stream. Internal parameters such as memory depths and address widths are fixed by the implementation.

## Parameters

This module does not expose configurable top-level parameters. State encodings, memory depths, and counter widths are defined internally in the RTL.

## Typedefs

This design does not declare any typedefs, enumerations, structures, or unions.

## Interfaces

The top-level ports of the `MSDAP` module are grouped into **control**, **serial input**, and **serial output** interfaces.

### Control Interface

| Port Name | Direction | Type | Description |
|-----------|-----------|------|-------------|
| `Sclk` | Input | `wire` | System clock used for all sequential logic in the datapath and FSM. |
| `Dclk` | Input | `wire` | Data clock used for serial input sampling in the S2P block. |
| `Start` | Input | `wire` | Initializes all internal registers and resets the FSM to the `INIT_S` state. |
| `Reset_n` | Input | `wire` | Active-low reset, sampled on `Sclk`. Clears the x(n) buffer and sends the FSM to the `CLEARING_S` state. |

### Serial Input Interface

| Port Name | Direction | Type | Description |
|-----------|-----------|------|-------------|
| `Frame` | Input | `wire` | Indicates the start of a new 16-bit serial word. High during the first bit (MSB). |
| `InputL` | Input | `wire` | Serial data input for the left channel. |
| `InputR` | Input | `wire` | Serial data input for the right channel. |
| `InReady` | Output | `wire` | Indicates that the chip is ready to accept input data. |

### Serial Output Interface

| Port Name | Direction | Type | Description |
|-----------|-----------|------|-------------|
| `OutputL` | Output | `wire` | Serial data output for the left channel. |
| `OutputR` | Output | `wire` | Serial data output for the right channel. |
| `OutReady` | Output | `wire` | Indicates that the chip is producing valid serial output data. |

## Design Assumptions

- Input values are **16-bit signed** serial words, transmitted MSB first.
- The ALU datapath operates on **40-bit internal precision**, producing a **40-bit output**.
- Memory depths are fixed:
  - Rj memory: 16 x 8 bits per channel (4-bit address)
  - Coefficient memory: 512 x 9 bits per channel (9-bit address)
  - x(n) circular buffer: 256 x 16 bits per channel (8-bit address)
- All datapath operations are synchronous with `Sclk`.
- Serial input sampling is synchronous with `Dclk`.
- The 16 Rj values must each be at least 1 and must add up to 512. An Rj of 0 is not supported and gives wrong results.
- `Reset_n` is assumed to be asserted in the **first half of a data frame** to allow clean frame discarding. The buffer sweep takes about 7.3 `Dclk` cycles after `Reset_n` is released, so a late release can cause the next frame to be missed as well.

---

# Clock Domains

The MSDAP design operates across **two clock domains**.

## Clock Domain Table

| Clock Domain | Nominal Frequency | Description |
|---|---|---|
| `Sclk` | 26.88 MHz (37.2 ns period) | Drives all sequential logic in the Data Controller, ALU, memories, and P2S. The ALU, P2S, Rj memory, and coefficient memory use the gated copy, `Sclk_out`. |
| `Dclk` | 768 kHz (1302.08 ns period) | Drives the S2P block for input data sampling. |

**Notes**

- All sequential elements in the Data Controller, ALU, and P2S are triggered on the **rising edge of `Sclk`**.
- The S2P block samples on the **falling edge of `Dclk`**.
- The S2P outputs (`DataInL`, `DataInR`, `InputReady`) and the external `Frame` signal cross from the `Dclk` domain into the `Sclk` domain. See [CDC Analysis](#cdc-analysis) for the results on these paths.
- During sleep, `Sclk_out` is stopped through `ClockGateEnable`. The Data Controller and x(n) buffer keep running on `Sclk`.
- One `Dclk` cycle is 35 `Sclk` cycles, so a new 16-bit sample arrives every 560 `Sclk` cycles (48 kHz).

## Annotated Block Diagram

- `Data Controller`: `Sclk` domain
- `ALU`: `Sclk` domain (gated `Sclk_out`)
- `Coefficient Memory`: `Sclk` domain (gated `Sclk_out`)
- `Rj Memory`: `Sclk` domain (gated `Sclk_out`)
- `x(n) Circular Buffer`: `Sclk` domain
- `P2S`: `Sclk` domain (gated `Sclk_out`)
- `S2P`: `Dclk` domain (falling edge)

## CDC Analysis

SpyGlass CDC (V-2023.12-SP2-8) was run across setup, structural, functional, reset, and hierarchical checks.

| Check | Result | Details |
|---|---|---|
| Setup | Pass | Every register in the 30,657-instance flat design has a clock definition. No multi-driven or muxed clocks. Five registers flagged `Reset_info09a` (no asynchronous reset defined). |
| Structural | **37 violations** | 37 unsynchronized crossings (9 scalar, 28 vector), most likely at the S2P interface where `DataInL`, `DataInR`, and `InputReady` feed the Data Controller and memories. No `cdc_false_path` constraints are declared. |
| Functional | Pass | No glitch or convergence issues. |
| Reset | **1 violation** | `Reset_sync02`: the active-low reset into S2P comes from the `Sclk` domain and is applied asynchronously in the `Dclk` domain without a synchronizer. A 2-FF reset synchronizer on the deassertion path would fix it. |
| Hierarchical | Pass | No mismatches between block-level and top-level CDC constraints. |

---

# Reset Domains

The MSDAP design has two external resets, `Start` and `Reset_n`. The Data Controller uses them to generate the internal resets.

## Reset Domains Table

| Reset Name | Synchronous/Asynchronous | Active High/Low | Associated Clock | Description |
|---|---|---|---|---|
| `Start` | Synchronous | Active High | `Sclk` | Initializes all controller registers, counters, and FSM state to known values at power-on or system start. |
| `Reset_n` | Synchronous (sampled by the FSM) | Active Low | `Sclk` | Clears the x(n) sample buffer and sends the FSM to `CLEARING_S`. Does not reinitialize coefficients or Rj parameters. |
| `Reset_in` | Asynchronous | Active Low | Generated on `Sclk` | Internal. Resets S2P and P2S, and the ALU through `Reset_inALU`. |
| `Reset_ALU` | Asynchronous | Active Low | Generated on `Sclk` | Internal. Resets only the ALU, at startup and when the chip enters sleep. |
| `xStart` | Asynchronous | Active High | Generated on `Sclk` | Internal. Resets the zero-detect logic in `X_MEM` at startup. |
| `xClear` | Synchronous | Active High | `Sclk` | Internal. Clears the zero count in `X_MEM` after `Reset_n`. |

## Reset Behavior

### Start Reset

When `Start` is asserted, the following happen on the next rising edge of `Sclk`:

- All counters (`initCounter`, `rjCounter`, `coeffCounter`, `xCounter`) reset to zero.
- All enables and write modes (`en_S2P`, `en_P2S`, `en_ALU`, `EnRj`, `EnCoeff`, `EnX`, `WMode`, `xWMode`) are deasserted.
- `Reset_in` and `Reset_ALU` go low and `xStart` goes high, which resets S2P, P2S, the ALUs, and the zero-detect logic.
- FSM transitions to `INIT_S`, which then writes zero to all memories over 512 cycles.

### Reset_n Reset

`Reset_n` is accepted in `WAIT_INPUT_S`, `WORKING_S`, `SLEEPING_S`, and `CLEARING_S`. It is ignored during initialization and while Rj values and coefficients are loading. When `Reset_n` is asserted (low), the following occur:

- FSM transitions to `CLEARING_S` on the next rising edge of `Sclk`.
- S2P, P2S, and the ALUs are reset. The input word being received and any output being computed are discarded.
- `xCounter` is reset to zero. Once `Reset_n` is released, the x(n) buffer is swept and zeroed.
- After the buffer sweep completes (`xCounter == 0xFF`), the FSM returns to `WAIT_INPUT_S`.
- Coefficient memory and Rj memory are **not** affected.

## Custom Reset Procedures

1. Assert `Reset_n = 0` at the start of a data frame (first half of frame per specification).
2. The current frame is discarded and `xCounter` is cleared.
3. Release `Reset_n`. The FSM sweeps the x(n) buffer to zero over 256 `Sclk` cycles.
4. On completion, the FSM returns to `WAIT_INPUT_S` and normal processing resumes at the next `Frame` pulse.

---

# Arbitration, Fairness, QoS, and Forward Progress Guarantees

The MSDAP block does not implement arbitration between multiple traffic classes or concurrent transactions. All data processing follows a single sequential flow controlled by the Data Controller FSM.

## Arbitration and Fairness

- **Arbitration Policy:** None. A single computation flow is active at all times.
- **Fairness:** Not applicable. No competing requesters exist.
- **Configurability:** No arbitration or QoS configuration parameters are exposed.

## Quality-of-Service (QoS)

- **QoS Features:** None.
- **Performance:** Determined by the FSM sequencing, memory access latency, and ALU computation time.

## Forward Progress Guarantees

Forward progress is guaranteed by the deterministic state transitions of the Data Controller FSM.

- **Deadlock and Livelock Prevention:** The FSM contains a finite number of states with deterministic transitions. Each state either advances a counter toward a fixed bound or waits on an externally driven signal (`Frame`, `InputReady`, `done`, `DataDone`).
- **Sleep Mode:** The FSM enters `SLEEPING_S` after 800 consecutive zero-valued samples on both channels, once the current output word has finished. No output is produced while asleep. It exits automatically when a non-zero sample is received, ensuring forward progress resumes without external intervention.
- **Assumptions:** External logic correctly drives `Frame`, `InputReady`, `done`, and `DataDone` according to protocol.

---

# Debugging

## System Tasks for Simulation Debugging

The RTL includes embedded `$display` statements to trace execution:

- FSM state transitions: the Data Controller prints the current and next state on every `Sclk` cycle.
- Output words: P2S prints the left and right 40-bit values each time it loads a new word.
- Reset, counter, and ALU traces are also in the code but commented out. They can be re-enabled for debug.

Example debug output includes:

- `[time] mainSTATE=X -> NEXT=Y`
- `[time] P2S loaded: DataOutL = X DataOutR = Y`

## DPI-Based Debugging Support

The design supports integration with external debugging utilities through the **SystemVerilog Direct Programming Interface (DPI)**. The ALU submodule uses DPI-C to validate arithmetic results against a reference C model.

## Mission-Mode Behavior

All `$display` statements are **non-synthesizable** and are used solely during simulation and verification. They do not affect the functional behavior, timing, or synthesized implementation of the MSDAP.

---

# Linting

SpyGlass lint was run in two passes. All lint **errors** come from the supplied `SRAM2RW16x8` model, whose second port is tied off because it is used as a single-port memory. That model was left unchanged. The remaining warnings are listed below.

| Rule | Location | Issue | Status |
|---|---|---|---|
| `AsyncResetOtherUse` | `addSub.v`, `oneBitShift.v` | `clear` is an asynchronous reset in `addSub` but a synchronous reset in `oneBitShift`. | **Open** |
| `W415a` | `dataController.v` | `nextState` is assigned more than once in `READ_RJ_S`, `READ_COEFF_S`, and `WORKING_S`. The last assignment wins. | **Open** |
| `W415a` | `dataController.v` | `xWAddrNext` is assigned more than once in `WORKING_S`. | **Open** |
| `W240` | `memory_macros.v` | The `Start` input of `CO_MEM` is not used. | Harmless |
| `W528` | `memory_macros.v` | The second read port of `R_MEM` is not used. | Harmless |

---

# Synthesis

The design was synthesized with Cadence Genus using the ASAP7 7nm predictive PDK at 0.63 V and 100 °C, with an `Sclk` constraint of about 33.3 ns (30 MHz).

In this run the SRAM models were mapped to standard cells (each `SRAM1RW128x12` became 3,369 cells) instead of being kept as hard macros. The area, cell count, and power below therefore should not be compared directly with the post-PnR numbers, which use the SRAM macros.

## Synthesis Results Table

| Metric | Value |
|---|---|
| Total area | 11,940 µm² |
| Cell count | 55,717 |
| Total power | 4.95 mW |
| Critical path slack | +31,348 ps |
| Critical path data delay | 1,861 ps |
| Required time | 33,209 ps |

### Area Breakdown

| Block | Area (µm²) | Share of Total |
|---|---|---|
| Coefficient memory (L+R) | 5,890 | 49% |
| x(n) buffer (L+R) | 5,483 | 46% |
| ALU paths (L+R) | 234 | 2% |
| Data Controller, S2P, P2S, Rj memory | ~300 | ~3% |

### Power Breakdown

| Component | Share of Total |
|---|---|
| Leakage | 84.57% |
| Internal | 14.82% |
| Switching | 0.61% |

By category, registers account for 74.24% and logic for 25.76%.

## Additional Comments

### Observations

- **Performance:** The critical path runs through the right ALU, from the `ALU_Controller` opcode register through the 40-bit `addSub` ripple-carry adder to `result_reg[38]`. Its 1,861 ps delay is about 5% of the 37.2 ns `Sclk` period, so the arithmetic does not limit the design at the target frequency.
- **Area:** The coefficient and x(n) memories take about 95% of the area. The design is memory-bound, not compute-bound.
- **Power:** The memories were built from flip-flops in this run, so their power is counted under registers and the report's memory category reads zero.
- **Recommendations:** Since memory dominates area, reducing memory size would save more than optimizing the ALU.

## Logic Equivalence Checking

Conformal LEC was run in two passes to confirm that synthesis did not change the logic.

| Pass | Comparison | Non-Equivalent Points | Result |
|---|---|---|---|
| Gate-to-gate | `fv_map` vs `MSDAP_mapped.v` | 0 | Pass |
| RTL-to-gates | RTL vs `fv_map` | 0 | Pass |

---

# Physical Implementation

Place and route was done in Cadence Innovus 21.16 using the ASAP7 7nm predictive PDK. Setup was checked at the slow corner (0.63 V, 100 °C) and hold at the fast corner (0.77 V, 0 °C). `Sclk` was constrained at 33.333 ns (30 MHz), slightly faster than the 26.88 MHz target, and `Dclk` at 1302 ns.

| Floorplan | Amoeba | Physical |
|---|---|---|
| ![Floorplan view](image/pnr_floorplan.jpg) | ![Amoeba view](image/pnr_amoeba.jpg) | ![Physical view](image/pnr_physical.jpg) |

## Post-PnR Area

Total area is 19,964.187 µm² with 3,713 instances, including 14 SRAM macros.

| Block | Instances | Area (µm²) | Share of Total |
|---|---|---|---|
| Coefficient memory (L+R) | 155 | 11,732 | 58.77% |
| x(n) buffer (L+R) | 275 | 7,474 | 37.44% |
| Rj memory (L+R) | 20 | 338 | 1.70% |
| ALU paths (L+R) | 1,782 | 232 | 1.16% |
| P2S | 400 | 66 | 0.33% |
| Data Controller | 484 | 53 | 0.26% |
| S2P | 164 | 26 | 0.13% |

The remaining 433 instances sit at the top level. The coefficient and x(n) memories together take 96% of the area.

## Post-PnR Power

Total power is 0.229 mW: 81.63% leakage, 13.33% internal, and 5.05% switching. It was estimated with a default activity of 0.2, without a VCD or SAIF file.

| Group | Share of Total |
|---|---|
| Combinational | 45.60% |
| Sequential | 40.08% |
| Clock network | 14.27% |
| SRAM macros | 0.05% |

The SRAM macros report zero internal and zero leakage power, so real memory power is missing from this total.

## Post-PnR Timing

| Check | Corner | Result | Worst Slack | Critical Path |
|---|---|---|---|---|
| Setup, clock gating | 0.63 V, 100 °C | Met | +29.457 ps | `ctrl/ClockGateEnable_reg` to `g418/A` (`Sclk`) |
| Setup, register to register | 0.63 V, 100 °C | Met | +31,818.451 ps | `alu_pathL` opcode register to `result_reg[39]` (`Sclk`) |
| Hold | 0.77 V, 0 °C | Met | 0.000 ps | `s2p_in/DataInR_reg[0]` (`Dclk`) |

The small setup slack is not caused by logic. `Sclk` is gated with a plain AND gate, so `ClockGateEnable` has to stay stable while the clock is high. Innovus met that hold check by adding 319 delay buffers to the net, which make up nearly all of its 33,061 ps path. The datapath itself has over 31 ns of slack.

## Design Rule Check (DRC)

DRC was run with the Innovus `check_drc` command against the ASAP7 rules. The first run reported 14 violations, all M1 parallel run length (PRL) spacing between the VSS rail and nearby cell pins or blockages. The final run reported **0 violations**. Fixes applied:

- Restricted routing layers to M2 through M7.
- Added wide-via rules for power stripe connections.
- Added placement blockages on the top and bottom standard cell rows.
- Inserted well taps (`TAPCELL_ASAP7_75t_L`) at regular intervals.
- Ran `route_eco -fix_drc`, followed by post-route optimization and filler/decap insertion.

## Layout vs Schematic (LVS)

LVS was run in Calibre v2021.1_33.19 and currently reports **INCORRECT**. Ports and SRAM macros match, but net and transistor counts do not.

| Object | Layout | Source | Status |
|---|---|---|---|
| Ports | 13 | 13 | Match |
| `SRAM1RW128x12` | 8 | 8 | Match |
| `SRAM1RW256x8` | 4 | 4 | Match |
| `SRAM2RW16x8` | 2 | 2 | Match |
| NAND and NOR gates (all sizes) | 1,907 | 1,907 | Match |
| Nets | 154,254 | 7,680 | Mismatch |
| Inverters | 3,669 | 2,303 | Mismatch |
| Other NMOS devices | 72,945 | 979 | Mismatch |
| Other PMOS devices | 72,291 | 325 | Mismatch |
| Stacks of 2, 3, and 4 NMOS | 2,939 | 1,663 | Mismatch |
| Stacks of 2, 3, and 4 PMOS | 2,881 | 1,605 | Mismatch |

These are the counts after Calibre's transformation step. Before it, the layout had 91,018 NMOS and 91,018 PMOS devices against 13,099 of each in the source.

The log points to the source netlist as the likely cause. It compares the Innovus layout against `MSDAP_genus.sp`, and the extra devices in the layout look like cells that place and route added later:

- 1,276 extra stacks of each type, which fits the hold buffers Innovus inserted.
- 71,966 extra NMOS and exactly 71,966 extra PMOS, which fits filler and decap cells.

The next step is to rerun LVS against a SPICE netlist generated from the final Innovus netlist, with the physical-only cells included.

---

# Verification

## Test Environment

Verification was conducted using a SystemVerilog testbench that provides serial input stimuli through `InputL`, `Frame`, and `Dclk`, and monitors the serial output via `OutputL` and `OutReady`. Simulation was used to verify FSM transitions, memory initialization, FIR computation, sleep mode entry and exit, and reset behavior.

Modules were checked individually first, then integrated in `MSDAP_tb`. The testbench drives reference vectors (`data*.in`, `Rj*.in`, `Coeff*.in`) and compares every P2S output word against `data*.out` from the Python golden reference. All output words match bit-exact.

![Post-PAR gate-level simulation](image/post_par_simulation.jpg)

### Test Environment Table

| Tool | Version | Relevant Configuration |
|---|---|---|
| DSim | Current | RTL simulation with SystemVerilog testbench |
| GTKWave | Current | Signal waveform analysis |
| ModelSim | Not recorded | Post-PAR gate-level simulation |
| SpyGlass | V-2023.12-SP2-8 | Lint and CDC analysis |
| Conformal LEC | Not recorded | Gate-to-gate and RTL-to-gates equivalence |
| Cadence Genus | Not recorded | Synthesis, area, power, and timing reports |
| Cadence Innovus | 21.16-s078_1 | Place and route, DRC, post-PAR netlist |
| Calibre | v2021.1_33.19 | LVS |

## Tests

### Tests Table

| Test Type | Description | Tools Used |
|---|---|---|
| Functional Simulation | Verified FSM transitions, memory loading, ALU computation, and serial output. | DSim |
| Directed Tests | Specific input sequences applied to validate each FSM state. | DSim |
| Sleep Mode Test | Sustained zero input applied to verify `SLEEPING_S` entry and exit. | DSim |
| Reset Test | `Reset_n` asserted mid-stream to verify buffer clearing and FSM recovery. | DSim |
| Output Comparison | Serial output compared against reference output file (`data_sample.out`). | DSim |
| Post-PAR Gate-Level Simulation | Innovus gate-level netlist simulated and compared against RTL simulation output. | ModelSim |
| Formal Equivalence | RTL and synthesized netlists compared. | Conformal LEC |

### Test Results

| Test Case | Description | Result |
|---|---|---|
| Memory Initialization | Verified coefficient, Rj, and x(n) memories zeroed on startup. | Pass |
| Rj Loading | Verified 16 Rj values loaded correctly into Rj memory. | Pass |
| Coefficient Loading | Verified all 512 coefficients loaded correctly into coefficient memory. | Pass |
| FIR Computation | Verified ALU output matches expected reference values. | Pass |
| Sleep Mode Entry | Verified FSM enters `SLEEPING_S` after 800 zero samples. | Pass |
| Sleep Mode Exit | Verified FSM returns to `WORKING_S` on non-zero input. | Pass |
| Reset Handling | Verified x(n) buffer is cleared and FSM recovers after `Reset_n`. | Pass |
| Serial Output | Verified 40-bit output words serialized correctly via P2S. | Pass |
| Post-PAR Output Match | 6,394 output words captured over 156.8 ms of simulation, matching RTL simulation output. | Pass |
| Logic Equivalence | 0 non-equivalent points in both LEC passes. | Pass |

## Benchmarks

### Benchmarks Table

| Metric | Value | Comments |
|---|---|---|
| Clock Frequency | 26.88 MHz, 768 kHz | Determined by system integration |
| Input Word Width | 16 bits | Serial, MSB first |
| Output Word Width | 40 bits | Serial, MSB first |
| FIR Filter Depth | Up to 256 past samples | Set by the 8-bit sample address and x(n) buffer depth |
| Coefficient Entries | Up to 512 per channel | Sign and address entries, split into 16 groups by Rj |
| Sample Rate | 48 kHz per channel | 768 kHz `Dclk` / 16 bits |
| Cycles per Sample | 560 `Sclk` cycles | Time available between input words |
| ALU Latency | 546 `Sclk` cycles | `InputReady` to `done`, measured in RTL simulation |
| Output Serialization | 40 `Sclk` cycles | One bit per cycle, overlaps the next sample |
| Sleep Threshold | 800 consecutive zero samples | Set by `SLEEP_NUM_ZEROS` in `X_MEM` |

## Issues and Resolutions

### Issues and Resolutions Table

| Issue | Description | Resolution |
|---|---|---|
| Sleep state corruption | Last output word before sleep was corrupted due to P2S being cut off mid-word. | Added `sleepingState` latch and gated FSM transition on `DataDone`. |
| Reset mid-stream | `Reset_n` assertion mid-word caused partial frame to be processed. | S2P is now reset along with the FSM, so the partial word is discarded and processing resumes at the next `Frame`. |
| ALU x address mismatch | ALU was starting from wrong x(n) position after sleep exit. | The ALU is now reset when entering sleep, and `xCounter` is reset to zero on sleep exit. |
| Zero counter runaway | `zeroCounter` continued incrementing past threshold during sleep entry. | Zero counting moved into a small FSM in `X_MEM` that stops at 800. `zeroCounter` is no longer used. |
| Output count reset on Reset_n | `out_word_count` was reset to zero on `Reset_n`, breaking output file capture. | Output counter decoupled from `Reset_n` in testbench. |
| Hold violations | The design first failed hold checks after place and route. | Innovus inserted delay buffers on the short paths, at the cost of extra area. |
| M1 spacing DRC violations | 14 PRL spacing violations next to the VSS rail. | Fixed with routing layer limits, blockages, well taps, and ECO routing. DRC is now clean. |

## Known Limitations

- **LVS does not match.** It needs a rerun against a source netlist taken from the final place and route database.
- **37 unsynchronized CDC crossings remain.** They need synchronizers, or documented constraints where the protocol makes them safe.
- **The reset into S2P has no synchronizer.** It crosses from `Sclk` to `Dclk` and could cause metastability when released.
- **The clock gate has no latch.** It relies on 319 delay buffers and leaves only 29.457 ps of setup slack. A latch-based clock gating cell would remove them. The delay was also tuned for a 30 MHz clock, so timing should be rechecked with a 26.88 MHz constraint.
- **Hold slack is 0 ps.** Hold timing is met but has no margin beyond the 100 ps clock uncertainty.
- **Lint warnings remain** in `dataController.v` and on the ALU `clear` signal.
- **Power is not final.** The post-PnR total has no SRAM internal or leakage power and uses default switching activity.

## Verification Summary

The MSDAP design was verified using simulation-based functional testing across all major operating modes, formal equivalence checking, and post-PAR gate-level simulation. Correct operation was confirmed for memory initialization, Rj and coefficient loading, FIR filter computation, sleep mode entry and exit, reset recovery, and serial output formatting. Output values were compared against a reference file to validate arithmetic correctness across multiple input sequences. LVS and the CDC items listed above are still open.

---

# Data Controller

## Description

The `dataController` submodule implements the top-level FSM that orchestrates all operations of the MSDAP chip. It sequences memory initialization, serial input reception, ALU computation, output serialization, sleep mode, and reset handling.

The controller generates all enable signals, write enables, and address signals for the S2P, ALU, memories, and P2S subsystems. It enters sleep mode when the x(n) memories report silence on both channels (`all_zeros`), and stops `Sclk_out` by driving `ClockGateEnable` low.

`InputReady` stays high for one `Dclk` cycle, which is about 35 `Sclk` cycles. The controller uses the `tk` flag while loading and the `xStored` flag while working so that each word is stored only once.

## I/O Table

### Input Table

| Input Name | Direction | Type | Description |
|---|---|---|---|
| `Sclk` | Input | `wire` | System clock for all sequential state updates. |
| `Start` | Input | `wire` | Initializes all internal state on assertion. |
| `Reset_n` | Input | `wire` | Active-low reset. Clears x(n) buffer and sends FSM to `CLEARING_S`. |
| `Frame` | Input | `wire` | Indicates start of a new serial word from the external source. |
| `all_zeros` | Input | `wire` | Asserted when both x(n) memories have detected sustained silence. |
| `InputReady` | Input | `wire` | Asserted by S2P when a complete 16-bit word is ready. |
| `done` | Input | `wire` | Asserted when both ALUs have finished the current sample. |
| `DataDone` | Input | `wire` | Asserted by P2S when the current 40-bit output word has been fully serialized. |

### Output Table

| Output Name | Direction | Type | Description |
|---|---|---|---|
| `InReady` | Output | `reg` | Signals to the external source that the chip is ready to receive input. |
| `ClockGateEnable` | Output | `reg` | Enables `Sclk_out`. Driven low in `SLEEPING_S`. |
| `Reset_in` | Output | `reg` | Active-low reset forwarded to S2P, P2S, and the ALUs. |
| `Reset_ALU` | Output | `reg` | Active-low reset forwarded only to the ALUs. |
| `en_S2P` | Output | `reg` | Enables the S2P block. |
| `EnRj` | Output | `reg` | Enables Rj memory for reads and writes. |
| `EnCoeff` | Output | `reg` | Enables coefficient memory for reads and writes. |
| `EnX` | Output | `reg` | Enables the x(n) circular buffer for reads and writes. |
| `WMode` | Output | `reg` | Selects write (1) or read (0) for the coefficient and Rj memories. |
| `xWMode` | Output | `reg` | Selects write (1) or read (0) for the x(n) circular buffer. |
| `WAddr` | Output | `reg [8:0]` | Write address for coefficient and Rj memories. Rj memory uses the lower 4 bits. |
| `xWAddr` | Output | `reg [7:0]` | Write address for x(n) circular buffer. |
| `en_ALU` | Output | `reg` | Enables ALU computation. |
| `xStart` | Output | `reg` | Resets the zero-detect logic in `X_MEM` at startup. |
| `xClear` | Output | `reg` | Clears the zero count in `X_MEM` after `Reset_n`. |
| `en_P2S` | Output | `reg` | Enables P2S serializer output. |

## FSM State Table

| State | Encoding | Description |
|---|---|---|
| `INIT_S` | `4'b0000` | Writes zero to the Rj, coefficient, and x(n) memories over 512 cycles. |
| `WAIT_RJ_S` | `4'b0001` | Waits for a `Frame` pulse before reading Rj parameters. |
| `READ_RJ_S` | `4'b0010` | Reads 16 Rj values into Rj memory. |
| `WAIT_COEFF_S` | `4'b0011` | Waits for a `Frame` pulse before reading filter coefficients. |
| `READ_COEFF_S` | `4'b0100` | Reads 512 filter coefficients into coefficient memory. |
| `WAIT_INPUT_S` | `4'b0101` | Waits for a `Frame` pulse before processing input samples. |
| `WORKING_S` | `4'b0110` | Stores input samples, runs ALU, and serializes output. |
| `CLEARING_S` | `4'b0111` | Sweeps x(n) buffer to zero following a reset event. |
| `SLEEPING_S` | `4'b1000` | Stops `Sclk_out` while input is silent. Exits on non-zero input. |

## FSM Diagram

```mermaid
stateDiagram-v2
    [*] --> INIT_S: Start
    INIT_S --> WAIT_RJ_S: memories zeroed
    WAIT_RJ_S --> READ_RJ_S: Frame
    READ_RJ_S --> WAIT_COEFF_S: 16 Rj values stored
    WAIT_COEFF_S --> READ_COEFF_S: Frame
    READ_COEFF_S --> WAIT_INPUT_S: 512 coefficients stored
    WAIT_INPUT_S --> WORKING_S: Frame
    WORKING_S --> SLEEPING_S: all_zeros and DataDone
    SLEEPING_S --> WORKING_S: non-zero sample
    WAIT_INPUT_S --> CLEARING_S: Reset_n low
    WORKING_S --> CLEARING_S: Reset_n low
    SLEEPING_S --> CLEARING_S: Reset_n low
    CLEARING_S --> WAIT_INPUT_S: sweep complete
```

---

# S2P (Serial-to-Parallel)

## Description

The S2P block receives serial bits from `InputL` and `InputR` on the falling edge of `Dclk`, MSB first. When `Frame` is high, it captures the first bit of each channel. The other 15 bits follow on the next 15 falling edges, and `Input_Ready` then goes high for one `Dclk` cycle. Both channels are received at the same time. This is the only block in the `Dclk` domain.

After a reset, `Input_Ready` starts high and drops on the first `Dclk` falling edge with `en_S2P` active.

## I/O Table

| Port Name | Direction | Type | Description |
|---|---|---|---|
| `InputL` | Input | `wire` | Serial left channel input bit. |
| `InputR` | Input | `wire` | Serial right channel input bit. |
| `Dclk` | Input | `wire` | Data clock. Bits are sampled on the falling edge. |
| `Frame` | Input | `wire` | High during the first bit of a word. |
| `Reset_n` | Input | `wire` | Active-low asynchronous reset, driven by `Reset_in`. |
| `en_S2P` | Input | `wire` | Enable from the Data Controller. |
| `Input_Ready` | Output | `reg` | High for one `Dclk` cycle when both words are complete. |
| `DataInL` | Output | `reg [15:0]` | Parallel left channel word. |
| `DataInR` | Output | `reg [15:0]` | Parallel right channel word. |

The word width is set by the `OUTWIDTH` parameter (default 16).

## Submodule Diagram

```mermaid
flowchart LR
    IL[InputL] --> SL[16-bit shift register, left] --> DL[DataInL]
    IR[InputR] --> SR[16-bit shift register, right] --> DR[DataInR]
    F[Frame] --> C[Bit counter] --> RDY[Input_Ready]
    F -. starts new word .-> SL
    F -. starts new word .-> SR
```

## Implementation

See `S2P.v`.

---

# P2S (Parallel-to-Serial)

## Description

When `done` is asserted, the P2S block latches the 40-bit left and right ALU outputs and drives the MSB of each immediately. The other 39 bits follow on the next 39 `Sclk` cycles, so a word takes 40 cycles in total. `OutputReady` is high while bits are being sent. `DataDone` goes high with the last bit and stays high until the next word is loaded or P2S is disabled.

## I/O Table

| Port Name | Direction | Type | Description |
|---|---|---|---|
| `DataOutL` | Input | `wire [39:0]` | Left ALU result (`yL`). |
| `DataOutR` | Input | `wire [39:0]` | Right ALU result (`yR`). |
| `Sclk` | Input | `wire` | Clock, connected to the gated `Sclk_out`. |
| `en_P2S` | Input | `wire` | Enable from the Data Controller. |
| `Reset_n` | Input | `wire` | Active-low asynchronous reset, driven by `Reset_in`. |
| `done` | Input | `wire` | Loads a new output word. |
| `OutputL` | Output | `reg` | Serial left channel output bit. |
| `OutputR` | Output | `reg` | Serial right channel output bit. |
| `DataDone` | Output | `reg` | High once the full word has been sent. |
| `OutputReady` | Output | `reg` | High while output bits are valid. Drives the top-level `OutReady`. |

The word width is set by the `INWIDTH` parameter (default 40).

## Submodule Diagram

```mermaid
flowchart LR
    YL[DataOutL] --> SL[40-bit shift register, left] --> OL[OutputL]
    YR[DataOutR] --> SR[40-bit shift register, right] --> OR[OutputR]
    D[done] --> C[Bit counter]
    D -. loads .-> SL
    D -. loads .-> SR
    C --> DD[DataDone]
    C --> RDY[OutputReady]
```

## Implementation

See `P2S.v`.

---

# Memories

Each memory is a wrapper around supplied SRAM macros and is duplicated for the left and right channels.

| Wrapper | SRAM Macros (per channel) | Logical Size | Contents |
|---|---|---|---|
| `R_MEM` | 1x `SRAM2RW16x8` | 16 x 8 bits | Rj values |
| `CO_MEM` | 4x `SRAM1RW128x12` | 512 x 9 bits | Coefficient sign and address |
| `X_MEM` | 2x `SRAM1RW256x8` | 256 x 16 bits | Input samples |

Writes happen on the rising clock edge. The SRAM models were modified to read asynchronously, so read data follows the address without waiting for a clock edge.

The address of each memory is selected by its write mode signal: `addr = WMode ? write_addr : read_addr`. The Data Controller drives the write address while loading, and the ALU controller drives the read address during computation.

## Rj Memory

Stores 16 Rj parameters. Written during `READ_RJ_S` and read by the ALU during computation. 4-bit address, 8-bit data width.

## Coefficient Memory

Stores up to 512 coefficient entries. Written during `READ_COEFF_S` and read by the ALU during computation. 9-bit address, 9-bit data width (1 sign bit and 8 sample address bits). The top 2 address bits select one of the four 128-entry macros, and the unused top 3 bits of each 12-bit entry are written as zero.

## x(n) Circular Buffer

Stores up to 256 input samples in a circular addressing scheme. Written during `WORKING_S` and read by the ALU. 8-bit address, 16-bit data width. Cleared to zero during `CLEARING_S` and `INIT_S`.

`X_MEM` also handles silence detection with a small 4-state FSM (`ClearZeros`, `IncrementZeros`, `HoldZeros`, `HoldMax`). It counts consecutive zero-valued samples as they are written. Once the count reaches 800, the next zero sample asserts `all_zeros`. When both channels report it, the Data Controller finishes the current output word and enters `SLEEPING_S`.

`X_MEM` runs on the ungated `Sclk`, so it keeps checking input during sleep. The first non-zero sample on either channel clears `all_zeros` and wakes the chip.

---

# ALU

See [`alu/README.md`](alu/README.md) for full documentation of the ALU submodule, including the ALU_Controller FSM, signExt, addSub, and oneBitShift submodules.

## Datapath

```mermaid
flowchart LR
    X["x(n - addr), 16 bits"] --> SE[signExt] --> AS[addSub] --> OBS[oneBitShift] --> Y["y, 40 bits"]
    OBS -- feedback --> AS
    CTRL[ALU_Controller] -. load, opcode, feedbackLoad, clear .-> AS
    CTRL -. shift_en, clear .-> OBS
```

- **`signExt`**: sign-extends the 16-bit sample to 40 bits and places it 16 bits up.
- **`addSub`**: registered 40-bit add/subtract, using two's complement for subtraction.
- **`oneBitShift`**: registered arithmetic right shift by one bit that preserves the sign. Its output is also the ALU result.
- **`ALU_Controller`**: FSM that sequences the datapath and generates the memory read addresses.

## ALU_Controller States

| State | Encoding | Description |
|---|---|---|
| `IDLE_S` | `3'b000` | Waits for `en_ALU`. |
| `EXEC_S` | `3'b001` | Processes one coefficient per cycle, with a shift at the end of each Rj group. |
| `FINAL_ANS_S` | `3'b110` | Does the last right shift after the 512th coefficient. |
| `DONE_S` | `3'b101` | Pulses `done` and advances to the next sample index. |
| `RESET_S` | `3'b100` | Clears the accumulator and returns to `IDLE_S`. |

For each coefficient, the read address is `xVal - coeff[7:0]`, where `xVal` is the index of the current sample. Bit 8 of the coefficient selects add (0) or subtract (1).

At the end of each group, the controller takes two extra cycles: one to shift the accumulator right, and one to load the shifted value back into `addSub`. This 3-step handoff avoids a read-after-write hazard between the two registers.

---

## Use of AI Tools

AI was used as a productivity assistant to help interpret tool reports and error messages, iterate on Innovus TCL scripts, and draft documentation. Results and conclusions were checked by the team.

---

## Contributors

- Areeb Iqbal
- Arham Virendra Dodal

**Advisor:** Dr. Alice Wang  
**Course:** EEDG/CE 6306, Application-Specific Integrated Circuits, The University of Texas at Dallas, Spring 2026 (Team 7)
