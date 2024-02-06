## Setup

### Simulator

- Spike ([`riscv-isa-sim `](https://github.com/riscv-software-src/riscv-isa-sim)) (ISS, CPI=1)

### Toolchains

- **Scalar:** Self compiled on `master` branch of [riscv-gnu-toolchain](https://github.com/riscv-collab/riscv-gnu-toolchain)
- **Packed:** Self compiled using patches found in https://github.com/riscv-collab/riscv-gcc/pull/258 and https://github.com/riscvarchive/riscv-binutils-gdb/pull/257
- **Vector:** Self compiled using this working-branch: [`riscv-gcc-rvv-next`](https://github.com/riscv-collab/riscv-gcc/tree/riscv-gcc-rvv-next)

### Models

- [MLPerfTiny](https://github.com/mlcommons/tiny) Benchmark

### Package Versions

- MLonMCU : main
- TFLM :  main
- TVM :  Nightly Pre-Build 
- Spike : 0bc176b3fca43560b9e8586cdbc41cfde073e17a
- Spike PK : 7e9b671c0415dfd7b562ac934feb9380075d4aa2


### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes




## Results (Framework: tflm, Toolchain: llvm, Backend: tflmi)


### Anomaly Detection (`toycar`)

|  Cycles   | Cycles(Relative) | Total ROM | Total ROM(Relative) | Total RAM | Total RAM(Relative) | ROM read-only | ROM code | VLEN |  Kernels    | Extensions |
| --------- | ---------------- |---------- | ------------------- |---------- | ------------------- | ------------- | -------- | ---- |  ---------- | ---------- |
| 3052974 | 1.654 | 342122 | 0.987 | 19376 | 1.0 | 279972 | 56642 | 0 | Default | - |
| 1846115 | 1.0 | 346714 | 1.0 | 19376 | 1.0 | 279972 | 60762 | 0 | muRISCV-NN | - |
| 448348 | 0.243 | 348562 | 1.005 | 19376 | 1.0 | 279996 | 62470 | 128 | muRISCV-NN | VEXT |
| 377684 | 0.205 | 348562 | 1.005 | 19376 | 1.0 | 279996 | 62470 | 1024 | muRISCV-NN | VEXT |






## Original data

Click [here](Benchmarks-2024-02-06-TFLM-LLVM.csv) to download the raw files for this benchmark.