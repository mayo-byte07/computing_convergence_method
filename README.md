# Computing Convergence Method (CCM)

A low-level performance study of **base-2 logarithm calculation** on ARM-based edge hardware. This repository explores a staged implementation of the Computing Convergence Method (CCM), moving from a standard library baseline to fixed-point arithmetic, a precomputed lookup table, and ARM NEON-oriented optimizations.

The experiments target the **Raspberry Pi 4 Model B (8 GB)** with the **Broadcom BCM2711** and **quad-core 64-bit ARM Cortex-A72** processor.

> **Project-reported headline:** up to **43% improvement across five performance metrics**. The checked-in `perf` reports also provide the raw counter values shown below. The headline percentage is retained as the project's reported aggregate; it should not be interpreted as a 43% reduction in every individual metric.

---

## Overview

Computing `log₂(x)` is a common numerical operation. On constrained or embedded systems, the cost of floating-point operations, memory access, branching, and instruction execution can matter.

This project studies how the CCM approach can be adapted to an ARM system through a sequence of implementation changes:

1. Establish a conventional `log2()` baseline.
2. Implement the iterative CCM procedure using floating-point arithmetic.
3. Replace floating-point state with scaled fixed-point integers.
4. Move the logarithm constants into a predefined lookup table (LUT).
5. Apply further low-level optimizations, including loop restructuring, register hints, and ARM NEON vector loads.

The repository also includes generated ARM assembly, Linux `perf` reports, plots, and an accuracy-testing program.

## Results

The repository contains performance-counter reports captured on **10 August 2024**. The following values are copied from the baseline and final general-optimization reports.

| Metric | Baseline | Final variant | Change |
|---|---:|---:|---:|
| Page faults | 55 | 46 | 16.4% fewer |
| CPU cycles | 379,156 | 323,445 | 14.7% fewer |
| Instructions | 104,739 | 85,037 | 18.8% fewer |
| Branch misses | 2,536 | 2,010 | 20.7% fewer |
| Task clock | 1.05 ms | 0.89 ms | 15.2% lower |

**Important notes**

- Linux `perf` reports branch counts as `<not supported>` on this setup. The available counter is **branch misses**, not total branches.
- These are recorded measurements for the checked-in runs, not a controlled statistical benchmark suite. Runtime, CPU frequency, background load, kernel, compiler, and tool versions can affect results.
- The project description reports a 43% aggregate improvement across five metrics. That aggregate is not directly derivable from the five baseline-to-final rows above; use the raw reports when comparing individual metrics.
- The final source uses ARM NEON intrinsics and is intended for a compatible ARM target.

Raw reports: [baseline](stats/1_base_perf_report.txt) · [unoptimized CCM](stats/2_unoptimized_perf_report.txt) · [fixed-point](stats/3_fixed_point_arithmetic_perf_report.txt) · [predefined LUT](stats/4_defined_lut_perf_report.txt) · [general optimizations](stats/5_general_optimizations_perf_report.txt).

## Implementation stages

| Stage | Source file | What it demonstrates |
|---|---|---|
| 1. Baseline | `src/1_base.c` | Uses the C math library's `log2()` as a reference baseline. |
| 2. Unoptimized CCM | `src/2_unoptimized.c` | Iterative CCM implementation with a dynamically calculated floating-point LUT. |
| 3. Fixed-point arithmetic | `src/3_fixed_point_arithmetic.c` | Replaces floating-point intermediate state with scaled `int32_t` arithmetic. |
| 4. Predefined LUT | `src/4_defined_lut.c` | Embeds precomputed constants to avoid calculating the LUT at runtime. |
| 5. General optimizations | `src/5_general_optimizations.c` | Uses fixed-point state, ARM NEON vector loads, loop restructuring, and other low-level changes. |
| Accuracy tester | `src/accuracy_tester.c` | Compares CCM output with the standard library's `log2()` across 1,000 generated test inputs. |

### Fixed-point representation

The fixed-point implementations use:

- `K = 16`
- `SCALE_FACTOR = 2^(K-1) = 32768`

Values are represented as scaled integers. The lookup constants approximate:

`log₂(1 + 2⁻ⁱ) × 32768`

The script `scripts/gen_lut.py` prints these scaled constants for embedding in the C implementation.

## Repository structure

```text
computing_convergence_method/
├── asm/       # Generated ARM assembly for the implementation stages
├── assets/    # Plots and visual assets
├── scripts/
│   ├── gen_lut.py
│   └── run.sh # Original remote Raspberry Pi runner (machine-specific)
├── src/
│   ├── 1_base.c
│   ├── 2_unoptimized.c
│   ├── 3_fixed_point_arithmetic.c
│   ├── 4_defined_lut.c
│   ├── 5_general_optimizations.c
│   └── accuracy_tester.c
└── stats/     # Captured Linux perf reports
```

## Hardware and tools

### Target hardware

