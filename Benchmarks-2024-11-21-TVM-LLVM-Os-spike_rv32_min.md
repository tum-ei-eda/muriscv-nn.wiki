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


- LLVM/Clang:
  - `clang version 18.1.8 (https://github.com/llvm/llvm-project.git 3b5b5c1ec4a3095ab096dd780e84d7ab81f3d7ff)`
  - Linker: lld (TODO)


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






## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm, Flags: -Os, Target: spike_rv32_min )



<a name="20241121-tvm-tvmaot-llvm-os-spike_rv32_min-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `29341745` <br>( 0.5x ) | `144844` <br>( 1.193 ) | `59492` <br>( 3.098 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `24953091` <br>( 0.6x ) | `135412` <br>( 1.116 ) | `59492` <br>( 3.098 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `6068444` <br>( 2.5x ) | `139360` <br>( 1.148 ) | `59492` <br>( 3.098 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `6068444` <br>( 2.5x ) | `139360` <br>( 1.148 ) | `59492` <br>( 3.098 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `6068444` <br>( 2.5x ) | `139360` <br>( 1.148 ) | `59492` <br>( 3.098 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `6068444` <br>( 2.5x ) | `139360` <br>( 1.148 ) | `59492` <br>( 3.098 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `6068444` <br>( 2.5x ) | `139360` <br>( 1.148 ) | `59492` <br>( 3.098 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `6071833` <br>( 2.5x ) | `139360` <br>( 1.148 ) | `59492` <br>( 3.098 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `10088187` <br>( 1.5x ) | `136212` <br>( 1.122 ) | `59492` <br>( 3.098 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `8440187` <br>( 1.8x ) | `136212` <br>( 1.122 ) | `59492` <br>( 3.098 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `7616187` <br>( 2.0x ) | `136212` <br>( 1.122 ) | `59492` <br>( 3.098 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `7204187` <br>( 2.1x ) | `136212` <br>( 1.122 ) | `59492` <br>( 3.098 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `7204187` <br>( 2.1x ) | `136212` <br>( 1.122 ) | `59492` <br>( 3.098 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `7207576` <br>( 2.1x ) | `136212` <br>( 1.122 ) | `59492` <br>( 3.098 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15106643` <br>( **Base** ) | `121372` <br>( **Base** ) | `19204` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `14550152` <br>( 1.0x ) | `120132` <br>( 0.99 ) | `23668` <br>( 1.232 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `7281721` <br>( 2.1x ) | `123820` <br>( 1.02 ) | `19204` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `6439411` <br>( 2.3x ) | `123820` <br>( 1.02 ) | `19204` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `6018355` <br>( 2.5x ) | `123820` <br>( 1.02 ) | `19204` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5807827` <br>( 2.6x ) | `123820` <br>( 1.02 ) | `19204` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5811216` <br>( 2.6x ) | `123820` <br>( 1.02 ) | `19204` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5814605` <br>( 2.6x ) | `123820` <br>( 1.02 ) | `19204` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5122959` <br>( 2.9x ) | `121848` <br>( 1.004 ) | `23668` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3988941` <br>( 3.8x ) | `121848` <br>( 1.004 ) | `23668` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3430663` <br>( 4.4x ) | `121848` <br>( 1.004 ) | `23668` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3389675` <br>( 4.5x ) | `121848` <br>( 1.004 ) | `23668` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3393064` <br>( 4.5x ) | `121848` <br>( 1.004 ) | `23668` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3396453` <br>( 4.4x ) | `121848` <br>( 1.004 ) | `23668` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8152697` <br>( 1.9x ) | `122408` <br>( 1.009 ) | `23668` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `7310387` <br>( 2.1x ) | `122408` <br>( 1.009 ) | `23668` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `6889331` <br>( 2.2x ) | `122408` <br>( 1.009 ) | `23668` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `6678803` <br>( 2.3x ) | `122408` <br>( 1.009 ) | `23668` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `6682192` <br>( 2.3x ) | `122408` <br>( 1.009 ) | `23668` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `6685581` <br>( 2.3x ) | `122408` <br>( 1.009 ) | `23668` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-llvm-os-spike_rv32_min-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `124480021` <br>( 0.5x ) | `254924` <br>( 1.523 ) | `108404` <br>( 1.953 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `101654631` <br>( 0.6x ) | `241316` <br>( 1.441 ) | `108404` <br>( 1.953 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `25278294` <br>( 2.2x ) | `248936` <br>( 1.487 ) | `108404` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `25278294` <br>( 2.2x ) | `248936` <br>( 1.487 ) | `108404` <br>( 1.953 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `25278295` <br>( 2.2x ) | `248940` <br>( 1.487 ) | `108404` <br>( 1.953 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `25278295` <br>( 2.2x ) | `248940` <br>( 1.487 ) | `108404` <br>( 1.953 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `25278294` <br>( 2.2x ) | `248936` <br>( 1.487 ) | `108404` <br>( 1.953 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `25281683` <br>( 2.2x ) | `248936` <br>( 1.487 ) | `108404` <br>( 1.953 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `37241479` <br>( 1.5x ) | `242628` <br>( 1.449 ) | `108404` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `28190343` <br>( 2.0x ) | `242628` <br>( 1.449 ) | `108404` <br>( 1.953 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `25925767` <br>( 2.2x ) | `242628` <br>( 1.449 ) | `108404` <br>( 1.953 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `25481607` <br>( 2.2x ) | `242628` <br>( 1.449 ) | `108404` <br>( 1.953 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `25481607` <br>( 2.2x ) | `242628` <br>( 1.449 ) | `108404` <br>( 1.953 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `25484996` <br>( 2.2x ) | `242628` <br>( 1.449 ) | `108404` <br>( 1.953 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `56263273` <br>( **Base** ) | `167428` <br>( **Base** ) | `55508` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `72451554` <br>( 0.8x ) | `166492` <br>( 0.994 ) | `55508` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `26484410` <br>( 2.1x ) | `170624` <br>( 1.019 ) | `55508` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `18423012` <br>( 3.1x ) | `170624` <br>( 1.019 ) | `55508` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14644316` <br>( 3.8x ) | `170624` <br>( 1.019 ) | `55508` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `12922904` <br>( 4.4x ) | `170624` <br>( 1.019 ) | `55508` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `12086613` <br>( 4.7x ) | `170624` <br>( 1.019 ) | `55508` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `11460242` <br>( 4.9x ) | `170624` <br>( 1.019 ) | `55508` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15265109` <br>( 3.7x ) | `168912` <br>( 1.009 ) | `55508` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `9682361` <br>( 5.8x ) | `168912` <br>( 1.009 ) | `55508` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `7136747` <br>( 7.9x ) | `168912` <br>( 1.009 ) | `55508` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5894731` <br>( 9.5x ) | `168912` <br>( 1.009 ) | `55508` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4969912` <br>( 11.3x ) | `168912` <br>( 1.009 ) | `55508` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4724237` <br>( 11.9x ) | `168912` <br>( 1.009 ) | `55508` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `20235932` <br>( 2.8x ) | `168948` <br>( 1.009 ) | `55508` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14140614` <br>( 4.0x ) | `168948` <br>( 1.009 ) | `55508` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `11283518` <br>( 5.0x ) | `168948` <br>( 1.009 ) | `55508` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `9981946` <br>( 5.6x ) | `168948` <br>( 1.009 ) | `55508` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `9350455` <br>( 6.0x ) | `168948` <br>( 1.009 ) | `55508` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `8877684` <br>( 6.3x ) | `168948` <br>( 1.009 ) | `55508` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-llvm-os-spike_rv32_min-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `3203005` <br>( 0.5x ) | `607644` <br>( 1.78 ) | `5540` <br>( 1.169 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `3203005` <br>( 0.5x ) | `607644` <br>( 1.78 ) | `5540` <br>( 1.169 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `1407035` <br>( 1.2x ) | `607256` <br>( 1.779 ) | `5540` <br>( 1.169 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1407035` <br>( 1.2x ) | `607256` <br>( 1.779 ) | `5540` <br>( 1.169 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1407035` <br>( 1.2x ) | `607256` <br>( 1.779 ) | `5540` <br>( 1.169 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1407035` <br>( 1.2x ) | `607256` <br>( 1.779 ) | `5540` <br>( 1.169 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1407035` <br>( 1.2x ) | `607256` <br>( 1.779 ) | `5540` <br>( 1.169 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1407035` <br>( 1.2x ) | `607256` <br>( 1.779 ) | `5540` <br>( 1.169 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1407035` <br>( 1.2x ) | `607256` <br>( 1.779 ) | `5540` <br>( 1.169 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1407035` <br>( 1.2x ) | `607256` <br>( 1.779 ) | `5540` <br>( 1.169 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1407035` <br>( 1.2x ) | `607256` <br>( 1.779 ) | `5540` <br>( 1.169 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1407035` <br>( 1.2x ) | `607256` <br>( 1.779 ) | `5540` <br>( 1.169 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1407035` <br>( 1.2x ) | `607256` <br>( 1.779 ) | `5540` <br>( 1.169 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1407035` <br>( 1.2x ) | `607256` <br>( 1.779 ) | `5540` <br>( 1.169 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1719310` <br>( **Base** ) | `341380` <br>( **Base** ) | `4740` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `1719312` <br>( 1.0x ) | `341388` <br>( 1.0 ) | `4740` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `621988` <br>( 2.8x ) | `341704` <br>( 1.001 ) | `4740` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `508067` <br>( 3.4x ) | `341700` <br>( 1.001 ) | `4740` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `451109` <br>( 3.8x ) | `341708` <br>( 1.001 ) | `4740` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `422628` <br>( 4.1x ) | `341704` <br>( 1.001 ) | `4740` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `408388` <br>( 4.2x ) | `341704` <br>( 1.001 ) | `4740` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `406604` <br>( 4.2x ) | `341704` <br>( 1.001 ) | `4740` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `617072` <br>( 2.8x ) | `342796` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `500392` <br>( 3.4x ) | `342796` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `442053` <br>( 3.9x ) | `342800` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `413205` <br>( 4.2x ) | `342792` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `409575` <br>( 4.2x ) | `342796` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `407721` <br>( 4.2x ) | `342804` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `621988` <br>( 2.8x ) | `341704` <br>( 1.001 ) | `4740` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `508068` <br>( 3.4x ) | `341704` <br>( 1.001 ) | `4740` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `451108` <br>( 3.8x ) | `341704` <br>( 1.001 ) | `4740` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `422628` <br>( 4.1x ) | `341704` <br>( 1.001 ) | `4740` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `408389` <br>( 4.2x ) | `341708` <br>( 1.001 ) | `4740` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `406603` <br>( 4.2x ) | `341700` <br>( 1.001 ) | `4740` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-llvm-os-spike_rv32_min-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `84532790` <br>( 0.5x ) | `592472` <br>( 1.663 ) | `181000` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `72618651` <br>( 0.6x ) | `560892` <br>( 1.574 ) | `181000` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `18315346` <br>( 2.5x ) | `573284` <br>( 1.609 ) | `181000` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `18315347` <br>( 2.5x ) | `573288` <br>( 1.609 ) | `181000` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `18315346` <br>( 2.5x ) | `573284` <br>( 1.609 ) | `181000` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `18315348` <br>( 2.5x ) | `573292` <br>( 1.609 ) | `181000` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `18315346` <br>( 2.5x ) | `573284` <br>( 1.609 ) | `181000` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `18318735` <br>( 2.5x ) | `573284` <br>( 1.609 ) | `181000` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `31551467` <br>( 1.4x ) | `561408` <br>( 1.576 ) | `181000` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `26920139` <br>( 1.7x ) | `561408` <br>( 1.576 ) | `181000` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `24723131` <br>( 1.8x ) | `561408` <br>( 1.576 ) | `181000` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `23800594` <br>( 1.9x ) | `561404` <br>( 1.576 ) | `181000` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `23435375` <br>( 1.9x ) | `561408` <br>( 1.576 ) | `181000` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `23407475` <br>( 1.9x ) | `561408` <br>( 1.576 ) | `181000` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `45052338` <br>( **Base** ) | `356324` <br>( **Base** ) | `85640` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `44863887` <br>( 1.0x ) | `355288` <br>( 0.997 ) | `85640` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `19436027` <br>( 2.3x ) | `359248` <br>( 1.008 ) | `85640` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16560411` <br>( 2.7x ) | `359248` <br>( 1.008 ) | `85640` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15182619` <br>( 3.0x ) | `359248` <br>( 1.008 ) | `85640` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14678379` <br>( 3.1x ) | `359248` <br>( 1.008 ) | `85640` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14475248` <br>( 3.1x ) | `359248` <br>( 1.008 ) | `85640` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14461201` <br>( 3.1x ) | `359248` <br>( 1.008 ) | `85640` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `13483808` <br>( 3.3x ) | `357480` <br>( 1.003 ) | `85640` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `10162808` <br>( 4.4x ) | `357480` <br>( 1.003 ) | `85640` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8871380` <br>( 5.1x ) | `357480` <br>( 1.003 ) | `85640` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8367390` <br>( 5.4x ) | `357480` <br>( 1.003 ) | `85640` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8323010` <br>( 5.4x ) | `357480` <br>( 1.003 ) | `85640` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8326398` <br>( 5.4x ) | `357476` <br>( 1.003 ) | `85640` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `22310128` <br>( 2.0x ) | `358040` <br>( 1.005 ) | `85640` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `19526672` <br>( 2.3x ) | `358040` <br>( 1.005 ) | `85640` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `18194959` <br>( 2.5x ) | `358036` <br>( 1.005 ) | `85640` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `17690720` <br>( 2.5x ) | `358040` <br>( 1.005 ) | `85640` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `17487589` <br>( 2.6x ) | `358040` <br>( 1.005 ) | `85640` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `17473542` <br>( 2.6x ) | `358040` <br>( 1.005 ) | `85640` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TVM-LLVM-Os-spike_rv32_min.csv) to download the raw files for this benchmark.