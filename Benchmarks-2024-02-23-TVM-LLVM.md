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
| `3384606` <br>( 4.6x ) | `105404` <br>( 1.162 ) | `59508` <br>( 3.097 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `9566669` <br>( 1.6x ) | `103606` <br>( 1.142 ) | `59508` <br>( 3.097 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `6682669` <br>( 2.3x ) | `103606` <br>( 1.142 ) | `59508` <br>( 3.097 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `6682669` <br>( 2.3x ) | `103606` <br>( 1.142 ) | `59508` <br>( 3.097 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `5607715` <br>( 2.8x ) | `106776` <br>( 1.177 ) | `51336` <br>( 2.672 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `3881984` <br>( 4.0x ) | `106776` <br>( 1.177 ) | `51336` <br>( 2.672 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `3888762` <br>( 4.0x ) | `106776` <br>( 1.177 ) | `51336` <br>( 2.672 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `9565134` <br>( 1.6x ) | `104544` <br>( 1.152 ) | `59508` <br>( 3.097 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `6683403` <br>( 2.3x ) | `104544` <br>( 1.152 ) | `59508` <br>( 3.097 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `6690181` <br>( 2.3x ) | `104544` <br>( 1.152 ) | `59508` <br>( 3.097 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15615253` <br>( **Base** ) | `90744` <br>( **Base** ) | `19212` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `6838472` <br>( 2.3x ) | `93956` <br>( 1.035 ) | `19212` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5367945` <br>( 2.9x ) | `93956` <br>( 1.035 ) | `19212` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5374723` <br>( 2.9x ) | `93956` <br>( 1.035 ) | `19212` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5393590` <br>( 2.9x ) | `90936` <br>( 1.002 ) | `23676` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `3650062` <br>( 4.3x ) | `90936` <br>( 1.002 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `3656840` <br>( 4.3x ) | `90936` <br>( 1.002 ) | `23676` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `144789099` <br>( 0.4x ) | `218266` <br>( 1.579 ) | `108420` <br>( 1.953 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `112394402` <br>( 0.5x ) | `209182` <br>( 1.514 ) | `108420` <br>( 1.953 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `53701816` <br>( 1.1x ) | `212580` <br>( 1.538 ) | `92236` <br>( 1.661 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `112389724` <br>( 0.5x ) | `209256` <br>( 1.514 ) | `108420` <br>( 1.953 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `12825991` <br>( 4.6x ) | `213678` <br>( 1.546 ) | `108420` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `12825991` <br>( 4.6x ) | `213678` <br>( 1.546 ) | `108420` <br>( 1.953 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `12825993` <br>( 4.6x ) | `213686` <br>( 1.546 ) | `108420` <br>( 1.953 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `36071695` <br>( 1.6x ) | `210194` <br>( 1.521 ) | `108420` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `24311825` <br>( 2.4x ) | `210202` <br>( 1.521 ) | `108420` <br>( 1.953 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `24311825` <br>( 2.4x ) | `210202` <br>( 1.521 ) | `108420` <br>( 1.953 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `19686221` <br>( 3.0x ) | `226234` <br>( 1.637 ) | `92236` <br>( 1.661 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `13965591` <br>( 4.2x ) | `226232` <br>( 1.637 ) | `92236` <br>( 1.661 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `14023204` <br>( 4.2x ) | `226232` <br>( 1.637 ) | `92236` <br>( 1.661 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `36069954` <br>( 1.6x ) | `210930` <br>( 1.526 ) | `108420` <br>( 1.953 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `24309151` <br>( 2.4x ) | `210930` <br>( 1.526 ) | `108420` <br>( 1.953 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `24315931` <br>( 2.4x ) | `210938` <br>( 1.526 ) | `108420` <br>( 1.953 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `58407308` <br>( **Base** ) | `138192` <br>( **Base** ) | `55516` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `28255208` <br>( 2.1x ) | `141914` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `13704813` <br>( 4.3x ) | `141914` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `12134631` <br>( 4.8x ) | `141914` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `15905989` <br>( 3.7x ) | `139024` <br>( 1.006 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `6531691` <br>( 8.9x ) | `139024` <br>( 1.006 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `5360777` <br>( 10.9x ) | `139024` <br>( 1.006 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `3404880` <br>( 0.5x ) | `581362` <br>( 1.84 ) | `5572` <br>( 1.168 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `3404882` <br>( 0.5x ) | `581370` <br>( 1.84 ) | `5572` <br>( 1.168 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `2245737` <br>( 0.8x ) | `609080` <br>( 1.928 ) | `6884` <br>( 1.443 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `2245737` <br>( 0.8x ) | `609080` <br>( 1.928 ) | `6884` <br>( 1.443 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `984695` <br>( 1.8x ) | `581106` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `984695` <br>( 1.8x ) | `581106` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `984695` <br>( 1.8x ) | `581106` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `984693` <br>( 1.8x ) | `581098` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `984695` <br>( 1.8x ) | `581106` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `984695` <br>( 1.8x ) | `581106` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `1280619` <br>( 1.3x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1148032` <br>( 1.5x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1151904` <br>( 1.5x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1280619` <br>( 1.3x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1148032` <br>( 1.5x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1151904` <br>( 1.5x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1724220` <br>( **Base** ) | `315978` <br>( **Base** ) | `4772` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `620488` <br>( 2.8x ) | `316614` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `421126` <br>( 4.1x ) | `316610` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `405104` <br>( 4.3x ) | `316614` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `618527` <br>( 2.8x ) | `316520` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `414660` <br>( 4.2x ) | `316518` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `409172` <br>( 4.2x ) | `316514` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `96665970` <br>( 0.5x ) | `545172` <br>( 1.684 ) | `181032` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `79940190` <br>( 0.6x ) | `521128` <br>( 1.61 ) | `181032` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `42404606` <br>( 1.1x ) | `525210` <br>( 1.622 ) | `181032` <br>( 2.113 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `79940190` <br>( 0.6x ) | `521128` <br>( 1.61 ) | `181032` <br>( 2.113 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `11010119` <br>( 4.2x ) | `532508` <br>( 1.645 ) | `181032` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `11010121` <br>( 4.2x ) | `532510` <br>( 1.645 ) | `181032` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `11010118` <br>( 4.2x ) | `532506` <br>( 1.645 ) | `181032` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `30451802` <br>( 1.5x ) | `523638` <br>( 1.617 ) | `181032` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `22700929` <br>( 2.1x ) | `523636` <br>( 1.617 ) | `181032` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `22307809` <br>( 2.1x ) | `523636` <br>( 1.617 ) | `181032` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `24965514` <br>( 1.9x ) | `550736` <br>( 1.701 ) | `181032` <br>( 2.113 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `19204885` <br>( 2.4x ) | `550734` <br>( 1.701 ) | `181032` <br>( 2.113 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `19039947` <br>( 2.5x ) | `550734` <br>( 1.701 ) | `181032` <br>( 2.113 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `30450317` <br>( 1.5x ) | `523748` <br>( 1.618 ) | `181032` <br>( 2.113 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `22698969` <br>( 2.1x ) | `523748` <br>( 1.618 ) | `181032` <br>( 2.113 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `22305797` <br>( 2.1x ) | `523746` <br>( 1.618 ) | `181032` <br>( 2.113 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `46765906` <br>( **Base** ) | `323762` <br>( **Base** ) | `85664` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `19684203` <br>( 2.4x ) | `327944` <br>( 1.013 ) | `85664` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14888473` <br>( 3.1x ) | `327948` <br>( 1.013 ) | `85664` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14671295` <br>( 3.2x ) | `327946` <br>( 1.013 ) | `85664` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14675146` <br>( 3.2x ) | `325036` <br>( 1.004 ) | `85664` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `9540606` <br>( 4.9x ) | `325036` <br>( 1.004 ) | `85664` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `9498994` <br>( 4.9x ) | `325036` <br>( 1.004 ) | `85664` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |






## Original data

Click [here](Benchmarks-2024-02-23-TVM-LLVM.csv) to download the raw files for this benchmark.