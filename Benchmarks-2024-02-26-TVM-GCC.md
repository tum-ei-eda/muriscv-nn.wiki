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
| `31536718` <br>( 0.5x ) | `107754` <br>( 1.064 ) | `59536` <br>( 1.159 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `29578962` <br>( 0.5x ) | `101832` <br>( 1.005 ) | `59536` <br>( 1.159 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `15873108` <br>( 1.0x ) | `101288` <br>( 1.0 ) | `51364` <br>( 1.0 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `29574349` <br>( 0.5x ) | `101974` <br>( 1.007 ) | `59536` <br>( 1.159 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.064 ) | `59536` <br>( 1.159 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.064 ) | `59536` <br>( 1.159 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.064 ) | `59536` <br>( 1.159 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.064 ) | `59536` <br>( 1.159 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.064 ) | `59536` <br>( 1.159 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.064 ) | `59536` <br>( 1.159 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `29578958` <br>( 0.5x ) | `101832` <br>( 1.005 ) | `59536` <br>( 1.159 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `29578958` <br>( 0.5x ) | `101832` <br>( 1.005 ) | `59536` <br>( 1.159 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `29578958` <br>( 0.5x ) | `101832` <br>( 1.005 ) | `59536` <br>( 1.159 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `29578958` <br>( 0.5x ) | `101832` <br>( 1.005 ) | `59536` <br>( 1.159 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `29578958` <br>( 0.5x ) | `101832` <br>( 1.005 ) | `59536` <br>( 1.159 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `29578958` <br>( 0.5x ) | `101832` <br>( 1.005 ) | `59536` <br>( 1.159 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `15873104` <br>( 1.0x ) | `101288` <br>( 1.0 ) | `51364` <br>( 1.0 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15873104` <br>( 1.0x ) | `101286` <br>( 1.0 ) | `51364` <br>( 1.0 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15873104` <br>( 1.0x ) | `101288` <br>( 1.0 ) | `51364` <br>( 1.0 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15873104` <br>( 1.0x ) | `101286` <br>( 1.0 ) | `51364` <br>( 1.0 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15873104` <br>( **Base** ) | `101288` <br>( **Base** ) | `51364` <br>( **Base** ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15873104` <br>( 1.0x ) | `101286` <br>( 1.0 ) | `51364` <br>( 1.0 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `29574345` <br>( 0.5x ) | `101974` <br>( 1.007 ) | `59536` <br>( 1.159 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `29574345` <br>( 0.5x ) | `101974` <br>( 1.007 ) | `59536` <br>( 1.159 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `29574345` <br>( 0.5x ) | `101974` <br>( 1.007 ) | `59536` <br>( 1.159 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `29574345` <br>( 0.5x ) | `101974` <br>( 1.007 ) | `59536` <br>( 1.159 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `29574345` <br>( 0.5x ) | `101974` <br>( 1.007 ) | `59536` <br>( 1.159 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `29574345` <br>( 0.5x ) | `101974` <br>( 1.007 ) | `59536` <br>( 1.159 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `28034895` <br>( 0.6x ) | `119608` <br>( 1.181 ) | `59484` <br>( 1.158 ) | 0 |  NCHW | TVM | Fallback | RV32GCP | - |
| `26289773` <br>( 0.6x ) | `113910` <br>( 1.125 ) | `59484` <br>( 1.158 ) | 0 |  NHWC | TVM | Fallback | RV32GCP | - |
| `12897999` <br>( 1.2x ) | `113210` <br>( 1.118 ) | `51312` <br>( 0.999 ) | 0 |  NCHW | TVM | Autotuned | RV32GCP | - |
| `26285154` <br>( 0.6x ) | `114032` <br>( 1.126 ) | `59484` <br>( 1.158 ) | 0 |  NHWC | TVM | Autotuned | RV32GCP | - |
| `16859464` <br>( 0.9x ) | `85086` <br>( 0.84 ) | `19224` <br>( 0.374 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `16859464` <br>( 0.9x ) | `85086` <br>( 0.84 ) | `19224` <br>( 0.374 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16859464` <br>( 0.9x ) | `85086` <br>( 0.84 ) | `19224` <br>( 0.374 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16859464` <br>( 0.9x ) | `85086` <br>( 0.84 ) | `19224` <br>( 0.374 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16859464` <br>( 0.9x ) | `85086` <br>( 0.84 ) | `19224` <br>( 0.374 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16859464` <br>( 0.9x ) | `85086` <br>( 0.84 ) | `19224` <br>( 0.374 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16859464` <br>( 0.9x ) | `85086` <br>( 0.84 ) | `19224` <br>( 0.374 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5986503` <br>( 2.7x ) | `86222` <br>( 0.851 ) | `23688` <br>( 0.461 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `4841391` <br>( 3.3x ) | `86222` <br>( 0.851 ) | `23688` <br>( 0.461 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `4273727` <br>( 3.7x ) | `86222` <br>( 0.851 ) | `23688` <br>( 0.461 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `4232015` <br>( 3.8x ) | `86222` <br>( 0.851 ) | `23688` <br>( 0.461 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `4232015` <br>( 3.8x ) | `86222` <br>( 0.851 ) | `23688` <br>( 0.461 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `4235404` <br>( 3.7x ) | `86222` <br>( 0.851 ) | `23688` <br>( 0.461 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `13443817` <br>( 1.2x ) | `97020` <br>( 0.958 ) | `19172` <br>( 0.373 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP | - |
| `15707734` <br>( 1.0x ) | `99208` <br>( 0.979 ) | `20324` <br>( 0.396 ) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `132014570` <br>( 0.4x ) | `217002` <br>( 1.028 ) | `108448` <br>( 1.175 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `115757507` <br>( 0.5x ) | `207910` <br>( 0.985 ) | `108448` <br>( 1.175 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `57193829` <br>( 1.0x ) | `211092` <br>( 1.0 ) | `92264` <br>( 1.0 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `115753589` <br>( 0.5x ) | `208014` <br>( 0.985 ) | `108448` <br>( 1.175 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `132147940` <br>( 0.4x ) | `216992` <br>( 1.028 ) | `108448` <br>( 1.175 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `132147940` <br>( 0.4x ) | `216992` <br>( 1.028 ) | `108448` <br>( 1.175 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `132147940` <br>( 0.4x ) | `216992` <br>( 1.028 ) | `108448` <br>( 1.175 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `132147940` <br>( 0.4x ) | `216992` <br>( 1.028 ) | `108448` <br>( 1.175 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `132147940` <br>( 0.4x ) | `216992` <br>( 1.028 ) | `108448` <br>( 1.175 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `132147940` <br>( 0.4x ) | `216992` <br>( 1.028 ) | `108448` <br>( 1.175 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `115757501` <br>( 0.5x ) | `207908` <br>( 0.985 ) | `108448` <br>( 1.175 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `115757501` <br>( 0.5x ) | `207908` <br>( 0.985 ) | `108448` <br>( 1.175 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `115757501` <br>( 0.5x ) | `207910` <br>( 0.985 ) | `108448` <br>( 1.175 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `115757501` <br>( 0.5x ) | `207910` <br>( 0.985 ) | `108448` <br>( 1.175 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `115757501` <br>( 0.5x ) | `207910` <br>( 0.985 ) | `108448` <br>( 1.175 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `115757501` <br>( 0.5x ) | `207908` <br>( 0.985 ) | `108448` <br>( 1.175 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `57193823` <br>( 1.0x ) | `211098` <br>( 1.0 ) | `92264` <br>( 1.0 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `57193823` <br>( 1.0x ) | `211098` <br>( 1.0 ) | `92264` <br>( 1.0 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `57193823` <br>( 1.0x ) | `211096` <br>( 1.0 ) | `92264` <br>( 1.0 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `57193823` <br>( 1.0x ) | `211098` <br>( 1.0 ) | `92264` <br>( 1.0 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `57193823` <br>( **Base** ) | `211096` <br>( **Base** ) | `92264` <br>( **Base** ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `57193823` <br>( 1.0x ) | `211098` <br>( 1.0 ) | `92264` <br>( 1.0 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `115753583` <br>( 0.5x ) | `208014` <br>( 0.985 ) | `108448` <br>( 1.175 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `115753583` <br>( 0.5x ) | `208014` <br>( 0.985 ) | `108448` <br>( 1.175 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `115753583` <br>( 0.5x ) | `208014` <br>( 0.985 ) | `108448` <br>( 1.175 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `115753583` <br>( 0.5x ) | `208012` <br>( 0.985 ) | `108448` <br>( 1.175 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `115753583` <br>( 0.5x ) | `208014` <br>( 0.985 ) | `108448` <br>( 1.175 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `115753583` <br>( 0.5x ) | `208014` <br>( 0.985 ) | `108448` <br>( 1.175 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `134393924` <br>( 0.4x ) | `229126` <br>( 1.085 ) | `108396` <br>( 1.175 ) | 0 |  NCHW | TVM | Fallback | RV32GCP | - |
| `102349260` <br>( 0.6x ) | `219946` <br>( 1.042 ) | `108396` <br>( 1.175 ) | 0 |  NHWC | TVM | Fallback | RV32GCP | - |
| `44503696` <br>( 1.3x ) | `222790` <br>( 1.055 ) | `92212` <br>( 0.999 ) | 0 |  NCHW | TVM | Autotuned | RV32GCP | - |
| `102345331` <br>( 0.6x ) | `220024` <br>( 1.042 ) | `108396` <br>( 1.175 ) | 0 |  NHWC | TVM | Autotuned | RV32GCP | - |
| `81013965` <br>( 0.7x ) | `134332` <br>( 0.636 ) | `55528` <br>( 0.602 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `81013965` <br>( 0.7x ) | `134332` <br>( 0.636 ) | `55528` <br>( 0.602 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `81013965` <br>( 0.7x ) | `134332` <br>( 0.636 ) | `55528` <br>( 0.602 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `81013965` <br>( 0.7x ) | `134332` <br>( 0.636 ) | `55528` <br>( 0.602 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `81013965` <br>( 0.7x ) | `134332` <br>( 0.636 ) | `55528` <br>( 0.602 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `81013965` <br>( 0.7x ) | `134332` <br>( 0.636 ) | `55528` <br>( 0.602 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `81013965` <br>( 0.7x ) | `134332` <br>( 0.636 ) | `55528` <br>( 0.602 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `15492114` <br>( 3.7x ) | `135822` <br>( 0.643 ) | `55528` <br>( 0.602 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `9805106` <br>( 5.8x ) | `135822` <br>( 0.643 ) | `55528` <br>( 0.602 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `7211458` <br>( 7.9x ) | `135822` <br>( 0.643 ) | `55528` <br>( 0.602 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `5945938` <br>( 9.6x ) | `135822` <br>( 0.643 ) | `55528` <br>( 0.602 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `5004247` <br>( 11.4x ) | `135822` <br>( 0.643 ) | `55528` <br>( 0.602 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `4753720` <br>( 12.0x ) | `135822` <br>( 0.643 ) | `55528` <br>( 0.602 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `62991355` <br>( 0.9x ) | `146268` <br>( 0.693 ) | `55476` <br>( 0.601 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP | - |
| `68441624` <br>( 0.8x ) | `149084` <br>( 0.706 ) | `55476` <br>( 0.601 ) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `3230152` <br>( 0.7x ) | `580142` <br>( 0.952 ) | `5580` <br>( 0.81 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `3230152` <br>( 0.7x ) | `580142` <br>( 0.952 ) | `5580` <br>( 0.81 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `2147464` <br>( 1.0x ) | `609314` <br>( 1.0 ) | `6892` <br>( 1.0 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `2147464` <br>( 1.0x ) | `609314` <br>( 1.0 ) | `6892` <br>( 1.0 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `3230152` <br>( 0.7x ) | `580130` <br>( 0.952 ) | `5580` <br>( 0.81 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.7x ) | `580130` <br>( 0.952 ) | `5580` <br>( 0.81 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.7x ) | `580130` <br>( 0.952 ) | `5580` <br>( 0.81 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.7x ) | `580130` <br>( 0.952 ) | `5580` <br>( 0.81 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.7x ) | `580130` <br>( 0.952 ) | `5580` <br>( 0.81 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.7x ) | `580130` <br>( 0.952 ) | `5580` <br>( 0.81 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.7x ) | `580130` <br>( 0.952 ) | `5580` <br>( 0.81 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.7x ) | `580130` <br>( 0.952 ) | `5580` <br>( 0.81 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.7x ) | `580130` <br>( 0.952 ) | `5580` <br>( 0.81 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.7x ) | `580130` <br>( 0.952 ) | `5580` <br>( 0.81 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.7x ) | `580130` <br>( 0.952 ) | `5580` <br>( 0.81 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.7x ) | `580130` <br>( 0.952 ) | `5580` <br>( 0.81 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `2147464` <br>( 1.0x ) | `609314` <br>( 1.0 ) | `6892` <br>( 1.0 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 1.0x ) | `609314` <br>( 1.0 ) | `6892` <br>( 1.0 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 1.0x ) | `609314` <br>( 1.0 ) | `6892` <br>( 1.0 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 1.0x ) | `609314` <br>( 1.0 ) | `6892` <br>( 1.0 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( **Base** ) | `609314` <br>( **Base** ) | `6892` <br>( **Base** ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 1.0x ) | `609314` <br>( 1.0 ) | `6892` <br>( 1.0 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 1.0x ) | `609314` <br>( 1.0 ) | `6892` <br>( 1.0 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 1.0x ) | `609314` <br>( 1.0 ) | `6892` <br>( 1.0 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 1.0x ) | `609314` <br>( 1.0 ) | `6892` <br>( 1.0 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 1.0x ) | `609314` <br>( 1.0 ) | `6892` <br>( 1.0 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 1.0x ) | `609314` <br>( 1.0 ) | `6892` <br>( 1.0 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 1.0x ) | `609314` <br>( 1.0 ) | `6892` <br>( 1.0 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2867860` <br>( 0.7x ) | `592550` <br>( 0.972 ) | `5528` <br>( 0.802 ) | 0 |  NCHW | TVM | Fallback | RV32GCP | - |
| `2867860` <br>( 0.7x ) | `592550` <br>( 0.972 ) | `5528` <br>( 0.802 ) | 0 |  NHWC | TVM | Fallback | RV32GCP | - |
| `1769706` <br>( 1.2x ) | `618794` <br>( 1.016 ) | `6840` <br>( 0.992 ) | 0 |  NCHW | TVM | Autotuned | RV32GCP | - |
| `1769706` <br>( 1.2x ) | `618794` <br>( 1.016 ) | `6840` <br>( 0.992 ) | 0 |  NHWC | TVM | Autotuned | RV32GCP | - |
| `1820385` <br>( 1.2x ) | `315402` <br>( 0.518 ) | `4780` <br>( 0.694 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `1820385` <br>( 1.2x ) | `315402` <br>( 0.518 ) | `4780` <br>( 0.694 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1820383` <br>( 1.2x ) | `315396` <br>( 0.518 ) | `4780` <br>( 0.694 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1820385` <br>( 1.2x ) | `315402` <br>( 0.518 ) | `4780` <br>( 0.694 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1820385` <br>( 1.2x ) | `315402` <br>( 0.518 ) | `4780` <br>( 0.694 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1820385` <br>( 1.2x ) | `315402` <br>( 0.518 ) | `4780` <br>( 0.694 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1820385` <br>( 1.2x ) | `315402` <br>( 0.518 ) | `4780` <br>( 0.694 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `627187` <br>( 3.4x ) | `315802` <br>( 0.518 ) | `4780` <br>( 0.694 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `508819` <br>( 4.2x ) | `315802` <br>( 0.518 ) | `4780` <br>( 0.694 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `449635` <br>( 4.8x ) | `315802` <br>( 0.518 ) | `4780` <br>( 0.694 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `420379` <br>( 5.1x ) | `315802` <br>( 0.518 ) | `4780` <br>( 0.694 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `416695` <br>( 5.2x ) | `315802` <br>( 0.518 ) | `4780` <br>( 0.694 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `414811` <br>( 5.2x ) | `315802` <br>( 0.518 ) | `4780` <br>( 0.694 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `1656904` <br>( 1.3x ) | `327620` <br>( 0.538 ) | `4728` <br>( 0.686 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP | - |
| `996956` <br>( 2.2x ) | `327838` <br>( 0.538 ) | `4728` <br>( 0.686 ) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `91779188` <br>( 0.5x ) | `540916` <br>( 1.036 ) | `181056` <br>( 1.0 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `86076684` <br>( 0.5x ) | `520542` <br>( 0.997 ) | `181056` <br>( 1.0 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `46542367` <br>( 1.0x ) | `521920` <br>( 1.0 ) | `181056` <br>( 1.0 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `86076687` <br>( 0.5x ) | `520544` <br>( 0.997 ) | `181056` <br>( 1.0 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `91775924` <br>( 0.5x ) | `540820` <br>( 1.036 ) | `181056` <br>( 1.0 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `91775924` <br>( 0.5x ) | `540820` <br>( 1.036 ) | `181056` <br>( 1.0 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `91775924` <br>( 0.5x ) | `540820` <br>( 1.036 ) | `181056` <br>( 1.0 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `91775924` <br>( 0.5x ) | `540820` <br>( 1.036 ) | `181056` <br>( 1.0 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `91775924` <br>( 0.5x ) | `540822` <br>( 1.036 ) | `181056` <br>( 1.0 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `91775924` <br>( 0.5x ) | `540822` <br>( 1.036 ) | `181056` <br>( 1.0 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `86076684` <br>( 0.5x ) | `520542` <br>( 0.997 ) | `181056` <br>( 1.0 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `86076684` <br>( 0.5x ) | `520542` <br>( 0.997 ) | `181056` <br>( 1.0 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `86076684` <br>( 0.5x ) | `520542` <br>( 0.997 ) | `181056` <br>( 1.0 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `86076684` <br>( 0.5x ) | `520542` <br>( 0.997 ) | `181056` <br>( 1.0 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `86076684` <br>( 0.5x ) | `520542` <br>( 0.997 ) | `181056` <br>( 1.0 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `86076684` <br>( 0.5x ) | `520542` <br>( 0.997 ) | `181056` <br>( 1.0 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `46557547` <br>( 1.0x ) | `521910` <br>( 1.0 ) | `181056` <br>( 1.0 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `46557547` <br>( 1.0x ) | `521910` <br>( 1.0 ) | `181056` <br>( 1.0 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `46557547` <br>( 1.0x ) | `521910` <br>( 1.0 ) | `181056` <br>( 1.0 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `46557547` <br>( 1.0x ) | `521910` <br>( 1.0 ) | `181056` <br>( 1.0 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `46557547` <br>( **Base** ) | `521910` <br>( **Base** ) | `181056` <br>( **Base** ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `46557547` <br>( 1.0x ) | `521912` <br>( 1.0 ) | `181056` <br>( 1.0 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `86076687` <br>( 0.5x ) | `520542` <br>( 0.997 ) | `181056` <br>( 1.0 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `86076687` <br>( 0.5x ) | `520544` <br>( 0.997 ) | `181056` <br>( 1.0 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `86076687` <br>( 0.5x ) | `520544` <br>( 0.997 ) | `181056` <br>( 1.0 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `86076687` <br>( 0.5x ) | `520544` <br>( 0.997 ) | `181056` <br>( 1.0 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `86076687` <br>( 0.5x ) | `520544` <br>( 0.997 ) | `181056` <br>( 1.0 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `86076687` <br>( 0.5x ) | `520544` <br>( 0.997 ) | `181056` <br>( 1.0 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `81680879` <br>( 0.6x ) | `551532` <br>( 1.057 ) | `181004` <br>( 1.0 ) | 0 |  NCHW | TVM | Fallback | RV32GCP | - |
| `76410709` <br>( 0.6x ) | `531796` <br>( 1.019 ) | `181004` <br>( 1.0 ) | 0 |  NHWC | TVM | Fallback | RV32GCP | - |
| `37728221` <br>( 1.2x ) | `533010` <br>( 1.021 ) | `181004` <br>( 1.0 ) | 0 |  NCHW | TVM | Autotuned | RV32GCP | - |
| `76410712` <br>( 0.6x ) | `531800` <br>( 1.019 ) | `181004` <br>( 1.0 ) | 0 |  NHWC | TVM | Autotuned | RV32GCP | - |
| `49801852` <br>( 0.9x ) | `318910` <br>( 0.611 ) | `85672` <br>( 0.473 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `49801852` <br>( 0.9x ) | `318910` <br>( 0.611 ) | `85672` <br>( 0.473 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49801852` <br>( 0.9x ) | `318910` <br>( 0.611 ) | `85672` <br>( 0.473 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49801852` <br>( 0.9x ) | `318910` <br>( 0.611 ) | `85672` <br>( 0.473 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49801852` <br>( 0.9x ) | `318910` <br>( 0.611 ) | `85672` <br>( 0.473 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49801852` <br>( 0.9x ) | `318910` <br>( 0.611 ) | `85672` <br>( 0.473 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49801852` <br>( 0.9x ) | `318910` <br>( 0.611 ) | `85672` <br>( 0.473 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `13603233` <br>( 3.4x ) | `320342` <br>( 0.614 ) | `85672` <br>( 0.473 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `10274605` <br>( 4.5x ) | `320342` <br>( 0.614 ) | `85672` <br>( 0.473 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `8985483` <br>( 5.2x ) | `320342` <br>( 0.614 ) | `85672` <br>( 0.473 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `8480984` <br>( 5.5x ) | `320342` <br>( 0.614 ) | `85672` <br>( 0.473 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `8432370` <br>( 5.5x ) | `320342` <br>( 0.614 ) | `85672` <br>( 0.473 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `8435759` <br>( 5.5x ) | `320342` <br>( 0.614 ) | `85672` <br>( 0.473 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `40880383` <br>( 1.1x ) | `330652` <br>( 0.634 ) | `85620` <br>( 0.473 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP | - |
| `49304040` <br>( 0.9x ) | `333084` <br>( 0.638 ) | `85620` <br>( 0.473 ) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP | - |






## Original data

Click [here](Benchmarks-2024-02-26-TVM-GCC.csv) to download the raw files for this benchmark.