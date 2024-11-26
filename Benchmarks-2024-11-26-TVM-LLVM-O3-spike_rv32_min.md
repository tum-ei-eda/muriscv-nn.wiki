## Setup

### Simulator


- Spike ([`riscv-isa-sim `](https://github.com/riscv-software-src/riscv-isa-sim)) (ISS, CPI=1)
  - Spike : `eb0a3e2b0a7c57522928be39de95cd9f8c6dc636`
  - Spike PK : `fix-gcc14-rvv`


### Toolchains


- RISC-V GCC:
  - **Scalar:** `riscv32-unknown-elf-gcc (g8b4bb54e6c4) 14.2.1 20241118`
  - **Vector:** `riscv32-unknown-elf-gcc (g8b4bb54e6c4) 14.2.1 20241118`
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






## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm, Flags: -O3, Target: spike_rv32_min )



<a name="20241126-tvm-tvmaot-llvm-o3-spike_rv32_min-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `13501144.0` <br>( 1.1x ) | `172048` <br>( 1.354 ) | `59492` <br>( 3.098 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `21040927.0` <br>( 0.7x ) | `155300` <br>( 1.222 ) | `59492` <br>( 3.098 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `-` <br>( ?x ) | `165676` <br>( 1.304 ) | `59492` <br>( 3.098 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `166636` <br>( 1.311 ) | `59492` <br>( 3.098 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `167524` <br>( 1.318 ) | `59492` <br>( 3.098 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `170204` <br>( 1.34 ) | `59492` <br>( 3.098 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `170664` <br>( 1.343 ) | `59492` <br>( 3.098 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `171256` <br>( 1.348 ) | `59492` <br>( 3.098 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `178572` <br>( 1.405 ) | `59492` <br>( 3.098 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `178516` <br>( 1.405 ) | `59492` <br>( 3.098 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `174524` <br>( 1.374 ) | `59492` <br>( 3.098 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `159584` <br>( 1.256 ) | `59492` <br>( 3.098 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `159756` <br>( 1.257 ) | `59492` <br>( 3.098 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `159520` <br>( 1.255 ) | `59492` <br>( 3.098 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15180408.0` <br>( **Base** ) | `127060` <br>( **Base** ) | `19204` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `14522433.0` <br>( 1.0x ) | `126696` <br>( 0.997 ) | `23668` <br>( 1.232 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `135104` <br>( 1.063 ) | `19244` <br>( 1.002 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `135120` <br>( 1.063 ) | `19204` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `135120` <br>( 1.063 ) | `19204` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `135120` <br>( 1.063 ) | `19204` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `135120` <br>( 1.063 ) | `19204` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `135120` <br>( 1.063 ) | `19204` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5104729.0` <br>( 3.0x ) | `129636` <br>( 1.02 ) | `23668` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3970756.0` <br>( 3.8x ) | `129608` <br>( 1.02 ) | `23668` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3412486.0` <br>( 4.4x ) | `129608` <br>( 1.02 ) | `23668` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3371502.0` <br>( 4.5x ) | `129608` <br>( 1.02 ) | `23668` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3371923.0` <br>( 4.5x ) | `129608` <br>( 1.02 ) | `23668` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3372248.0` <br>( 4.5x ) | `129608` <br>( 1.02 ) | `23668` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `135812` <br>( 1.069 ) | `23708` <br>( 1.235 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `135704` <br>( 1.068 ) | `23668` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `135704` <br>( 1.068 ) | `23668` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `135704` <br>( 1.068 ) | `23668` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `135656` <br>( 1.068 ) | `23668` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `135656` <br>( 1.068 ) | `23668` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-llvm-o3-spike_rv32_min-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `61065388.0` <br>( 0.9x ) | `277900` <br>( 1.607 ) | `108404` <br>( 1.953 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `66654801.0` <br>( 0.8x ) | `267868` <br>( 1.549 ) | `108404` <br>( 1.953 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `-` <br>( ?x ) | `351848` <br>( 2.035 ) | `108404` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `349064` <br>( 2.019 ) | `108404` <br>( 1.953 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `349152` <br>( 2.019 ) | `108404` <br>( 1.953 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `348192` <br>( 2.014 ) | `108404` <br>( 1.953 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `347856` <br>( 2.012 ) | `108404` <br>( 1.953 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `348108` <br>( 2.013 ) | `108404` <br>( 1.953 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `54562451.0` <br>( 1.0x ) | `272028` <br>( 1.573 ) | `108404` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `51420843.0` <br>( 1.1x ) | `271988` <br>( 1.573 ) | `108404` <br>( 1.953 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `268424` <br>( 1.552 ) | `108404` <br>( 1.953 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `266308` <br>( 1.54 ) | `108404` <br>( 1.953 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `266052` <br>( 1.539 ) | `108404` <br>( 1.953 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `265656` <br>( 1.536 ) | `108404` <br>( 1.953 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `56117151.0` <br>( **Base** ) | `172900` <br>( **Base** ) | `55508` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `72319168.0` <br>( 0.8x ) | `172316` <br>( 0.997 ) | `55508` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `182636` <br>( 1.056 ) | `55540` <br>( 1.001 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `182780` <br>( 1.057 ) | `55508` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `182780` <br>( 1.057 ) | `55508` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `182780` <br>( 1.057 ) | `55508` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `182780` <br>( 1.057 ) | `55508` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `182780` <br>( 1.057 ) | `55508` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15166972.0` <br>( 3.7x ) | `175976` <br>( 1.018 ) | `55508` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `9584333.0` <br>( 5.9x ) | `176124` <br>( 1.019 ) | `55508` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `7038743.0` <br>( 8.0x ) | `176124` <br>( 1.019 ) | `55508` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5796679.0` <br>( 9.7x ) | `176124` <br>( 1.019 ) | `55508` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4868892.0` <br>( 11.5x ) | `176124` <br>( 1.019 ) | `55508` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4620135.0` <br>( 12.1x ) | `176124` <br>( 1.019 ) | `55508` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `181604` <br>( 1.05 ) | `55540` <br>( 1.001 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `181748` <br>( 1.051 ) | `55508` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `181748` <br>( 1.051 ) | `55508` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `181748` <br>( 1.051 ) | `55508` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `181748` <br>( 1.051 ) | `55508` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `181748` <br>( 1.051 ) | `55508` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-llvm-o3-spike_rv32_min-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `1646617.0` <br>( 1.0x ) | `621844` <br>( 1.799 ) | `5540` <br>( 1.169 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `1646617.0` <br>( 1.0x ) | `621844` <br>( 1.799 ) | `5540` <br>( 1.169 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `840888.0` <br>( 2.0x ) | `623712` <br>( 1.804 ) | `5540` <br>( 1.169 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `781448.0` <br>( 2.2x ) | `623468` <br>( 1.804 ) | `5540` <br>( 1.169 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `622784` <br>( 1.802 ) | `5540` <br>( 1.169 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `622500` <br>( 1.801 ) | `5540` <br>( 1.169 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `632204` <br>( 1.829 ) | `5540` <br>( 1.169 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `623196` <br>( 1.803 ) | `5540` <br>( 1.169 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `840888.0` <br>( 2.0x ) | `623712` <br>( 1.804 ) | `5540` <br>( 1.169 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `781448.0` <br>( 2.2x ) | `623468` <br>( 1.804 ) | `5540` <br>( 1.169 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `622784` <br>( 1.802 ) | `5540` <br>( 1.169 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `622500` <br>( 1.801 ) | `5540` <br>( 1.169 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `632204` <br>( 1.829 ) | `5540` <br>( 1.169 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `623196` <br>( 1.803 ) | `5540` <br>( 1.169 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1717519.0` <br>( **Base** ) | `345656` <br>( **Base** ) | `4740` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `1717519.0` <br>( 1.0x ) | `345656` <br>( 1.0 ) | `4740` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `347096` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `347008` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `347008` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `347008` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `347008` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `347008` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `620814.0` <br>( 2.8x ) | `347420` <br>( 1.005 ) | `4740` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `504124.0` <br>( 3.4x ) | `347384` <br>( 1.005 ) | `4740` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `445789.0` <br>( 3.9x ) | `347384` <br>( 1.005 ) | `4740` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `416941.0` <br>( 4.1x ) | `347384` <br>( 1.005 ) | `4740` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `413310.0` <br>( 4.2x ) | `347384` <br>( 1.005 ) | `4740` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `411455.0` <br>( 4.2x ) | `347384` <br>( 1.005 ) | `4740` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `347096` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `347008` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `347008` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `347008` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `347008` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `347008` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-llvm-o3-spike_rv32_min-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `42157983.0` <br>( 1.1x ) | `665152` <br>( 1.837 ) | `181000` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `55748115.0` <br>( 0.8x ) | `630596` <br>( 1.742 ) | `181000` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `-` <br>( ?x ) | `816876` <br>( 2.256 ) | `181000` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `817704` <br>( 2.259 ) | `181000` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `823108` <br>( 2.274 ) | `181000` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `821988` <br>( 2.271 ) | `181000` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `821372` <br>( 2.269 ) | `181000` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `819564` <br>( 2.264 ) | `181000` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `707260` <br>( 1.954 ) | `181000` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `707456` <br>( 1.954 ) | `181000` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `701356` <br>( 1.937 ) | `181000` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `679876` <br>( 1.878 ) | `181000` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `662276` <br>( 1.829 ) | `181000` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `656416` <br>( 1.813 ) | `181000` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `45237678.0` <br>( **Base** ) | `362020` <br>( **Base** ) | `85640` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `44813418.0` <br>( 1.0x ) | `361852` <br>( 1.0 ) | `85640` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `370380` <br>( 1.023 ) | `85784` <br>( 1.002 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `370488` <br>( 1.023 ) | `85640` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `370488` <br>( 1.023 ) | `85640` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `370488` <br>( 1.023 ) | `85640` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `370488` <br>( 1.023 ) | `85640` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `370488` <br>( 1.023 ) | `85640` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `365224` <br>( 1.009 ) | `85640` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `365352` <br>( 1.009 ) | `85640` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `365352` <br>( 1.009 ) | `85640` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `365352` <br>( 1.009 ) | `85640` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `365348` <br>( 1.009 ) | `85640` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `365352` <br>( 1.009 ) | `85640` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `371284` <br>( 1.026 ) | `85784` <br>( 1.002 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `371264` <br>( 1.026 ) | `85640` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `371268` <br>( 1.026 ) | `85640` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `371268` <br>( 1.026 ) | `85640` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `371216` <br>( 1.025 ) | `85640` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `371220` <br>( 1.025 ) | `85640` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-26-TVM-LLVM-O3-spike_rv32_min.csv) to download the raw files for this benchmark.