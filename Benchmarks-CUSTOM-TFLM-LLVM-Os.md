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





## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm, Flags: -Os)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `39299313` <br>( 0.4x ) | `147040` <br>( 0.869 ) | `36124` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | 0 | - |
| `33496503` <br>( 0.5x ) | `152732` <br>( 0.903 ) | `36132` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `31703831` <br>( 0.5x ) | `152732` <br>( 0.903 ) | `36132` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30807495` <br>( 0.5x ) | `152732` <br>( 0.903 ) | `36132` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30359327` <br>( 0.5x ) | `152732` <br>( 0.903 ) | `36132` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30362716` <br>( 0.5x ) | `152732` <br>( 0.903 ) | `36132` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30362716` <br>( 0.5x ) | `152732` <br>( 0.903 ) | `36132` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `15089987` <br>( **Base** ) | `169180` <br>( **Base** ) | `36124` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `6142871` <br>( 2.5x ) | `179372` <br>( 1.06 ) | `36132` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5140180` <br>( 2.9x ) | `179372` <br>( 1.06 ) | `36132` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4638932` <br>( 3.3x ) | `179372` <br>( 1.06 ) | `36132` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4351601` <br>( 3.5x ) | `179372` <br>( 1.06 ) | `36132` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4351601` <br>( 3.5x ) | `179372` <br>( 1.06 ) | `36132` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4358379` <br>( 3.5x ) | `179372` <br>( 1.06 ) | `36132` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4078846` <br>( 3.7x ) | `169536` <br>( 1.002 ) | `36124` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2823868` <br>( 5.3x ) | `169536` <br>( 1.002 ) | `36124` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2146550` <br>( 7.0x ) | `169536` <br>( 1.002 ) | `36124` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2105562` <br>( 7.2x ) | `169536` <br>( 1.002 ) | `36124` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2108951` <br>( 7.2x ) | `169536` <br>( 1.002 ) | `36124` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2112340` <br>( 7.1x ) | `169536` <br>( 1.002 ) | `36124` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `121053737` <br>( 0.5x ) | `188840` <br>( 0.929 ) | `68892` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | 0 | - |
| `56889926` <br>( 1.0x ) | `194476` <br>( 0.957 ) | `68900` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `47133270` <br>( 1.2x ) | `194476` <br>( 0.957 ) | `68900` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44786366` <br>( 1.3x ) | `194476` <br>( 0.957 ) | `68900` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44352562` <br>( 1.3x ) | `194476` <br>( 0.957 ) | `68900` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44355951` <br>( 1.3x ) | `194476` <br>( 0.957 ) | `68900` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44355951` <br>( 1.3x ) | `194476` <br>( 0.957 ) | `68900` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `56368693` <br>( **Base** ) | `203198` <br>( **Base** ) | `68888` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `26157077` <br>( 2.2x ) | `213618` <br>( 1.051 ) | `68896` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `18292290` <br>( 3.1x ) | `213618` <br>( 1.051 ) | `68896` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14605754` <br>( 3.9x ) | `213618` <br>( 1.051 ) | `68896` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `12929715` <br>( 4.4x ) | `213618` <br>( 1.051 ) | `68896` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `12110515` <br>( 4.7x ) | `213618` <br>( 1.051 ) | `68896` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `11502893` <br>( 4.9x ) | `213618` <br>( 1.051 ) | `68896` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15254126` <br>( 3.7x ) | `204270` <br>( 1.005 ) | `68888` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9670930` <br>( 5.8x ) | `204270` <br>( 1.005 ) | `68888` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7125092` <br>( 7.9x ) | `204270` <br>( 1.005 ) | `68888` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5882964` <br>( 9.6x ) | `204270` <br>( 1.005 ) | `68888` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4958089` <br>( 11.4x ) | `204270` <br>( 1.005 ) | `68888` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4712386` <br>( 12.0x ) | `204270` <br>( 1.005 ) | `68888` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2804288` <br>( 0.6x ) | `342396` <br>( 0.988 ) | `19376` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | 0 | - |
| `898428` <br>( 1.9x ) | `344096` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `668156` <br>( 2.5x ) | `344096` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `553020` <br>( 3.1x ) | `344096` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `495452` <br>( 3.4x ) | `344096` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `466668` <br>( 3.6x ) | `344096` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `463084` <br>( 3.7x ) | `344096` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `1693692` <br>( **Base** ) | `346606` <br>( **Base** ) | `19376` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `598024` <br>( 2.8x ) | `349842` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `484104` <br>( 3.5x ) | `349842` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `427144` <br>( 4.0x ) | `349842` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `398664` <br>( 4.2x ) | `349842` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `384424` <br>( 4.4x ) | `349842` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `382640` <br>( 4.4x ) | `349842` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `595027` <br>( 2.8x ) | `347268` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `478347` <br>( 3.5x ) | `347268` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `420007` <br>( 4.0x ) | `347268` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `391161` <br>( 4.3x ) | `347268` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `387530` <br>( 4.4x ) | `347268` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `385674` <br>( 4.4x ) | `347268` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `103598496` <br>( 0.4x ) | `420802` <br>( 0.95 ) | `134452` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | 0 | - |
| `72373406` <br>( 0.6x ) | `426442` <br>( 0.963 ) | `134460` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `67211998` <br>( 0.7x ) | `426442` <br>( 0.963 ) | `134460` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `64760318` <br>( 0.7x ) | `426442` <br>( 0.963 ) | `134460` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `63728014` <br>( 0.7x ) | `426442` <br>( 0.963 ) | `134460` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `63312019` <br>( 0.7x ) | `426442` <br>( 0.963 ) | `134460` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `63279735` <br>( 0.7x ) | `426442` <br>( 0.963 ) | `134460` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `45201423` <br>( **Base** ) | `442944` <br>( **Base** ) | `134452` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `19579538` <br>( 2.3x ) | `453082` <br>( 1.023 ) | `134460` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16713138` <br>( 2.7x ) | `453082` <br>( 1.023 ) | `134460` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15339954` <br>( 2.9x ) | `453082` <br>( 1.023 ) | `134460` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14839103` <br>( 3.0x ) | `453082` <br>( 1.023 ) | `134460` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14632583` <br>( 3.1x ) | `453082` <br>( 1.023 ) | `134460` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14621925` <br>( 3.1x ) | `453082` <br>( 1.023 ) | `134460` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13374433` <br>( 3.4x ) | `443298` <br>( 1.001 ) | `134452` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `10053433` <br>( 4.5x ) | `443298` <br>( 1.001 ) | `134452` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8762005` <br>( 5.2x ) | `443298` <br>( 1.001 ) | `134452` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8258015` <br>( 5.5x ) | `443298` <br>( 1.001 ) | `134452` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8213635` <br>( 5.5x ) | `443298` <br>( 1.001 ) | `134452` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8217024` <br>( 5.5x ) | `443298` <br>( 1.001 ) | `134452` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |







## Original data

Click [here](Benchmarks-CUSTOM-TFLM-LLVM-Os.csv) to download the raw files for this benchmark.