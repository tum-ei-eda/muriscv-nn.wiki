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
| `31536718` <br>( 0.8x ) | `107754` <br>( 0.946 ) | `59536` <br>( 1.001 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `29578962` <br>( 0.9x ) | `101832` <br>( 0.894 ) | `59536` <br>( 1.001 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `15873108` <br>( 1.7x ) | `101288` <br>( 0.889 ) | `51364` <br>( 0.863 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `29574349` <br>( 0.9x ) | `101974` <br>( 0.895 ) | `59536` <br>( 1.001 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `31529514` <br>( 0.8x ) | `107730` <br>( 0.946 ) | `59536` <br>( 1.001 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `31529514` <br>( 0.8x ) | `107730` <br>( 0.946 ) | `59536` <br>( 1.001 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `31529514` <br>( 0.8x ) | `107730` <br>( 0.946 ) | `59536` <br>( 1.001 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `29578958` <br>( 0.9x ) | `101832` <br>( 0.894 ) | `59536` <br>( 1.001 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `29578958` <br>( 0.9x ) | `101832` <br>( 0.894 ) | `59536` <br>( 1.001 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `29578958` <br>( 0.9x ) | `101832` <br>( 0.894 ) | `59536` <br>( 1.001 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `15873104` <br>( 1.7x ) | `101286` <br>( 0.889 ) | `51364` <br>( 0.863 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15873104` <br>( 1.7x ) | `101288` <br>( 0.889 ) | `51364` <br>( 0.863 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15873104` <br>( 1.7x ) | `101286` <br>( 0.889 ) | `51364` <br>( 0.863 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `29574345` <br>( 0.9x ) | `101974` <br>( 0.895 ) | `59536` <br>( 1.001 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `29574345` <br>( 0.9x ) | `101974` <br>( 0.895 ) | `59536` <br>( 1.001 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `29574345` <br>( 0.9x ) | `101974` <br>( 0.895 ) | `59536` <br>( 1.001 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `28034895` <br>( 0.9x ) | `119608` <br>( 1.05 ) | `59484` <br>( 1.0 ) | 0 |  NCHW | TVM | Fallback | RV32GCP | - |
| `26289773` <br>( **Base** ) | `113910` <br>( **Base** ) | `59484` <br>( **Base** ) | 0 |  NHWC | TVM | Fallback | RV32GCP | - |
| `12897999` <br>( 2.0x ) | `113212` <br>( 0.994 ) | `51312` <br>( 0.863 ) | 0 |  NCHW | TVM | Autotuned | RV32GCP | - |
| `26285154` <br>( 1.0x ) | `114032` <br>( 1.001 ) | `59484` <br>( 1.0 ) | 0 |  NHWC | TVM | Autotuned | RV32GCP | - |
| `16859464` <br>( 1.6x ) | `85086` <br>( 0.747 ) | `19224` <br>( 0.323 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `16859464` <br>( 1.6x ) | `85086` <br>( 0.747 ) | `19224` <br>( 0.323 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16859464` <br>( 1.6x ) | `85086` <br>( 0.747 ) | `19224` <br>( 0.323 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16859464` <br>( 1.6x ) | `85086` <br>( 0.747 ) | `19224` <br>( 0.323 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `6321997` <br>( 4.2x ) | `86102` <br>( 0.756 ) | `23688` <br>( 0.398 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `4472277` <br>( 5.9x ) | `86102` <br>( 0.756 ) | `23688` <br>( 0.398 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `4475666` <br>( 5.9x ) | `86102` <br>( 0.756 ) | `23688` <br>( 0.398 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `13443817` <br>( 2.0x ) | `97020` <br>( 0.852 ) | `19172` <br>( 0.322 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP | - |
| `15707734` <br>( 1.7x ) | `99208` <br>( 0.871 ) | `20324` <br>( 0.342 ) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `132014570` <br>( 0.8x ) | `217002` <br>( 0.987 ) | `108448` <br>( 1.0 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `115757507` <br>( 0.9x ) | `207910` <br>( 0.945 ) | `108448` <br>( 1.0 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `57193829` <br>( 1.8x ) | `211090` <br>( 0.96 ) | `92264` <br>( 0.851 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `115753589` <br>( 0.9x ) | `208012` <br>( 0.946 ) | `108448` <br>( 1.0 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `132147940` <br>( 0.8x ) | `216994` <br>( 0.987 ) | `108448` <br>( 1.0 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `132147940` <br>( 0.8x ) | `216992` <br>( 0.987 ) | `108448` <br>( 1.0 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `132147940` <br>( 0.8x ) | `216994` <br>( 0.987 ) | `108448` <br>( 1.0 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `115757501` <br>( 0.9x ) | `207908` <br>( 0.945 ) | `108448` <br>( 1.0 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `115757501` <br>( 0.9x ) | `207910` <br>( 0.945 ) | `108448` <br>( 1.0 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `115757501` <br>( 0.9x ) | `207910` <br>( 0.945 ) | `108448` <br>( 1.0 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `57193823` <br>( 1.8x ) | `211096` <br>( 0.96 ) | `92264` <br>( 0.851 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `57193823` <br>( 1.8x ) | `211098` <br>( 0.96 ) | `92264` <br>( 0.851 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `57193823` <br>( 1.8x ) | `211098` <br>( 0.96 ) | `92264` <br>( 0.851 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `115753583` <br>( 0.9x ) | `208012` <br>( 0.946 ) | `108448` <br>( 1.0 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `115753583` <br>( 0.9x ) | `208012` <br>( 0.946 ) | `108448` <br>( 1.0 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `115753583` <br>( 0.9x ) | `208014` <br>( 0.946 ) | `108448` <br>( 1.0 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `134393924` <br>( 0.8x ) | `229126` <br>( 1.042 ) | `108396` <br>( 1.0 ) | 0 |  NCHW | TVM | Fallback | RV32GCP | - |
| `102349260` <br>( **Base** ) | `219946` <br>( **Base** ) | `108396` <br>( **Base** ) | 0 |  NHWC | TVM | Fallback | RV32GCP | - |
| `44503696` <br>( 2.3x ) | `222790` <br>( 1.013 ) | `92212` <br>( 0.851 ) | 0 |  NCHW | TVM | Autotuned | RV32GCP | - |
| `102345331` <br>( 1.0x ) | `220022` <br>( 1.0 ) | `108396` <br>( 1.0 ) | 0 |  NHWC | TVM | Autotuned | RV32GCP | - |
| `81013965` <br>( 1.3x ) | `134332` <br>( 0.611 ) | `55528` <br>( 0.512 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `81013965` <br>( 1.3x ) | `134332` <br>( 0.611 ) | `55528` <br>( 0.512 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `81013965` <br>( 1.3x ) | `134332` <br>( 0.611 ) | `55528` <br>( 0.512 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `81013965` <br>( 1.3x ) | `134332` <br>( 0.611 ) | `55528` <br>( 0.512 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16854114` <br>( 6.1x ) | `135702` <br>( 0.617 ) | `55528` <br>( 0.512 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `6689442` <br>( 15.3x ) | `135702` <br>( 0.617 ) | `55528` <br>( 0.512 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `5419400` <br>( 18.9x ) | `135702` <br>( 0.617 ) | `55528` <br>( 0.512 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `62991355` <br>( 1.6x ) | `146266` <br>( 0.665 ) | `55476` <br>( 0.512 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP | - |
| `68441624` <br>( 1.5x ) | `149084` <br>( 0.678 ) | `55476` <br>( 0.512 ) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `3230152` <br>( 0.9x ) | `580142` <br>( 0.979 ) | `5580` <br>( 1.009 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `3230152` <br>( 0.9x ) | `580142` <br>( 0.979 ) | `5580` <br>( 1.009 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `2147464` <br>( 1.3x ) | `609314` <br>( 1.028 ) | `6892` <br>( 1.247 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `2147464` <br>( 1.3x ) | `609314` <br>( 1.028 ) | `6892` <br>( 1.247 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `3230152` <br>( 0.9x ) | `580130` <br>( 0.979 ) | `5580` <br>( 1.009 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.9x ) | `580130` <br>( 0.979 ) | `5580` <br>( 1.009 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.9x ) | `580130` <br>( 0.979 ) | `5580` <br>( 1.009 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.9x ) | `580130` <br>( 0.979 ) | `5580` <br>( 1.009 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.9x ) | `580130` <br>( 0.979 ) | `5580` <br>( 1.009 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `3230152` <br>( 0.9x ) | `580130` <br>( 0.979 ) | `5580` <br>( 1.009 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `2147464` <br>( 1.3x ) | `609314` <br>( 1.028 ) | `6892` <br>( 1.247 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 1.3x ) | `609314` <br>( 1.028 ) | `6892` <br>( 1.247 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 1.3x ) | `609314` <br>( 1.028 ) | `6892` <br>( 1.247 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 1.3x ) | `609314` <br>( 1.028 ) | `6892` <br>( 1.247 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 1.3x ) | `609314` <br>( 1.028 ) | `6892` <br>( 1.247 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2147464` <br>( 1.3x ) | `609314` <br>( 1.028 ) | `6892` <br>( 1.247 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `2867860` <br>( 1.0x ) | `592550` <br>( 1.0 ) | `5528` <br>( 1.0 ) | 0 |  NCHW | TVM | Fallback | RV32GCP | - |
| `2867860` <br>( **Base** ) | `592550` <br>( **Base** ) | `5528` <br>( **Base** ) | 0 |  NHWC | TVM | Fallback | RV32GCP | - |
| `1769706` <br>( 1.6x ) | `618794` <br>( 1.044 ) | `6840` <br>( 1.237 ) | 0 |  NCHW | TVM | Autotuned | RV32GCP | - |
| `1769706` <br>( 1.6x ) | `618794` <br>( 1.044 ) | `6840` <br>( 1.237 ) | 0 |  NHWC | TVM | Autotuned | RV32GCP | - |
| `1820385` <br>( 1.6x ) | `315402` <br>( 0.532 ) | `4780` <br>( 0.865 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `1820385` <br>( 1.6x ) | `315402` <br>( 0.532 ) | `4780` <br>( 0.865 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1820385` <br>( 1.6x ) | `315402` <br>( 0.532 ) | `4780` <br>( 0.865 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1820385` <br>( 1.6x ) | `315402` <br>( 0.532 ) | `4780` <br>( 0.865 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `627187` <br>( 4.6x ) | `315802` <br>( 0.533 ) | `4780` <br>( 0.865 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `420379` <br>( 6.8x ) | `315802` <br>( 0.533 ) | `4780` <br>( 0.865 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `414811` <br>( 6.9x ) | `315802` <br>( 0.533 ) | `4780` <br>( 0.865 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `1656904` <br>( 1.7x ) | `327620` <br>( 0.553 ) | `4728` <br>( 0.855 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP | - |
| `996956` <br>( 2.9x ) | `327838` <br>( 0.553 ) | `4728` <br>( 0.855 ) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `91779188` <br>( 0.8x ) | `540914` <br>( 1.017 ) | `181056` <br>( 1.0 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `86076684` <br>( 0.9x ) | `520542` <br>( 0.979 ) | `181056` <br>( 1.0 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `46542367` <br>( 1.6x ) | `521918` <br>( 0.981 ) | `181056` <br>( 1.0 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `86076687` <br>( 0.9x ) | `520544` <br>( 0.979 ) | `181056` <br>( 1.0 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `91775924` <br>( 0.8x ) | `540820` <br>( 1.017 ) | `181056` <br>( 1.0 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `91775924` <br>( 0.8x ) | `540820` <br>( 1.017 ) | `181056` <br>( 1.0 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `91775924` <br>( 0.8x ) | `540820` <br>( 1.017 ) | `181056` <br>( 1.0 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `86076684` <br>( 0.9x ) | `520542` <br>( 0.979 ) | `181056` <br>( 1.0 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `86076684` <br>( 0.9x ) | `520542` <br>( 0.979 ) | `181056` <br>( 1.0 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `86076684` <br>( 0.9x ) | `520542` <br>( 0.979 ) | `181056` <br>( 1.0 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `46557547` <br>( 1.6x ) | `521910` <br>( 0.981 ) | `181056` <br>( 1.0 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `46557547` <br>( 1.6x ) | `521912` <br>( 0.981 ) | `181056` <br>( 1.0 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `46557547` <br>( 1.6x ) | `521912` <br>( 0.981 ) | `181056` <br>( 1.0 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `86076687` <br>( 0.9x ) | `520544` <br>( 0.979 ) | `181056` <br>( 1.0 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `86076687` <br>( 0.9x ) | `520544` <br>( 0.979 ) | `181056` <br>( 1.0 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `86076687` <br>( 0.9x ) | `520544` <br>( 0.979 ) | `181056` <br>( 1.0 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `81680879` <br>( 0.9x ) | `551532` <br>( 1.037 ) | `181004` <br>( 1.0 ) | 0 |  NCHW | TVM | Fallback | RV32GCP | - |
| `76410709` <br>( **Base** ) | `531796` <br>( **Base** ) | `181004` <br>( **Base** ) | 0 |  NHWC | TVM | Fallback | RV32GCP | - |
| `37728221` <br>( 2.0x ) | `533010` <br>( 1.002 ) | `181004` <br>( 1.0 ) | 0 |  NCHW | TVM | Autotuned | RV32GCP | - |
| `76410712` <br>( 1.0x ) | `531800` <br>( 1.0 ) | `181004` <br>( 1.0 ) | 0 |  NHWC | TVM | Autotuned | RV32GCP | - |
| `49801852` <br>( 1.5x ) | `318910` <br>( 0.6 ) | `85672` <br>( 0.473 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `49801852` <br>( 1.5x ) | `318910` <br>( 0.6 ) | `85672` <br>( 0.473 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49801852` <br>( 1.5x ) | `318910` <br>( 0.6 ) | `85672` <br>( 0.473 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49801852` <br>( 1.5x ) | `318910` <br>( 0.6 ) | `85672` <br>( 0.473 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14992375` <br>( 5.1x ) | `320222` <br>( 0.602 ) | `85672` <br>( 0.473 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `9578286` <br>( 8.0x ) | `320222` <br>( 0.602 ) | `85672` <br>( 0.473 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `9531013` <br>( 8.0x ) | `320222` <br>( 0.602 ) | `85672` <br>( 0.473 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `40880383` <br>( 1.9x ) | `330644` <br>( 0.622 ) | `85620` <br>( 0.473 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP | - |
| `49304040` <br>( 1.5x ) | `333096` <br>( 0.626 ) | `85620` <br>( 0.473 ) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP | - |






## Original data

Click [here](Benchmarks-2024-02-22-TVM-GCC.csv) to download the raw files for this benchmark.