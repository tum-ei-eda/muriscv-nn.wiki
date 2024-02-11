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

- MLonMCU : main

- TFLM :  a549448bb234cf3fed15ad5dabf83d06f82326ce



- Spike : 0bc176b3fca43560b9e8586cdbc41cfde073e17a
- Spike PK : 7e9b671c0415dfd7b562ac934feb9380075d4aa2



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes




## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `43849979` (0.4x) | `146710` (0.863) | `36124` (1.0) | 0 | TFLM | Reference | RV32GC |  |
| `15555116` (1.0x) | `169970` (1.0) | `36124` (1.0) | 0 | muRISCV-NN | Scalar | RV32GC |  |
| `15555117` (1.0x) | `170210` (1.001) | `36124` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `15555117` (1.0x) | `170210` (1.001) | `36124` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `6656543` (2.3x) | `169584` (0.998) | `36124` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `2530451` (6.1x) | `169584` (0.998) | `36124` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `134756807` (0.4x) | `188332` (0.924) | `68892` (1.0) | 0 | TFLM | Reference | RV32GC |  |
| `58391132` (1.0x) | `203794` (1.0) | `68888` (1.0) | 0 | muRISCV-NN | Scalar | RV32GC |  |
| `58391291` (1.0x) | `204000` (1.001) | `68888` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `58391291` (1.0x) | `204000` (1.001) | `68888` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `27964207` (2.1x) | `204102` (1.002) | `68888` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `8022385` (7.3x) | `204102` (1.002) | `68888` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `3052975` (0.6x) | `342160` (0.987) | `19376` (1.0) | 0 | TFLM | Reference | RV32GC |  |
| `1846118` (1.0x) | `346742` (1.0) | `19376` (1.0) | 0 | muRISCV-NN | Scalar | RV32GC |  |
| `1846139` (1.0x) | `346858` (1.0) | `19376` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `1846139` (1.0x) | `346858` (1.0) | `19376` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `591772` (3.1x) | `346750` (1.0) | `19376` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `418324` (4.4x) | `346750` (1.0) | `19376` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `114164825` (0.4x) | `420470` (0.948) | `134452` (1.0) | 0 | TFLM | Reference | RV32GC |  |
| `46651565` (1.0x) | `443730` (1.0) | `134452` (1.0) | 0 | muRISCV-NN | Scalar | RV32GC |  |
| `46651480` (1.0x) | `443962` (1.001) | `134452` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `46651480` (1.0x) | `443962` (1.001) | `134452` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `21026824` (2.2x) | `443336` (0.999) | `134452` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `10339644` (4.5x) | `443336` (0.999) | `134452` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |






## Original data

Click [here](Benchmarks-2024-02-11-TFLM-LLVM.csv) to download the raw files for this benchmark.