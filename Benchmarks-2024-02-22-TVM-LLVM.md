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
| `33508602` <br>( 0.3x ) | `109102` <br>( 1.044 ) | `59508` <br>( 1.0 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `27511073` <br>( 0.3x ) | `102506` <br>( 0.981 ) | `59508` <br>( 1.0 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `13706216` <br>( 0.7x ) | `102504` <br>( 0.98 ) | `51336` <br>( 0.863 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `27505623` <br>( 0.3x ) | `102618` <br>( 0.982 ) | `59508` <br>( 1.0 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `3384606` <br>( 2.8x ) | `105404` <br>( 1.008 ) | `59508` <br>( 1.0 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3384606` <br>( 2.8x ) | `105404` <br>( 1.008 ) | `59508` <br>( 1.0 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3384606` <br>( 2.8x ) | `105404` <br>( 1.008 ) | `59508` <br>( 1.0 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `9566669` <br>( 1.0x ) | `103606` <br>( 0.991 ) | `59508` <br>( 1.0 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `6682669` <br>( 1.4x ) | `103606` <br>( 0.991 ) | `59508` <br>( 1.0 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `6682669` <br>( 1.4x ) | `103606` <br>( 0.991 ) | `59508` <br>( 1.0 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `5607715` <br>( 1.7x ) | `106776` <br>( 1.021 ) | `51336` <br>( 0.863 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `3881984` <br>( 2.5x ) | `106776` <br>( 1.021 ) | `51336` <br>( 0.863 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `3888762` <br>( 2.5x ) | `106776` <br>( 1.021 ) | `51336` <br>( 0.863 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `9565134` <br>( **Base** ) | `104544` <br>( **Base** ) | `59508` <br>( **Base** ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `6683403` <br>( 1.4x ) | `104544` <br>( 1.0 ) | `59508` <br>( 1.0 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `6690181` <br>( 1.4x ) | `104544` <br>( 1.0 ) | `59508` <br>( 1.0 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15615253` <br>( 0.6x ) | `90744` <br>( 0.868 ) | `19212` <br>( 0.323 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `6838472` <br>( 1.4x ) | `93956` <br>( 0.899 ) | `19212` <br>( 0.323 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5367945` <br>( 1.8x ) | `93956` <br>( 0.899 ) | `19212` <br>( 0.323 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5374723` <br>( 1.8x ) | `93956` <br>( 0.899 ) | `19212` <br>( 0.323 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5393590` <br>( 1.8x ) | `90936` <br>( 0.87 ) | `23676` <br>( 0.398 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `3650062` <br>( 2.6x ) | `90936` <br>( 0.87 ) | `23676` <br>( 0.398 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `3656840` <br>( 2.6x ) | `90936` <br>( 0.87 ) | `23676` <br>( 0.398 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `144789098` <br>( 0.2x ) | `218264` <br>( 1.035 ) | `108420` <br>( 1.0 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `112394400` <br>( 0.3x ) | `209174` <br>( 0.992 ) | `108420` <br>( 1.0 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `53701816` <br>( 0.7x ) | `212580` <br>( 1.008 ) | `92236` <br>( 0.851 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `112389726` <br>( 0.3x ) | `209264` <br>( 0.992 ) | `108420` <br>( 1.0 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `12825990` <br>( 2.8x ) | `213676` <br>( 1.013 ) | `108420` <br>( 1.0 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `12825992` <br>( 2.8x ) | `213684` <br>( 1.013 ) | `108420` <br>( 1.0 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `12825990` <br>( 2.8x ) | `213676` <br>( 1.013 ) | `108420` <br>( 1.0 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `36071695` <br>( 1.0x ) | `210194` <br>( 0.997 ) | `108420` <br>( 1.0 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `24311825` <br>( 1.5x ) | `210202` <br>( 0.997 ) | `108420` <br>( 1.0 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `24311825` <br>( 1.5x ) | `210202` <br>( 0.997 ) | `108420` <br>( 1.0 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `19686221` <br>( 1.8x ) | `226234` <br>( 1.073 ) | `92236` <br>( 0.851 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `13965592` <br>( 2.6x ) | `226234` <br>( 1.073 ) | `92236` <br>( 0.851 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `14023205` <br>( 2.6x ) | `226234` <br>( 1.073 ) | `92236` <br>( 0.851 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `36069954` <br>( **Base** ) | `210930` <br>( **Base** ) | `108420` <br>( **Base** ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `24309153` <br>( 1.5x ) | `210938` <br>( 1.0 ) | `108420` <br>( 1.0 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `24315929` <br>( 1.5x ) | `210930` <br>( 1.0 ) | `108420` <br>( 1.0 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `58407308` <br>( 0.6x ) | `138192` <br>( 0.655 ) | `55516` <br>( 0.512 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `28255208` <br>( 1.3x ) | `141914` <br>( 0.673 ) | `55516` <br>( 0.512 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `13704813` <br>( 2.6x ) | `141914` <br>( 0.673 ) | `55516` <br>( 0.512 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `12134631` <br>( 3.0x ) | `141914` <br>( 0.673 ) | `55516` <br>( 0.512 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `15905989` <br>( 2.3x ) | `139024` <br>( 0.659 ) | `55516` <br>( 0.512 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `6531691` <br>( 5.5x ) | `139024` <br>( 0.659 ) | `55516` <br>( 0.512 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `5360777` <br>( 6.7x ) | `139024` <br>( 0.659 ) | `55516` <br>( 0.512 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `3404880` <br>( 0.4x ) | `581362` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `3404880` <br>( 0.4x ) | `581362` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `2245737` <br>( 0.6x ) | `609080` <br>( 1.014 ) | `6884` <br>( 1.0 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `2245737` <br>( 0.6x ) | `609080` <br>( 1.014 ) | `6884` <br>( 1.0 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `984695` <br>( 1.3x ) | `581106` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `984695` <br>( 1.3x ) | `581106` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `984693` <br>( 1.3x ) | `581098` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `984695` <br>( 1.3x ) | `581106` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `984693` <br>( 1.3x ) | `581098` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `984693` <br>( 1.3x ) | `581098` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `1280619` <br>( 1.0x ) | `600432` <br>( 1.0 ) | `6884` <br>( 1.0 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1148032` <br>( 1.1x ) | `600432` <br>( 1.0 ) | `6884` <br>( 1.0 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1151904` <br>( 1.1x ) | `600432` <br>( 1.0 ) | `6884` <br>( 1.0 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1280619` <br>( **Base** ) | `600432` <br>( **Base** ) | `6884` <br>( **Base** ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1148032` <br>( 1.1x ) | `600432` <br>( 1.0 ) | `6884` <br>( 1.0 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1151904` <br>( 1.1x ) | `600432` <br>( 1.0 ) | `6884` <br>( 1.0 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1724219` <br>( 0.7x ) | `315976` <br>( 0.526 ) | `4772` <br>( 0.693 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `620488` <br>( 2.1x ) | `316614` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `421128` <br>( 3.0x ) | `316614` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `405102` <br>( 3.2x ) | `316608` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `618525` <br>( 2.1x ) | `316516` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `414660` <br>( 3.1x ) | `316518` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `409173` <br>( 3.1x ) | `316518` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `96665972` <br>( 0.3x ) | `545176` <br>( 1.041 ) | `181032` <br>( 1.0 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `79940190` <br>( 0.4x ) | `521128` <br>( 0.995 ) | `181032` <br>( 1.0 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `42404605` <br>( 0.7x ) | `525206` <br>( 1.003 ) | `181032` <br>( 1.0 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `79940189` <br>( 0.4x ) | `521126` <br>( 0.995 ) | `181032` <br>( 1.0 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `11010121` <br>( 2.8x ) | `532512` <br>( 1.017 ) | `181032` <br>( 1.0 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `11010119` <br>( 2.8x ) | `532508` <br>( 1.017 ) | `181032` <br>( 1.0 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `11010120` <br>( 2.8x ) | `532512` <br>( 1.017 ) | `181032` <br>( 1.0 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `30451802` <br>( 1.0x ) | `523638` <br>( 1.0 ) | `181032` <br>( 1.0 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `22700929` <br>( 1.3x ) | `523638` <br>( 1.0 ) | `181032` <br>( 1.0 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `22307809` <br>( 1.4x ) | `523638` <br>( 1.0 ) | `181032` <br>( 1.0 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `24965513` <br>( 1.2x ) | `550722` <br>( 1.051 ) | `181032` <br>( 1.0 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `19204882` <br>( 1.6x ) | `550722` <br>( 1.051 ) | `181032` <br>( 1.0 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `19039942` <br>( 1.6x ) | `550718` <br>( 1.051 ) | `181032` <br>( 1.0 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `30450319` <br>( **Base** ) | `523750` <br>( **Base** ) | `181032` <br>( **Base** ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `22698969` <br>( 1.3x ) | `523748` <br>( 1.0 ) | `181032` <br>( 1.0 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `22305797` <br>( 1.4x ) | `523746` <br>( 1.0 ) | `181032` <br>( 1.0 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `46765906` <br>( 0.7x ) | `323762` <br>( 0.618 ) | `85664` <br>( 0.473 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `19684204` <br>( 1.5x ) | `327948` <br>( 0.626 ) | `85664` <br>( 0.473 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14888472` <br>( 2.0x ) | `327942` <br>( 0.626 ) | `85664` <br>( 0.473 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14671294` <br>( 2.1x ) | `327944` <br>( 0.626 ) | `85664` <br>( 0.473 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14675146` <br>( 2.1x ) | `325034` <br>( 0.621 ) | `85664` <br>( 0.473 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `9540606` <br>( 3.2x ) | `325034` <br>( 0.621 ) | `85664` <br>( 0.473 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `9498994` <br>( 3.2x ) | `325036` <br>( 0.621 ) | `85664` <br>( 0.473 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |






## Original data

Click [here](Benchmarks-2024-02-22-TVM-LLVM.csv) to download the raw files for this benchmark.