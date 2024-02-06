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


### Audio Wake Words (`aww`)

|  Cycles   | Cycles(Relative) | Total ROM | Total ROM(Relative) | Total RAM | Total RAM(Relative) | ROM read-only | ROM code | VLEN |  Kernels    | Extensions |
| --------- | ---------------- |---------- | ------------------- |---------- | ------------------- | ------------- | -------- | ---- |  ---------- | ---------- |
| 43849979 | 2.819 | 146704 | 0.863 | 36124 | 1.0 | 62772 | 76260 | 0 | Default | - |
| 15555116 | 1.0 | 169942 | 1.0 | 36124 | 1.0 | 62780 | 98026 | 0 | muRISCV-NN | - |
| 3495113 | 0.225 | 178286 | 1.049 | 36132 | 1.0 | 62804 | 106034 | 128 | muRISCV-NN | VEXT |
| 1605982 | 0.103 | 178286 | 1.049 | 36132 | 1.0 | 62804 | 106034 | 1024 | muRISCV-NN | VEXT |


### Image Classification (`resnet`)

|  Cycles   | Cycles(Relative) | Total ROM | Total ROM(Relative) | Total RAM | Total RAM(Relative) | ROM read-only | ROM code | VLEN |  Kernels    | Extensions |
| --------- | ---------------- |---------- | ------------------- |---------- | ------------------- | ------------- | -------- | ---- |  ---------- | ---------- |
| 134756807 | 2.308 | 188318 | 0.924 | 68892 | 1.0 | 101612 | 78702 | 0 | Default | - |
| 58391163 | 1.0 | 203766 | 1.0 | 68888 | 1.0 | 101612 | 93030 | 0 | muRISCV-NN | - |
| 12970171 | 0.222 | 212976 | 1.045 | 68896 | 1.0 | 101628 | 101908 | 128 | muRISCV-NN | VEXT |
| 4607998 | 0.079 | 212976 | 1.045 | 68896 | 1.0 | 101628 | 101908 | 1024 | muRISCV-NN | VEXT |


### Anomaly Detection (`toycar`)

|  Cycles   | Cycles(Relative) | Total ROM | Total ROM(Relative) | Total RAM | Total RAM(Relative) | ROM read-only | ROM code | VLEN |  Kernels    | Extensions |
| --------- | ---------------- |---------- | ------------------- |---------- | ------------------- | ------------- | -------- | ---- |  ---------- | ---------- |
| 3052974 | 1.654 | 342122 | 0.987 | 19376 | 1.0 | 279972 | 56642 | 0 | Default | - |
| 1846115 | 1.0 | 346714 | 1.0 | 19376 | 1.0 | 279972 | 60762 | 0 | muRISCV-NN | - |
| 448348 | 0.243 | 348562 | 1.005 | 19376 | 1.0 | 279996 | 62470 | 128 | muRISCV-NN | VEXT |
| 377684 | 0.205 | 348562 | 1.005 | 19376 | 1.0 | 279996 | 62470 | 1024 | muRISCV-NN | VEXT |


### Visual Wake Words (`vww`)

|  Cycles   | Cycles(Relative) | Total ROM | Total ROM(Relative) | Total RAM | Total RAM(Relative) | ROM read-only | ROM code | VLEN |  Kernels    | Extensions |
| --------- | ---------------- |---------- | ------------------- |---------- | ------------------- | ------------- | -------- | ---- |  ---------- | ---------- |
| 114164825 | 2.447 | 420464 | 0.948 | 134452 | 1.0 | 336412 | 76368 | 0 | Default | - |
| 46651549 | 1.0 | 443702 | 1.0 | 134452 | 1.0 | 336420 | 98134 | 0 | muRISCV-NN | - |
| 11556382 | 0.248 | 451982 | 1.019 | 134460 | 1.0 | 336436 | 106086 | 128 | muRISCV-NN | VEXT |
| 6770415 | 0.145 | 451982 | 1.019 | 134460 | 1.0 | 336436 | 106086 | 1024 | muRISCV-NN | VEXT |






## Original data

Click [here](Benchmarks-2024-02-06-TFLM-LLVM.csv) to download the raw files for this benchmark.