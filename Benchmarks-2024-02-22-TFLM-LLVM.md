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

- TFLM :  main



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
| `43849979` <br>( 0.4x ) | `146710` <br>( 0.863 ) | `36124` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `34194781` <br>( 0.5x ) | `152484` <br>( 0.897 ) | `36132` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `31057605` <br>( 0.5x ) | `152484` <br>( 0.897 ) | `36132` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `31064383` <br>( 0.5x ) | `152484` <br>( 0.897 ) | `36132` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `15553945` <br>( **Base** ) | `169998` <br>( **Base** ) | `36124` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `6139966` <br>( 2.5x ) | `181260` <br>( 1.066 ) | `36132` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `4316927` <br>( 3.6x ) | `181260` <br>( 1.066 ) | `36132` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `4323705` <br>( 3.6x ) | `181260` <br>( 1.066 ) | `36132` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `4382758` <br>( 3.5x ) | `170064` <br>( 1.0 ) | `36124` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `2399230` <br>( 6.5x ) | `170064` <br>( 1.0 ) | `36124` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `2406008` <br>( 6.5x ) | `170064` <br>( 1.0 ) | `36124` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `134756807` <br>( 0.4x ) | `188332` <br>( 0.924 ) | `68892` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `58895120` <br>( 1.0x ) | `194258` <br>( 0.953 ) | `68900` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `46357756` <br>( 1.3x ) | `194258` <br>( 0.953 ) | `68900` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `46364534` <br>( 1.3x ) | `194258` <br>( 0.953 ) | `68900` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `58388361` <br>( **Base** ) | `203824` <br>( **Base** ) | `68888` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `28231465` <br>( 2.1x ) | `215534` <br>( 1.057 ) | `68896` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `13681070` <br>( 4.3x ) | `215534` <br>( 1.057 ) | `68896` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `12110888` <br>( 4.8x ) | `215534` <br>( 1.057 ) | `68896` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `15880816` <br>( 3.7x ) | `204580` <br>( 1.004 ) | `68888` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `6506518` <br>( 9.0x ) | `204580` <br>( 1.004 ) | `68888` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `5335604` <br>( 10.9x ) | `204580` <br>( 1.004 ) | `68888` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `3052975` <br>( 0.5x ) | `342160` <br>( 0.986 ) | `19376` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `895486` <br>( 1.9x ) | `343940` <br>( 0.991 ) | `19376` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `492510` <br>( 3.4x ) | `343940` <br>( 0.991 ) | `19376` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `460142` <br>( 3.6x ) | `343940` <br>( 0.991 ) | `19376` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `1676686` <br>( **Base** ) | `346982` <br>( **Base** ) | `19376` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `578110` <br>( 2.9x ) | `350516` <br>( 1.01 ) | `19376` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `378750` <br>( 4.4x ) | `350516` <br>( 1.01 ) | `19376` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `362726` <br>( 4.6x ) | `350516` <br>( 1.01 ) | `19376` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `571020` <br>( 2.9x ) | `347474` <br>( 1.001 ) | `19376` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `367154` <br>( 4.6x ) | `347474` <br>( 1.001 ) | `19376` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `361667` <br>( 4.6x ) | `347474` <br>( 1.001 ) | `19376` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `114164825` <br>( 0.4x ) | `420470` <br>( 0.948 ) | `134452` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `72029724` <br>( 0.6x ) | `426196` <br>( 0.96 ) | `134460` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `63384332` <br>( 0.7x ) | `426196` <br>( 0.96 ) | `134460` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `62939442` <br>( 0.7x ) | `426196` <br>( 0.96 ) | `134460` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `46648295` <br>( **Base** ) | `443758` <br>( **Base** ) | `134452` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `19561436` <br>( 2.4x ) | `454956` <br>( 1.025 ) | `134460` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14765705` <br>( 3.2x ) | `454956` <br>( 1.025 ) | `134460` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14548527` <br>( 3.2x ) | `454956` <br>( 1.025 ) | `134460` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14562635` <br>( 3.2x ) | `443816` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `9428095` <br>( 4.9x ) | `443816` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `9386483` <br>( 5.0x ) | `443816` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |






## Original data

Click [here](Benchmarks-2024-02-22-TFLM-LLVM.csv) to download the raw files for this benchmark.