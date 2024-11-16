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





## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm, Flags: -O3)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `13659226` <br>( 1.0x ) | `128506` <br>( 1.232 ) | `59508` <br>( 3.097 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 1 | - |
| `15156140` <br>( 0.9x ) | `151698` <br>( 1.455 ) | `59508` <br>( 3.097 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 1 | - |
| `10931215` <br>( 1.3x ) | `113718` <br>( 1.091 ) | `51336` <br>( 2.672 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | 1 | - |
| `15156025` <br>( 0.9x ) | `151936` <br>( 1.457 ) | `59508` <br>( 3.097 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | 1 | - |
| `7134661` <br>( 1.9x ) | `128312` <br>( 1.231 ) | `59508` <br>( 3.097 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `7134818` <br>( 1.9x ) | `128312` <br>( 1.231 ) | `59508` <br>( 3.097 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `7139085` <br>( 1.9x ) | `128312` <br>( 1.231 ) | `59508` <br>( 3.097 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `7142404` <br>( 1.9x ) | `128312` <br>( 1.231 ) | `59508` <br>( 3.097 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `7150732` <br>( 1.9x ) | `128312` <br>( 1.231 ) | `59508` <br>( 3.097 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `7167677` <br>( 1.9x ) | `128312` <br>( 1.231 ) | `59508` <br>( 3.097 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `3675716` <br>( 3.8x ) | `134828` <br>( 1.293 ) | `59508` <br>( 3.097 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `2239792` <br>( 6.2x ) | `134828` <br>( 1.293 ) | `59508` <br>( 3.097 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `1522890` <br>( 9.1x ) | `134828` <br>( 1.293 ) | `59508` <br>( 3.097 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `1758669` <br>( 7.9x ) | `134828` <br>( 1.293 ) | `59508` <br>( 3.097 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `22748654` <br>( 0.6x ) | `134828` <br>( 1.293 ) | `59508` <br>( 3.097 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `22755432` <br>( 0.6x ) | `134828` <br>( 1.293 ) | `59508` <br>( 3.097 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `4753190` <br>( 2.9x ) | `114180` <br>( 1.095 ) | `51336` <br>( 2.672 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `3801250` <br>( 3.6x ) | `114180` <br>( 1.095 ) | `51336` <br>( 2.672 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `3453530` <br>( 4.0x ) | `114180` <br>( 1.095 ) | `51336` <br>( 2.672 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `3467061` <br>( 4.0x ) | `114180` <br>( 1.095 ) | `51336` <br>( 2.672 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `11384002` <br>( 1.2x ) | `114180` <br>( 1.095 ) | `51336` <br>( 2.672 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `11387391` <br>( 1.2x ) | `114180` <br>( 1.095 ) | `51336` <br>( 2.672 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `3675556` <br>( 3.8x ) | `135082` <br>( 1.296 ) | `59508` <br>( 3.097 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `2239696` <br>( 6.2x ) | `135082` <br>( 1.296 ) | `59508` <br>( 3.097 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1522826` <br>( 9.1x ) | `135082` <br>( 1.296 ) | `59508` <br>( 3.097 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1758621` <br>( 7.9x ) | `135082` <br>( 1.296 ) | `59508` <br>( 3.097 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `22749585` <br>( 0.6x ) | `135082` <br>( 1.296 ) | `59508` <br>( 3.097 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `22756363` <br>( 0.6x ) | `135082` <br>( 1.296 ) | `59508` <br>( 3.097 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `13853219` <br>( **Base** ) | `104270` <br>( **Base** ) | `19212` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 1 | - |
| `5959524` <br>( 2.3x ) | `104326` <br>( 1.001 ) | `19212` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `5345011` <br>( 2.6x ) | `104326` <br>( 1.001 ) | `19212` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `5040536` <br>( 2.7x ) | `104326` <br>( 1.001 ) | `19212` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `4886604` <br>( 2.8x ) | `104326` <br>( 1.001 ) | `19212` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `13861489` <br>( 1.0x ) | `104326` <br>( 1.001 ) | `19212` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `13864878` <br>( 1.0x ) | `104326` <br>( 1.001 ) | `19212` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `5999392` <br>( 2.3x ) | `97100` <br>( 0.931 ) | `23676` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `4859646` <br>( 2.9x ) | `97100` <br>( 0.931 ) | `23676` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `4298376` <br>( 3.2x ) | `97100` <br>( 0.931 ) | `23676` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `4255892` <br>( 3.3x ) | `97100` <br>( 0.931 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `4259281` <br>( 3.3x ) | `97100` <br>( 0.931 ) | `23676` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `4262670` <br>( 3.2x ) | `97100` <br>( 0.931 ) | `23676` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `61157543` <br>( 0.8x ) | `236458` <br>( 1.596 ) | `108420` <br>( 1.953 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 1 | - |
| `61510957` <br>( 0.8x ) | `222108` <br>( 1.499 ) | `108420` <br>( 1.953 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 1 | - |
| `46796243` <br>( 1.0x ) | `230842` <br>( 1.558 ) | `92236` <br>( 1.661 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | 1 | - |
| `61505795` <br>( 0.8x ) | `221884` <br>( 1.497 ) | `108420` <br>( 1.953 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | 1 | - |
| `67875486` <br>( 0.7x ) | `278038` <br>( 1.876 ) | `108420` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `67837841` <br>( 0.7x ) | `278038` <br>( 1.876 ) | `108420` <br>( 1.953 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `68393194` <br>( 0.7x ) | `278038` <br>( 1.876 ) | `108420` <br>( 1.953 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `68399922` <br>( 0.7x ) | `278038` <br>( 1.876 ) | `108420` <br>( 1.953 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `68418184` <br>( 0.7x ) | `278044` <br>( 1.876 ) | `108420` <br>( 1.953 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `68448685` <br>( 0.7x ) | `278044` <br>( 1.876 ) | `108420` <br>( 1.953 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `28921548` <br>( 1.6x ) | `225938` <br>( 1.525 ) | `108420` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `25784893` <br>( 1.8x ) | `225938` <br>( 1.525 ) | `108420` <br>( 1.953 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `24261053` <br>( 1.9x ) | `225938` <br>( 1.525 ) | `108420` <br>( 1.953 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `53046146` <br>( 0.9x ) | `225938` <br>( 1.525 ) | `108420` <br>( 1.953 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `72077810` <br>( 0.7x ) | `225934` <br>( 1.525 ) | `108420` <br>( 1.953 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `72077810` <br>( 0.7x ) | `225934` <br>( 1.525 ) | `108420` <br>( 1.953 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `16630876` <br>( 2.8x ) | `253738` <br>( 1.712 ) | `92236` <br>( 1.661 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `12966145` <br>( 3.6x ) | `253744` <br>( 1.712 ) | `92236` <br>( 1.661 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `29372386` <br>( 1.6x ) | `253742` <br>( 1.712 ) | `92236` <br>( 1.661 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `42794295` <br>( 1.1x ) | `253740` <br>( 1.712 ) | `92236` <br>( 1.661 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `55150466` <br>( 0.9x ) | `253742` <br>( 1.712 ) | `92236` <br>( 1.661 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `55191135` <br>( 0.9x ) | `253744` <br>( 1.712 ) | `92236` <br>( 1.661 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `28921552` <br>( 1.6x ) | `225888` <br>( 1.524 ) | `108420` <br>( 1.953 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `25784913` <br>( 1.8x ) | `225884` <br>( 1.524 ) | `108420` <br>( 1.953 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `24261081` <br>( 1.9x ) | `225888` <br>( 1.524 ) | `108420` <br>( 1.953 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `53046178` <br>( 0.9x ) | `225884` <br>( 1.524 ) | `108420` <br>( 1.953 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `72078686` <br>( 0.7x ) | `225888` <br>( 1.524 ) | `108420` <br>( 1.953 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `72078686` <br>( 0.7x ) | `225884` <br>( 1.524 ) | `108420` <br>( 1.953 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `47068782` <br>( **Base** ) | `148182` <br>( **Base** ) | `55516` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 1 | - |
| `11895602` <br>( 4.0x ) | `149850` <br>( 1.011 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `11555669` <br>( 4.1x ) | `149850` <br>( 1.011 ) | `55516` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `14581955` <br>( 3.2x ) | `149850` <br>( 1.011 ) | `55516` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `16147489` <br>( 2.9x ) | `149850` <br>( 1.011 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `16851190` <br>( 2.8x ) | `149850` <br>( 1.011 ) | `55516` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `36741489` <br>( 1.3x ) | `149850` <br>( 1.011 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `15301556` <br>( 3.1x ) | `142530` <br>( 0.962 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `9716568` <br>( 4.8x ) | `142530` <br>( 0.962 ) | `55516` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `7169834` <br>( 6.6x ) | `142530` <br>( 0.962 ) | `55516` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `5927258` <br>( 7.9x ) | `142530` <br>( 0.962 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `5002159` <br>( 9.4x ) | `142530` <br>( 0.962 ) | `55516` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `4756344` <br>( 9.9x ) | `142530` <br>( 0.962 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `1598296` <br>( 0.9x ) | `588410` <br>( 1.845 ) | `5572` <br>( 1.168 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 1 | - |
| `1598296` <br>( 0.9x ) | `588410` <br>( 1.845 ) | `5572` <br>( 1.168 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 1 | - |
| `2242578` <br>( 0.6x ) | `614954` <br>( 1.929 ) | `6884` <br>( 1.443 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | 1 | - |
| `2242578` <br>( 0.6x ) | `614954` <br>( 1.929 ) | `6884` <br>( 1.443 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | 1 | - |
| `758695` <br>( 1.8x ) | `588236` <br>( 1.845 ) | `5572` <br>( 1.168 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `757749` <br>( 1.8x ) | `588236` <br>( 1.845 ) | `5572` <br>( 1.168 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `767299` <br>( 1.8x ) | `588236` <br>( 1.845 ) | `5572` <br>( 1.168 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `767299` <br>( 1.8x ) | `588236` <br>( 1.845 ) | `5572` <br>( 1.168 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `767299` <br>( 1.8x ) | `588236` <br>( 1.845 ) | `5572` <br>( 1.168 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `767299` <br>( 1.8x ) | `588236` <br>( 1.845 ) | `5572` <br>( 1.168 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `758695` <br>( 1.8x ) | `588236` <br>( 1.845 ) | `5572` <br>( 1.168 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `757749` <br>( 1.8x ) | `588236` <br>( 1.845 ) | `5572` <br>( 1.168 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `767299` <br>( 1.8x ) | `588236` <br>( 1.845 ) | `5572` <br>( 1.168 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `767299` <br>( 1.8x ) | `588236` <br>( 1.845 ) | `5572` <br>( 1.168 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `767299` <br>( 1.8x ) | `588236` <br>( 1.845 ) | `5572` <br>( 1.168 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `767299` <br>( 1.8x ) | `588236` <br>( 1.845 ) | `5572` <br>( 1.168 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `1181651` <br>( 1.2x ) | `603170` <br>( 1.892 ) | `6884` <br>( 1.443 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1141790` <br>( 1.2x ) | `603170` <br>( 1.892 ) | `6884` <br>( 1.443 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1123466` <br>( 1.2x ) | `603170` <br>( 1.892 ) | `6884` <br>( 1.443 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1116913` <br>( 1.2x ) | `603170` <br>( 1.892 ) | `6884` <br>( 1.443 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1115331` <br>( 1.2x ) | `603170` <br>( 1.892 ) | `6884` <br>( 1.443 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1428115` <br>( 1.0x ) | `603170` <br>( 1.892 ) | `6884` <br>( 1.443 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1181651` <br>( 1.2x ) | `603170` <br>( 1.892 ) | `6884` <br>( 1.443 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1141790` <br>( 1.2x ) | `603170` <br>( 1.892 ) | `6884` <br>( 1.443 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1123466` <br>( 1.2x ) | `603170` <br>( 1.892 ) | `6884` <br>( 1.443 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1116913` <br>( 1.2x ) | `603170` <br>( 1.892 ) | `6884` <br>( 1.443 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1115331` <br>( 1.2x ) | `603170` <br>( 1.892 ) | `6884` <br>( 1.443 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1428115` <br>( 1.0x ) | `603170` <br>( 1.892 ) | `6884` <br>( 1.443 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `1379083` <br>( **Base** ) | `318848` <br>( **Base** ) | `4772` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 1 | - |
| `574427` <br>( 2.4x ) | `317962` <br>( 0.997 ) | `4772` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `488822` <br>( 2.8x ) | `317962` <br>( 0.997 ) | `4772` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `443606` <br>( 3.1x ) | `317962` <br>( 0.997 ) | `4772` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `420998` <br>( 3.3x ) | `317962` <br>( 0.997 ) | `4772` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `409694` <br>( 3.4x ) | `317962` <br>( 0.997 ) | `4772` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `1392002` <br>( 1.0x ) | `317962` <br>( 0.997 ) | `4772` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `620637` <br>( 2.2x ) | `318386` <br>( 0.999 ) | `4772` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `503957` <br>( 2.7x ) | `318386` <br>( 0.999 ) | `4772` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `445617` <br>( 3.1x ) | `318386` <br>( 0.999 ) | `4772` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `416771` <br>( 3.3x ) | `318386` <br>( 0.999 ) | `4772` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `413140` <br>( 3.3x ) | `318386` <br>( 0.999 ) | `4772` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `411284` <br>( 3.4x ) | `318386` <br>( 0.999 ) | `4772` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `43216782` <br>( 0.9x ) | `603242` <br>( 1.787 ) | `181040` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 1 | - |
| `44676670` <br>( 0.9x ) | `683242` <br>( 2.024 ) | `181040` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 1 | - |
| `34081937` <br>( 1.1x ) | `560852` <br>( 1.662 ) | `181040` <br>( 2.113 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | 1 | - |
| `44676670` <br>( 0.9x ) | `683234` <br>( 2.024 ) | `181040` <br>( 2.113 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | 1 | - |
| `52860741` <br>( 0.7x ) | `708346` <br>( 2.098 ) | `181040` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `52797989` <br>( 0.7x ) | `708350` <br>( 2.099 ) | `181040` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `52801377` <br>( 0.7x ) | `708350` <br>( 2.099 ) | `181040` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `52811544` <br>( 0.7x ) | `708350` <br>( 2.099 ) | `181040` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `52835265` <br>( 0.7x ) | `708346` <br>( 2.098 ) | `181040` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `52879324` <br>( 0.7x ) | `708348` <br>( 2.098 ) | `181040` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `12969532` <br>( 2.9x ) | `643768` <br>( 1.907 ) | `181040` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `9304156` <br>( 4.1x ) | `643770` <br>( 1.907 ) | `181040` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `10033438` <br>( 3.8x ) | `643762` <br>( 1.907 ) | `181040` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `19222575` <br>( 2.0x ) | `643762` <br>( 1.907 ) | `181040` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `29248452` <br>( 1.3x ) | `643766` <br>( 1.907 ) | `181040` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `57479155` <br>( 0.7x ) | `643768` <br>( 1.907 ) | `181040` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 1 | Loop+SLP |
| `16914104` <br>( 2.3x ) | `578528` <br>( 1.714 ) | `181040` <br>( 2.113 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `14873961` <br>( 2.6x ) | `578532` <br>( 1.714 ) | `181040` <br>( 2.113 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `15738494` <br>( 2.4x ) | `578534` <br>( 1.714 ) | `181040` <br>( 2.113 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `18618579` <br>( 2.1x ) | `578530` <br>( 1.714 ) | `181040` <br>( 2.113 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `22818699` <br>( 1.7x ) | `578532` <br>( 1.714 ) | `181040` <br>( 2.113 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `35125170` <br>( 1.1x ) | `578534` <br>( 1.714 ) | `181040` <br>( 2.113 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `12969713` <br>( 2.9x ) | `643822` <br>( 1.907 ) | `181040` <br>( 2.113 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `9304129` <br>( 4.1x ) | `643820` <br>( 1.907 ) | `181040` <br>( 2.113 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `10033306` <br>( 3.8x ) | `643814` <br>( 1.907 ) | `181040` <br>( 2.113 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `19222391` <br>( 2.0x ) | `643820` <br>( 1.907 ) | `181040` <br>( 2.113 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `29248250` <br>( 1.3x ) | `643820` <br>( 1.907 ) | `181040` <br>( 2.113 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `57478941` <br>( 0.7x ) | `643820` <br>( 1.907 ) | `181040` <br>( 2.113 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | 1 | Loop+SLP |
| `38242307` <br>( **Base** ) | `337550` <br>( **Base** ) | `85664` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 1 | - |
| `17816817` <br>( 2.1x ) | `338286` <br>( 1.002 ) | `85664` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `17351435` <br>( 2.2x ) | `338286` <br>( 1.002 ) | `85664` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `18602295` <br>( 2.1x ) | `338282` <br>( 1.002 ) | `85664` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `21936031` <br>( 1.7x ) | `338282` <br>( 1.002 ) | `85664` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `25672113` <br>( 1.5x ) | `338284` <br>( 1.002 ) | `85664` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `40494679` <br>( 0.9x ) | `338280` <br>( 1.002 ) | `85664` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `13624400` <br>( 2.8x ) | `331464` <br>( 0.982 ) | `85664` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `10291784` <br>( 3.7x ) | `331464` <br>( 0.982 ) | `85664` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `8995412` <br>( 4.3x ) | `331464` <br>( 0.982 ) | `85664` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `8489902` <br>( 4.5x ) | `331466` <br>( 0.982 ) | `85664` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `8444904` <br>( 4.5x ) | `331464` <br>( 0.982 ) | `85664` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `8448293` <br>( 4.5x ) | `331466` <br>( 0.982 ) | `85664` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 1 | - |







## Original data

Click [here](Benchmarks-CUSTOM-TVM-LLVM-O3.csv) to download the raw files for this benchmark.