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
| `33508602` <br>( 0.2x ) | `109102` <br>( 1.022 ) | `59508` <br>( 1.159 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `27511073` <br>( 0.2x ) | `102506` <br>( 0.96 ) | `59508` <br>( 1.159 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `13706216` <br>( 0.4x ) | `102504` <br>( 0.96 ) | `51336` <br>( 1.0 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `27505623` <br>( 0.2x ) | `102618` <br>( 0.961 ) | `59508` <br>( 1.159 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `3384606` <br>( 1.7x ) | `105404` <br>( 0.987 ) | `59508` <br>( 1.159 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3384606` <br>( 1.7x ) | `105404` <br>( 0.987 ) | `59508` <br>( 1.159 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3384606` <br>( 1.7x ) | `105404` <br>( 0.987 ) | `59508` <br>( 1.159 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3384606` <br>( 1.7x ) | `105404` <br>( 0.987 ) | `59508` <br>( 1.159 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3384606` <br>( 1.7x ) | `105404` <br>( 0.987 ) | `59508` <br>( 1.159 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3384606` <br>( 1.7x ) | `105404` <br>( 0.987 ) | `59508` <br>( 1.159 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `9566669` <br>( 0.6x ) | `103606` <br>( 0.97 ) | `59508` <br>( 1.159 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `7918669` <br>( 0.7x ) | `103606` <br>( 0.97 ) | `59508` <br>( 1.159 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `7094669` <br>( 0.8x ) | `103606` <br>( 0.97 ) | `59508` <br>( 1.159 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `6682669` <br>( 0.8x ) | `103606` <br>( 0.97 ) | `59508` <br>( 1.159 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `6682669` <br>( 0.8x ) | `103606` <br>( 0.97 ) | `59508` <br>( 1.159 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `6682669` <br>( 0.8x ) | `103606` <br>( 0.97 ) | `59508` <br>( 1.159 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `5607715` <br>( **Base** ) | `106776` <br>( **Base** ) | `51336` <br>( **Base** ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `4512654` <br>( 1.2x ) | `106776` <br>( 1.0 ) | `51336` <br>( 1.0 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `4089948` <br>( 1.4x ) | `106776` <br>( 1.0 ) | `51336` <br>( 1.0 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `3881984` <br>( 1.4x ) | `106776` <br>( 1.0 ) | `51336` <br>( 1.0 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `3881984` <br>( 1.4x ) | `106776` <br>( 1.0 ) | `51336` <br>( 1.0 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `3888762` <br>( 1.4x ) | `106776` <br>( 1.0 ) | `51336` <br>( 1.0 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `9565134` <br>( 0.6x ) | `104544` <br>( 0.979 ) | `59508` <br>( 1.159 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `7916473` <br>( 0.7x ) | `104544` <br>( 0.979 ) | `59508` <br>( 1.159 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `7092167` <br>( 0.8x ) | `104544` <br>( 0.979 ) | `59508` <br>( 1.159 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `6683403` <br>( 0.8x ) | `104544` <br>( 0.979 ) | `59508` <br>( 1.159 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `6683403` <br>( 0.8x ) | `104544` <br>( 0.979 ) | `59508` <br>( 1.159 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `6690181` <br>( 0.8x ) | `104544` <br>( 0.979 ) | `59508` <br>( 1.159 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15615253` <br>( 0.4x ) | `90744` <br>( 0.85 ) | `19212` <br>( 0.374 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `6838472` <br>( 0.8x ) | `93956` <br>( 0.88 ) | `19212` <br>( 0.374 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5996140` <br>( 0.9x ) | `93956` <br>( 0.88 ) | `19212` <br>( 0.374 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5575084` <br>( 1.0x ) | `93956` <br>( 0.88 ) | `19212` <br>( 0.374 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5367945` <br>( 1.0x ) | `93956` <br>( 0.88 ) | `19212` <br>( 0.374 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5367945` <br>( 1.0x ) | `93956` <br>( 0.88 ) | `19212` <br>( 0.374 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5374723` <br>( 1.0x ) | `93956` <br>( 0.88 ) | `19212` <br>( 0.374 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5187254` <br>( 1.1x ) | `91052` <br>( 0.853 ) | `23676` <br>( 0.461 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `4047492` <br>( 1.4x ) | `91052` <br>( 0.853 ) | `23676` <br>( 0.461 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `3486214` <br>( 1.6x ) | `91052` <br>( 0.853 ) | `23676` <br>( 0.461 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `3443726` <br>( 1.6x ) | `91052` <br>( 0.853 ) | `23676` <br>( 0.461 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `3447115` <br>( 1.6x ) | `91052` <br>( 0.853 ) | `23676` <br>( 0.461 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `3450504` <br>( 1.6x ) | `91052` <br>( 0.853 ) | `23676` <br>( 0.461 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `144789097` <br>( 0.1x ) | `218258` <br>( 0.965 ) | `108420` <br>( 1.175 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `112394402` <br>( 0.2x ) | `209182` <br>( 0.925 ) | `108420` <br>( 1.175 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `53701817` <br>( 0.4x ) | `212582` <br>( 0.94 ) | `92236` <br>( 1.0 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `112389724` <br>( 0.2x ) | `209256` <br>( 0.925 ) | `108420` <br>( 1.175 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `12825991` <br>( 1.5x ) | `213678` <br>( 0.945 ) | `108420` <br>( 1.175 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `12825992` <br>( 1.5x ) | `213684` <br>( 0.945 ) | `108420` <br>( 1.175 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `12825993` <br>( 1.5x ) | `213686` <br>( 0.945 ) | `108420` <br>( 1.175 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `12825993` <br>( 1.5x ) | `213686` <br>( 0.945 ) | `108420` <br>( 1.175 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `12825991` <br>( 1.5x ) | `213678` <br>( 0.945 ) | `108420` <br>( 1.175 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `12825990` <br>( 1.5x ) | `213676` <br>( 0.944 ) | `108420` <br>( 1.175 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `36071695` <br>( 0.5x ) | `210194` <br>( 0.929 ) | `108420` <br>( 1.175 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `27020561` <br>( 0.7x ) | `210202` <br>( 0.929 ) | `108420` <br>( 1.175 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `24755985` <br>( 0.8x ) | `210202` <br>( 0.929 ) | `108420` <br>( 1.175 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `24311825` <br>( 0.8x ) | `210202` <br>( 0.929 ) | `108420` <br>( 1.175 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `24311825` <br>( 0.8x ) | `210202` <br>( 0.929 ) | `108420` <br>( 1.175 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `24311825` <br>( 0.8x ) | `210202` <br>( 0.929 ) | `108420` <br>( 1.175 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `19686220` <br>( **Base** ) | `226232` <br>( **Base** ) | `92236` <br>( **Base** ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15460449` <br>( 1.3x ) | `226234` <br>( 1.0 ) | `92236` <br>( 1.0 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `14238175` <br>( 1.4x ) | `226234` <br>( 1.0 ) | `92236` <br>( 1.0 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `13965591` <br>( 1.4x ) | `226232` <br>( 1.0 ) | `92236` <br>( 1.0 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `13982536` <br>( 1.4x ) | `226232` <br>( 1.0 ) | `92236` <br>( 1.0 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `14023204` <br>( 1.4x ) | `226232` <br>( 1.0 ) | `92236` <br>( 1.0 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `36069956` <br>( 0.5x ) | `210938` <br>( 0.932 ) | `108420` <br>( 1.175 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `27018265` <br>( 0.7x ) | `210930` <br>( 0.932 ) | `108420` <br>( 1.175 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `24753439` <br>( 0.8x ) | `210938` <br>( 0.932 ) | `108420` <br>( 1.175 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `24309153` <br>( 0.8x ) | `210938` <br>( 0.932 ) | `108420` <br>( 1.175 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `24312542` <br>( 0.8x ) | `210938` <br>( 0.932 ) | `108420` <br>( 1.175 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `24315929` <br>( 0.8x ) | `210930` <br>( 0.932 ) | `108420` <br>( 1.175 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `58407308` <br>( 0.3x ) | `138192` <br>( 0.611 ) | `55516` <br>( 0.602 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `28255208` <br>( 0.7x ) | `141914` <br>( 0.627 ) | `55516` <br>( 0.602 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `19603964` <br>( 1.0x ) | `141914` <br>( 0.627 ) | `55516` <br>( 0.602 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `15548788` <br>( 1.3x ) | `141914` <br>( 0.627 ) | `55516` <br>( 0.602 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `13704813` <br>( 1.4x ) | `141914` <br>( 0.627 ) | `55516` <br>( 0.602 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `12803693` <br>( 1.5x ) | `141914` <br>( 0.627 ) | `55516` <br>( 0.602 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `12134631` <br>( 1.6x ) | `141914` <br>( 0.627 ) | `55516` <br>( 0.602 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `15346885` <br>( 1.3x ) | `139140` <br>( 0.615 ) | `55516` <br>( 0.602 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `9761897` <br>( 2.0x ) | `139140` <br>( 0.615 ) | `55516` <br>( 0.602 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `7215163` <br>( 2.7x ) | `139140` <br>( 0.615 ) | `55516` <br>( 0.602 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `5972587` <br>( 3.3x ) | `139140` <br>( 0.615 ) | `55516` <br>( 0.602 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `5047488` <br>( 3.9x ) | `139140` <br>( 0.615 ) | `55516` <br>( 0.602 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `4801673` <br>( 4.1x ) | `139140` <br>( 0.615 ) | `55516` <br>( 0.602 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `3404880` <br>( 0.4x ) | `581362` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `3404882` <br>( 0.4x ) | `581370` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `2245737` <br>( 0.6x ) | `609080` <br>( 1.014 ) | `6884` <br>( 1.0 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `2245737` <br>( 0.6x ) | `609080` <br>( 1.014 ) | `6884` <br>( 1.0 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `984693` <br>( 1.3x ) | `581098` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `984695` <br>( 1.3x ) | `581106` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `984695` <br>( 1.3x ) | `581106` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `984693` <br>( 1.3x ) | `581098` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `984693` <br>( 1.3x ) | `581098` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `984693` <br>( 1.3x ) | `581098` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `984693` <br>( 1.3x ) | `581098` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `984693` <br>( 1.3x ) | `581098` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `984693` <br>( 1.3x ) | `581098` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `984695` <br>( 1.3x ) | `581106` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `984693` <br>( 1.3x ) | `581098` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `984693` <br>( 1.3x ) | `581098` <br>( 0.968 ) | `5572` <br>( 0.809 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `1280619` <br>( **Base** ) | `600432` <br>( **Base** ) | `6884` <br>( **Base** ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1202747` <br>( 1.1x ) | `600432` <br>( 1.0 ) | `6884` <br>( 1.0 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1164011` <br>( 1.1x ) | `600432` <br>( 1.0 ) | `6884` <br>( 1.0 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1148032` <br>( 1.1x ) | `600432` <br>( 1.0 ) | `6884` <br>( 1.0 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1145126` <br>( 1.1x ) | `600432` <br>( 1.0 ) | `6884` <br>( 1.0 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1151904` <br>( 1.1x ) | `600432` <br>( 1.0 ) | `6884` <br>( 1.0 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1280619` <br>( 1.0x ) | `600432` <br>( 1.0 ) | `6884` <br>( 1.0 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1202747` <br>( 1.1x ) | `600432` <br>( 1.0 ) | `6884` <br>( 1.0 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1164011` <br>( 1.1x ) | `600432` <br>( 1.0 ) | `6884` <br>( 1.0 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1148032` <br>( 1.1x ) | `600432` <br>( 1.0 ) | `6884` <br>( 1.0 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1145126` <br>( 1.1x ) | `600432` <br>( 1.0 ) | `6884` <br>( 1.0 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1151904` <br>( 1.1x ) | `600432` <br>( 1.0 ) | `6884` <br>( 1.0 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1724218` <br>( 0.7x ) | `315974` <br>( 0.526 ) | `4772` <br>( 0.693 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `620487` <br>( 2.1x ) | `316612` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `506567` <br>( 2.5x ) | `316612` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `449608` <br>( 2.8x ) | `316614` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `421127` <br>( 3.0x ) | `316612` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `406887` <br>( 3.1x ) | `316612` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `405105` <br>( 3.2x ) | `316616` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `618525` <br>( 2.1x ) | `316516` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `501846` <br>( 2.6x ) | `316518` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `443507` <br>( 2.9x ) | `316520` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `414659` <br>( 3.1x ) | `316516` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `411030` <br>( 3.1x ) | `316520` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `409172` <br>( 3.1x ) | `316516` <br>( 0.527 ) | `4772` <br>( 0.693 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `96665971` <br>( 0.3x ) | `545174` <br>( 0.99 ) | `181032` <br>( 1.0 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `79940191` <br>( 0.3x ) | `521128` <br>( 0.946 ) | `181032` <br>( 1.0 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `42404609` <br>( 0.6x ) | `525222` <br>( 0.954 ) | `181032` <br>( 1.0 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `79940192` <br>( 0.3x ) | `521130` <br>( 0.946 ) | `181032` <br>( 1.0 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `11010120` <br>( 2.3x ) | `532510` <br>( 0.967 ) | `181032` <br>( 1.0 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `11010119` <br>( 2.3x ) | `532508` <br>( 0.967 ) | `181032` <br>( 1.0 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `11010120` <br>( 2.3x ) | `532510` <br>( 0.967 ) | `181032` <br>( 1.0 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `11010120` <br>( 2.3x ) | `532510` <br>( 0.967 ) | `181032` <br>( 1.0 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `11010120` <br>( 2.3x ) | `532510` <br>( 0.967 ) | `181032` <br>( 1.0 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `11010119` <br>( 2.3x ) | `532508` <br>( 0.967 ) | `181032` <br>( 1.0 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `30451802` <br>( 0.8x ) | `523638` <br>( 0.951 ) | `181032` <br>( 1.0 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `25820474` <br>( 1.0x ) | `523638` <br>( 0.951 ) | `181032` <br>( 1.0 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `23623468` <br>( 1.1x ) | `523640` <br>( 0.951 ) | `181032` <br>( 1.0 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `22700930` <br>( 1.1x ) | `523638` <br>( 0.951 ) | `181032` <br>( 1.0 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `22335709` <br>( 1.1x ) | `523638` <br>( 0.951 ) | `181032` <br>( 1.0 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `22307810` <br>( 1.1x ) | `523638` <br>( 0.951 ) | `181032` <br>( 1.0 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `24965516` <br>( **Base** ) | `550738` <br>( **Base** ) | `181032` <br>( **Base** ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `21454902` <br>( 1.2x ) | `550716` <br>( 1.0 ) | `181032` <br>( 1.0 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `19785357` <br>( 1.3x ) | `550722` <br>( 1.0 ) | `181032` <br>( 1.0 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `19204884` <br>( 1.3x ) | `550724` <br>( 1.0 ) | `181032` <br>( 1.0 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `19019628` <br>( 1.3x ) | `550724` <br>( 1.0 ) | `181032` <br>( 1.0 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `19039943` <br>( 1.3x ) | `550726` <br>( 1.0 ) | `181032` <br>( 1.0 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `30450317` <br>( 0.8x ) | `523748` <br>( 0.951 ) | `181032` <br>( 1.0 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `25818718` <br>( 1.0x ) | `523748` <br>( 0.951 ) | `181032` <br>( 1.0 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `23621573` <br>( 1.1x ) | `523748` <br>( 0.951 ) | `181032` <br>( 1.0 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `22698968` <br>( 1.1x ) | `523748` <br>( 0.951 ) | `181032` <br>( 1.0 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `22333716` <br>( 1.1x ) | `523748` <br>( 0.951 ) | `181032` <br>( 1.0 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `22305797` <br>( 1.1x ) | `523746` <br>( 0.951 ) | `181032` <br>( 1.0 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `46765907` <br>( 0.5x ) | `323766` <br>( 0.588 ) | `85664` <br>( 0.473 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `19684203` <br>( 1.3x ) | `327942` <br>( 0.595 ) | `85664` <br>( 0.473 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16780940` <br>( 1.5x ) | `327946` <br>( 0.595 ) | `85664` <br>( 0.473 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `15389324` <br>( 1.6x ) | `327948` <br>( 0.595 ) | `85664` <br>( 0.473 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14888473` <br>( 1.7x ) | `327946` <br>( 0.595 ) | `85664` <br>( 0.473 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14681953` <br>( 1.7x ) | `327946` <br>( 0.595 ) | `85664` <br>( 0.473 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14671294` <br>( 1.7x ) | `327944` <br>( 0.595 ) | `85664` <br>( 0.473 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `13749961` <br>( 1.8x ) | `325146` <br>( 0.59 ) | `85664` <br>( 0.473 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `10417322` <br>( 2.4x ) | `325150` <br>( 0.59 ) | `85664` <br>( 0.473 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `9120938` <br>( 2.7x ) | `325152` <br>( 0.59 ) | `85664` <br>( 0.473 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `8615422` <br>( 2.9x ) | `325152` <br>( 0.59 ) | `85664` <br>( 0.473 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `8570421` <br>( 2.9x ) | `325150` <br>( 0.59 ) | `85664` <br>( 0.473 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `8573810` <br>( 2.9x ) | `325152` <br>( 0.59 ) | `85664` <br>( 0.473 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |






## Original data

Click [here](Benchmarks-2024-02-26-TVM-LLVM.csv) to download the raw files for this benchmark.