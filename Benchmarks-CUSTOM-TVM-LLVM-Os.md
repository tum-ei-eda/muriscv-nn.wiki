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





## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm, Flags: -Os)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `33508602` <br>( 0.5x ) | `109102` <br>( 1.202 ) | `59508` <br>( 3.097 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 1 | - |
| `27511073` <br>( 0.6x ) | `102506` <br>( 1.13 ) | `59508` <br>( 3.097 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 1 | - |
| `13706216` <br>( 1.1x ) | `102504` <br>( 1.13 ) | `51336` <br>( 2.672 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | 1 | - |
| `27505623` <br>( 0.6x ) | `102618` <br>( 1.131 ) | `59508` <br>( 3.097 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | 1 | - |
| `3384606` <br>( 4.6x ) | `105404` <br>( 1.162 ) | `59508` <br>( 3.097 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `3384606` <br>( 4.6x ) | `105404` <br>( 1.162 ) | `59508` <br>( 3.097 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `3384606` <br>( 4.6x ) | `105404` <br>( 1.162 ) | `59508` <br>( 3.097 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `3384606` <br>( 4.6x ) | `105404` <br>( 1.162 ) | `59508` <br>( 3.097 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `3384606` <br>( 4.6x ) | `105404` <br>( 1.162 ) | `59508` <br>( 3.097 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `3384606` <br>( 4.6x ) | `105404` <br>( 1.162 ) | `59508` <br>( 3.097 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `9566669` <br>( 1.6x ) | `103606` <br>( 1.142 ) | `59508` <br>( 3.097 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `7918669` <br>( 2.0x ) | `103606` <br>( 1.142 ) | `59508` <br>( 3.097 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `7094669` <br>( 2.2x ) | `103606` <br>( 1.142 ) | `59508` <br>( 3.097 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `6682669` <br>( 2.3x ) | `103606` <br>( 1.142 ) | `59508` <br>( 3.097 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `6682669` <br>( 2.3x ) | `103606` <br>( 1.142 ) | `59508` <br>( 3.097 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `6682669` <br>( 2.3x ) | `103606` <br>( 1.142 ) | `59508` <br>( 3.097 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `5607715` <br>( 2.8x ) | `106776` <br>( 1.177 ) | `51336` <br>( 2.672 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `4512654` <br>( 3.5x ) | `106776` <br>( 1.177 ) | `51336` <br>( 2.672 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `4089948` <br>( 3.8x ) | `106776` <br>( 1.177 ) | `51336` <br>( 2.672 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `3881984` <br>( 4.0x ) | `106776` <br>( 1.177 ) | `51336` <br>( 2.672 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `3881984` <br>( 4.0x ) | `106776` <br>( 1.177 ) | `51336` <br>( 2.672 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `3888762` <br>( 4.0x ) | `106776` <br>( 1.177 ) | `51336` <br>( 2.672 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `9565134` <br>( 1.6x ) | `104544` <br>( 1.152 ) | `59508` <br>( 3.097 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `7916473` <br>( 2.0x ) | `104544` <br>( 1.152 ) | `59508` <br>( 3.097 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `7092167` <br>( 2.2x ) | `104544` <br>( 1.152 ) | `59508` <br>( 3.097 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `6683403` <br>( 2.3x ) | `104544` <br>( 1.152 ) | `59508` <br>( 3.097 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `6683403` <br>( 2.3x ) | `104544` <br>( 1.152 ) | `59508` <br>( 3.097 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `6690181` <br>( 2.3x ) | `104544` <br>( 1.152 ) | `59508` <br>( 3.097 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `15615253` <br>( **Base** ) | `90744` <br>( **Base** ) | `19212` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 1 | - |
| `6838472` <br>( 2.3x ) | `93956` <br>( 1.035 ) | `19212` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `5996140` <br>( 2.6x ) | `93956` <br>( 1.035 ) | `19212` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `5575084` <br>( 2.8x ) | `93956` <br>( 1.035 ) | `19212` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `5367945` <br>( 2.9x ) | `93956` <br>( 1.035 ) | `19212` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `5367945` <br>( 2.9x ) | `93956` <br>( 1.035 ) | `19212` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `5374723` <br>( 2.9x ) | `93956` <br>( 1.035 ) | `19212` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `5187254` <br>( 3.0x ) | `91052` <br>( 1.003 ) | `23676` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `4047492` <br>( 3.9x ) | `91052` <br>( 1.003 ) | `23676` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `3486214` <br>( 4.5x ) | `91052` <br>( 1.003 ) | `23676` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `3443726` <br>( 4.5x ) | `91052` <br>( 1.003 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `3447115` <br>( 4.5x ) | `91052` <br>( 1.003 ) | `23676` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `3450504` <br>( 4.5x ) | `91052` <br>( 1.003 ) | `23676` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `144789099` <br>( 0.4x ) | `218266` <br>( 1.579 ) | `108420` <br>( 1.953 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 1 | - |
| `112394400` <br>( 0.5x ) | `209174` <br>( 1.514 ) | `108420` <br>( 1.953 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 1 | - |
| `53701816` <br>( 1.1x ) | `212580` <br>( 1.538 ) | `92236` <br>( 1.661 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | 1 | - |
| `112389726` <br>( 0.5x ) | `209264` <br>( 1.514 ) | `108420` <br>( 1.953 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | 1 | - |
| `12825993` <br>( 4.6x ) | `213686` <br>( 1.546 ) | `108420` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `12825991` <br>( 4.6x ) | `213678` <br>( 1.546 ) | `108420` <br>( 1.953 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `12825990` <br>( 4.6x ) | `213676` <br>( 1.546 ) | `108420` <br>( 1.953 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `12825992` <br>( 4.6x ) | `213684` <br>( 1.546 ) | `108420` <br>( 1.953 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `12825992` <br>( 4.6x ) | `213684` <br>( 1.546 ) | `108420` <br>( 1.953 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `12825993` <br>( 4.6x ) | `213686` <br>( 1.546 ) | `108420` <br>( 1.953 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `36071695` <br>( 1.6x ) | `210194` <br>( 1.521 ) | `108420` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `27020561` <br>( 2.2x ) | `210202` <br>( 1.521 ) | `108420` <br>( 1.953 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `24755985` <br>( 2.4x ) | `210202` <br>( 1.521 ) | `108420` <br>( 1.953 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `24311823` <br>( 2.4x ) | `210194` <br>( 1.521 ) | `108420` <br>( 1.953 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `24311825` <br>( 2.4x ) | `210202` <br>( 1.521 ) | `108420` <br>( 1.953 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `24311825` <br>( 2.4x ) | `210202` <br>( 1.521 ) | `108420` <br>( 1.953 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `19686221` <br>( 3.0x ) | `226234` <br>( 1.637 ) | `92236` <br>( 1.661 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `15460448` <br>( 3.8x ) | `226232` <br>( 1.637 ) | `92236` <br>( 1.661 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `14238174` <br>( 4.1x ) | `226232` <br>( 1.637 ) | `92236` <br>( 1.661 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `13965592` <br>( 4.2x ) | `226234` <br>( 1.637 ) | `92236` <br>( 1.661 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `13982536` <br>( 4.2x ) | `226232` <br>( 1.637 ) | `92236` <br>( 1.661 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `14023205` <br>( 4.2x ) | `226234` <br>( 1.637 ) | `92236` <br>( 1.661 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `36069954` <br>( 1.6x ) | `210930` <br>( 1.526 ) | `108420` <br>( 1.953 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `27018267` <br>( 2.2x ) | `210938` <br>( 1.526 ) | `108420` <br>( 1.953 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `24753439` <br>( 2.4x ) | `210938` <br>( 1.526 ) | `108420` <br>( 1.953 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `24309151` <br>( 2.4x ) | `210930` <br>( 1.526 ) | `108420` <br>( 1.953 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `24312540` <br>( 2.4x ) | `210930` <br>( 1.526 ) | `108420` <br>( 1.953 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `24315931` <br>( 2.4x ) | `210938` <br>( 1.526 ) | `108420` <br>( 1.953 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `58407308` <br>( **Base** ) | `138192` <br>( **Base** ) | `55516` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 1 | - |
| `28255208` <br>( 2.1x ) | `141914` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `19603964` <br>( 3.0x ) | `141914` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `15548788` <br>( 3.8x ) | `141914` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `13704813` <br>( 4.3x ) | `141914` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `12803693` <br>( 4.6x ) | `141914` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `12134631` <br>( 4.8x ) | `141914` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `15346885` <br>( 3.8x ) | `139140` <br>( 1.007 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `9761897` <br>( 6.0x ) | `139140` <br>( 1.007 ) | `55516` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `7215163` <br>( 8.1x ) | `139140` <br>( 1.007 ) | `55516` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `5972587` <br>( 9.8x ) | `139140` <br>( 1.007 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `5047488` <br>( 11.6x ) | `139140` <br>( 1.007 ) | `55516` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `4801673` <br>( 12.2x ) | `139140` <br>( 1.007 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `3404880` <br>( 0.5x ) | `581362` <br>( 1.84 ) | `5572` <br>( 1.168 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 1 | - |
| `3404880` <br>( 0.5x ) | `581362` <br>( 1.84 ) | `5572` <br>( 1.168 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 1 | - |
| `2245737` <br>( 0.8x ) | `609080` <br>( 1.928 ) | `6884` <br>( 1.443 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | 1 | - |
| `2245737` <br>( 0.8x ) | `609080` <br>( 1.928 ) | `6884` <br>( 1.443 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | 1 | - |
| `984693` <br>( 1.8x ) | `581098` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `984695` <br>( 1.8x ) | `581106` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `984695` <br>( 1.8x ) | `581106` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `984695` <br>( 1.8x ) | `581106` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `984693` <br>( 1.8x ) | `581098` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `984693` <br>( 1.8x ) | `581098` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `984695` <br>( 1.8x ) | `581106` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `984693` <br>( 1.8x ) | `581098` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `984695` <br>( 1.8x ) | `581106` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `984693` <br>( 1.8x ) | `581098` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `984695` <br>( 1.8x ) | `581106` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `984695` <br>( 1.8x ) | `581106` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `1280619` <br>( 1.3x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1202747` <br>( 1.4x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1164011` <br>( 1.5x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1148032` <br>( 1.5x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1145126` <br>( 1.5x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1151904` <br>( 1.5x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1280619` <br>( 1.3x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1202747` <br>( 1.4x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1164011` <br>( 1.5x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1148032` <br>( 1.5x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1145126` <br>( 1.5x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1151904` <br>( 1.5x ) | `600432` <br>( 1.9 ) | `6884` <br>( 1.443 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1724219` <br>( **Base** ) | `315976` <br>( **Base** ) | `4772` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 1 | - |
| `620488` <br>( 2.8x ) | `316616` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `506567` <br>( 3.4x ) | `316612` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `449608` <br>( 3.8x ) | `316614` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `421127` <br>( 4.1x ) | `316612` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `406887` <br>( 4.2x ) | `316612` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `405102` <br>( 4.3x ) | `316610` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `618528` <br>( 2.8x ) | `316522` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `501847` <br>( 3.4x ) | `316522` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `443506` <br>( 3.9x ) | `316518` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `414661` <br>( 4.2x ) | `316520` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `411030` <br>( 4.2x ) | `316520` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `409171` <br>( 4.2x ) | `316514` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `96665970` <br>( 0.5x ) | `545172` <br>( 1.684 ) | `181032` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 1 | - |
| `79940189` <br>( 0.6x ) | `521128` <br>( 1.61 ) | `181032` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 1 | - |
| `42404607` <br>( 1.1x ) | `525212` <br>( 1.622 ) | `181032` <br>( 2.113 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | 1 | - |
| `79940192` <br>( 0.6x ) | `521130` <br>( 1.61 ) | `181032` <br>( 2.113 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | 1 | - |
| `11010122` <br>( 4.2x ) | `532514` <br>( 1.645 ) | `181032` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `11010119` <br>( 4.2x ) | `532508` <br>( 1.645 ) | `181032` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `11010118` <br>( 4.2x ) | `532508` <br>( 1.645 ) | `181032` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `11010120` <br>( 4.2x ) | `532510` <br>( 1.645 ) | `181032` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `11010119` <br>( 4.2x ) | `532508` <br>( 1.645 ) | `181032` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `11010119` <br>( 4.2x ) | `532508` <br>( 1.645 ) | `181032` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `30451801` <br>( 1.5x ) | `523636` <br>( 1.617 ) | `181032` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `25820473` <br>( 1.8x ) | `523636` <br>( 1.617 ) | `181032` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `23623465` <br>( 2.0x ) | `523636` <br>( 1.617 ) | `181032` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `22700930` <br>( 2.1x ) | `523638` <br>( 1.617 ) | `181032` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `22335711` <br>( 2.1x ) | `523638` <br>( 1.617 ) | `181032` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `22307812` <br>( 2.1x ) | `523640` <br>( 1.617 ) | `181032` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `24965511` <br>( 1.9x ) | `550720` <br>( 1.701 ) | `181032` <br>( 2.113 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `21454901` <br>( 2.2x ) | `550714` <br>( 1.701 ) | `181032` <br>( 2.113 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `19785357` <br>( 2.4x ) | `550722` <br>( 1.701 ) | `181032` <br>( 2.113 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `19204886` <br>( 2.4x ) | `550732` <br>( 1.701 ) | `181032` <br>( 2.113 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `19019629` <br>( 2.5x ) | `550730` <br>( 1.701 ) | `181032` <br>( 2.113 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `19039941` <br>( 2.5x ) | `550720` <br>( 1.701 ) | `181032` <br>( 2.113 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `30450316` <br>( 1.5x ) | `523746` <br>( 1.618 ) | `181032` <br>( 2.113 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `25818718` <br>( 1.8x ) | `523748` <br>( 1.618 ) | `181032` <br>( 2.113 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `23621573` <br>( 2.0x ) | `523748` <br>( 1.618 ) | `181032` <br>( 2.113 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `22698971` <br>( 2.1x ) | `523750` <br>( 1.618 ) | `181032` <br>( 2.113 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `22333715` <br>( 2.1x ) | `523748` <br>( 1.618 ) | `181032` <br>( 2.113 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `22305799` <br>( 2.1x ) | `523750` <br>( 1.618 ) | `181032` <br>( 2.113 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `46765906` <br>( **Base** ) | `323762` <br>( **Base** ) | `85664` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 1 | - |
| `19684204` <br>( 2.4x ) | `327946` <br>( 1.013 ) | `85664` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `16780938` <br>( 2.8x ) | `327938` <br>( 1.013 ) | `85664` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `15389323` <br>( 3.0x ) | `327944` <br>( 1.013 ) | `85664` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `14888472` <br>( 3.1x ) | `327942` <br>( 1.013 ) | `85664` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `14681953` <br>( 3.2x ) | `327948` <br>( 1.013 ) | `85664` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `14671294` <br>( 3.2x ) | `327944` <br>( 1.013 ) | `85664` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `13749962` <br>( 3.4x ) | `325152` <br>( 1.004 ) | `85664` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `10417322` <br>( 4.5x ) | `325152` <br>( 1.004 ) | `85664` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `9120938` <br>( 5.1x ) | `325152` <br>( 1.004 ) | `85664` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `8615422` <br>( 5.4x ) | `325152` <br>( 1.004 ) | `85664` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `8570421` <br>( 5.5x ) | `325152` <br>( 1.004 ) | `85664` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `8573810` <br>( 5.5x ) | `325150` <br>( 1.004 ) | `85664` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |







## Original data

Click [here](Benchmarks-CUSTOM-TVM-LLVM-Os.csv) to download the raw files for this benchmark.