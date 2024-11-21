## Setup

### Simulator


- Spike ([`riscv-isa-sim `](https://github.com/riscv-software-src/riscv-isa-sim)) (ISS, CPI=1)
  - Spike : `0bc176b3fca43560b9e8586cdbc41cfde073e17a`
  - Spike PK : `7e9b671c0415dfd7b562ac934feb9380075d4aa2`


### Toolchains


- RISC-V GCC:
  - **Scalar:** `riscv32-unknown-elf-gcc (gc891d8dc23e) 13.2.0`
  - **Vector:** `riscv32-unknown-elf-gcc (gc891d8dc23e) 13.2.0`
  - **Packed:** Self compiled using patches found in https://github.com/riscv-collab/riscv-gcc/pull/258 and https://github.com/riscvarchive/riscv-binutils-gdb/pull/257



### Models


- [MLPerfTiny](https://github.com/mlcommons/tiny) Benchmark

- TODO: others!

### Frameworks

- MLonMCU : `develop`


- TVM : ` Nightly Pre-Build `



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes






## Results (Framework: tvm, Backend: tvmaot, Toolchain: gcc, Flags: -Os, Target: spike_rv32 )



<a name="20241121-tvm-tvmaot-gcc-os-spike_rv32-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `31536155` <br>( 0.5x ) | `106750` <br>( 1.269 ) | `59468` <br>( 3.094 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `29578399` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `16864599` <br>( **Base** ) | `84138` <br>( **Base** ) | `19220` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `16729837` <br>( 1.0x ) | `83948` <br>( 0.998 ) | `23684` <br>( 1.232 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5986530` <br>( 2.8x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4841418` <br>( 3.5x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4273754` <br>( 3.9x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4232042` <br>( 4.0x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4232042` <br>( 4.0x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4235431` <br>( 4.0x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `16729837` <br>( 1.0x ) | `83948` <br>( 0.998 ) | `23684` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16729837` <br>( 1.0x ) | `83948` <br>( 0.998 ) | `23684` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16729837` <br>( 1.0x ) | `83948` <br>( 0.998 ) | `23684` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16729837` <br>( 1.0x ) | `83948` <br>( 0.998 ) | `23684` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16729837` <br>( 1.0x ) | `83948` <br>( 0.998 ) | `23684` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16729837` <br>( 1.0x ) | `83948` <br>( 0.998 ) | `23684` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-os-spike_rv32-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `132014110` <br>( 0.6x ) | `215994` <br>( 1.619 ) | `108380` <br>( 1.952 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `115762181` <br>( 0.7x ) | `206902` <br>( 1.551 ) | `108380` <br>( 1.952 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `132147480` <br>( 0.6x ) | `215986` <br>( 1.619 ) | `108380` <br>( 1.952 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `132147480` <br>( 0.6x ) | `215984` <br>( 1.619 ) | `108380` <br>( 1.952 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `132147480` <br>( 0.6x ) | `215984` <br>( 1.619 ) | `108380` <br>( 1.952 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `132147480` <br>( 0.6x ) | `215986` <br>( 1.619 ) | `108380` <br>( 1.952 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `132147480` <br>( 0.6x ) | `215984` <br>( 1.619 ) | `108380` <br>( 1.952 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `132147480` <br>( 0.6x ) | `215986` <br>( 1.619 ) | `108380` <br>( 1.952 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `115762175` <br>( 0.7x ) | `206902` <br>( 1.551 ) | `108380` <br>( 1.952 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `115762175` <br>( 0.7x ) | `206902` <br>( 1.551 ) | `108380` <br>( 1.952 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `115762175` <br>( 0.7x ) | `206904` <br>( 1.551 ) | `108380` <br>( 1.952 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `115762175` <br>( 0.7x ) | `206904` <br>( 1.551 ) | `108380` <br>( 1.952 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `115762175` <br>( 0.7x ) | `206902` <br>( 1.551 ) | `108380` <br>( 1.952 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `115762175` <br>( 0.7x ) | `206904` <br>( 1.551 ) | `108380` <br>( 1.952 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `81013966` <br>( **Base** ) | `133384` <br>( **Base** ) | `55524` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `78471433` <br>( 1.0x ) | `133096` <br>( 0.998 ) | `55524` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `81013966` <br>( 1.0x ) | `133384` <br>( 1.0 ) | `55524` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `81013966` <br>( 1.0x ) | `133384` <br>( 1.0 ) | `55524` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `81013966` <br>( 1.0x ) | `133384` <br>( 1.0 ) | `55524` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `81013966` <br>( 1.0x ) | `133384` <br>( 1.0 ) | `55524` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `81013966` <br>( 1.0x ) | `133384` <br>( 1.0 ) | `55524` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `81013966` <br>( 1.0x ) | `133384` <br>( 1.0 ) | `55524` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15497251` <br>( 5.2x ) | `135408` <br>( 1.015 ) | `55524` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9810243` <br>( 8.3x ) | `135408` <br>( 1.015 ) | `55524` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7216595` <br>( 11.2x ) | `135408` <br>( 1.015 ) | `55524` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5951075` <br>( 13.6x ) | `135408` <br>( 1.015 ) | `55524` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5009384` <br>( 16.2x ) | `135408` <br>( 1.015 ) | `55524` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4758857` <br>( 17.0x ) | `135408` <br>( 1.015 ) | `55524` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `78471433` <br>( 1.0x ) | `133096` <br>( 0.998 ) | `55524` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `78471433` <br>( 1.0x ) | `133096` <br>( 0.998 ) | `55524` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `78471433` <br>( 1.0x ) | `133096` <br>( 0.998 ) | `55524` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `78471433` <br>( 1.0x ) | `133096` <br>( 0.998 ) | `55524` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `78471433` <br>( 1.0x ) | `133096` <br>( 0.998 ) | `55524` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `78471433` <br>( 1.0x ) | `133096` <br>( 0.998 ) | `55524` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-os-spike_rv32-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `3225018` <br>( 0.6x ) | `578914` <br>( 1.843 ) | `5556` <br>( 1.168 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `3225018` <br>( 0.6x ) | `578914` <br>( 1.843 ) | `5556` <br>( 1.168 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `3225018` <br>( 0.6x ) | `578902` <br>( 1.843 ) | `5556` <br>( 1.168 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `3225018` <br>( 0.6x ) | `578902` <br>( 1.843 ) | `5556` <br>( 1.168 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `3225018` <br>( 0.6x ) | `578902` <br>( 1.843 ) | `5556` <br>( 1.168 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `3225018` <br>( 0.6x ) | `578902` <br>( 1.843 ) | `5556` <br>( 1.168 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `3225018` <br>( 0.6x ) | `578902` <br>( 1.843 ) | `5556` <br>( 1.168 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `3225018` <br>( 0.6x ) | `578902` <br>( 1.843 ) | `5556` <br>( 1.168 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `3225018` <br>( 0.6x ) | `578902` <br>( 1.843 ) | `5556` <br>( 1.168 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `3225018` <br>( 0.6x ) | `578902` <br>( 1.843 ) | `5556` <br>( 1.168 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `3225018` <br>( 0.6x ) | `578902` <br>( 1.843 ) | `5556` <br>( 1.168 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `3225018` <br>( 0.6x ) | `578902` <br>( 1.843 ) | `5556` <br>( 1.168 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `3225018` <br>( 0.6x ) | `578902` <br>( 1.843 ) | `5556` <br>( 1.168 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `3225018` <br>( 0.6x ) | `578902` <br>( 1.843 ) | `5556` <br>( 1.168 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1820393` <br>( **Base** ) | `314174` <br>( **Base** ) | `4756` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `1820395` <br>( 1.0x ) | `314180` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `1820395` <br>( 1.0x ) | `314180` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `314180` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `314180` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `314180` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `314180` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `314180` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `627566` <br>( 2.9x ) | `315098` <br>( 1.003 ) | `4756` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `509198` <br>( 3.6x ) | `315098` <br>( 1.003 ) | `4756` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `450014` <br>( 4.0x ) | `315098` <br>( 1.003 ) | `4756` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `420760` <br>( 4.3x ) | `315104` <br>( 1.003 ) | `4756` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `417074` <br>( 4.4x ) | `315098` <br>( 1.003 ) | `4756` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `415192` <br>( 4.4x ) | `315104` <br>( 1.003 ) | `4756` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1820395` <br>( 1.0x ) | `314180` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `314180` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `314180` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `314180` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `314180` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `1820393` <br>( 1.0x ) | `314174` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-os-spike_rv32-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `91784259` <br>( 0.5x ) | `539726` <br>( 1.699 ) | `180976` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `86081755` <br>( 0.6x ) | `519282` <br>( 1.634 ) | `180976` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `91780995` <br>( 0.5x ) | `539632` <br>( 1.699 ) | `180976` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `91780995` <br>( 0.5x ) | `539632` <br>( 1.699 ) | `180976` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `91780995` <br>( 0.5x ) | `539634` <br>( 1.699 ) | `180976` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `91780995` <br>( 0.5x ) | `539632` <br>( 1.699 ) | `180976` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `91780995` <br>( 0.5x ) | `539634` <br>( 1.699 ) | `180976` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `91780995` <br>( 0.5x ) | `539632` <br>( 1.699 ) | `180976` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `86081755` <br>( 0.6x ) | `519282` <br>( 1.634 ) | `180976` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `86081755` <br>( 0.6x ) | `519280` <br>( 1.634 ) | `180976` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `86081755` <br>( 0.6x ) | `519282` <br>( 1.634 ) | `180976` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `86081755` <br>( 0.6x ) | `519282` <br>( 1.634 ) | `180976` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `86081755` <br>( 0.6x ) | `519282` <br>( 1.634 ) | `180976` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `86081755` <br>( 0.6x ) | `519280` <br>( 1.634 ) | `180976` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `49806987` <br>( **Base** ) | `317706` <br>( **Base** ) | `85656` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `50408857` <br>( 1.0x ) | `317814` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `49806987` <br>( 1.0x ) | `317706` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `49806987` <br>( 1.0x ) | `317706` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `49806987` <br>( 1.0x ) | `317706` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `49806987` <br>( 1.0x ) | `317706` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `49806987` <br>( 1.0x ) | `317706` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `49806987` <br>( 1.0x ) | `317706` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13603264` <br>( 3.7x ) | `319678` <br>( 1.006 ) | `85656` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `10274636` <br>( 4.8x ) | `319678` <br>( 1.006 ) | `85656` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8985514` <br>( 5.5x ) | `319678` <br>( 1.006 ) | `85656` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8481015` <br>( 5.9x ) | `319678` <br>( 1.006 ) | `85656` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8432401` <br>( 5.9x ) | `319678` <br>( 1.006 ) | `85656` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8435790` <br>( 5.9x ) | `319678` <br>( 1.006 ) | `85656` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `50408857` <br>( 1.0x ) | `317814` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `50408857` <br>( 1.0x ) | `317814` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `50408857` <br>( 1.0x ) | `317814` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `50408857` <br>( 1.0x ) | `317814` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `50408857` <br>( 1.0x ) | `317814` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `50408857` <br>( 1.0x ) | `317814` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TVM-GCC-Os-spike_rv32.csv) to download the raw files for this benchmark.