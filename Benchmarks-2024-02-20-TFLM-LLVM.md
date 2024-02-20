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
| `43849979` <br>( 0.4x ) | `146710` <br>( 0.864 ) | `36124` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `34194781` <br>( 0.5x ) | `152484` <br>( 0.898 ) | `36132` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `31057605` <br>( 0.5x ) | `152484` <br>( 0.898 ) | `36132` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `15553915` <br>( **Base** ) | `169764` <br>( **Base** ) | `36124` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `6139962` <br>( 2.5x ) | `181040` <br>( 1.066 ) | `36132` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `4316923` <br>( 3.6x ) | `181040` <br>( 1.066 ) | `36132` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `6655337` <br>( 2.3x ) | `169342` <br>( 0.998 ) | `36124` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `2529245` <br>( 6.1x ) | `169342` <br>( 0.998 ) | `36124` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `134756807` <br>( 0.4x ) | `188332` <br>( 0.925 ) | `68892` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `58895120` <br>( 1.0x ) | `194258` <br>( 0.954 ) | `68900` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `46357756` <br>( 1.3x ) | `194258` <br>( 0.954 ) | `68900` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `58389211` <br>( **Base** ) | `203590` <br>( **Base** ) | `68888` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `28236740` <br>( 2.1x ) | `215314` <br>( 1.058 ) | `68896` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `13686219` <br>( 4.3x ) | `215314` <br>( 1.058 ) | `68896` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `27961963` <br>( 2.1x ) | `203862` <br>( 1.001 ) | `68888` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `8020141` <br>( 7.3x ) | `203862` <br>( 1.001 ) | `68888` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `3052975` <br>( 0.6x ) | `342160` <br>( 0.987 ) | `19376` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `895486` <br>( 2.1x ) | `343940` <br>( 0.992 ) | `19376` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `492510` <br>( 3.7x ) | `343940` <br>( 0.992 ) | `19376` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `1846118` <br>( **Base** ) | `346748` <br>( **Base** ) | `19376` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `620218` <br>( 3.0x ) | `350296` <br>( 1.01 ) | `19376` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `387846` <br>( 4.8x ) | `350296` <br>( 1.01 ) | `19376` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `591777` <br>( 3.1x ) | `346756` <br>( 1.0 ) | `19376` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `418329` <br>( 4.4x ) | `346756` <br>( 1.0 ) | `19376` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `114164825` <br>( 0.4x ) | `420470` <br>( 0.948 ) | `134452` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `72029724` <br>( 0.6x ) | `426196` <br>( 0.961 ) | `134460` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `63384332` <br>( 0.7x ) | `426196` <br>( 0.961 ) | `134460` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `46648207` <br>( **Base** ) | `443524` <br>( **Base** ) | `134452` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `19561414` <br>( 2.4x ) | `454736` <br>( 1.025 ) | `134460` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14765683` <br>( 3.2x ) | `454736` <br>( 1.025 ) | `134460` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `21023473` <br>( 2.2x ) | `443094` <br>( 0.999 ) | `134452` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `10336293` <br>( 4.5x ) | `443094` <br>( 0.999 ) | `134452` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |






## Original data

Click [here](Benchmarks-2024-02-20-TFLM-LLVM.csv) to download the raw files for this benchmark.