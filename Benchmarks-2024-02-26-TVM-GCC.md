## Setup

### Simulator


- Spike ([`riscv-isa-sim `](https://github.com/riscv-software-src/riscv-isa-sim)) (ISS, CPI=1)


### Toolchains


- RISC-V GCC:
  - **Scalar:** TODO: version & url
  - **Vector:** TODO: version & url
  - **Packed:** Self compiled using patches found in https://github.com/riscv-collab/riscv-gcc/pull/258 and https://github.com/riscvarchive/riscv-binutils-gdb/pull/257



### Models


- [MLPerfTiny](https://github.com/mlcommons/tiny) Benchmark

- TODO: others!

### Package Versions

- MLonMCU : main


- TVM :  Nightly Pre-Build 


- Spike : 0bc176b3fca43560b9e8586cdbc41cfde073e17a
- Spike PK : 7e9b671c0415dfd7b562ac934feb9380075d4aa2



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes




## Results (Framework: tvm, Backend: tvmaot, Toolchain: gcc)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `31536718` <br>( 0.5x ) | `107754` <br>( 1.266 ) | `59536` <br>( 3.097 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `29578962` <br>( 0.6x ) | `101832` <br>( 1.197 ) | `59536` <br>( 3.097 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `15873108` <br>( 1.1x ) | `101286` <br>( 1.19 ) | `51364` <br>( 2.672 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `29574349` <br>( 0.6x ) | `101974` <br>( 1.198 ) | `59536` <br>( 3.097 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.266 ) | `59536` <br>( 3.097 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.266 ) | `59536` <br>( 3.097 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.266 ) | `59536` <br>( 3.097 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.266 ) | `59536` <br>( 3.097 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.266 ) | `59536` <br>( 3.097 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.266 ) | `59536` <br>( 3.097 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `29578958` <br>( 0.6x ) | `101832` <br>( 1.197 ) | `59536` <br>( 3.097 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `29578958` <br>( 0.6x ) | `101832` <br>( 1.197 ) | `59536` <br>( 3.097 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `29578958` <br>( 0.6x ) | `101832` <br>( 1.197 ) | `59536` <br>( 3.097 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `29578958` <br>( 0.6x ) | `101832` <br>( 1.197 ) | `59536` <br>( 3.097 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `29578958` <br>( 0.6x ) | `101832` <br>( 1.197 ) | `59536` <br>( 3.097 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `29578958` <br>( 0.6x ) | `101832` <br>( 1.197 ) | `59536` <br>( 3.097 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `15873104` <br>( 1.1x ) | `101288` <br>( 1.19 ) | `51364` <br>( 2.672 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15873104` <br>( 1.1x ) | `101286` <br>( 1.19 ) | `51364` <br>( 2.672 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15873104` <br>( 1.1x ) | `101286` <br>( 1.19 ) | `51364` <br>( 2.672 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15873104` <br>( 1.1x ) | `101286` <br>( 1.19 ) | `51364` <br>( 2.672 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15873104` <br>( 1.1x ) | `101286` <br>( 1.19 ) | `51364` <br>( 2.672 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15873104` <br>( 1.1x ) | `101286` <br>( 1.19 ) | `51364` <br>( 2.672 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `29574345` <br>( 0.6x ) | `101974` <br>( 1.198 ) | `59536` <br>( 3.097 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `29574345` <br>( 0.6x ) | `101974` <br>( 1.198 ) | `59536` <br>( 3.097 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `29574345` <br>( 0.6x ) | `101974` <br>( 1.198 ) | `59536` <br>( 3.097 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `29574345` <br>( 0.6x ) | `101974` <br>( 1.198 ) | `59536` <br>( 3.097 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `29574345` <br>( 0.6x ) | `101974` <br>( 1.198 ) | `59536` <br>( 3.097 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `29574345` <br>( 0.6x ) | `101974` <br>( 1.198 ) | `59536` <br>( 3.097 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `28034895` <br>( 0.6x ) | `119608` <br>( 1.406 ) | `59484` <br>( 3.094 ) | 0 |  NCHW | TVM | Fallback | RV32GCP | - |
| `26289773` <br>( 0.6x ) | `113910` <br>( 1.339 ) | `59484` <br>( 3.094 ) | 0 |  NHWC | TVM | Fallback | RV32GCP | - |
| `12897999` <br>( 1.3x ) | `113210` <br>( 1.331 ) | `51312` <br>( 2.669 ) | 0 |  NCHW | TVM | Autotuned | RV32GCP | - |
| `26285154` <br>( 0.6x ) | `114032` <br>( 1.34 ) | `59484` <br>( 3.094 ) | 0 |  NHWC | TVM | Autotuned | RV32GCP | - |
| `16859464` <br>( **Base** ) | `85086` <br>( **Base** ) | `19224` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `16859464` <br>( 1.0x ) | `85086` <br>( 1.0 ) | `19224` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16859464` <br>( 1.0x ) | `85086` <br>( 1.0 ) | `19224` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16859464` <br>( 1.0x ) | `85086` <br>( 1.0 ) | `19224` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16859464` <br>( 1.0x ) | `85086` <br>( 1.0 ) | `19224` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16859464` <br>( 1.0x ) | `85086` <br>( 1.0 ) | `19224` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16859464` <br>( 1.0x ) | `85086` <br>( 1.0 ) | `19224` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5986503` <br>( 2.8x ) | `86222` <br>( 1.013 ) | `23688` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `4841391` <br>( 3.5x ) | `86222` <br>( 1.013 ) | `23688` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `4273727` <br>( 3.9x ) | `86222` <br>( 1.013 ) | `23688` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `4232015` <br>( 4.0x ) | `86222` <br>( 1.013 ) | `23688` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `4232015` <br>( 4.0x ) | `86222` <br>( 1.013 ) | `23688` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `4235404` <br>( 4.0x ) | `86222` <br>( 1.013 ) | `23688` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `13443817` <br>( 1.3x ) | `97020` <br>( 1.14 ) | `19172` <br>( 0.997 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP | - |
| `15707734` <br>( 1.1x ) | `99208` <br>( 1.166 ) | `20324` <br>( 1.057 ) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `132014570` <br>( 0.6x ) | `217000` <br>( 1.615 ) | `108448` <br>( 1.953 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `115757507` <br>( 0.7x ) | `207908` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `57193829` <br>( 1.4x ) | `211092` <br>( 1.571 ) | `92264` <br>( 1.662 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `115753589` <br>( 0.7x ) | `208012` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `132147940` <br>( 0.6x ) | `216996` <br>( 1.615 ) | `108448` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `132147940` <br>( 0.6x ) | `216994` <br>( 1.615 ) | `108448` <br>( 1.953 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `132147940` <br>( 0.6x ) | `216994` <br>( 1.615 ) | `108448` <br>( 1.953 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `132147940` <br>( 0.6x ) | `216992` <br>( 1.615 ) | `108448` <br>( 1.953 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `132147940` <br>( 0.6x ) | `216994` <br>( 1.615 ) | `108448` <br>( 1.953 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `132147940` <br>( 0.6x ) | `216996` <br>( 1.615 ) | `108448` <br>( 1.953 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `115757501` <br>( 0.7x ) | `207908` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `115757501` <br>( 0.7x ) | `207910` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `115757501` <br>( 0.7x ) | `207908` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `115757501` <br>( 0.7x ) | `207908` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `115757501` <br>( 0.7x ) | `207908` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `115757501` <br>( 0.7x ) | `207908` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `57193823` <br>( 1.4x ) | `211098` <br>( 1.571 ) | `92264` <br>( 1.662 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `57193823` <br>( 1.4x ) | `211098` <br>( 1.571 ) | `92264` <br>( 1.662 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `57193823` <br>( 1.4x ) | `211096` <br>( 1.571 ) | `92264` <br>( 1.662 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `57193823` <br>( 1.4x ) | `211098` <br>( 1.571 ) | `92264` <br>( 1.662 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `57193823` <br>( 1.4x ) | `211096` <br>( 1.571 ) | `92264` <br>( 1.662 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `57193823` <br>( 1.4x ) | `211098` <br>( 1.571 ) | `92264` <br>( 1.662 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `115753583` <br>( 0.7x ) | `208012` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `115753583` <br>( 0.7x ) | `208014` <br>( 1.549 ) | `108448` <br>( 1.953 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `115753583` <br>( 0.7x ) | `208014` <br>( 1.549 ) | `108448` <br>( 1.953 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `115753583` <br>( 0.7x ) | `208014` <br>( 1.549 ) | `108448` <br>( 1.953 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `115753583` <br>( 0.7x ) | `208014` <br>( 1.549 ) | `108448` <br>( 1.953 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `115753583` <br>( 0.7x ) | `208014` <br>( 1.549 ) | `108448` <br>( 1.953 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `134393924` <br>( 0.6x ) | `229126` <br>( 1.706 ) | `108396` <br>( 1.952 ) | 0 |  NCHW | TVM | Fallback | RV32GCP | - |
| `102349260` <br>( 0.8x ) | `219946` <br>( 1.637 ) | `108396` <br>( 1.952 ) | 0 |  NHWC | TVM | Fallback | RV32GCP | - |
| `44503696` <br>( 1.8x ) | `222790` <br>( 1.659 ) | `92212` <br>( 1.661 ) | 0 |  NCHW | TVM | Autotuned | RV32GCP | - |
| `102345331` <br>( 0.8x ) | `220022` <br>( 1.638 ) | `108396` <br>( 1.952 ) | 0 |  NHWC | TVM | Autotuned | RV32GCP | - |
| `81013965` <br>( **Base** ) | `134332` <br>( **Base** ) | `55528` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `81013965` <br>( 1.0x ) | `134332` <br>( 1.0 ) | `55528` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `81013965` <br>( 1.0x ) | `134332` <br>( 1.0 ) | `55528` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `81013965` <br>( 1.0x ) | `134332` <br>( 1.0 ) | `55528` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `81013965` <br>( 1.0x ) | `134332` <br>( 1.0 ) | `55528` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `81013965` <br>( 1.0x ) | `134332` <br>( 1.0 ) | `55528` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `81013965` <br>( 1.0x ) | `134332` <br>( 1.0 ) | `55528` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `15492114` <br>( 5.2x ) | `135822` <br>( 1.011 ) | `55528` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `9805106` <br>( 8.3x ) | `135822` <br>( 1.011 ) | `55528` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `7211458` <br>( 11.2x ) | `135822` <br>( 1.011 ) | `55528` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `5945938` <br>( 13.6x ) | `135822` <br>( 1.011 ) | `55528` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `5004247` <br>( 16.2x ) | `135822` <br>( 1.011 ) | `55528` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `4753720` <br>( 17.0x ) | `135822` <br>( 1.011 ) | `55528` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `62991355` <br>( 1.3x ) | `146266` <br>( 1.089 ) | `55476` <br>( 0.999 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP | - |
| `68441624` <br>( 1.2x ) | `149086` <br>( 1.11 ) | `55476` <br>( 0.999 ) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `3230152` <br>( 0.6x ) | `580142` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `3230152` <br>( 0.6x ) | `580142` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2867860` <br>( 0.6x ) | `592550` <br>( 1.879 ) | `5528` <br>( 1.156 ) | 0 |  NCHW | TVM | Fallback | RV32GCP | - |
| `2867860` <br>( 0.6x ) | `592550` <br>( 1.879 ) | `5528` <br>( 1.156 ) | 0 |  NHWC | TVM | Fallback | RV32GCP | - |
| `1769706` <br>( 1.0x ) | `618794` <br>( 1.962 ) | `6840` <br>( 1.431 ) | 0 |  NCHW | TVM | Autotuned | RV32GCP | - |
| `1769706` <br>( 1.0x ) | `618794` <br>( 1.962 ) | `6840` <br>( 1.431 ) | 0 |  NHWC | TVM | Autotuned | RV32GCP | - |
| `1820385` <br>( **Base** ) | `315402` <br>( **Base** ) | `4780` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `1820385` <br>( 1.0x ) | `315402` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1820385` <br>( 1.0x ) | `315402` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1820385` <br>( 1.0x ) | `315402` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1820385` <br>( 1.0x ) | `315402` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1820383` <br>( 1.0x ) | `315396` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1820385` <br>( 1.0x ) | `315402` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `627187` <br>( 2.9x ) | `315802` <br>( 1.001 ) | `4780` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `508819` <br>( 3.6x ) | `315802` <br>( 1.001 ) | `4780` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `449635` <br>( 4.0x ) | `315802` <br>( 1.001 ) | `4780` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `420379` <br>( 4.3x ) | `315802` <br>( 1.001 ) | `4780` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `416695` <br>( 4.4x ) | `315802` <br>( 1.001 ) | `4780` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `414811` <br>( 4.4x ) | `315802` <br>( 1.001 ) | `4780` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `1656904` <br>( 1.1x ) | `327620` <br>( 1.039 ) | `4728` <br>( 0.989 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP | - |
| `996956` <br>( 1.8x ) | `327838` <br>( 1.039 ) | `4728` <br>( 0.989 ) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `91779188` <br>( 0.5x ) | `540914` <br>( 1.696 ) | `181056` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `86076684` <br>( 0.6x ) | `520542` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `46542367` <br>( 1.1x ) | `521918` <br>( 1.637 ) | `181056` <br>( 2.113 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `86076687` <br>( 0.6x ) | `520544` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `91775924` <br>( 0.5x ) | `540820` <br>( 1.696 ) | `181056` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `91775924` <br>( 0.5x ) | `540822` <br>( 1.696 ) | `181056` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `91775924` <br>( 0.5x ) | `540822` <br>( 1.696 ) | `181056` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `91775924` <br>( 0.5x ) | `540822` <br>( 1.696 ) | `181056` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `91775924` <br>( 0.5x ) | `540820` <br>( 1.696 ) | `181056` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `91775924` <br>( 0.5x ) | `540822` <br>( 1.696 ) | `181056` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `86076684` <br>( 0.6x ) | `520542` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `86076684` <br>( 0.6x ) | `520542` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `86076684` <br>( 0.6x ) | `520542` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `86076684` <br>( 0.6x ) | `520542` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `86076684` <br>( 0.6x ) | `520542` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `86076684` <br>( 0.6x ) | `520542` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `46557547` <br>( 1.1x ) | `521912` <br>( 1.637 ) | `181056` <br>( 2.113 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `46557547` <br>( 1.1x ) | `521910` <br>( 1.637 ) | `181056` <br>( 2.113 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `46557547` <br>( 1.1x ) | `521910` <br>( 1.637 ) | `181056` <br>( 2.113 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `46557547` <br>( 1.1x ) | `521910` <br>( 1.637 ) | `181056` <br>( 2.113 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `46557547` <br>( 1.1x ) | `521910` <br>( 1.637 ) | `181056` <br>( 2.113 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `46557547` <br>( 1.1x ) | `521912` <br>( 1.637 ) | `181056` <br>( 2.113 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `86076687` <br>( 0.6x ) | `520544` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `86076687` <br>( 0.6x ) | `520544` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `86076687` <br>( 0.6x ) | `520544` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `86076687` <br>( 0.6x ) | `520542` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `86076687` <br>( 0.6x ) | `520544` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `86076687` <br>( 0.6x ) | `520544` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `81680879` <br>( 0.6x ) | `551532` <br>( 1.729 ) | `181004` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32GCP | - |
| `76410709` <br>( 0.7x ) | `531798` <br>( 1.668 ) | `181004` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32GCP | - |
| `37728221` <br>( 1.3x ) | `533010` <br>( 1.671 ) | `181004` <br>( 2.113 ) | 0 |  NCHW | TVM | Autotuned | RV32GCP | - |
| `76410712` <br>( 0.7x ) | `531800` <br>( 1.668 ) | `181004` <br>( 2.113 ) | 0 |  NHWC | TVM | Autotuned | RV32GCP | - |
| `49801852` <br>( **Base** ) | `318910` <br>( **Base** ) | `85672` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `49801852` <br>( 1.0x ) | `318910` <br>( 1.0 ) | `85672` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49801852` <br>( 1.0x ) | `318910` <br>( 1.0 ) | `85672` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49801852` <br>( 1.0x ) | `318910` <br>( 1.0 ) | `85672` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49801852` <br>( 1.0x ) | `318910` <br>( 1.0 ) | `85672` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49801852` <br>( 1.0x ) | `318910` <br>( 1.0 ) | `85672` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49801852` <br>( 1.0x ) | `318910` <br>( 1.0 ) | `85672` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `13603233` <br>( 3.7x ) | `320342` <br>( 1.004 ) | `85672` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `10274605` <br>( 4.8x ) | `320342` <br>( 1.004 ) | `85672` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `8985483` <br>( 5.5x ) | `320342` <br>( 1.004 ) | `85672` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `8480984` <br>( 5.9x ) | `320342` <br>( 1.004 ) | `85672` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `8432370` <br>( 5.9x ) | `320342` <br>( 1.004 ) | `85672` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `8435759` <br>( 5.9x ) | `320342` <br>( 1.004 ) | `85672` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `40880383` <br>( 1.2x ) | `330620` <br>( 1.037 ) | `85620` <br>( 0.999 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP | - |
| `49304040` <br>( 1.0x ) | `333096` <br>( 1.044 ) | `85620` <br>( 0.999 ) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP | - |






## Original data

Click [here](Benchmarks-2024-02-26-TVM-GCC.csv) to download the raw files for this benchmark.