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






## Results (Framework: tvm, Backend: tvmaot, Toolchain: gcc, Flags: -Os, Target: spike_rv32_min )



<a name="20241125-tvm-tvmaot-gcc-os-spike_rv32_min-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `31342199.0` <br>( 0.6x ) | `144984` <br>( 1.223 ) | `59524` <br>( 3.098 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `29616448.0` <br>( 0.6x ) | `137544` <br>( 1.16 ) | `59524` <br>( 3.098 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `32045897.0` <br>( 0.5x ) | `144948` <br>( 1.222 ) | `59524` <br>( 3.098 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVL128B_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `144804` <br>( 1.221 ) | `59524` <br>( 3.098 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X_ZVL256B | 0 | Loop+SLP |
| `-` <br>( ?x ) | `144728` <br>( 1.22 ) | `59524` <br>( 3.098 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X_ZVL512B | 0 | Loop+SLP |
| `-` <br>( ?x ) | `144368` <br>( 1.217 ) | `59524` <br>( 3.098 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVL1024B_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `144536` <br>( 1.219 ) | `59524` <br>( 3.098 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X_ZVL2048B | 0 | Loop+SLP |
| `-` <br>( ?x ) | `144536` <br>( 1.219 ) | `59524` <br>( 3.098 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X_ZVL4096B | 0 | Loop+SLP |
| `29615599.0` <br>( 0.6x ) | `138024` <br>( 1.164 ) | `59524` <br>( 3.098 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVL128B_ZVE64X | 0 | Loop+SLP |
| `29615599.0` <br>( 0.6x ) | `138024` <br>( 1.164 ) | `59524` <br>( 3.098 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X_ZVL256B | 0 | Loop+SLP |
| `29615599.0` <br>( 0.6x ) | `138024` <br>( 1.164 ) | `59524` <br>( 3.098 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X_ZVL512B | 0 | Loop+SLP |
| `29615599.0` <br>( 0.6x ) | `138024` <br>( 1.164 ) | `59524` <br>( 3.098 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVL1024B_ZVE64X | 0 | Loop+SLP |
| `29615599.0` <br>( 0.6x ) | `138024` <br>( 1.164 ) | `59524` <br>( 3.098 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X_ZVL2048B | 0 | Loop+SLP |
| `29615599.0` <br>( 0.6x ) | `138024` <br>( 1.164 ) | `59524` <br>( 3.098 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X_ZVL4096B | 0 | Loop+SLP |
| `17268071.0` <br>( **Base** ) | `118596` <br>( **Base** ) | `19212` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `17213817.0` <br>( 1.0x ) | `118276` <br>( 0.997 ) | `23676` <br>( 1.232 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `17265521.0` <br>( 1.0x ) | `119008` <br>( 1.003 ) | `19212` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVL128B_ZVE64X | 0 | Loop+SLP |
| `17265475.0` <br>( 1.0x ) | `118976` <br>( 1.003 ) | `19212` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X_ZVL256B | 0 | Loop+SLP |
| `-` <br>( ?x ) | `118976` <br>( 1.003 ) | `19212` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X_ZVL512B | 0 | Loop+SLP |
| `-` <br>( ?x ) | `118976` <br>( 1.003 ) | `19212` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVL1024B_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `118976` <br>( 1.003 ) | `19212` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X_ZVL2048B | 0 | Loop+SLP |
| `-` <br>( ?x ) | `118976` <br>( 1.003 ) | `19212` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X_ZVL4096B | 0 | Loop+SLP |
| `-` <br>( ?x ) | `122516` <br>( 1.033 ) | `23676` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVL128B_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `122516` <br>( 1.033 ) | `23676` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X_ZVL256B | 0 | - |
| `-` <br>( ?x ) | `122516` <br>( 1.033 ) | `23676` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X_ZVL512B | 0 | - |
| `-` <br>( ?x ) | `122516` <br>( 1.033 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVL1024B_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `122516` <br>( 1.033 ) | `23676` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X_ZVL2048B | 0 | - |
| `-` <br>( ?x ) | `122516` <br>( 1.033 ) | `23676` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X_ZVL4096B | 0 | - |
| `17211767.0` <br>( 1.0x ) | `118692` <br>( 1.001 ) | `23676` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVL128B_ZVE64X | 0 | Loop+SLP |
| `17211721.0` <br>( 1.0x ) | `118660` <br>( 1.001 ) | `23676` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X_ZVL256B | 0 | Loop+SLP |
| `-` <br>( ?x ) | `118660` <br>( 1.001 ) | `23676` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X_ZVL512B | 0 | Loop+SLP |
| `-` <br>( ?x ) | `118660` <br>( 1.001 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVL1024B_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `118660` <br>( 1.001 ) | `23676` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X_ZVL2048B | 0 | Loop+SLP |
| `-` <br>( ?x ) | `118660` <br>( 1.001 ) | `23676` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X_ZVL4096B | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-25-TVM-GCC-Os-spike_rv32_min.csv) to download the raw files for this benchmark.