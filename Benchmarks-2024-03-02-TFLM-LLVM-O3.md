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





## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm, Flags: -O3)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `42613536` <br>( 0.4x ) | `156982` <br>( 0.892 ) | `36148` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `30264099` <br>( 0.5x ) | `173052` <br>( 0.984 ) | `36156` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `28765301` <br>( 0.5x ) | `173052` <br>( 0.984 ) | `36156` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `28061037` <br>( 0.6x ) | `173052` <br>( 0.984 ) | `36156` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `27712294` <br>( 0.6x ) | `173052` <br>( 0.984 ) | `36156` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `45607770` <br>( 0.3x ) | `173052` <br>( 0.984 ) | `36156` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `45617937` <br>( 0.3x ) | `173052` <br>( 0.984 ) | `36156` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `15645936` <br>( **Base** ) | `175930` <br>( **Base** ) | `36148` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `5422098` <br>( 2.9x ) | `194876` <br>( 1.108 ) | `36156` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4967759` <br>( 3.1x ) | `194876` <br>( 1.108 ) | `36156` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4630487` <br>( 3.4x ) | `194876` <br>( 1.108 ) | `36156` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5411336` <br>( 2.9x ) | `194876` <br>( 1.108 ) | `36156` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14394157` <br>( 1.1x ) | `194876` <br>( 1.108 ) | `36156` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14400935` <br>( 1.1x ) | `194876` <br>( 1.108 ) | `36156` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4139348` <br>( 3.8x ) | `177552` <br>( 1.009 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2878642` <br>( 5.4x ) | `177552` <br>( 1.009 ) | `36148` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2198332` <br>( 7.1x ) | `177552` <br>( 1.009 ) | `36148` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2155848` <br>( 7.3x ) | `177552` <br>( 1.009 ) | `36148` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2159237` <br>( 7.2x ) | `177552` <br>( 1.009 ) | `36148` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2162626` <br>( 7.2x ) | `177552` <br>( 1.009 ) | `36148` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `132471988` <br>( 0.4x ) | `197152` <br>( 0.942 ) | `68916` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `52716169` <br>( 1.1x ) | `215044` <br>( 1.027 ) | `68924` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `45054716` <br>( 1.3x ) | `215044` <br>( 1.027 ) | `68924` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `89137984` <br>( 0.7x ) | `215044` <br>( 1.027 ) | `68924` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `117435471` <br>( 0.5x ) | `215044` <br>( 1.027 ) | `68924` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `134757285` <br>( 0.4x ) | `215044` <br>( 1.027 ) | `68924` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `134767452` <br>( 0.4x ) | `215044` <br>( 1.027 ) | `68924` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `58314324` <br>( **Base** ) | `209358` <br>( **Base** ) | `68912` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `11909943` <br>( 4.9x ) | `231122` <br>( 1.104 ) | `68920` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `11569873` <br>( 5.0x ) | `231122` <br>( 1.104 ) | `68920` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14592770` <br>( 4.0x ) | `231122` <br>( 1.104 ) | `68920` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16161693` <br>( 3.6x ) | `231122` <br>( 1.104 ) | `68920` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16865394` <br>( 3.5x ) | `231122` <br>( 1.104 ) | `68920` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `36759082` <br>( 1.6x ) | `231122` <br>( 1.104 ) | `68920` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15298076` <br>( 3.8x ) | `211228` <br>( 1.009 ) | `68912` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9713088` <br>( 6.0x ) | `211228` <br>( 1.009 ) | `68912` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7166354` <br>( 8.1x ) | `211228` <br>( 1.009 ) | `68912` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5923778` <br>( 9.8x ) | `211228` <br>( 1.009 ) | `68912` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4998679` <br>( 11.7x ) | `211228` <br>( 1.009 ) | `68912` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4752864` <br>( 12.3x ) | `211228` <br>( 1.009 ) | `68912` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `3071225` <br>( 0.6x ) | `342862` <br>( 0.987 ) | `19384` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `816342` <br>( 2.1x ) | `346914` <br>( 0.999 ) | `19384` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `643478` <br>( 2.6x ) | `346914` <br>( 0.999 ) | `19384` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `553014` <br>( 3.1x ) | `346914` <br>( 0.999 ) | `19384` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `507782` <br>( 3.3x ) | `346914` <br>( 0.999 ) | `19384` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `485166` <br>( 3.5x ) | `346914` <br>( 0.999 ) | `19384` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `2433574` <br>( 0.7x ) | `346914` <br>( 0.999 ) | `19384` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `1693239` <br>( **Base** ) | `347344` <br>( **Base** ) | `19384` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `542096` <br>( 3.1x ) | `351986` <br>( 1.013 ) | `19384` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `455420` <br>( 3.7x ) | `351986` <br>( 1.013 ) | `19384` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `410204` <br>( 4.1x ) | `351986` <br>( 1.013 ) | `19384` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `387596` <br>( 4.4x ) | `351986` <br>( 1.013 ) | `19384` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `376292` <br>( 4.5x ) | `351986` <br>( 1.013 ) | `19384` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1358600` <br>( 1.2x ) | `351986` <br>( 1.013 ) | `19384` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `586965` <br>( 2.9x ) | `347688` <br>( 1.001 ) | `19384` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `470285` <br>( 3.6x ) | `347688` <br>( 1.001 ) | `19384` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `411945` <br>( 4.1x ) | `347688` <br>( 1.001 ) | `19384` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `383099` <br>( 4.4x ) | `347688` <br>( 1.001 ) | `19384` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `379468` <br>( 4.5x ) | `347688` <br>( 1.001 ) | `19384` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `377612` <br>( 4.5x ) | `347688` <br>( 1.001 ) | `19384` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `112276178` <br>( 0.4x ) | `430466` <br>( 0.958 ) | `134476` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `72688978` <br>( 0.6x ) | `446742` <br>( 0.994 ) | `134484` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `70412718` <br>( 0.7x ) | `446742` <br>( 0.994 ) | `134484` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `70827262` <br>( 0.7x ) | `446742` <br>( 0.994 ) | `134484` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `77512163` <br>( 0.6x ) | `446742` <br>( 0.994 ) | `134484` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `84910263` <br>( 0.6x ) | `446742` <br>( 0.994 ) | `134484` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `113660504` <br>( 0.4x ) | `446742` <br>( 0.994 ) | `134484` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `46914513` <br>( **Base** ) | `449414` <br>( **Base** ) | `134476` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `17690680` <br>( 2.7x ) | `468566` <br>( 1.043 ) | `134484` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `17234514` <br>( 2.7x ) | `468566` <br>( 1.043 ) | `134484` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `18486594` <br>( 2.5x ) | `468566` <br>( 1.043 ) | `134484` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `21830631` <br>( 2.1x ) | `468566` <br>( 1.043 ) | `134484` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `25570168` <br>( 1.8x ) | `468566` <br>( 1.043 ) | `134484` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `40402396` <br>( 1.2x ) | `468566` <br>( 1.043 ) | `134484` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13541089` <br>( 3.5x ) | `451036` <br>( 1.004 ) | `134476` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `10208473` <br>( 4.6x ) | `451036` <br>( 1.004 ) | `134476` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8912101` <br>( 5.3x ) | `451036` <br>( 1.004 ) | `134476` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8406591` <br>( 5.6x ) | `451036` <br>( 1.004 ) | `134476` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8361593` <br>( 5.6x ) | `451036` <br>( 1.004 ) | `134476` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8364982` <br>( 5.6x ) | `451036` <br>( 1.004 ) | `134476` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |







## Original data

Click [here](Benchmarks-2024-03-02-TFLM-LLVM-O3.csv) to download the raw files for this benchmark.