# Side-Channel-Hardened AES on a RISC-V Core (FPGA)

Hardware/software co-design of AES-128 on a CV32E40P (RISCY) RISC-V soft core,
running on a PYNQ-Z1 (Zynq-7020) FPGA. The project adds RISC-V scalar-crypto
(Zkne) AES instructions to the core, speeds them up with a custom LLVM pass and
a parallel S-box, and protects the S-box against power analysis with
Domain-Oriented Masking (DOM).

Course project at TU Delft.

## Results

| Version | Cycles for one AES-128 encryption | Speedup |
|---|---:|---:|
| Software AES in C (baseline) | 61,184 | 1x |
| Zkne hardware AES instructions | 6,260 | 9.8x |
| + custom LLVM loop-unroll pass | 4,800 | 12.7x |
| + parallel DOM-masked S-box | **4,104** | **14.9x** |

Side-channel evaluation (TVLA, |t| > 4.5 means leakage), measured on a
ChipWhisperer CW305:

| Design | Max \|t\| | Result |
|---|---:|---|
| NewAE reference hardware AES | 49.27 | Strong leakage |
| Baseline RISCY, software AES | 4.69 | Marginal leakage |
| RISCY + DOM-protected Zkne | 3.98 | Below threshold |

![TVLA comparison](sca_results/tvla_comparison.png)

## What's in here

| Folder | Contents |
|---|---|
| `hardware/src/design/riscy/` | Modified CV32E40P core, Zkne AES unit (`cv32e40p_zkne*.sv`), DOM-masked Canright S-box (`aes_sbox_dom.sv`) |
| `hardware/src/design/zynq_system/` | AXI glue, BRAM interface, reboot controller for the Zynq system |
| `hardware/scripts/` | Vivado Tcl: project creation, simulation, OOC synthesis, bitstream |
| `software/` | AES firmware, startup code, linker script, `.coe` generation |
| `compiler/aes-unroll-pass/` | LLVM pass plugin that fully unrolls the AES round loop |
| `sca_results/` | TVLA traces, plots and methodology |
| `docs/` | [Baseline](docs/BASELINE.md), [profiling](docs/PROFILING.md), [side-channel track](docs/SIDECHANNEL.md), [setup guide](docs/SETUP.md) |
| `future-work/super-instruction/` | Unfinished 4-lane fused AES instruction, kept as a snapshot (not part of the build) |

## Tools

Vivado 2024.2, RISC-V GCC, LLVM/Clang, Python (numpy/scipy/matplotlib),
ChipWhisperer. See [docs/SETUP.md](docs/SETUP.md) for the full build and
run instructions.

## Credits

Base CV32E40P core from the [OpenHW Group](https://github.com/openhwgroup/cv32e40p).
Project template and Zynq system provided by the TU Delft course staff.
