## Setup

### Simulator

- Spike ([`riscv-isa-sim `](https://github.com/riscv-software-src/riscv-isa-sim)) (ISS, CPI=1)

### Toolchains



- LLVM/Clang:
  - TODO: Version
  - Linker: lld (TODO)
  - RISC-V GCC for Headers, libc,...


### Models


- [MLPerfTiny](https://github.com/mlcommons/tiny) Benchmark

- TODO: others!

### Package Versions

- MLonMCU : default

- TFLM :  default



- Spike : default
- Spike PK : default



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes




## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | ROM read-only | ROM code | VLEN |  Kernels    | Extensions | Auto-Vectorization |
| --------------:|-----------------:| ----------------:| -------------:| --------:| ----:|  ---------- | ---------- | -------------------|
| `43849979` (0.4x) | `146704` (0.863) | `36124` (1.0) | `62772` | `76260` | 0 | Default | - | - |
| `15555116` (1.0x) | `169942` (1.0) | `36124` (1.0) | `62780` | `98026` | 0 | muRISCV-NN | - | - |
| `3495113` (4.5x) | `178286` (1.049) | `36132` (1.0) | `62804` | `106034` | 128 | muRISCV-NN | VEXT | - |
| `1605982` (9.7x) | `178286` (1.049) | `36132` (1.0) | `62804` | `106034` | 1024 | muRISCV-NN | VEXT | - |






## Original data

Click [here](Benchmarks-2024-02-06-TFLM-LLVM.csv) to download the raw files for this benchmark.