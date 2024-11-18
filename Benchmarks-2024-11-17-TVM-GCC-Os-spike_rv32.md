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

- MLonMCU : default


- TVM :  default 


- Spike : default
- Spike PK : default



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes






## Results (Framework: tvm, Backend: tvmaot, Toolchain: gcc, Flags: -Os, Target: spike )



<a name="20241117-tvm-tvmaot-gcc-os-spike-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `31536155` <br>( 0.5x ) | `106750` <br>( 1.269 ) | `59468` <br>( 3.094 ) | 128 |  NCHW | TVM | Fallback | RV32GC | False | - |
| `29578399` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 128 |  NHWC | TVM | Fallback | RV32GC | False | - |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `16864599` <br>( **Base** ) | `84138` <br>( **Base** ) | `19220` <br>( **Base** ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GC | False | - |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `5986530` <br>( 2.8x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4841418` <br>( 3.5x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4273754` <br>( 3.9x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4232042` <br>( 4.0x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4232042` <br>( 4.0x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4235431` <br>( 4.0x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `31536155` <br>( 0.5x ) | `106750` <br>( 1.269 ) | `59468` <br>( 3.094 ) | 128 |  NCHW | TVM | Fallback | RV32GC | False | - |
| `29578399` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 128 |  NHWC | TVM | Fallback | RV32GC | False | - |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GC | False | - |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `5986530` <br>( 2.8x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4841418` <br>( 3.5x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4273754` <br>( 3.9x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4232042` <br>( 4.0x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4232042` <br>( 4.0x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4235431` <br>( 4.0x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `31536155` <br>( 0.5x ) | `106750` <br>( 1.269 ) | `59468` <br>( 3.094 ) | 128 |  NCHW | TVM | Fallback | RV32GC | False | - |
| `29578399` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 128 |  NHWC | TVM | Fallback | RV32GC | False | - |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GC | False | - |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `5986530` <br>( 2.8x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4841418` <br>( 3.5x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4273754` <br>( 3.9x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4232042` <br>( 4.0x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4232042` <br>( 4.0x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4235431` <br>( 4.0x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `31536155` <br>( 0.5x ) | `106750` <br>( 1.269 ) | `59468` <br>( 3.094 ) | 128 |  NCHW | TVM | Fallback | RV32GC | False | - |
| `29578399` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 128 |  NHWC | TVM | Fallback | RV32GC | False | - |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `31528951` <br>( 0.5x ) | `106726` <br>( 1.268 ) | `59468` <br>( 3.094 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `29578395` <br>( 0.6x ) | `100828` <br>( 1.198 ) | `59468` <br>( 3.094 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GC | False | - |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16864599` <br>( 1.0x ) | `84138` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `5986530` <br>( 2.8x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4841418` <br>( 3.5x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4273754` <br>( 3.9x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4232042` <br>( 4.0x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4232042` <br>( 4.0x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `4235431` <br>( 4.0x ) | `85806` <br>( 1.02 ) | `23684` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |








## Original data

Click [here](Benchmarks-2024-11-17-TVM-GCC-Os-SpikeRV32.csv) to download the raw files for this benchmark.