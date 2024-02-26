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
| `43849979` <br>( 0.4x ) | `146710` <br>( 0.865 ) | `36124` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `34194781` <br>( 0.5x ) | `152484` <br>( 0.899 ) | `36132` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `32402109` <br>( 0.5x ) | `152484` <br>( 0.899 ) | `36132` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | Loop+SLP |
| `31505773` <br>( 0.5x ) | `152484` <br>( 0.899 ) | `36132` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | Loop+SLP |
| `31057605` <br>( 0.5x ) | `152484` <br>( 0.899 ) | `36132` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `31060994` <br>( 0.5x ) | `152484` <br>( 0.899 ) | `36132` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | Loop+SLP |
| `31064383` <br>( 0.5x ) | `152484` <br>( 0.899 ) | `36132` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `15553948` <br>( **Base** ) | `169550` <br>( **Base** ) | `36124` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `6139969` <br>( 2.5x ) | `180562` <br>( 1.065 ) | `36132` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5121381` <br>( 3.0x ) | `180562` <br>( 1.065 ) | `36132` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `4612197` <br>( 3.4x ) | `180562` <br>( 1.065 ) | `36132` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `4316930` <br>( 3.6x ) | `180562` <br>( 1.065 ) | `36132` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `4320319` <br>( 3.6x ) | `180562` <br>( 1.065 ) | `36132` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `4323708` <br>( 3.6x ) | `180562` <br>( 1.065 ) | `36132` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `4124842` <br>( 3.8x ) | `169736` <br>( 1.001 ) | `36124` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `2864120` <br>( 5.4x ) | `169736` <br>( 1.001 ) | `36124` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | - |
| `2183802` <br>( 7.1x ) | `169736` <br>( 1.001 ) | `36124` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | - |
| `2141314` <br>( 7.3x ) | `169736` <br>( 1.001 ) | `36124` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `2144703` <br>( 7.3x ) | `169736` <br>( 1.001 ) | `36124` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | - |
| `2148092` <br>( 7.2x ) | `169736` <br>( 1.001 ) | `36124` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `134756807` <br>( 0.4x ) | `188332` <br>( 0.926 ) | `68892` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `58895120` <br>( 1.0x ) | `194258` <br>( 0.955 ) | `68900` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `49138464` <br>( 1.2x ) | `194258` <br>( 0.955 ) | `68900` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | Loop+SLP |
| `46791560` <br>( 1.2x ) | `194258` <br>( 0.955 ) | `68900` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | Loop+SLP |
| `46357756` <br>( 1.3x ) | `194258` <br>( 0.955 ) | `68900` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `46361145` <br>( 1.3x ) | `194258` <br>( 0.955 ) | `68900` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | Loop+SLP |
| `46364534` <br>( 1.3x ) | `194258` <br>( 0.955 ) | `68900` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `58393682` <br>( **Base** ) | `203380` <br>( **Base** ) | `68888` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `28246841` <br>( 2.1x ) | `214840` <br>( 1.056 ) | `68896` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `19595597` <br>( 3.0x ) | `214840` <br>( 1.056 ) | `68896` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `15540421` <br>( 3.8x ) | `214840` <br>( 1.056 ) | `68896` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `13696446` <br>( 4.3x ) | `214840` <br>( 1.056 ) | `68896` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `12798715` <br>( 4.6x ) | `214840` <br>( 1.056 ) | `68896` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `12126264` <br>( 4.8x ) | `214840` <br>( 1.056 ) | `68896` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `15321692` <br>( 3.8x ) | `204252` <br>( 1.004 ) | `68888` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `9736704` <br>( 6.0x ) | `204252` <br>( 1.004 ) | `68888` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | - |
| `7189970` <br>( 8.1x ) | `204252` <br>( 1.004 ) | `68888` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | - |
| `5947394` <br>( 9.8x ) | `204252` <br>( 1.004 ) | `68888` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `5022295` <br>( 11.6x ) | `204252` <br>( 1.004 ) | `68888` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | - |
| `4776480` <br>( 12.2x ) | `204252` <br>( 1.004 ) | `68888` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `3052975` <br>( 0.5x ) | `342160` <br>( 0.988 ) | `19376` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `895486` <br>( 1.9x ) | `343940` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `665214` <br>( 2.5x ) | `343940` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | Loop+SLP |
| `550078` <br>( 3.0x ) | `343940` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | Loop+SLP |
| `492510` <br>( 3.4x ) | `343940` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `463726` <br>( 3.6x ) | `343940` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | Loop+SLP |
| `460142` <br>( 3.6x ) | `343940` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `1676718` <br>( **Base** ) | `346374` <br>( **Base** ) | `19376` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `578148` <br>( 2.9x ) | `349656` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `464228` <br>( 3.6x ) | `349656` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `407268` <br>( 4.1x ) | `349656` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `378788` <br>( 4.4x ) | `349656` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `364548` <br>( 4.6x ) | `349656` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `362764` <br>( 4.6x ) | `349656` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `571060` <br>( 2.9x ) | `346982` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `454380` <br>( 3.7x ) | `346982` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | - |
| `396040` <br>( 4.2x ) | `346982` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | - |
| `367194` <br>( 4.6x ) | `346982` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `363563` <br>( 4.6x ) | `346982` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | - |
| `361707` <br>( 4.6x ) | `346982` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `114164825` <br>( 0.4x ) | `420470` <br>( 0.948 ) | `134452` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `72029724` <br>( 0.6x ) | `426196` <br>( 0.961 ) | `134460` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `66868316` <br>( 0.7x ) | `426196` <br>( 0.961 ) | `134460` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | Loop+SLP |
| `64416636` <br>( 0.7x ) | `426196` <br>( 0.961 ) | `134460` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | Loop+SLP |
| `63384332` <br>( 0.7x ) | `426196` <br>( 0.961 ) | `134460` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `62968337` <br>( 0.7x ) | `426196` <br>( 0.961 ) | `134460` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | Loop+SLP |
| `62939442` <br>( 0.7x ) | `426196` <br>( 0.961 ) | `134460` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `46648145` <br>( **Base** ) | `443316` <br>( **Base** ) | `134452` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `19561421` <br>( 2.4x ) | `454260` <br>( 1.025 ) | `134460` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16658157` <br>( 2.8x ) | `454260` <br>( 1.025 ) | `134460` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `15266541` <br>( 3.1x ) | `454260` <br>( 1.025 ) | `134460` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14765690` <br>( 3.2x ) | `454260` <br>( 1.025 ) | `134460` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14562559` <br>( 3.2x ) | `454260` <br>( 1.025 ) | `134460` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14548512` <br>( 3.2x ) | `454260` <br>( 1.025 ) | `134460` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `13637449` <br>( 3.4x ) | `443490` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `10304809` <br>( 4.5x ) | `443490` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | - |
| `9008425` <br>( 5.2x ) | `443490` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | - |
| `8502909` <br>( 5.5x ) | `443490` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `8457908` <br>( 5.5x ) | `443490` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | - |
| `8461297` <br>( 5.5x ) | `443490` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |






## Original data

Click [here](Benchmarks-2024-02-26-TFLM-LLVM.csv) to download the raw files for this benchmark.