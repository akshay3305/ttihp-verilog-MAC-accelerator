# Dynamic-Precision MAC Accelerator (`tt_um_dyn_prec_mac`)

![gds](https://github.com/akshay3305/mac_tiny_tapeout/workflows/gds/badge.svg) ![docs](https://github.com/akshay3305/mac_tiny_tapeout/workflows/docs/badge.svg) ![test](https://github.com/akshay3305/mac_tiny_tapeout/workflows/test/badge.svg) ![fpga](https://github.com/akshay3305/mac_tiny_tapeout/workflows/fpga/badge.svg)

A **Tiny Tapeout** multiply-accumulate (MAC) unit whose activation and weight precision (INT8 or INT4) are chosen **independently at run time**. It fits a **1x1 tile** behind the 24-pin Tiny Tapeout interface.

| | |
|---|---|
| Top module | `tt_um_dyn_prec_mac` (Verilog-2001) |
| Tile size | 1x1 |
| Process | IHP SG13CMOS5L (hardened with Tiny Tapeout CI / LibreLane) |
| Declared clock | 10 MHz |
| Team | N Akshay Urs, Pranjana Srivastava, Sameer Tallapragada |
| Guides | Dr. Eleena Mohapatra and Dr. Shylashree N, R.V. College of Engineering, Bengaluru |

![Placed-and-routed layout](img/layout2d.png)
*Placed-and-routed 1x1 tile (2D GDS viewer).*

---

## What it does

Quantized neural networks use 8-bit values in some layers and 4-bit in others. A tile this small cannot hold a separate datapath for each, so this design reuses one.

1. **Operand-independent precision.** Activation `A` and weight `W` are each INT8 or INT4, giving five modes. All of them run on the same four shared 5x5 signed sub-multipliers.
2. **Split-carry saturating accumulator.** One 32-bit register and adder work as a single 32-bit accumulator or as two independent 16-bit lanes, by cutting one carry. Each lane saturates (clamps to the rails) instead of wrapping.
3. **Sticky overflow flags on pins.** `uio_out[7]` (`sat_hi`) and `uio_out[6]` (`sat_lo`) stay high once a lane saturates, until cleared.
4. **Narrow-operand profiling counter.** An 8-bit saturating counter (`ncnt`) counts MACs whose INT8 operands would have fit in INT4. A high count suggests that layer can run in INT4.
5. **Requantization helpers.** An INT8-clamped readout and a per-lane arithmetic shift right by 1.

### Precision modes

| `A4` | `W4` | `SA` | Mode | Products per MAC | Accumulator |
|:-:|:-:|:-:|---|:-:|---|
| 0 | 0 | x | INT8 x INT8 | 1 | 1x32 |
| 1 | 1 | 0 | INT4 x INT4, summed (ST) | 2, added together | 1x32 |
| 1 | 1 | 1 | INT4 x INT4, separate (SA) | 2 | 2x16 |
| 0 | 1 | x | INT8 x INT4 | 2 (`A*wL`, `A*wH`) | 2x16 |
| 1 | 0 | x | INT4 x INT8 | 2 (`aL*W`, `aH*W`) | 2x16 |

Lane control: `split = (A4 ^ W4) | (A4 & W4 & SA)`.
In the 4x4 modes the two cross-term sub-multipliers are zeroed, and the low nibble of an operand is signed only when that operand is 4-bit.

---

## Block diagram and mapping

![Vivado RTL schematic](img/schematic.png)
*Top-level RTL schematic from Vivado.*

Data path summary:

- Four 5x5 signed sub-multipliers: `m_ll`, `m_hh`, `m_hl`, `m_lh`.
- `lane0 = ll + (mix << 4) + (mode_8x8 ? hh << 8 : 0)`
- `lane1 = (mode_8x8 ? 0 : (both4 ? hh : hh << 4)) + cross term`
- The adder is split at bit 16. In 1x32 mode the low carry feeds the high half. In 2x16 mode it is cut.
- Overflow is detected from sign bits only (no wide comparators):
  `ovf = (acc_sign == b_sign) & (sum_sign != acc_sign)`.
- Saturation rails are `0x7FFF` / `0x8000` per lane (2x16) and `0x7FFFFFFF` / `0x80000000` (1x32). In 1x32 mode only `sat_hi` is set.

---

## Pinout

| Pin | Direction | Function |
|---|---|---|
| `ui_in[7:0]` | in | Operand byte: A (load), W (MAC), or config (WR_CFG) |
| `uio_in[2:0]` | in | Command (table below) |
| `uio_in[4:3]` | in | `byte_sel`: which accumulator byte or lane to read |
| `uio_in[7:5]` | in | Unused |
| `uo_out[7:0]` | out | Readout (raw byte, INT8-clamped value, or `ncnt`) |
| `uio_out[7]` | out | `sat_hi` (the 32-bit saturation flag in 1x32 mode) |
| `uio_out[6]` | out | `sat_lo` (2x16 modes) |
| `uio_oe` | out | `8'b1100_0000` (only `uio[7:6]` are outputs) |
| `clk`, `rst_n`, `ena` | in | Clock, active-low reset, enable |

### Commands (`uio_in[2:0]`)

| Code | Name | Action |
|:-:|---|---|
| `000` | LOAD_A | `A <= ui_in` |
| `001` | MAC | `acc += A x W`, with `W = ui_in` |
| `010` | CLR | Clear accumulator and saturation flags |
| `011` | CLR_FLAGS | Clear flags and `ncnt` (accumulator kept) |
| `100` | WR_CFG | `cfg <= ui_in[4:0]` |
| `101` | ASR | Arithmetic shift right by 1 (per lane when split) |
| `11x` | NOP | No operation |

### Config register (`WR_CFG`, `ui_in[4:0]`)

| Bit | Name | Meaning |
|:-:|---|---|
| 0 | `A4` | Activation is INT4 (uses the low nibble and the high nibble of `A` as two values) |
| 1 | `W4` | Weight is INT4 (same) |
| 2 | `SA` | In 4x4, keep the two products separate (2x16) instead of summing |
| 3 | `CLAMP` | `uo_out` shows the INT8-saturated value |
| 4 | `NCNT` | `uo_out` shows the narrow-operand counter (overrides `CLAMP`) |

### Readout (`uo_out`)

- `CLAMP=0, NCNT=0`: raw accumulator byte selected by `byte_sel` (`00` = `acc[7:0]` ... `11` = `acc[31:24]`).
- `CLAMP=1`: value clamped to the INT8 range `0x80..0x7F`. In 2x16 modes `byte_sel[0]` picks the lane (0 = lane 0, 1 = lane 1). In 1x32 mode the whole 32-bit value is clamped.
- `NCNT=1`: the saturating profiling counter.

---

## How to use (example)

INT8 x INT8, accumulate `3*5 + 7*(-2)`:

| Step | `uio_in[2:0]` | `ui_in` | Note |
|:-:|:-:|:-:|---|
| 1 | `010` | x | Clear accumulator |
| 2 | `100` | `0x00` | cfg = INT8 x INT8 |
| 3 | `000` | `0x03` | A = 3 |
| 4 | `001` | `0x05` | MAC, W = 5 |
| 5 | `000` | `0x07` | A = 7 |
| 6 | `001` | `0xFE` | MAC, W = -2 |
| 7 | `000` + `byte_sel=00` | x | `uo_out` = `0x01` (3*5 - 14 = 1) |

For INT4 x INT4 with two separate lanes, write `cfg = 0b00111` (`A4`, `W4`, `SA`). Pack two nibbles into `A` and `W`. Lane 0 gets `aL*wL` and lane 1 gets `aH*wH`.

---

## What is what

| Term | Meaning |
|---|---|
| MAC | Multiply-accumulate: `acc = acc + A x W`, the core step of neural-network math |
| INT8 / INT4 | 8-bit / 4-bit signed integers (-128..127 / -8..7) |
| `A`, `W` | Activation (loaded first, held in `a_reg`) and weight (arrives with the MAC command) |
| `acc` | The 32-bit accumulator register that holds the running total |
| Lane | One independent 16-bit half of the accumulator (lane 0 = bits 15:0, lane 1 = bits 31:16) |
| 1x32 / 2x16 | One 32-bit total, or two separate 16-bit totals |
| ST / SA | 4x4 products summed together into one total / kept apart in two lanes |
| Saturation | On overflow the lane clamps to its max or min value instead of wrapping around |
| `sat_hi`, `sat_lo` | Sticky overflow flags on `uio_out[7]` / `uio_out[6]`, cleared by CLR or CLR_FLAGS |
| `ncnt` | Counter of MACs whose INT8 operands would also have fit in INT4 |
| `cfg` | 5-bit config register that selects the mode and the readout |
| Clamp readout | Shows the accumulator squeezed into INT8 range, for requantization |
| ASR | Arithmetic shift right by 1, a cheap divide by 2 that keeps the sign |

### Files

| File | What it is |
|---|---|
| `src/project.v` | The design (Verilog-2001), top module `tt_um_dyn_prec_mac` |
| `test/tb_dyn_prec_mac.v` | Plain Verilog self-checking testbench with a reference model (runs in Icarus and Vivado) |
| `test/test.py`, `test/tb.v`, `test/Makefile` | cocotb tests used by the Tiny Tapeout flow (RTL and gate-level) |
| `run_xsim.tcl` | Vivado batch-simulation script for the Verilog testbench |
| `info.yaml` | Tiny Tapeout metadata (title, authors, clock, tile size, source files) |
| `docs/info.md` | Datasheet text shown on the Tiny Tapeout page |
| `.github/workflows/` | CI: `gds` (hardening), `test` (cocotb), `docs`, `fpga` |

---

## How to run

### 1. Plain Verilog simulation (Icarus Verilog)

```bash
sudo apt install iverilog           # or install from your package manager
iverilog -g2001 -o sim src/project.v test/tb_dyn_prec_mac.v
vvp sim
```
Look for a final line reporting PASS with 0 errors. The run takes a while because it executes about 3.6 million checks. A mismatch prints the mode, operands, expected and actual values.

### 2. Vivado simulation (xsim)

```bash
vivado -mode batch -source run_xsim.tcl
```
Or in the GUI: create a project, add `src/project.v` as a design source and `test/tb_dyn_prec_mac.v` as a simulation source, set `tb_dyn_prec_mac` as the top simulation module, and press Run Simulation. The same testbench is plain Verilog, so no SystemVerilog setting is needed.

### 3. Vivado synthesis (FPGA numbers)

Add `src/project.v` as the only design source, set `tt_um_dyn_prec_mac` as top, choose any Xilinx part, and run Synthesis, then open the Utilization report. Expect about 349 LUTs, 55 FFs and 0 DSP. Use "Open Elaborated Design, Schematic" for the RTL schematic.

### 4. cocotb tests (Tiny Tapeout flow)

```bash
pip install cocotb pytest
cd test
make -B                  # RTL simulation
make -B GATES=yes        # gate-level, needs the hardened netlist from CI
```
Results appear in `test/results.xml`. All 7 tests should pass. `make -B` forces a rebuild, and `rm -rf sim_build` cleans up.

### 5. Hardening to GDS (Tiny Tapeout CI)

Push to GitHub. The `gds` workflow runs LibreLane for you. When it finishes, open the run in the Actions tab:
- the summary shows cell count, utilization and wire length,
- the artifacts hold the GDS, the netlist and the reports,
- the 2D and 3D viewers are linked from the `gds` job and the repository's GitHub Pages.

The `test` workflow then runs the gate-level cocotb tests, and `precheck` runs the Tiny Tapeout checks (10 of 10 should pass).

### 6. Testing on a real chip or FPGA board

Drive `ui_in`, `uio_in[4:0]` and `clk`, and read `uo_out` and `uio_out[7:6]`. The sequence from "How to use" above is the first smoke test: expected `uo_out = 0x01`.

---

## Verification

| Suite | What it covers | Result |
|---|---|---|
| Verilog testbench (`test/tb_dyn_prec_mac.v`) | Bit-exact against an independent integer reference. Exhaustive: 524,288 (8 mode combinations x 65,536 operand pairs). Random command stream: 900,000. Saturation stress over all 32 cfg values: 1,920,000. Both 32-bit rails: 280,000. | **3,624,288 checks, 0 mismatches** |
| cocotb (`test/test.py`) | Reset state, corner sweep, random operands, random stream, split saturation, 32-bit rails, clamp / `ncnt` / ASR | 7 of 7 pass (RTL), gate-level `gl_test` passes in CI |
| Fault injection | 3 deliberate bugs (low-lane overflow bit, `uio_oe` mask, cross-term enable) | caught by 1, 6 and 5 of 7 tests |

---

## Implementation results

### FPGA (Vivado synthesis)

| Resource | Count |
|---|---:|
| LUTs | 349 (LUT1 2, LUT2 39, LUT3 11, LUT4 58, LUT5 48, LUT6 191) |
| CARRY4 | 38 |
| Flip-flops (FDRE) | 55 |
| DSP blocks | 0 |

The module carries `(* use_dsp = "no" *)` so the small multipliers stay in LUTs.

<p align="center">
  <img src="img/fpga_grid.png" width="300" alt="FPGA clock regions"/>
</p>

*Device clock regions in Vivado.*

### ASIC (Tiny Tapeout CI, IHP SG13CMOS5L)

| Metric | Value |
|---|---:|
| Standard cells | 2,299 (+ 792 fill) |
| Flip-flops (`dfrbpq`) | 55 |
| Core utilization | 95.316 % |
| Total wire length | 78,392 um |
| Tiny Tapeout precheck | 10 of 10 passed |
| Gate-level test (`gl_test`) | passed |

![Cell mix](img/cellmix.png)
*Standard-cell mix of the hardened design.*

![CI summary](img/ci_summary.png)
*GitHub Actions summary of the hardening run.*

![Precheck](img/precheck.png)
*Tiny Tapeout precheck: all 10 checks pass.*

### 3D view

![3D GDS view](img/gds3d.png)
*3D GDS viewer.*

---

## Novelty

Multiplier fusion on shared sub-multipliers and the sum-together / sum-apart idea come from earlier work (for example Bit Fusion, and Urbinati and Casu). We do not claim a new multiplier architecture. As far as our literature and web search found, the combination below has not been published together:

- a split-carry accumulator that is **both** a 1x32 and a 2x16 **saturating** accumulator on one register,
- sticky per-lane overflow flags exposed on output pins,
- an on-chip narrow-operand profiling counter for choosing INT4 layers,
- a verified, hardened 1x1 Tiny Tapeout implementation.

This rests on a literature and web search, not an exhaustive patent search.

---

## References

1. H. Sharma et al., "Bit Fusion: Bit-Level Dynamically Composable Architecture for Accelerating Deep Neural Networks," ISCA 2018.
2. F. Urbinati and A. Casu, "A Precision-Scalable MAC Unit for Quantized Neural Networks," 2022.
3. Tiny Tapeout: https://tinytapeout.com
4. IHP SG13CMOS5L open PDK: https://github.com/IHP-GmbH/IHP-Open-PDK

Check the reference details against the paper's bibliography before publishing.

---

## Acknowledgement

We gratefully acknowledge the Center of Excellence (CoE) in Integrated Circuits and Systems (ICAS) and the Department of Electronics and Communication Engineering (ECE) for providing the necessary resources and guidance. Special thanks to Dr. H V Ravish Aradhya (HoD- ECE), Dr. K R Usha Rani (Associate Dean- PG), Dr. K. S. Geetha (Vice Principal) and Dr. K. N. Subramanya (Principal) for their constant encouragement and support in facilitating this Tiny Tapeout submission. This project was executed by N Akshay Urs, Pranjana Srivastava and Sameer Tallapragada under the guidance of Dr. Eleena Mohapatra and Dr. Shylashree N.
