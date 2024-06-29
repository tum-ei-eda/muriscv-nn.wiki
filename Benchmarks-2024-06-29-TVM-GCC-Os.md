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





## Results (Framework: tvm, Backend: tvmaot, Toolchain: gcc, Flags: -Os)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `31536718` <br>( 0.5x ) | `107754` <br>( 1.266 ) | `59536` <br>( 3.097 ) | 128 |  NCHW | TVM | Fallback | RV32GC | False | - |
| `29578962` <br>( 0.6x ) | `101832` <br>( 1.197 ) | `59536` <br>( 3.097 ) | 128 |  NHWC | TVM | Fallback | RV32GC | False | - |
| `15873108` <br>( 1.1x ) | `101286` <br>( 1.19 ) | `51364` <br>( 2.672 ) | 128 |  NCHW | TVM | Autotuned | RV32GC | False | - |
| `29574349` <br>( 0.6x ) | `101974` <br>( 1.198 ) | `59536` <br>( 3.097 ) | 128 |  NHWC | TVM | Autotuned | RV32GC | False | - |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.266 ) | `59536` <br>( 3.097 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.266 ) | `59536` <br>( 3.097 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.266 ) | `59536` <br>( 3.097 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.266 ) | `59536` <br>( 3.097 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.266 ) | `59536` <br>( 3.097 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31529514` <br>( 0.5x ) | `107730` <br>( 1.266 ) | `59536` <br>( 3.097 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578958` <br>( 0.6x ) | `101832` <br>( 1.197 ) | `59536` <br>( 3.097 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578958` <br>( 0.6x ) | `101832` <br>( 1.197 ) | `59536` <br>( 3.097 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578958` <br>( 0.6x ) | `101832` <br>( 1.197 ) | `59536` <br>( 3.097 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578958` <br>( 0.6x ) | `101832` <br>( 1.197 ) | `59536` <br>( 3.097 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578958` <br>( 0.6x ) | `101832` <br>( 1.197 ) | `59536` <br>( 3.097 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578958` <br>( 0.6x ) | `101832` <br>( 1.197 ) | `59536` <br>( 3.097 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `15873104` <br>( 1.1x ) | `101286` <br>( 1.19 ) | `51364` <br>( 2.672 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `15873104` <br>( 1.1x ) | `101286` <br>( 1.19 ) | `51364` <br>( 2.672 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `15873104` <br>( 1.1x ) | `101286` <br>( 1.19 ) | `51364` <br>( 2.672 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `15873104` <br>( 1.1x ) | `101286` <br>( 1.19 ) | `51364` <br>( 2.672 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `15873104` <br>( 1.1x ) | `101286` <br>( 1.19 ) | `51364` <br>( 2.672 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `15873104` <br>( 1.1x ) | `101286` <br>( 1.19 ) | `51364` <br>( 2.672 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `29574345` <br>( 0.6x ) | `101974` <br>( 1.198 ) | `59536` <br>( 3.097 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `29574345` <br>( 0.6x ) | `101974` <br>( 1.198 ) | `59536` <br>( 3.097 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `29574345` <br>( 0.6x ) | `101974` <br>( 1.198 ) | `59536` <br>( 3.097 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `29574345` <br>( 0.6x ) | `101974` <br>( 1.198 ) | `59536` <br>( 3.097 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `29574345` <br>( 0.6x ) | `101974` <br>( 1.198 ) | `59536` <br>( 3.097 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `29574345` <br>( 0.6x ) | `101974` <br>( 1.198 ) | `59536` <br>( 3.097 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `28034895` <br>( 0.6x ) | `119608` <br>( 1.406 ) | `59484` <br>( 3.094 ) | 128 |  NCHW | TVM | Fallback | RV32GCP | False | - |
| `26289773` <br>( 0.6x ) | `113910` <br>( 1.339 ) | `59484` <br>( 3.094 ) | 128 |  NHWC | TVM | Fallback | RV32GCP | False | - |
| `12897999` <br>( 1.3x ) | `113210` <br>( 1.331 ) | `51312` <br>( 2.669 ) | 128 |  NCHW | TVM | Autotuned | RV32GCP | False | - |
| `26285154` <br>( 0.6x ) | `114032` <br>( 1.34 ) | `59484` <br>( 3.094 ) | 128 |  NHWC | TVM | Autotuned | RV32GCP | False | - |
| `16859465` <br>( **Base** ) | `85088` <br>( **Base** ) | `19224` <br>( **Base** ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GC | False | - |
| `16859465` <br>( 1.0x ) | `85088` <br>( 1.0 ) | `19224` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16859465` <br>( 1.0x ) | `85088` <br>( 1.0 ) | `19224` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16859465` <br>( 1.0x ) | `85088` <br>( 1.0 ) | `19224` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16859465` <br>( 1.0x ) | `85088` <br>( 1.0 ) | `19224` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16859465` <br>( 1.0x ) | `85088` <br>( 1.0 ) | `19224` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16859465` <br>( 1.0x ) | `85088` <br>( 1.0 ) | `19224` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `5986504` <br>( 2.8x ) | `86224` <br>( 1.013 ) | `23688` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4841392` <br>( 3.5x ) | `86224` <br>( 1.013 ) | `23688` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4273728` <br>( 3.9x ) | `86224` <br>( 1.013 ) | `23688` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4232016` <br>( 4.0x ) | `86224` <br>( 1.013 ) | `23688` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4232016` <br>( 4.0x ) | `86224` <br>( 1.013 ) | `23688` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4235405` <br>( 4.0x ) | `86224` <br>( 1.013 ) | `23688` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `13443818` <br>( 1.3x ) | `97022` <br>( 1.14 ) | `19172` <br>( 0.997 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCP | False | - |
| `15707735` <br>( 1.1x ) | `99210` <br>( 1.166 ) | `20324` <br>( 1.057 ) | 128 |  NHWC | muRISCV-NN | Packed | RV32GCP | False | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `132014570` <br>( 0.6x ) | `217002` <br>( 1.615 ) | `108448` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32GC | False | - |
| `115757507` <br>( 0.7x ) | `207908` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32GC | False | - |
| `57193829` <br>( 1.4x ) | `211090` <br>( 1.571 ) | `92264` <br>( 1.662 ) | 128 |  NCHW | TVM | Autotuned | RV32GC | False | - |
| `115753589` <br>( 0.7x ) | `208012` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 128 |  NHWC | TVM | Autotuned | RV32GC | False | - |
| `132147940` <br>( 0.6x ) | `216992` <br>( 1.615 ) | `108448` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `132147940` <br>( 0.6x ) | `216992` <br>( 1.615 ) | `108448` <br>( 1.953 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `132147940` <br>( 0.6x ) | `216994` <br>( 1.615 ) | `108448` <br>( 1.953 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `132147940` <br>( 0.6x ) | `216994` <br>( 1.615 ) | `108448` <br>( 1.953 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `132147940` <br>( 0.6x ) | `216994` <br>( 1.615 ) | `108448` <br>( 1.953 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `132147940` <br>( 0.6x ) | `216994` <br>( 1.615 ) | `108448` <br>( 1.953 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `115757501` <br>( 0.7x ) | `207908` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `115757501` <br>( 0.7x ) | `207908` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `115757501` <br>( 0.7x ) | `207910` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `115757501` <br>( 0.7x ) | `207908` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `115757501` <br>( 0.7x ) | `207908` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `115757501` <br>( 0.7x ) | `207908` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `57193823` <br>( 1.4x ) | `211098` <br>( 1.571 ) | `92264` <br>( 1.662 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `57193823` <br>( 1.4x ) | `211098` <br>( 1.571 ) | `92264` <br>( 1.662 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `57193823` <br>( 1.4x ) | `211098` <br>( 1.571 ) | `92264` <br>( 1.662 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `57193823` <br>( 1.4x ) | `211098` <br>( 1.571 ) | `92264` <br>( 1.662 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `57193823` <br>( 1.4x ) | `211096` <br>( 1.571 ) | `92264` <br>( 1.662 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `57193823` <br>( 1.4x ) | `211098` <br>( 1.571 ) | `92264` <br>( 1.662 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `115753583` <br>( 0.7x ) | `208012` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `115753583` <br>( 0.7x ) | `208012` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `115753583` <br>( 0.7x ) | `208014` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `115753583` <br>( 0.7x ) | `208014` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `115753583` <br>( 0.7x ) | `208012` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `115753583` <br>( 0.7x ) | `208012` <br>( 1.548 ) | `108448` <br>( 1.953 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `134393924` <br>( 0.6x ) | `229126` <br>( 1.706 ) | `108396` <br>( 1.952 ) | 128 |  NCHW | TVM | Fallback | RV32GCP | False | - |
| `102349260` <br>( 0.8x ) | `219946` <br>( 1.637 ) | `108396` <br>( 1.952 ) | 128 |  NHWC | TVM | Fallback | RV32GCP | False | - |
| `44503696` <br>( 1.8x ) | `222792` <br>( 1.658 ) | `92212` <br>( 1.661 ) | 128 |  NCHW | TVM | Autotuned | RV32GCP | False | - |
| `102345331` <br>( 0.8x ) | `220022` <br>( 1.638 ) | `108396` <br>( 1.952 ) | 128 |  NHWC | TVM | Autotuned | RV32GCP | False | - |
| `81013966` <br>( **Base** ) | `134334` <br>( **Base** ) | `55528` <br>( **Base** ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GC | False | - |
| `81013966` <br>( 1.0x ) | `134334` <br>( 1.0 ) | `55528` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81013966` <br>( 1.0x ) | `134334` <br>( 1.0 ) | `55528` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81013966` <br>( 1.0x ) | `134334` <br>( 1.0 ) | `55528` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81013966` <br>( 1.0x ) | `134334` <br>( 1.0 ) | `55528` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81013966` <br>( 1.0x ) | `134334` <br>( 1.0 ) | `55528` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81013966` <br>( 1.0x ) | `134334` <br>( 1.0 ) | `55528` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `15492115` <br>( 5.2x ) | `135824` <br>( 1.011 ) | `55528` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `9805107` <br>( 8.3x ) | `135824` <br>( 1.011 ) | `55528` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `7211459` <br>( 11.2x ) | `135824` <br>( 1.011 ) | `55528` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `5945939` <br>( 13.6x ) | `135824` <br>( 1.011 ) | `55528` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `5004248` <br>( 16.2x ) | `135824` <br>( 1.011 ) | `55528` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4753721` <br>( 17.0x ) | `135824` <br>( 1.011 ) | `55528` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `62991356` <br>( 1.3x ) | `146270` <br>( 1.089 ) | `55476` <br>( 0.999 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCP | False | - |
| `68441625` <br>( 1.2x ) | `149086` <br>( 1.11 ) | `55476` <br>( 0.999 ) | 128 |  NHWC | muRISCV-NN | Packed | RV32GCP | False | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `3230152` <br>( 0.6x ) | `580142` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 128 |  NCHW | TVM | Fallback | RV32GC | False | - |
| `3230152` <br>( 0.6x ) | `580142` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 128 |  NHWC | TVM | Fallback | RV32GC | False | - |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 128 |  NCHW | TVM | Autotuned | RV32GC | False | - |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 128 |  NHWC | TVM | Autotuned | RV32GC | False | - |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `3230152` <br>( 0.6x ) | `580130` <br>( 1.839 ) | `5580` <br>( 1.167 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `2147464` <br>( 0.8x ) | `609314` <br>( 1.932 ) | `6892` <br>( 1.442 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `2867860` <br>( 0.6x ) | `592550` <br>( 1.879 ) | `5528` <br>( 1.156 ) | 128 |  NCHW | TVM | Fallback | RV32GCP | False | - |
| `2867860` <br>( 0.6x ) | `592550` <br>( 1.879 ) | `5528` <br>( 1.156 ) | 128 |  NHWC | TVM | Fallback | RV32GCP | False | - |
| `1769706` <br>( 1.0x ) | `618794` <br>( 1.962 ) | `6840` <br>( 1.431 ) | 128 |  NCHW | TVM | Autotuned | RV32GCP | False | - |
| `1769706` <br>( 1.0x ) | `618794` <br>( 1.962 ) | `6840` <br>( 1.431 ) | 128 |  NHWC | TVM | Autotuned | RV32GCP | False | - |
| `1820393` <br>( **Base** ) | `315398` <br>( **Base** ) | `4780` <br>( **Base** ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GC | False | - |
| `1820395` <br>( 1.0x ) | `315404` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1820395` <br>( 1.0x ) | `315404` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1820395` <br>( 1.0x ) | `315404` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1820395` <br>( 1.0x ) | `315404` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1820395` <br>( 1.0x ) | `315404` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1820395` <br>( 1.0x ) | `315404` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `627197` <br>( 2.9x ) | `315804` <br>( 1.001 ) | `4780` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `508829` <br>( 3.6x ) | `315804` <br>( 1.001 ) | `4780` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `449645` <br>( 4.0x ) | `315804` <br>( 1.001 ) | `4780` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `420389` <br>( 4.3x ) | `315804` <br>( 1.001 ) | `4780` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `416705` <br>( 4.4x ) | `315804` <br>( 1.001 ) | `4780` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `414819` <br>( 4.4x ) | `315798` <br>( 1.001 ) | `4780` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `1656914` <br>( 1.1x ) | `327622` <br>( 1.039 ) | `4728` <br>( 0.989 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCP | False | - |
| `996966` <br>( 1.8x ) | `327840` <br>( 1.039 ) | `4728` <br>( 0.989 ) | 128 |  NHWC | muRISCV-NN | Packed | RV32GCP | False | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `91779188` <br>( 0.5x ) | `540914` <br>( 1.696 ) | `181056` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GC | False | - |
| `86076684` <br>( 0.6x ) | `520542` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GC | False | - |
| `46542367` <br>( 1.1x ) | `521918` <br>( 1.637 ) | `181056` <br>( 2.113 ) | 128 |  NCHW | TVM | Autotuned | RV32GC | False | - |
| `86076687` <br>( 0.6x ) | `520544` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 128 |  NHWC | TVM | Autotuned | RV32GC | False | - |
| `91775924` <br>( 0.5x ) | `540820` <br>( 1.696 ) | `181056` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `91775924` <br>( 0.5x ) | `540820` <br>( 1.696 ) | `181056` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `91775924` <br>( 0.5x ) | `540822` <br>( 1.696 ) | `181056` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `91775924` <br>( 0.5x ) | `540822` <br>( 1.696 ) | `181056` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `91775924` <br>( 0.5x ) | `540820` <br>( 1.696 ) | `181056` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `91775924` <br>( 0.5x ) | `540820` <br>( 1.696 ) | `181056` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `86076684` <br>( 0.6x ) | `520542` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `86076684` <br>( 0.6x ) | `520542` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `86076684` <br>( 0.6x ) | `520542` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `86076684` <br>( 0.6x ) | `520542` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `86076684` <br>( 0.6x ) | `520542` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `86076684` <br>( 0.6x ) | `520542` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `46557547` <br>( 1.1x ) | `521912` <br>( 1.637 ) | `181056` <br>( 2.113 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `46557547` <br>( 1.1x ) | `521912` <br>( 1.637 ) | `181056` <br>( 2.113 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `46557547` <br>( 1.1x ) | `521910` <br>( 1.637 ) | `181056` <br>( 2.113 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `46557547` <br>( 1.1x ) | `521908` <br>( 1.637 ) | `181056` <br>( 2.113 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `46557547` <br>( 1.1x ) | `521910` <br>( 1.637 ) | `181056` <br>( 2.113 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `46557547` <br>( 1.1x ) | `521910` <br>( 1.637 ) | `181056` <br>( 2.113 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `86076687` <br>( 0.6x ) | `520544` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `86076687` <br>( 0.6x ) | `520544` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `86076687` <br>( 0.6x ) | `520544` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `86076687` <br>( 0.6x ) | `520544` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `86076687` <br>( 0.6x ) | `520544` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `86076687` <br>( 0.6x ) | `520544` <br>( 1.632 ) | `181056` <br>( 2.113 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `81680879` <br>( 0.6x ) | `551532` <br>( 1.729 ) | `181004` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GCP | False | - |
| `76410709` <br>( 0.7x ) | `531796` <br>( 1.668 ) | `181004` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GCP | False | - |
| `37728221` <br>( 1.3x ) | `533010` <br>( 1.671 ) | `181004` <br>( 2.113 ) | 128 |  NCHW | TVM | Autotuned | RV32GCP | False | - |
| `76410712` <br>( 0.7x ) | `531802` <br>( 1.668 ) | `181004` <br>( 2.113 ) | 128 |  NHWC | TVM | Autotuned | RV32GCP | False | - |
| `49801853` <br>( **Base** ) | `318912` <br>( **Base** ) | `85672` <br>( **Base** ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GC | False | - |
| `49801853` <br>( 1.0x ) | `318912` <br>( 1.0 ) | `85672` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49801853` <br>( 1.0x ) | `318912` <br>( 1.0 ) | `85672` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49801853` <br>( 1.0x ) | `318912` <br>( 1.0 ) | `85672` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49801853` <br>( 1.0x ) | `318912` <br>( 1.0 ) | `85672` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49801853` <br>( 1.0x ) | `318912` <br>( 1.0 ) | `85672` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49801853` <br>( 1.0x ) | `318912` <br>( 1.0 ) | `85672` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `13603234` <br>( 3.7x ) | `320344` <br>( 1.004 ) | `85672` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `10274606` <br>( 4.8x ) | `320344` <br>( 1.004 ) | `85672` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `8985484` <br>( 5.5x ) | `320344` <br>( 1.004 ) | `85672` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `8480985` <br>( 5.9x ) | `320344` <br>( 1.004 ) | `85672` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `8432371` <br>( 5.9x ) | `320344` <br>( 1.004 ) | `85672` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `8435760` <br>( 5.9x ) | `320344` <br>( 1.004 ) | `85672` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `40880384` <br>( 1.2x ) | `330636` <br>( 1.037 ) | `85620` <br>( 0.999 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCP | False | - |
| `49304041` <br>( 1.0x ) | `333084` <br>( 1.044 ) | `85620` <br>( 0.999 ) | 128 |  NHWC | muRISCV-NN | Packed | RV32GCP | False | - |







## Original data

Click [here](Benchmarks-2024-06-29-TVM-GCC-Os.csv) to download the raw files for this benchmark.