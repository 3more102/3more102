<div align="center">
  <img src="./assets/profile-banner.svg" alt="Omar Islam | Digital IC Design and Verification" width="960">
</div>

# Digital IC design & verification

I build RTL for processors, memory systems, and accelerators. For each project, I aim to make it easy to see **what was verified, how it was verified, and what is still unproven**.

**Zewail City University · Nanotechnology & Nanoelectronics**

[RISC-V & SoCs](#processors-and-socs) · [RTL verification](#verification-and-interconnects) · [Accelerators](#hardware-acceleration) · [Open source](#selected-open-source-work)

## Featured projects

### Processors and SoCs

- **[Cascade RV32I](https://github.com/3more102/cascade-rv32i)** — A five-stage RISC-V core. Start here for architectural commit-log comparison, gate-level regression, and FPGA bring-up.
- **[Cascade SoC](https://github.com/3more102/cascade-soc)** — RISC-V system integration with an INT8 accelerator; includes verification, DFT and a SKY130HD implementation flow.

### Verification and interconnects

- **[Coherex](https://github.com/3more102/Coherex)** — MESI coherence RTL with protocol model checks, an independent sequential-consistency oracle, and mutation testing within the documented model.
- **[AXI Interconnect Verification](https://github.com/3more102/axi-interconnect-verif)** — 2×2 AXI4 and AXI4-Lite interconnects with simulation, mutation tests and formal properties. The repo documents the assumptions and scope of its checks.
- **[Portable FIFO Verification](https://github.com/3more102/portable-fifo-rtl-verification)** — A single-clock FIFO checked against an independent queue. The [short-trace regression](https://github.com/3more102/portable-fifo-rtl-verification/commit/0fcacccd4784c6a4669337b3f9fcc23bc1dfeb48) passed **390,625 bounded traces across five depths** and detected two deliberately injected faults.
- **[UCIe-Inspired Flit Lab](https://github.com/3more102/ucie-flit-verification-lab)** — Bidirectional flit transport under backpressure and reset, with scoreboard and mutation tests. An educational model, **not** a UCIe compliance suite.

### Hardware acceleration

- **[8×8 Systolic Tile](https://github.com/3more102/systolic-tile)** — INT8 matrix multiplication with a bit-exact Python reference and FPGA build artifacts.
- **[LeNet-5 ASIC Accelerator](https://github.com/3more102/lenet5-asic-accelerator)** — Quantized inference with a Python golden model, RTL and SKY130HD implementation reports. The reports describe implementation estimates, not measured silicon.
- **[MNIST from Scratch](https://github.com/3more102/mnist-nn-scratch)** — A NumPy implementation of forward and backward passes without an automatic differentiation framework.

## Selected open-source work

- **[CHIPS Alliance / sv-tests](https://github.com/chipsalliance/sv-tests/pull/9490#issuecomment-7814580237)** — Independently tested the revised `unique_index()` check. It accepted all 36 valid orderings in a Verilator harness, versus 6 with the previous check.
- **[Lcapy](https://github.com/mph-/lcapy/pull/181)** — Merged contribution to an open-source circuit analysis tool.
- **[QAMpy](https://github.com/ChalmersPhotonicsLab/QAMpy/issues/18#issuecomment-7813044717)** — Reproduced a sequence-synchronization error on an all-zero receive window and documented the test.

## How I verify

1. Compare the RTL to an independent model or scoreboard.
2. Use formal properties where the model and assumptions are explicit.
3. Inject faults to test the checkers themselves.
4. Report simulation, synthesis, and hardware evidence separately.

**Toolbox:** SystemVerilog · Icarus Verilog · Verilator · cocotb · Python/NumPy · FPGA tools · SKY130HD RTL-to-GDSII flows
