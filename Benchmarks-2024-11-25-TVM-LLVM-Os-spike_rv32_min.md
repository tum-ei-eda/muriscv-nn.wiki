## Setup

### Simulator


- Spike ([`riscv-isa-sim `](https://github.com/riscv-software-src/riscv-isa-sim)) (ISS, CPI=1)
  - Spike : `eb0a3e2b0a7c57522928be39de95cd9f8c6dc636`
  - Spike PK : `abadfdc507d5a75b6272dc360e70a80a510c758a`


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



<a name="20241125-tvm-tvmaot-llvm-os-spike_rv32_min-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `29341873.0` <br>( 0.5x ) | `148940` <br>( 1.187 ) | `59492` <br>( 3.098 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `24953197.0` <br>( 0.6x ) | `139508` <br>( 1.112 ) | `59492` <br>( 3.098 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `-` <br>( ?x ) | `143968` <br>( 1.147 ) | `59492` <br>( 3.098 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `143968` <br>( 1.147 ) | `59492` <br>( 3.098 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `143968` <br>( 1.147 ) | `59492` <br>( 3.098 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `143968` <br>( 1.147 ) | `59492` <br>( 3.098 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `143968` <br>( 1.147 ) | `59492` <br>( 3.098 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `143968` <br>( 1.147 ) | `59492` <br>( 3.098 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `140820` <br>( 1.122 ) | `59492` <br>( 3.098 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `140820` <br>( 1.122 ) | `59492` <br>( 3.098 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `140820` <br>( 1.122 ) | `59492` <br>( 3.098 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `140820` <br>( 1.122 ) | `59492` <br>( 3.098 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `140820` <br>( 1.122 ) | `59492` <br>( 3.098 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `140820` <br>( 1.122 ) | `59492` <br>( 3.098 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15106764.0` <br>( **Base** ) | `125468` <br>( **Base** ) | `19204` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `14538885.0` <br>( 1.0x ) | `124228` <br>( 0.99 ) | `23668` <br>( 1.232 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `128428` <br>( 1.024 ) | `19204` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `128428` <br>( 1.024 ) | `19204` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `128428` <br>( 1.024 ) | `19204` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `128428` <br>( 1.024 ) | `19204` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `128428` <br>( 1.024 ) | `19204` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `128428` <br>( 1.024 ) | `19204` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `126456` <br>( 1.008 ) | `23668` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `126456` <br>( 1.008 ) | `23668` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `126456` <br>( 1.008 ) | `23668` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `126456` <br>( 1.008 ) | `23668` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `126456` <br>( 1.008 ) | `23668` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `126456` <br>( 1.008 ) | `23668` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `127016` <br>( 1.012 ) | `23668` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `127016` <br>( 1.012 ) | `23668` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `127016` <br>( 1.012 ) | `23668` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `127016` <br>( 1.012 ) | `23668` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `127016` <br>( 1.012 ) | `23668` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `127016` <br>( 1.012 ) | `23668` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-25-TVM-LLVM-Os-spike_rv32_min.csv) to download the raw files for this benchmark.