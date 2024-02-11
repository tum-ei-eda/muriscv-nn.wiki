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


- TVM :  Nightly Pre-Build 


- Spike : 0bc176b3fca43560b9e8586cdbc41cfde073e17a
- Spike PK : 7e9b671c0415dfd7b562ac934feb9380075d4aa2



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes




## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `33508602` (0.5x) | `109102` (1.205) | `59508` (3.097) | 0 |  NCHW | TVM | Fallback | RV32GC |  |
| `27511073` (0.6x) | `102506` (1.133) | `59508` (3.097) | 0 |  NHWC | TVM | Fallback | RV32GC |  |
| `13706216` (1.1x) | `102504` (1.133) | `51336` (2.672) | 0 |  NCHW | TVM | Autotuned | RV32GC |  |
| `27505623` (0.6x) | `102618` (1.134) | `59508` (3.097) | 0 |  NHWC | TVM | Autotuned | RV32GC |  |
| `15615223` (1.0x) | `90510` (1.0) | `19212` (1.0) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC |  |
| `15615202` (1.0x) | `90930` (1.005) | `19212` (1.0) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `15615202` (1.0x) | `90930` (1.005) | `19212` (1.0) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `7407276` (2.1x) | `90216` (0.997) | `23676` (1.232) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `3759264` (4.2x) | `90216` (0.997) | `23676` (1.232) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `144789096` (0.4x) | `218256` (1.582) | `108420` (1.953) | 0 |  NCHW | TVM | Fallback | RV32GC |  |
| `112394400` (0.5x) | `209174` (1.516) | `108420` (1.953) | 0 |  NHWC | TVM | Fallback | RV32GC |  |
| `53701816` (1.1x) | `212580` (1.541) | `92236` (1.661) | 0 |  NCHW | TVM | Autotuned | RV32GC |  |
| `112389726` (0.5x) | `209264` (1.517) | `108420` (1.953) | 0 |  NHWC | TVM | Autotuned | RV32GC |  |
| `58402822` (1.0x) | `137958` (1.0) | `55516` (1.0) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC |  |
| `58413082` (1.0x) | `138616` (1.005) | `55516` (1.0) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `58413082` (1.0x) | `138616` (1.005) | `55516` (1.0) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `27976928` (2.1x) | `138304` (1.003) | `55516` (1.0) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `8035106` (7.3x) | `138304` (1.003) | `55516` (1.0) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `3404880` (0.6x) | `581362` (1.841) | `5572` (1.168) | 0 |  NCHW | TVM | Fallback | RV32GC |  |
| `3404882` (0.6x) | `581370` (1.841) | `5572` (1.168) | 0 |  NHWC | TVM | Fallback | RV32GC |  |
| `2245737` (0.8x) | `609080` (1.929) | `6884` (1.443) | 0 |  NCHW | TVM | Autotuned | RV32GC |  |
| `2245737` (0.8x) | `609080` (1.929) | `6884` (1.443) | 0 |  NHWC | TVM | Autotuned | RV32GC |  |
| `1893649` (1.0x) | `315744` (1.0) | `4772` (1.0) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC |  |
| `1893657` (1.0x) | `316076` (1.001) | `4772` (1.0) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `1893656` (1.0x) | `316076` (1.001) | `4772` (1.0) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `639280` (3.0x) | `315740` (1.0) | `4772` (1.0) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `465830` (4.1x) | `315734` (1.0) | `4772` (1.0) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `96665970` (0.5x) | `545172` (1.685) | `181032` (2.113) | 0 |  NCHW | TVM | Fallback | RV32GC |  |
| `79940189` (0.6x) | `521126` (1.611) | `181032` (2.113) | 0 |  NHWC | TVM | Fallback | RV32GC |  |
| `42404603` (1.1x) | `525206` (1.623) | `181032` (2.113) | 0 |  NCHW | TVM | Autotuned | RV32GC |  |
| `79940192` (0.6x) | `521130` (1.611) | `181032` (2.113) | 0 |  NHWC | TVM | Autotuned | RV32GC |  |
| `46765906` (1.0x) | `323534` (1.0) | `85664` (1.0) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC |  |
| `46760737` (1.0x) | `324916` (1.004) | `85664` (1.0) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `46760737` (1.0x) | `324916` (1.004) | `85664` (1.0) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `21141100` (2.2x) | `324314` (1.002) | `85664` (1.0) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `10453920` (4.5x) | `324316` (1.002) | `85664` (1.0) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |






## Original data

Click [here](Benchmarks-2024-02-11-TVM-LLVM.csv) to download the raw files for this benchmark.