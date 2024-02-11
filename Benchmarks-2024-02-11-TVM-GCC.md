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
| `31536718` (1.0x) | `107754` (1.0) | `59536` (1.0) | 0 |  NCHW | TVM | Fallback | RV32GC |  |
| `29578962` (1.1x) | `101832` (0.945) | `59536` (1.0) | 0 |  NHWC | TVM | Fallback | RV32GC |  |
| `15873108` (2.0x) | `101286` (0.94) | `51364` (0.863) | 0 |  NCHW | TVM | Autotuned | RV32GC |  |
| `29574349` (1.1x) | `101974` (0.946) | `59536` (1.0) | 0 |  NHWC | TVM | Autotuned | RV32GC |  |
| `31536718` (1.0x) | `107754` (1.0) | `59536` (1.0) | 128 |  NCHW | TVM | Fallback | RV32GCV |  |
| `31529514` (1.0x) | `107730` (1.0) | `59536` (1.0) | 128 |  NCHW | TVM | Fallback | RV32GCV |  |
| `31536718` (1.0x) | `107754` (1.0) | `59536` (1.0) | 1024 |  NCHW | TVM | Fallback | RV32GCV |  |
| `31529514` (1.0x) | `107730` (1.0) | `59536` (1.0) | 1024 |  NCHW | TVM | Fallback | RV32GCV |  |
| `29578962` (1.1x) | `101832` (0.945) | `59536` (1.0) | 128 |  NHWC | TVM | Fallback | RV32GCV |  |
| `29578958` (1.1x) | `101832` (0.945) | `59536` (1.0) | 128 |  NHWC | TVM | Fallback | RV32GCV |  |
| `29578962` (1.1x) | `101832` (0.945) | `59536` (1.0) | 1024 |  NHWC | TVM | Fallback | RV32GCV |  |
| `29578958` (1.1x) | `101832` (0.945) | `59536` (1.0) | 1024 |  NHWC | TVM | Fallback | RV32GCV |  |
| `15873108` (2.0x) | `101286` (0.94) | `51364` (0.863) | 128 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `15873104` (2.0x) | `101288` (0.94) | `51364` (0.863) | 128 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `15873108` (2.0x) | `101286` (0.94) | `51364` (0.863) | 1024 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `15873104` (2.0x) | `101286` (0.94) | `51364` (0.863) | 1024 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `29574349` (1.1x) | `101974` (0.946) | `59536` (1.0) | 128 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `29574345` (1.1x) | `101974` (0.946) | `59536` (1.0) | 128 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `29574349` (1.1x) | `101974` (0.946) | `59536` (1.0) | 1024 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `29574345` (1.1x) | `101974` (0.946) | `59536` (1.0) | 1024 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `28034895` (1.1x) | `119608` (1.11) | `59484` (0.999) | 0 |  NCHW | TVM | Fallback | RV32GCP |  |
| `26289773` (1.2x) | `113910` (1.057) | `59484` (0.999) | 0 |  NHWC | TVM | Fallback | RV32GCP |  |
| `12897999` (2.4x) | `113210` (1.051) | `51312` (0.862) | 0 |  NCHW | TVM | Autotuned | RV32GCP |  |
| `26285154` (1.2x) | `114032` (1.058) | `59484` (0.999) | 0 |  NHWC | TVM | Autotuned | RV32GCP |  |
| `16859470` (1.9x) | `84938` (0.788) | `19224` (0.323) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC |  |
| `16859470` (1.9x) | `84938` (0.788) | `19224` (0.323) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `16859470` (1.9x) | `84938` (0.788) | `19224` (0.323) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `16859470` (1.9x) | `84938` (0.788) | `19224` (0.323) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `16859470` (1.9x) | `84938` (0.788) | `19224` (0.323) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `8513393` (3.7x) | `85408` (0.793) | `23688` (0.398) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `8513393` (3.7x) | `85410` (0.793) | `23688` (0.398) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `4600465` (6.9x) | `85408` (0.793) | `23688` (0.398) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `4600465` (6.9x) | `85410` (0.793) | `23688` (0.398) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `13443818` (2.3x) | `96894` (0.899) | `19172` (0.322) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP |  |
| `15707734` (2.0x) | `99208` (0.921) | `20324` (0.341) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP |  |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `132014570` (1.0x) | `217004` (1.0) | `108448` (1.0) | 0 |  NCHW | TVM | Fallback | RV32GC |  |
| `115757507` (1.1x) | `207906` (0.958) | `108448` (1.0) | 0 |  NHWC | TVM | Fallback | RV32GC |  |
| `57193829` (2.3x) | `211092` (0.973) | `92264` (0.851) | 0 |  NCHW | TVM | Autotuned | RV32GC |  |
| `115753589` (1.1x) | `208012` (0.959) | `108448` (1.0) | 0 |  NHWC | TVM | Autotuned | RV32GC |  |
| `132014570` (1.0x) | `217004` (1.0) | `108448` (1.0) | 128 |  NCHW | TVM | Fallback | RV32GCV |  |
| `132147940` (1.0x) | `216992` (1.0) | `108448` (1.0) | 128 |  NCHW | TVM | Fallback | RV32GCV |  |
| `132014570` (1.0x) | `217002` (1.0) | `108448` (1.0) | 1024 |  NCHW | TVM | Fallback | RV32GCV |  |
| `132147940` (1.0x) | `216992` (1.0) | `108448` (1.0) | 1024 |  NCHW | TVM | Fallback | RV32GCV |  |
| `115757507` (1.1x) | `207908` (0.958) | `108448` (1.0) | 128 |  NHWC | TVM | Fallback | RV32GCV |  |
| `115757501` (1.1x) | `207908` (0.958) | `108448` (1.0) | 128 |  NHWC | TVM | Fallback | RV32GCV |  |
| `115757507` (1.1x) | `207908` (0.958) | `108448` (1.0) | 1024 |  NHWC | TVM | Fallback | RV32GCV |  |
| `115757501` (1.1x) | `207910` (0.958) | `108448` (1.0) | 1024 |  NHWC | TVM | Fallback | RV32GCV |  |
| `57193829` (2.3x) | `211090` (0.973) | `92264` (0.851) | 128 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `57193823` (2.3x) | `211096` (0.973) | `92264` (0.851) | 128 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `57193829` (2.3x) | `211092` (0.973) | `92264` (0.851) | 1024 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `57193823` (2.3x) | `211096` (0.973) | `92264` (0.851) | 1024 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `115753589` (1.1x) | `208012` (0.959) | `108448` (1.0) | 128 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `115753583` (1.1x) | `208012` (0.959) | `108448` (1.0) | 128 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `115753589` (1.1x) | `208012` (0.959) | `108448` (1.0) | 1024 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `115753583` (1.1x) | `208012` (0.959) | `108448` (1.0) | 1024 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `134393924` (1.0x) | `229126` (1.056) | `108396` (1.0) | 0 |  NCHW | TVM | Fallback | RV32GCP |  |
| `102349260` (1.3x) | `219946` (1.014) | `108396` (1.0) | 0 |  NHWC | TVM | Fallback | RV32GCP |  |
| `44503696` (3.0x) | `222790` (1.027) | `92212` (0.85) | 0 |  NCHW | TVM | Autotuned | RV32GCP |  |
| `102345331` (1.3x) | `220022` (1.014) | `108396` (1.0) | 0 |  NHWC | TVM | Autotuned | RV32GCP |  |
| `81014730` (1.6x) | `134184` (0.618) | `55528` (0.512) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC |  |
| `81014730` (1.6x) | `134184` (0.618) | `55528` (0.512) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `81014730` (1.6x) | `134184` (0.618) | `55528` (0.512) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `81014730` (1.6x) | `134184` (0.618) | `55528` (0.512) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `81014730` (1.6x) | `134184` (0.618) | `55528` (0.512) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `29990082` (4.4x) | `135008` (0.622) | `55528` (0.512) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `29990082` (4.4x) | `135010` (0.622) | `55528` (0.512) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `8377242` (15.8x) | `135008` (0.622) | `55528` (0.512) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `8377242` (15.8x) | `135010` (0.622) | `55528` (0.512) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `62992383` (2.1x) | `146142` (0.673) | `55476` (0.512) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP |  |
| `68441624` (1.9x) | `149086` (0.687) | `55476` (0.512) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP |  |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `3230152` (1.0x) | `580142` (1.0) | `5580` (1.0) | 0 |  NCHW | TVM | Fallback | RV32GC |  |
| `3230152` (1.0x) | `580142` (1.0) | `5580` (1.0) | 0 |  NHWC | TVM | Fallback | RV32GC |  |
| `2147464` (1.5x) | `609314` (1.05) | `6892` (1.235) | 0 |  NCHW | TVM | Autotuned | RV32GC |  |
| `2147464` (1.5x) | `609314` (1.05) | `6892` (1.235) | 0 |  NHWC | TVM | Autotuned | RV32GC |  |
| `3230152` (1.0x) | `580142` (1.0) | `5580` (1.0) | 128 |  NCHW | TVM | Fallback | RV32GCV |  |
| `3230152` (1.0x) | `580130` (1.0) | `5580` (1.0) | 128 |  NCHW | TVM | Fallback | RV32GCV |  |
| `3230152` (1.0x) | `580142` (1.0) | `5580` (1.0) | 1024 |  NCHW | TVM | Fallback | RV32GCV |  |
| `3230152` (1.0x) | `580130` (1.0) | `5580` (1.0) | 1024 |  NCHW | TVM | Fallback | RV32GCV |  |
| `3230152` (1.0x) | `580142` (1.0) | `5580` (1.0) | 128 |  NHWC | TVM | Fallback | RV32GCV |  |
| `3230152` (1.0x) | `580130` (1.0) | `5580` (1.0) | 128 |  NHWC | TVM | Fallback | RV32GCV |  |
| `3230152` (1.0x) | `580142` (1.0) | `5580` (1.0) | 1024 |  NHWC | TVM | Fallback | RV32GCV |  |
| `3230152` (1.0x) | `580130` (1.0) | `5580` (1.0) | 1024 |  NHWC | TVM | Fallback | RV32GCV |  |
| `2147464` (1.5x) | `609314` (1.05) | `6892` (1.235) | 128 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `2147464` (1.5x) | `609314` (1.05) | `6892` (1.235) | 128 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `2147464` (1.5x) | `609314` (1.05) | `6892` (1.235) | 1024 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `2147464` (1.5x) | `609314` (1.05) | `6892` (1.235) | 1024 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `2147464` (1.5x) | `609314` (1.05) | `6892` (1.235) | 128 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `2147464` (1.5x) | `609314` (1.05) | `6892` (1.235) | 128 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `2147464` (1.5x) | `609314` (1.05) | `6892` (1.235) | 1024 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `2147464` (1.5x) | `609314` (1.05) | `6892` (1.235) | 1024 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `2867860` (1.1x) | `592550` (1.021) | `5528` (0.991) | 0 |  NCHW | TVM | Fallback | RV32GCP |  |
| `2867860` (1.1x) | `592550` (1.021) | `5528` (0.991) | 0 |  NHWC | TVM | Fallback | RV32GCP |  |
| `1769706` (1.8x) | `618794` (1.067) | `6840` (1.226) | 0 |  NCHW | TVM | Autotuned | RV32GCP |  |
| `1769706` (1.8x) | `618794` (1.067) | `6840` (1.226) | 0 |  NHWC | TVM | Autotuned | RV32GCP |  |
| `2023538` (1.6x) | `315248` (0.543) | `4780` (0.857) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC |  |
| `2023540` (1.6x) | `315254` (0.543) | `4780` (0.857) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `2023540` (1.6x) | `315254` (0.543) | `4780` (0.857) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `2023540` (1.6x) | `315254` (0.543) | `4780` (0.857) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `2023540` (1.6x) | `315254` (0.543) | `4780` (0.857) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `662387` (4.9x) | `315038` (0.543) | `4780` (0.857) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `662389` (4.9x) | `315044` (0.543) | `4780` (0.857) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `482517` (6.7x) | `315044` (0.543) | `4780` (0.857) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `482517` (6.7x) | `315044` (0.543) | `4780` (0.857) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `1927607` (1.7x) | `327486` (0.564) | `4728` (0.847) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP |  |
| `996956` (3.2x) | `327838` (0.565) | `4728` (0.847) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP |  |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `91779188` (1.0x) | `540916` (1.0) | `181056` (1.0) | 0 |  NCHW | TVM | Fallback | RV32GC |  |
| `86076684` (1.1x) | `520542` (0.962) | `181056` (1.0) | 0 |  NHWC | TVM | Fallback | RV32GC |  |
| `46542367` (2.0x) | `521918` (0.965) | `181056` (1.0) | 0 |  NCHW | TVM | Autotuned | RV32GC |  |
| `86076687` (1.1x) | `520544` (0.962) | `181056` (1.0) | 0 |  NHWC | TVM | Autotuned | RV32GC |  |
| `91779188` (1.0x) | `540914` (1.0) | `181056` (1.0) | 128 |  NCHW | TVM | Fallback | RV32GCV |  |
| `91775924` (1.0x) | `540820` (1.0) | `181056` (1.0) | 128 |  NCHW | TVM | Fallback | RV32GCV |  |
| `91779188` (1.0x) | `540914` (1.0) | `181056` (1.0) | 1024 |  NCHW | TVM | Fallback | RV32GCV |  |
| `91775924` (1.0x) | `540822` (1.0) | `181056` (1.0) | 1024 |  NCHW | TVM | Fallback | RV32GCV |  |
| `86076684` (1.1x) | `520542` (0.962) | `181056` (1.0) | 128 |  NHWC | TVM | Fallback | RV32GCV |  |
| `86076684` (1.1x) | `520542` (0.962) | `181056` (1.0) | 128 |  NHWC | TVM | Fallback | RV32GCV |  |
| `86076684` (1.1x) | `520542` (0.962) | `181056` (1.0) | 1024 |  NHWC | TVM | Fallback | RV32GCV |  |
| `86076684` (1.1x) | `520542` (0.962) | `181056` (1.0) | 1024 |  NHWC | TVM | Fallback | RV32GCV |  |
| `46542367` (2.0x) | `521920` (0.965) | `181056` (1.0) | 128 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `46557547` (2.0x) | `521910` (0.965) | `181056` (1.0) | 128 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `46542367` (2.0x) | `521920` (0.965) | `181056` (1.0) | 1024 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `46557547` (2.0x) | `521912` (0.965) | `181056` (1.0) | 1024 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `86076687` (1.1x) | `520544` (0.962) | `181056` (1.0) | 128 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `86076687` (1.1x) | `520544` (0.962) | `181056` (1.0) | 128 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `86076687` (1.1x) | `520544` (0.962) | `181056` (1.0) | 1024 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `86076687` (1.1x) | `520544` (0.962) | `181056` (1.0) | 1024 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `81680879` (1.1x) | `551532` (1.02) | `181004` (1.0) | 0 |  NCHW | TVM | Fallback | RV32GCP |  |
| `76410709` (1.2x) | `531796` (0.983) | `181004` (1.0) | 0 |  NHWC | TVM | Fallback | RV32GCP |  |
| `37728221` (2.4x) | `533010` (0.985) | `181004` (1.0) | 0 |  NCHW | TVM | Autotuned | RV32GCP |  |
| `76410712` (1.2x) | `531800` (0.983) | `181004` (1.0) | 0 |  NHWC | TVM | Autotuned | RV32GCP |  |
| `49801846` (1.8x) | `318762` (0.589) | `85672` (0.473) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC |  |
| `49801846` (1.8x) | `318762` (0.589) | `85672` (0.473) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `49801846` (1.8x) | `318762` (0.589) | `85672` (0.473) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `49801846` (1.8x) | `318762` (0.589) | `85672` (0.473) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `49801846` (1.8x) | `318762` (0.589) | `85672` (0.473) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `22057141` (4.2x) | `319530` (0.591) | `85672` (0.473) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `22057141` (4.2x) | `319532` (0.591) | `85672` (0.473) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `10627692` (8.6x) | `319530` (0.591) | `85672` (0.473) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `10627692` (8.6x) | `319532` (0.591) | `85672` (0.473) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `40880380` (2.2x) | `330522` (0.611) | `85620` (0.473) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP |  |
| `49304040` (1.9x) | `333098` (0.616) | `85620` (0.473) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP |  |






## Original data

Click [here](Benchmarks-2024-02-11-TVM-GCC.csv) to download the raw files for this benchmark.