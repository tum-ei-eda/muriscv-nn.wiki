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
| `31536718` (0.5x) | `107754` (1.269) | `59536` (3.097) | 0 |  NCHW | TVM | Fallback | RV32GC |  |
| `29578962` (0.6x) | `101832` (1.199) | `59536` (3.097) | 0 |  NHWC | TVM | Fallback | RV32GC |  |
| `15873108` (1.1x) | `101288` (1.192) | `51364` (2.672) | 0 |  NCHW | TVM | Autotuned | RV32GC |  |
| `29574349` (0.6x) | `101974` (1.201) | `59536` (3.097) | 0 |  NHWC | TVM | Autotuned | RV32GC |  |
| `16859470` (1.0x) | `84938` (1.0) | `19224` (1.0) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC |  |
| `16859470` (1.0x) | `84938` (1.0) | `19224` (1.0) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `16859470` (1.0x) | `84938` (1.0) | `19224` (1.0) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `8513393` (2.0x) | `85408` (1.006) | `23688` (1.232) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `4600465` (3.7x) | `85408` (1.006) | `23688` (1.232) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `13443818` (1.3x) | `96894` (1.141) | `19172` (0.997) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP |  |
| `15707734` (1.1x) | `99208` (1.168) | `20324` (1.057) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP |  |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `132014570` (0.6x) | `217002` (1.617) | `108448` (1.953) | 0 |  NCHW | TVM | Fallback | RV32GC |  |
| `115757507` (0.7x) | `207908` (1.549) | `108448` (1.953) | 0 |  NHWC | TVM | Fallback | RV32GC |  |
| `57193829` (1.4x) | `211092` (1.573) | `92264` (1.662) | 0 |  NCHW | TVM | Autotuned | RV32GC |  |
| `115753589` (0.7x) | `208014` (1.55) | `108448` (1.953) | 0 |  NHWC | TVM | Autotuned | RV32GC |  |
| `81014730` (1.0x) | `134184` (1.0) | `55528` (1.0) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC |  |
| `81014730` (1.0x) | `134184` (1.0) | `55528` (1.0) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `81014730` (1.0x) | `134184` (1.0) | `55528` (1.0) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `29990082` (2.7x) | `135008` (1.006) | `55528` (1.0) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `8377242` (9.7x) | `135008` (1.006) | `55528` (1.0) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `62992383` (1.3x) | `146142` (1.089) | `55476` (0.999) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP |  |
| `68441624` (1.2x) | `149084` (1.111) | `55476` (0.999) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP |  |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `3230152` (0.6x) | `580142` (1.84) | `5580` (1.167) | 0 |  NCHW | TVM | Fallback | RV32GC |  |
| `3230152` (0.6x) | `580142` (1.84) | `5580` (1.167) | 0 |  NHWC | TVM | Fallback | RV32GC |  |
| `2147464` (0.9x) | `609314` (1.933) | `6892` (1.442) | 0 |  NCHW | TVM | Autotuned | RV32GC |  |
| `2147464` (0.9x) | `609314` (1.933) | `6892` (1.442) | 0 |  NHWC | TVM | Autotuned | RV32GC |  |
| `2023540` (1.0x) | `315254` (1.0) | `4780` (1.0) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC |  |
| `2023540` (1.0x) | `315254` (1.0) | `4780` (1.0) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `2023540` (1.0x) | `315254` (1.0) | `4780` (1.0) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `662389` (3.1x) | `315044` (0.999) | `4780` (1.0) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `482517` (4.2x) | `315044` (0.999) | `4780` (1.0) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `1927607` (1.0x) | `327486` (1.039) | `4728` (0.989) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP |  |
| `996956` (2.0x) | `327838` (1.04) | `4728` (0.989) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP |  |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `91779188` (0.5x) | `540916` (1.697) | `181056` (2.113) | 0 |  NCHW | TVM | Fallback | RV32GC |  |
| `86076684` (0.6x) | `520542` (1.633) | `181056` (2.113) | 0 |  NHWC | TVM | Fallback | RV32GC |  |
| `46542367` (1.1x) | `521918` (1.637) | `181056` (2.113) | 0 |  NCHW | TVM | Autotuned | RV32GC |  |
| `86076687` (0.6x) | `520544` (1.633) | `181056` (2.113) | 0 |  NHWC | TVM | Autotuned | RV32GC |  |
| `49801846` (1.0x) | `318762` (1.0) | `85672` (1.0) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC |  |
| `49801846` (1.0x) | `318762` (1.0) | `85672` (1.0) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `49801846` (1.0x) | `318762` (1.0) | `85672` (1.0) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `22057141` (2.3x) | `319530` (1.002) | `85672` (1.0) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `10627692` (4.7x) | `319530` (1.002) | `85672` (1.0) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `40880380` (1.2x) | `330500` (1.037) | `85620` (0.999) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP |  |
| `49304040` (1.0x) | `333074` (1.045) | `85620` (0.999) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP |  |






## Original data

Click [here](Benchmarks-2024-02-11-TVM-GCC.csv) to download the raw files for this benchmark.