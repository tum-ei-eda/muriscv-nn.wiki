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






## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm, Flags: -Os, Target: spike_rv32_min )



<a name="20241126-tvm-tvmaot-llvm-os-spike_rv32_min-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `29341873.0` <br>( 0.5x ) | `148940` <br>( 1.187 ) | `59492` <br>( 3.098 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `24953197.0` <br>( 0.6x ) | `139508` <br>( 1.112 ) | `59492` <br>( 3.098 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `-` <br>( ?x ) | `143940` <br>( 1.147 ) | `59492` <br>( 3.098 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `143188` <br>( 1.141 ) | `59492` <br>( 3.098 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `143140` <br>( 1.141 ) | `59492` <br>( 3.098 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `143388` <br>( 1.143 ) | `59492` <br>( 3.098 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `143348` <br>( 1.143 ) | `59492` <br>( 3.098 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `143872` <br>( 1.147 ) | `59492` <br>( 3.098 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `140800` <br>( 1.122 ) | `59492` <br>( 3.098 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `8443312.0` <br>( 1.8x ) | `140732` <br>( 1.122 ) | `59492` <br>( 3.098 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `7621578.0` <br>( 2.0x ) | `140672` <br>( 1.121 ) | `59492` <br>( 3.098 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `7648641.0` <br>( 2.0x ) | `150996` <br>( 1.203 ) | `59492` <br>( 3.098 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `7649624.0` <br>( 2.0x ) | `150984` <br>( 1.203 ) | `59492` <br>( 3.098 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `7652201.0` <br>( 2.0x ) | `151044` <br>( 1.204 ) | `59492` <br>( 3.098 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15106764.0` <br>( **Base** ) | `125468` <br>( **Base** ) | `19204` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `14538885.0` <br>( 1.0x ) | `124228` <br>( 0.99 ) | `23668` <br>( 1.232 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `128144` <br>( 1.021 ) | `19276` <br>( 1.004 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `128208` <br>( 1.022 ) | `19204` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `128208` <br>( 1.022 ) | `19204` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `128208` <br>( 1.022 ) | `19204` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `128208` <br>( 1.022 ) | `19204` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `128208` <br>( 1.022 ) | `19204` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5123082.0` <br>( 2.9x ) | `126420` <br>( 1.008 ) | `23668` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3989093.0` <br>( 3.8x ) | `126392` <br>( 1.007 ) | `23668` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3430815.0` <br>( 4.4x ) | `126392` <br>( 1.007 ) | `23668` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3389827.0` <br>( 4.5x ) | `126392` <br>( 1.007 ) | `23668` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3390248.0` <br>( 4.5x ) | `126392` <br>( 1.007 ) | `23668` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3390573.0` <br>( 4.5x ) | `126392` <br>( 1.007 ) | `23668` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `126732` <br>( 1.01 ) | `23740` <br>( 1.236 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `126660` <br>( 1.01 ) | `23668` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `126660` <br>( 1.01 ) | `23668` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `126660` <br>( 1.01 ) | `23668` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `126660` <br>( 1.01 ) | `23668` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `126660` <br>( 1.01 ) | `23668` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-llvm-os-spike_rv32_min-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `124480494.0` <br>( 0.5x ) | `259020` <br>( 1.51 ) | `108404` <br>( 1.953 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `101655071.0` <br>( 0.6x ) | `245412` <br>( 1.431 ) | `108404` <br>( 1.953 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `-` <br>( ?x ) | `253516` <br>( 1.478 ) | `108404` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `253248` <br>( 1.476 ) | `108404` <br>( 1.953 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `252548` <br>( 1.472 ) | `108404` <br>( 1.953 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `252552` <br>( 1.472 ) | `108404` <br>( 1.953 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `252692` <br>( 1.473 ) | `108404` <br>( 1.953 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `253464` <br>( 1.478 ) | `108404` <br>( 1.953 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `37247381.0` <br>( 1.5x ) | `247216` <br>( 1.441 ) | `108404` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `29649810.0` <br>( 1.9x ) | `247304` <br>( 1.442 ) | `108404` <br>( 1.953 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `28368603.0` <br>( 2.0x ) | `247604` <br>( 1.444 ) | `108404` <br>( 1.953 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `249116` <br>( 1.452 ) | `108404` <br>( 1.953 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `28358790.0` <br>( 2.0x ) | `249104` <br>( 1.452 ) | `108404` <br>( 1.953 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `249172` <br>( 1.453 ) | `108404` <br>( 1.953 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `56263526.0` <br>( **Base** ) | `171524` <br>( **Base** ) | `55508` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `72490862.0` <br>( 0.8x ) | `170588` <br>( 0.995 ) | `55508` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `175044` <br>( 1.021 ) | `55580` <br>( 1.001 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `175252` <br>( 1.022 ) | `55508` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `175252` <br>( 1.022 ) | `55508` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `175252` <br>( 1.022 ) | `55508` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `175252` <br>( 1.022 ) | `55508` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `175252` <br>( 1.022 ) | `55508` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15265296.0` <br>( 3.7x ) | `173500` <br>( 1.012 ) | `55508` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `9682591.0` <br>( 5.8x ) | `173648` <br>( 1.012 ) | `55508` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `7137049.0` <br>( 7.9x ) | `173648` <br>( 1.012 ) | `55508` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5895003.0` <br>( 9.5x ) | `173648` <br>( 1.012 ) | `55508` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4967288.0` <br>( 11.3x ) | `173648` <br>( 1.012 ) | `55508` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4718519.0` <br>( 11.9x ) | `173648` <br>( 1.012 ) | `55508` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `173368` <br>( 1.011 ) | `55580` <br>( 1.001 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `173576` <br>( 1.012 ) | `55508` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `173576` <br>( 1.012 ) | `55508` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `173576` <br>( 1.012 ) | `55508` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `173576` <br>( 1.012 ) | `55508` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `173576` <br>( 1.012 ) | `55508` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-llvm-os-spike_rv32_min-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `3204435.0` <br>( 0.5x ) | `611740` <br>( 1.771 ) | `5540` <br>( 1.169 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `3204435.0` <br>( 0.5x ) | `611740` <br>( 1.771 ) | `5540` <br>( 1.169 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `-` <br>( ?x ) | `610720` <br>( 1.768 ) | `5540` <br>( 1.169 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `610536` <br>( 1.767 ) | `5540` <br>( 1.169 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `611824` <br>( 1.771 ) | `5540` <br>( 1.169 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `611824` <br>( 1.771 ) | `5540` <br>( 1.169 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `611824` <br>( 1.771 ) | `5540` <br>( 1.169 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `611824` <br>( 1.771 ) | `5540` <br>( 1.169 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `610720` <br>( 1.768 ) | `5540` <br>( 1.169 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `610536` <br>( 1.767 ) | `5540` <br>( 1.169 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `611824` <br>( 1.771 ) | `5540` <br>( 1.169 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `611824` <br>( 1.771 ) | `5540` <br>( 1.169 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `611824` <br>( 1.771 ) | `5540` <br>( 1.169 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `611824` <br>( 1.771 ) | `5540` <br>( 1.169 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1720025.0` <br>( **Base** ) | `345476` <br>( **Base** ) | `4740` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `1720026.0` <br>( 1.0x ) | `345480` <br>( 1.0 ) | `4740` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `346244` <br>( 1.002 ) | `4740` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `346260` <br>( 1.002 ) | `4740` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `346260` <br>( 1.002 ) | `4740` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `346256` <br>( 1.002 ) | `4740` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `346256` <br>( 1.002 ) | `4740` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `346264` <br>( 1.002 ) | `4740` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `622983.0` <br>( 2.8x ) | `347344` <br>( 1.005 ) | `4740` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `506305.0` <br>( 3.4x ) | `347348` <br>( 1.005 ) | `4740` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `447966.0` <br>( 3.8x ) | `347348` <br>( 1.005 ) | `4740` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `419117.0` <br>( 4.1x ) | `347344` <br>( 1.005 ) | `4740` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `415491.0` <br>( 4.1x ) | `347352` <br>( 1.005 ) | `4740` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `413633.0` <br>( 4.2x ) | `347348` <br>( 1.005 ) | `4740` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `346244` <br>( 1.002 ) | `4740` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `346264` <br>( 1.002 ) | `4740` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `346260` <br>( 1.002 ) | `4740` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `346248` <br>( 1.002 ) | `4740` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `346264` <br>( 1.002 ) | `4740` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `346252` <br>( 1.002 ) | `4740` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-llvm-os-spike_rv32_min-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `84534158.0` <br>( 0.5x ) | `596564` <br>( 1.655 ) | `181000` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `72619933.0` <br>( 0.6x ) | `564992` <br>( 1.568 ) | `181000` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `-` <br>( ?x ) | `577636` <br>( 1.603 ) | `181000` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `576700` <br>( 1.6 ) | `181000` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `576500` <br>( 1.6 ) | `181000` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `575320` <br>( 1.596 ) | `181000` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `575660` <br>( 1.597 ) | `181000` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `577888` <br>( 1.603 ) | `181000` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `565732` <br>( 1.57 ) | `181000` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `565500` <br>( 1.569 ) | `181000` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `24029580.0` <br>( 1.9x ) | `566076` <br>( 1.571 ) | `181000` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `23497727.0` <br>( 1.9x ) | `580008` <br>( 1.609 ) | `181000` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `23506160.0` <br>( 1.9x ) | `600884` <br>( 1.667 ) | `181000` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `23545443.0` <br>( 1.9x ) | `609568` <br>( 1.691 ) | `181000` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `45053097.0` <br>( **Base** ) | `360420` <br>( **Base** ) | `85640` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `44929595.0` <br>( 1.0x ) | `359384` <br>( 0.997 ) | `85640` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `363328` <br>( 1.008 ) | `85856` <br>( 1.003 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `363572` <br>( 1.009 ) | `85640` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `363572` <br>( 1.009 ) | `85640` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `363572` <br>( 1.009 ) | `85640` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `363572` <br>( 1.009 ) | `85640` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `363572` <br>( 1.009 ) | `85640` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `362008` <br>( 1.004 ) | `85640` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `362180` <br>( 1.005 ) | `85640` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `362180` <br>( 1.005 ) | `85640` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `362184` <br>( 1.005 ) | `85640` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `362184` <br>( 1.005 ) | `85640` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `362184` <br>( 1.005 ) | `85640` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `362120` <br>( 1.005 ) | `85856` <br>( 1.003 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `362224` <br>( 1.005 ) | `85640` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `362228` <br>( 1.005 ) | `85640` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `362228` <br>( 1.005 ) | `85640` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `362224` <br>( 1.005 ) | `85640` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `362228` <br>( 1.005 ) | `85640` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-26-TVM-LLVM-Os-spike_rv32_min.csv) to download the raw files for this benchmark.