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
| `29352780` <br>( 0.5x ) | `110144` <br>( 1.213 ) | `59508` <br>( 3.097 ) | 128 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `24906064` <br>( 0.6x ) | `103490` <br>( 1.14 ) | `59508` <br>( 3.097 ) | 128 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `13101388` <br>( 1.2x ) | `102978` <br>( 1.134 ) | `51336` <br>( 2.672 ) | 128 |  NCHW | TVM | Autotuned | RV32GC | 0 | - |
| `24901440` <br>( 0.6x ) | `103618` <br>( 1.141 ) | `59508` <br>( 3.097 ) | 128 |  NHWC | TVM | Autotuned | RV32GC | 0 | - |
| `6062819` <br>( 2.5x ) | `106868` <br>( 1.177 ) | `59508` <br>( 3.097 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6062819` <br>( 2.5x ) | `106868` <br>( 1.177 ) | `59508` <br>( 3.097 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6062819` <br>( 2.5x ) | `106868` <br>( 1.177 ) | `59508` <br>( 3.097 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6062819` <br>( 2.5x ) | `106868` <br>( 1.177 ) | `59508` <br>( 3.097 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6062819` <br>( 2.5x ) | `106868` <br>( 1.177 ) | `59508` <br>( 3.097 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6062819` <br>( 2.5x ) | `106868` <br>( 1.177 ) | `59508` <br>( 3.097 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `10045509` <br>( 1.5x ) | `104080` <br>( 1.146 ) | `59508` <br>( 3.097 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `8397509` <br>( 1.8x ) | `104080` <br>( 1.146 ) | `59508` <br>( 3.097 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7573509` <br>( 2.0x ) | `104080` <br>( 1.146 ) | `59508` <br>( 3.097 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7161509` <br>( 2.1x ) | `104080` <br>( 1.146 ) | `59508` <br>( 3.097 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7161509` <br>( 2.1x ) | `104080` <br>( 1.146 ) | `59508` <br>( 3.097 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7161509` <br>( 2.1x ) | `104080` <br>( 1.146 ) | `59508` <br>( 3.097 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `4369986` <br>( 3.5x ) | `105352` <br>( 1.16 ) | `51336` <br>( 2.672 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `3500718` <br>( 4.3x ) | `105352` <br>( 1.16 ) | `51336` <br>( 2.672 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `3129308` <br>( 4.8x ) | `105352` <br>( 1.16 ) | `51336` <br>( 2.672 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `2943603` <br>( 5.2x ) | `105352` <br>( 1.16 ) | `51336` <br>( 2.672 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `2946992` <br>( 5.1x ) | `105352` <br>( 1.16 ) | `51336` <br>( 2.672 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `2950381` <br>( 5.1x ) | `105352` <br>( 1.16 ) | `51336` <br>( 2.672 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `10043679` <br>( 1.5x ) | `104920` <br>( 1.155 ) | `59508` <br>( 3.097 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `8395211` <br>( 1.8x ) | `104920` <br>( 1.155 ) | `59508` <br>( 3.097 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `7571001` <br>( 2.0x ) | `104920` <br>( 1.155 ) | `59508` <br>( 3.097 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `7158896` <br>( 2.1x ) | `104920` <br>( 1.155 ) | `59508` <br>( 3.097 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `7162285` <br>( 2.1x ) | `104920` <br>( 1.155 ) | `59508` <br>( 3.097 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `7165674` <br>( 2.1x ) | `104920` <br>( 1.155 ) | `59508` <br>( 3.097 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `15175760` <br>( **Base** ) | `90814` <br>( **Base** ) | `19212` <br>( **Base** ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `7279052` <br>( 2.1x ) | `93914` <br>( 1.034 ) | `19284` <br>( 1.004 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6436745` <br>( 2.4x ) | `93914` <br>( 1.034 ) | `19284` <br>( 1.004 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6015689` <br>( 2.5x ) | `93914` <br>( 1.034 ) | `19284` <br>( 1.004 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5805161` <br>( 2.6x ) | `93914` <br>( 1.034 ) | `19284` <br>( 1.004 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5808550` <br>( 2.6x ) | `93914` <br>( 1.034 ) | `19284` <br>( 1.004 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5811939` <br>( 2.6x ) | `93914` <br>( 1.034 ) | `19284` <br>( 1.004 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5120813` <br>( 3.0x ) | `91040` <br>( 1.002 ) | `23676` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3986795` <br>( 3.8x ) | `91040` <br>( 1.002 ) | `23676` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3428517` <br>( 4.4x ) | `91040` <br>( 1.002 ) | `23676` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3387529` <br>( 4.5x ) | `91040` <br>( 1.002 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3390918` <br>( 4.5x ) | `91040` <br>( 1.002 ) | `23676` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3394307` <br>( 4.5x ) | `91040` <br>( 1.002 ) | `23676` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `124501902` <br>( 0.5x ) | `219348` <br>( 1.586 ) | `108420` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `101622291` <br>( 0.6x ) | `209790` <br>( 1.517 ) | `108420` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `51833230` <br>( 1.1x ) | `213566` <br>( 1.544 ) | `92236` <br>( 1.661 ) | 128 |  NCHW | TVM | Autotuned | RV32GC | 0 | - |
| `101623451` <br>( 0.6x ) | `209890` <br>( 1.518 ) | `108420` <br>( 1.953 ) | 128 |  NHWC | TVM | Autotuned | RV32GC | 0 | - |
| `25170934` <br>( 2.2x ) | `215538` <br>( 1.559 ) | `108420` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25170933` <br>( 2.2x ) | `215532` <br>( 1.559 ) | `108420` <br>( 1.953 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25170934` <br>( 2.2x ) | `215538` <br>( 1.559 ) | `108420` <br>( 1.953 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25170934` <br>( 2.2x ) | `215538` <br>( 1.559 ) | `108420` <br>( 1.953 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25170935` <br>( 2.2x ) | `215540` <br>( 1.559 ) | `108420` <br>( 1.953 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25170934` <br>( 2.2x ) | `215538` <br>( 1.559 ) | `108420` <br>( 1.953 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `37227804` <br>( 1.5x ) | `210624` <br>( 1.523 ) | `108420` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `28176668` <br>( 2.0x ) | `210624` <br>( 1.523 ) | `108420` <br>( 1.953 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25912090` <br>( 2.2x ) | `210616` <br>( 1.523 ) | `108420` <br>( 1.953 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25467932` <br>( 2.2x ) | `210624` <br>( 1.523 ) | `108420` <br>( 1.953 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25467930` <br>( 2.2x ) | `210616` <br>( 1.523 ) | `108420` <br>( 1.953 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25467932` <br>( 2.2x ) | `210624` <br>( 1.523 ) | `108420` <br>( 1.953 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `16341004` <br>( 3.4x ) | `220604` <br>( 1.595 ) | `92236` <br>( 1.661 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `12679330` <br>( 4.4x ) | `220608` <br>( 1.595 ) | `92236` <br>( 1.661 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `11570495` <br>( 4.9x ) | `220604` <br>( 1.595 ) | `92236` <br>( 1.661 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `11291182` <br>( 5.0x ) | `220606` <br>( 1.595 ) | `92236` <br>( 1.661 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `11297960` <br>( 5.0x ) | `220606` <br>( 1.595 ) | `92236` <br>( 1.661 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `11308128` <br>( 5.0x ) | `220608` <br>( 1.595 ) | `92236` <br>( 1.661 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `37225763` <br>( 1.5x ) | `211256` <br>( 1.528 ) | `108420` <br>( 1.953 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `28174265` <br>( 2.0x ) | `211264` <br>( 1.528 ) | `108420` <br>( 1.953 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `25909529` <br>( 2.2x ) | `211256` <br>( 1.528 ) | `108420` <br>( 1.953 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `25465290` <br>( 2.2x ) | `211256` <br>( 1.528 ) | `108420` <br>( 1.953 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `25468679` <br>( 2.2x ) | `211256` <br>( 1.528 ) | `108420` <br>( 1.953 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `25468679` <br>( 2.2x ) | `211256` <br>( 1.528 ) | `108420` <br>( 1.953 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `56364139` <br>( **Base** ) | `138278` <br>( **Base** ) | `55516` <br>( **Base** ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `26148996` <br>( 2.2x ) | `141854` <br>( 1.026 ) | `55588` <br>( 1.001 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `18284209` <br>( 3.1x ) | `141854` <br>( 1.026 ) | `55588` <br>( 1.001 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14597673` <br>( 3.9x ) | `141854` <br>( 1.026 ) | `55588` <br>( 1.001 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `12918245` <br>( 4.4x ) | `141854` <br>( 1.026 ) | `55588` <br>( 1.001 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `12102434` <br>( 4.7x ) | `141854` <br>( 1.026 ) | `55588` <br>( 1.001 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `11491423` <br>( 4.9x ) | `141854` <br>( 1.026 ) | `55588` <br>( 1.001 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15262911` <br>( 3.7x ) | `139194` <br>( 1.007 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9679715` <br>( 5.8x ) | `139194` <br>( 1.007 ) | `55516` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7133877` <br>( 7.9x ) | `139194` <br>( 1.007 ) | `55516` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5891749` <br>( 9.6x ) | `139194` <br>( 1.007 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4966874` <br>( 11.3x ) | `139194` <br>( 1.007 ) | `55516` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4721171` <br>( 11.9x ) | `139194` <br>( 1.007 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `3203505` <br>( 0.5x ) | `581944` <br>( 1.842 ) | `5572` <br>( 1.168 ) | 128 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `3203505` <br>( 0.5x ) | `581944` <br>( 1.842 ) | `5572` <br>( 1.168 ) | 128 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `2245161` <br>( 0.8x ) | `609120` <br>( 1.928 ) | `6884` <br>( 1.443 ) | 128 |  NCHW | TVM | Autotuned | RV32GC | 0 | - |
| `2245161` <br>( 0.8x ) | `609120` <br>( 1.928 ) | `6884` <br>( 1.443 ) | 128 |  NHWC | TVM | Autotuned | RV32GC | 0 | - |
| `1042189` <br>( 1.6x ) | `581196` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1042189` <br>( 1.6x ) | `581196` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1042189` <br>( 1.6x ) | `581196` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1042189` <br>( 1.6x ) | `581196` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1042189` <br>( 1.6x ) | `581196` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1042189` <br>( 1.6x ) | `581196` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1042189` <br>( 1.6x ) | `581196` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1042189` <br>( 1.6x ) | `581196` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1042189` <br>( 1.6x ) | `581196` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1042189` <br>( 1.6x ) | `581196` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1042189` <br>( 1.6x ) | `581196` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1042189` <br>( 1.6x ) | `581196` <br>( 1.839 ) | `5572` <br>( 1.168 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1343813` <br>( 1.3x ) | `592770` <br>( 1.876 ) | `6884` <br>( 1.443 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1263925` <br>( 1.4x ) | `592770` <br>( 1.876 ) | `6884` <br>( 1.443 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1224201` <br>( 1.4x ) | `592770` <br>( 1.876 ) | `6884` <br>( 1.443 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1207728` <br>( 1.4x ) | `592770` <br>( 1.876 ) | `6884` <br>( 1.443 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1204575` <br>( 1.4x ) | `592770` <br>( 1.876 ) | `6884` <br>( 1.443 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1211353` <br>( 1.4x ) | `592770` <br>( 1.876 ) | `6884` <br>( 1.443 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1343813` <br>( 1.3x ) | `592770` <br>( 1.876 ) | `6884` <br>( 1.443 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1263925` <br>( 1.4x ) | `592770` <br>( 1.876 ) | `6884` <br>( 1.443 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1224201` <br>( 1.4x ) | `592770` <br>( 1.876 ) | `6884` <br>( 1.443 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1207728` <br>( 1.4x ) | `592770` <br>( 1.876 ) | `6884` <br>( 1.443 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1204575` <br>( 1.4x ) | `592770` <br>( 1.876 ) | `6884` <br>( 1.443 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1211355` <br>( 1.4x ) | `592778` <br>( 1.876 ) | `6884` <br>( 1.443 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1719018` <br>( **Base** ) | `315994` <br>( **Base** ) | `4772` <br>( **Base** ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `623317` <br>( 2.8x ) | `316678` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `509400` <br>( 3.4x ) | `316686` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `452440` <br>( 3.8x ) | `316688` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `423958` <br>( 4.1x ) | `316682` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `409720` <br>( 4.2x ) | `316686` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `407936` <br>( 4.2x ) | `316688` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `618326` <br>( 2.8x ) | `316550` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `501645` <br>( 3.4x ) | `316548` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `443304` <br>( 3.9x ) | `316546` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `414457` <br>( 4.1x ) | `316544` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `410829` <br>( 4.2x ) | `316554` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `408972` <br>( 4.2x ) | `316548` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `84663689` <br>( 0.5x ) | `546140` <br>( 1.686 ) | `181032` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `72594453` <br>( 0.6x ) | `524076` <br>( 1.618 ) | `181032` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `40394214` <br>( 1.1x ) | `526454` <br>( 1.626 ) | `181032` <br>( 2.113 ) | 128 |  NCHW | TVM | Autotuned | RV32GC | 0 | - |
| `72594454` <br>( 0.6x ) | `524078` <br>( 1.618 ) | `181032` <br>( 2.113 ) | 128 |  NHWC | TVM | Autotuned | RV32GC | 0 | - |
| `18322929` <br>( 2.5x ) | `535938` <br>( 1.655 ) | `181032` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18322927` <br>( 2.5x ) | `535934` <br>( 1.655 ) | `181032` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18322926` <br>( 2.5x ) | `535932` <br>( 1.655 ) | `181032` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18322926` <br>( 2.5x ) | `535934` <br>( 1.655 ) | `181032` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18322926` <br>( 2.5x ) | `535932` <br>( 1.655 ) | `181032` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18326316` <br>( 2.5x ) | `535934` <br>( 1.655 ) | `181032` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `30926458` <br>( 1.5x ) | `525392` <br>( 1.622 ) | `181032` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `26295129` <br>( 1.7x ) | `525390` <br>( 1.622 ) | `181032` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `24092990` <br>( 1.9x ) | `525394` <br>( 1.622 ) | `181032` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `23175586` <br>( 2.0x ) | `525392` <br>( 1.622 ) | `181032` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `22810365` <br>( 2.0x ) | `525392` <br>( 1.622 ) | `181032` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `22782466` <br>( 2.0x ) | `525392` <br>( 1.622 ) | `181032` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `20188040` <br>( 2.2x ) | `542862` <br>( 1.676 ) | `181032` <br>( 2.113 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `17067912` <br>( 2.7x ) | `542866` <br>( 1.676 ) | `181032` <br>( 2.113 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `15588382` <br>( 2.9x ) | `542862` <br>( 1.676 ) | `181032` <br>( 2.113 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `15088554` <br>( 3.0x ) | `542864` <br>( 1.676 ) | `181032` <br>( 2.113 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `14939898` <br>( 3.0x ) | `542866` <br>( 1.676 ) | `181032` <br>( 2.113 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `14980551` <br>( 3.0x ) | `542870` <br>( 1.676 ) | `181032` <br>( 2.113 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `30920064` <br>( 1.5x ) | `525500` <br>( 1.623 ) | `181032` <br>( 2.113 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `26288479` <br>( 1.7x ) | `525500` <br>( 1.623 ) | `181032` <br>( 2.113 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `24091343` <br>( 1.9x ) | `525500` <br>( 1.623 ) | `181032` <br>( 2.113 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `23168742` <br>( 2.0x ) | `525498` <br>( 1.623 ) | `181032` <br>( 2.113 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `22803493` <br>( 2.0x ) | `525502` <br>( 1.623 ) | `181032` <br>( 2.113 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `22775575` <br>( 2.0x ) | `525500` <br>( 1.623 ) | `181032` <br>( 2.113 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `45302675` <br>( **Base** ) | `323834` <br>( **Base** ) | `85664` <br>( **Base** ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `19678857` <br>( 2.3x ) | `327912` <br>( 1.013 ) | `85880` <br>( 1.003 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16812457` <br>( 2.7x ) | `327912` <br>( 1.013 ) | `85880` <br>( 1.003 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15439273` <br>( 2.9x ) | `327912` <br>( 1.013 ) | `85880` <br>( 1.003 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14935033` <br>( 3.0x ) | `327912` <br>( 1.013 ) | `85880` <br>( 1.003 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14731903` <br>( 3.1x ) | `327914` <br>( 1.013 ) | `85880` <br>( 1.003 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14717855` <br>( 3.1x ) | `327910` <br>( 1.013 ) | `85880` <br>( 1.003 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13470573` <br>( 3.4x ) | `325132` <br>( 1.004 ) | `85664` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `10149573` <br>( 4.5x ) | `325134` <br>( 1.004 ) | `85664` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8858145` <br>( 5.1x ) | `325132` <br>( 1.004 ) | `85664` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8354155` <br>( 5.4x ) | `325134` <br>( 1.004 ) | `85664` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8309775` <br>( 5.5x ) | `325132` <br>( 1.004 ) | `85664` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8313164` <br>( 5.4x ) | `325132` <br>( 1.004 ) | `85664` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |







## Original data

Click [here](Benchmarks-2024-06-29-TVM-LLVM-Os.csv) to download the raw files for this benchmark.