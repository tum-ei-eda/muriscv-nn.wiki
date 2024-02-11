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
| `43849979` (1.0x) | `146710` (0.999) | `36124` (1.0) | 0 | TFLM | Reference | RV32GC |  |
| `43849979` (1.0x) | `146790` (1.0) | `36124` (1.0) | 128 | TFLM | Reference | RV32GCV |  |
| `34194781` (1.3x) | `152484` (1.039) | `36132` (1.0) | 128 | TFLM | Reference | RV32GCV |  |
| `43849979` (1.0x) | `146790` (1.0) | `36124` (1.0) | 1024 | TFLM | Reference | RV32GCV |  |
| `31057605` (1.4x) | `152484` (1.039) | `36132` (1.0) | 1024 | TFLM | Reference | RV32GCV |  |
| `15555116` (2.8x) | `169970` (1.158) | `36124` (1.0) | 0 | muRISCV-NN | Scalar | RV32GC |  |
| `15555117` (2.8x) | `170210` (1.16) | `36124` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `6141153` (7.1x) | `181156` (1.234) | `36132` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `15555117` (2.8x) | `170210` (1.16) | `36124` (1.0) | 1024 | muRISCV-NN | Scalar | RV32GCV |  |
| `4318114` (10.2x) | `181156` (1.234) | `36132` (1.0) | 1024 | muRISCV-NN | Scalar | RV32GCV |  |
| `6656543` (6.6x) | `169584` (1.155) | `36124` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `6661716` (6.6x) | `178666` (1.217) | `36132` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `2530451` (17.3x) | `169584` (1.155) | `36124` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |
| `2538793` (17.3x) | `178666` (1.217) | `36132` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `134756807` (1.0x) | `188332` (1.0) | `68892` (1.0) | 0 | TFLM | Reference | RV32GC |  |
| `134755993` (1.0x) | `188422` (1.0) | `68892` (1.0) | 128 | TFLM | Reference | RV32GCV |  |
| `58895120` (2.3x) | `194258` (1.031) | `68900` (1.0) | 128 | TFLM | Reference | RV32GCV |  |
| `134755993` (1.0x) | `188422` (1.0) | `68892` (1.0) | 1024 | TFLM | Reference | RV32GCV |  |
| `46357756` (2.9x) | `194258` (1.031) | `68900` (1.0) | 1024 | TFLM | Reference | RV32GCV |  |
| `58391132` (2.3x) | `203794` (1.082) | `68888` (1.0) | 0 | muRISCV-NN | Scalar | RV32GC |  |
| `58391291` (2.3x) | `204000` (1.083) | `68888` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `28233936` (4.8x) | `215430` (1.143) | `68896` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `58391291` (2.3x) | `204000` (1.083) | `68888` (1.0) | 1024 | muRISCV-NN | Scalar | RV32GCV |  |
| `13683415` (9.8x) | `215430` (1.143) | `68896` (1.0) | 1024 | muRISCV-NN | Scalar | RV32GCV |  |
| `27964207` (4.8x) | `204102` (1.083) | `68888` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `27962961` (4.8x) | `213360` (1.132) | `68896` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `8022385` (16.8x) | `204102` (1.083) | `68888` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |
| `8024308` (16.8x) | `213360` (1.132) | `68896` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `3052975` (1.0x) | `342160` (1.0) | `19376` (1.0) | 0 | TFLM | Reference | RV32GC |  |
| `3052964` (1.0x) | `342228` (1.0) | `19376` (1.0) | 128 | TFLM | Reference | RV32GCV |  |
| `895486` (3.4x) | `343940` (1.005) | `19376` (1.0) | 128 | TFLM | Reference | RV32GCV |  |
| `3052964` (1.0x) | `342228` (1.0) | `19376` (1.0) | 1024 | TFLM | Reference | RV32GCV |  |
| `492510` (6.2x) | `343940` (1.005) | `19376` (1.0) | 1024 | TFLM | Reference | RV32GCV |  |
| `1846118` (1.7x) | `346742` (1.013) | `19376` (1.0) | 0 | muRISCV-NN | Scalar | RV32GC |  |
| `1846139` (1.7x) | `346858` (1.014) | `19376` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `620218` (4.9x) | `350290` (1.024) | `19376` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `1846139` (1.7x) | `346858` (1.014) | `19376` (1.0) | 1024 | muRISCV-NN | Scalar | RV32GCV |  |
| `387846` (7.9x) | `350290` (1.024) | `19376` (1.0) | 1024 | muRISCV-NN | Scalar | RV32GCV |  |
| `591772` (5.2x) | `346750` (1.013) | `19376` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `591773` (5.2x) | `348972` (1.02) | `19376` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `418324` (7.3x) | `346750` (1.013) | `19376` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |
| `418325` (7.3x) | `348972` (1.02) | `19376` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `114164825` (1.0x) | `420470` (1.0) | `134452` (1.0) | 0 | TFLM | Reference | RV32GC |  |
| `114164773` (1.0x) | `420558` (1.0) | `134452` (1.0) | 128 | TFLM | Reference | RV32GCV |  |
| `72029724` (1.6x) | `426196` (1.013) | `134460` (1.0) | 128 | TFLM | Reference | RV32GCV |  |
| `114164773` (1.0x) | `420558` (1.0) | `134452` (1.0) | 1024 | TFLM | Reference | RV32GCV |  |
| `63384332` (1.8x) | `426196` (1.013) | `134460` (1.0) | 1024 | TFLM | Reference | RV32GCV |  |
| `46651565` (2.4x) | `443730` (1.055) | `134452` (1.0) | 0 | muRISCV-NN | Scalar | RV32GC |  |
| `46651480` (2.4x) | `443962` (1.056) | `134452` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `19564767` (5.8x) | `454852` (1.082) | `134460` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `46651480` (2.4x) | `443962` (1.056) | `134452` (1.0) | 1024 | muRISCV-NN | Scalar | RV32GCV |  |
| `14769036` (7.7x) | `454852` (1.082) | `134460` (1.0) | 1024 | muRISCV-NN | Scalar | RV32GCV |  |
| `21026824` (5.4x) | `443336` (1.054) | `134452` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `21031934` (5.4x) | `452362` (1.076) | `134460` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `10339644` (11.0x) | `443336` (1.054) | `134452` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |
| `10348143` (11.0x) | `452362` (1.076) | `134460` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |






## Original data

Click [here](Benchmarks-2024-02-11-TFLM-LLVM.csv) to download the raw files for this benchmark.