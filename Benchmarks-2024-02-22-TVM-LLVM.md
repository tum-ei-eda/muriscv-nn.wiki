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
| `33508602` <br>( 0.5x ) | `109102` <br>( 1.202 ) | `59508` <br>( 3.097 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `27511073` <br>( 0.6x ) | `102506` <br>( 1.13 ) | `59508` <br>( 3.097 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `13706216` <br>( 1.1x ) | `102504` <br>( 1.13 ) | `51336` <br>( 2.672 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `27505623` <br>( 0.6x ) | `102618` <br>( 1.131 ) | `59508` <br>( 3.097 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `3384606` <br>( 4.6x ) | `105404` <br>( 1.162 ) | `59508` <br>( 3.097 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3384606` <br>( 4.6x ) | `105404` <br>( 1.162 ) | `59508` <br>( 3.097 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `9566669` <br>( 1.6x ) | `103606` <br>( 1.142 ) | `59508` <br>( 3.097 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `6682669` <br>( 2.3x ) | `103606` <br>( 1.142 ) | `59508` <br>( 3.097 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `5607715` <br>( 2.8x ) | `106776` <br>( 1.177 ) | `51336` <br>( 2.672 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `3881984` <br>( 4.0x ) | `106776` <br>( 1.177 ) | `51336` <br>( 2.672 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `9565134` <br>( 1.6x ) | `104544` <br>( 1.152 ) | `59508` <br>( 3.097 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `6683403` <br>( 2.3x ) | `104544` <br>( 1.152 ) | `59508` <br>( 3.097 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15615253` <br>( **Base** ) | `90744` <br>( **Base** ) | `19212` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `6838472` <br>( 2.3x ) | `93956` <br>( 1.035 ) | `19212` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5367945` <br>( 2.9x ) | `93956` <br>( 1.035 ) | `19212` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5393590` <br>( 2.9x ) | `90936` <br>( 1.002 ) | `23676` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `3650062` <br>( 4.3x ) | `90936` <br>( 1.002 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `144789096` <br>( 0.4x ) | `218256` <br>( 1.579 ) | `108420` <br>( 1.953 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `112394400` <br>( 0.5x ) | `209174` <br>( 1.514 ) | `108420` <br>( 1.953 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `53701816` <br>( 1.1x ) | `212580` <br>( 1.538 ) | `92236` <br>( 1.661 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `112389726` <br>( 0.5x ) | `209264` <br>( 1.514 ) | `108420` <br>( 1.953 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `12825992` <br>( 4.6x ) | `213684` <br>( 1.546 ) | `108420` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `12825993` <br>( 4.6x ) | `213686` <br>( 1.546 ) | `108420` <br>( 1.953 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `36071695` <br>( 1.6x ) | `210194` <br>( 1.521 ) | `108420` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `24311823` <br>( 2.4x ) | `210194` <br>( 1.521 ) | `108420` <br>( 1.953 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `19686220` <br>( 3.0x ) | `226232` <br>( 1.637 ) | `92236` <br>( 1.661 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `13965592` <br>( 4.2x ) | `226234` <br>( 1.637 ) | `92236` <br>( 1.661 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `36069956` <br>( 1.6x ) | `210938` <br>( 1.526 ) | `108420` <br>( 1.953 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `24309151` <br>( 2.4x ) | `210930` <br>( 1.526 ) | `108420` <br>( 1.953 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `58407308` <br>( **Base** ) | `138192` <br>( **Base** ) | `55516` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `28255208` <br>( 2.1x ) | `141914` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `13704813` <br>( 4.3x ) | `141914` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `15905989` <br>( 3.7x ) | `139024` <br>( 1.006 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `6531691` <br>( 8.9x ) | `139024` <br>( 1.006 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `3404880` <br>( 0.5x ) | `581362` <br>( 1.84 ) | `5572` <br>( 1.168 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `3404880` <br>( 0.5x ) | `581362` <br>( 1.84 ) | `5572` <br>( 1.168 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `2245737` <br>( 0.8x ) | `609080` <br>( 1.928 ) | `6884` <br>( 1.443 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `2245737` <br>( 0.8x ) | `609080` <br>( 1.928 ) | `6884` <br>( 1.443 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `984695` <br>( 1.8x ) | `581106` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `984693` <br>( 1.8x ) | `581098` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `984693` <br>( 1.8x ) | `581098` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `984693` <br>( 1.8x ) | `581098` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `1280619` <br>( 1.3x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1148032` <br>( 1.5x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1280619` <br>( 1.3x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1148032` <br>( 1.5x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1724220` <br>( **Base** ) | `315978` <br>( **Base** ) | `4772` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `620487` <br>( 2.8x ) | `316612` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `421127` <br>( 4.1x ) | `316612` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `618526` <br>( 2.8x ) | `316518` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `414659` <br>( 4.2x ) | `316516` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `96665972` <br>( 0.5x ) | `545176` <br>( 1.684 ) | `181032` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `79940189` <br>( 0.6x ) | `521126` <br>( 1.61 ) | `181032` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `42404611` <br>( 1.1x ) | `525222` <br>( 1.622 ) | `181032` <br>( 2.113 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `79940189` <br>( 0.6x ) | `521126` <br>( 1.61 ) | `181032` <br>( 2.113 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `11010120` <br>( 4.2x ) | `532510` <br>( 1.645 ) | `181032` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `11010120` <br>( 4.2x ) | `532510` <br>( 1.645 ) | `181032` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `30451801` <br>( 1.5x ) | `523636` <br>( 1.617 ) | `181032` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `22700930` <br>( 2.1x ) | `523638` <br>( 1.617 ) | `181032` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `24965513` <br>( 1.9x ) | `550720` <br>( 1.701 ) | `181032` <br>( 2.113 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `19204881` <br>( 2.4x ) | `550716` <br>( 1.701 ) | `181032` <br>( 2.113 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `30450317` <br>( 1.5x ) | `523748` <br>( 1.618 ) | `181032` <br>( 2.113 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `22698971` <br>( 2.1x ) | `523750` <br>( 1.618 ) | `181032` <br>( 2.113 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `46765905` <br>( **Base** ) | `323758` <br>( **Base** ) | `85664` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `19684204` <br>( 2.4x ) | `327948` <br>( 1.013 ) | `85664` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14888473` <br>( 3.1x ) | `327946` <br>( 1.013 ) | `85664` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14675145` <br>( 3.2x ) | `325032` <br>( 1.004 ) | `85664` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `9540606` <br>( 4.9x ) | `325034` <br>( 1.004 ) | `85664` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |






## Original data

Click [here](Benchmarks-2024-02-22-TVM-LLVM.csv) to download the raw files for this benchmark.