| Component | Target |
|---|---|
| Board | Raspberry Pi 4 Model B |
| Memory | 8 GB |
| SoC | Broadcom BCM2711 |
| CPU | Quad-core 64-bit ARM Cortex-A72 |
| CPU frequency | 1.8 GHz (target specification) |

### Software

- Linux on Raspberry Pi OS or another compatible ARM64 distribution
- GCC with ARM NEON intrinsic support
- GNU binutils (for assembly inspection)
- Linux `perf` (for hardware/software performance counters)
- Python 3 (for LUT generation)

## Build and run

The source files are independent experiments and each contains its own `main()`. Compile **one source file at a time**.

### 1. Clone the repository

```bash
git clone https://github.com/mayo-byte07/computing_convergence_method.git
cd computing_convergence_method
```

### 2. Build a stage

On the Raspberry Pi 4 (or a compatible ARM64 Linux machine), compile the baseline:

```bash
gcc -O3 -Wall -Wextra src/1_base.c -o base -lm
./base
```

Compile the CCM variants individually:

```bash
gcc -O3 -Wall -Wextra src/2_unoptimized.c -o ccm_unoptimized -lm
gcc -O3 -Wall -Wextra src/3_fixed_point_arithmetic.c -o ccm_fixed_point -lm
gcc -O3 -Wall -Wextra src/4_defined_lut.c -o ccm_defined_lut
```

The final implementation and accuracy tester include `arm_neon.h`, so build them on an ARM target with NEON support:

```bash
gcc -O3 -Wall -Wextra -mcpu=cortex-a72 -march=armv8-a \
  src/5_general_optimizations.c -o ccm_optimized
gcc -O3 -Wall -Wextra -mcpu=cortex-a72 -march=armv8-a \
  src/accuracy_tester.c -o accuracy_tester -lm
```

Run an executable, for example:

```bash
./ccm_unoptimized
./ccm_fixed_point
./ccm_defined_lut
./ccm_optimized
./accuracy_tester
```

> The examples above are build templates for the checked-in C files. The fixed-point examples currently use hard-coded demonstration inputs, and the final optimized program's printed demonstration output is not a general command-line interface.

### 3. Generate lookup-table constants

```bash
python3 scripts/gen_lut.py
```

The script prints the 15 scaled constants used by the 16-bit-precision lookup table.

### 4. Inspect generated assembly

Generate assembly from a source file on the target:

```bash
gcc -S -O3 -mcpu=cortex-a72 -march=armv8-a \
  src/5_general_optimizations.c -o optimized.s
```

### 5. Capture performance counters

On a Linux system with `perf` installed and permissions configured:

```bash
perf stat -r 5 ./ccm_optimized
```

For a report file:

```bash
perf stat -o optimized_perf_report.txt ./ccm_optimized
```

For a meaningful comparison, use the same device, compiler flags, input workload, and system conditions for every implementation. Run multiple repetitions and report the distribution (for example, median and range), not just one sample.

## Accuracy testing

`src/accuracy_tester.c` runs 1,000 generated inputs and compares the CCM approximation against the C math library's `log2()`. It prints each case and the mean percentage difference.

The current test generator samples values from 0 to 100. Since `log2(0)` is undefined and the percentage-difference formula divides by the reference result, values at or very near zero can make the reported percentage difference invalid or unstable. Treat the existing tester as an experimental utility rather than a complete numerical validation suite.

For stronger validation, consider:
- Excluding zero and defining the supported input domain explicitly.
- Measuring absolute error as well as relative error.
- Testing boundary values and values around powers of two.
- Using a fixed random seed for repeatable runs.
- Reporting maximum, mean, and percentile error.

## Remote benchmark script

`scripts/run.sh` is the original remote execution helper. It contains machine-specific SSH settings and paths from the original development environment. It is **not portable as committed**; edit its connection variables and verify its compile/assembly-generation steps before using it. The manual build and `perf` commands above are the portable starting point.

## Limitations and reproducibility

- The repository is an experimental implementation study, not a drop-in replacement for the standard math library.
- The source examples use hard-coded inputs and do not expose a shared library or stable public API.
- The final optimized implementation is ARM NEON-specific.
- The fixed-point format has a finite precision and range; applications must define and validate their supported input domain.
- The checked-in benchmark reports are individual historical runs. They do not establish a universal speedup on every Raspberry Pi or ARM processor.
- Some source comments and generated files reflect iterative experimentation and may not represent a polished release.

## Further reading

The repository's original in-depth project write-up is available here:

**[Computing Convergence Method — project article](https://matthewtrent.me/articles/ccm)**

## Contributing

Issues, experiments, and improvements are welcome. Useful contributions include reproducible benchmark scripts, expanded accuracy tests, clearer input-domain handling, and comparisons across ARM hardware.

## License

No license file is currently present in the repository. Unless a license is added, assume that standard copyright applies and that reuse, distribution, and modification are not automatically permitted.
