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






## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm, Flags: -Os, Target: spike_rv32 )



<a name="20241125-tvm-tvmaot-llvm-os-spike_rv32-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `29352385.0` <br>( 0.5x ) | `112074` <br>( 1.208 ) | `59444` <br>( 3.094 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `24905657.0` <br>( 0.6x ) | `105418` <br>( 1.136 ) | `59444` <br>( 3.094 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `6062412.0` <br>( 2.5x ) | `108746` <br>( 1.172 ) | `59444` <br>( 3.094 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6062412.0` <br>( 2.5x ) | `108746` <br>( 1.172 ) | `59444` <br>( 3.094 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6062414.0` <br>( 2.5x ) | `108754` <br>( 1.172 ) | `59444` <br>( 3.094 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6062412.0` <br>( 2.5x ) | `108746` <br>( 1.172 ) | `59444` <br>( 3.094 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6062412.0` <br>( 2.5x ) | `108746` <br>( 1.172 ) | `59444` <br>( 3.094 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6062412.0` <br>( 2.5x ) | `108746` <br>( 1.172 ) | `59444` <br>( 3.094 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `10045091.0` <br>( 1.5x ) | `105956` <br>( 1.142 ) | `59444` <br>( 3.094 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `10045091.0` <br>( 1.5x ) | `105956` <br>( 1.142 ) | `59444` <br>( 3.094 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `10045091.0` <br>( 1.5x ) | `105956` <br>( 1.142 ) | `59444` <br>( 3.094 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `10045091.0` <br>( 1.5x ) | `105956` <br>( 1.142 ) | `59444` <br>( 3.094 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `10045091.0` <br>( 1.5x ) | `105956` <br>( 1.142 ) | `59444` <br>( 3.094 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `10045091.0` <br>( 1.5x ) | `105956` <br>( 1.142 ) | `59444` <br>( 3.094 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `15175868.0` <br>( **Base** ) | `92800` <br>( **Base** ) | `19212` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `14592937.0` <br>( 1.0x ) | `91906` <br>( 0.99 ) | `23676` <br>( 1.232 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `7274038.0` <br>( 2.1x ) | `95848` <br>( 1.033 ) | `19284` <br>( 1.004 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `7274038.0` <br>( 2.1x ) | `95848` <br>( 1.033 ) | `19284` <br>( 1.004 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `7274038.0` <br>( 2.1x ) | `95848` <br>( 1.033 ) | `19284` <br>( 1.004 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `7274038.0` <br>( 2.1x ) | `95848` <br>( 1.033 ) | `19284` <br>( 1.004 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `7274038.0` <br>( 2.1x ) | `95848` <br>( 1.033 ) | `19284` <br>( 1.004 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `7274038.0` <br>( 2.1x ) | `95848` <br>( 1.033 ) | `19284` <br>( 1.004 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5126075.0` <br>( 3.0x ) | `93856` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5126075.0` <br>( 3.0x ) | `93856` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5126075.0` <br>( 3.0x ) | `93856` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5126075.0` <br>( 3.0x ) | `93856` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5126075.0` <br>( 3.0x ) | `93856` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5126075.0` <br>( 3.0x ) | `93856` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8112710.0` <br>( 1.9x ) | `94632` <br>( 1.02 ) | `23748` <br>( 1.236 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `8112710.0` <br>( 1.9x ) | `94632` <br>( 1.02 ) | `23748` <br>( 1.236 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `8112710.0` <br>( 1.9x ) | `94632` <br>( 1.02 ) | `23748` <br>( 1.236 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `8112710.0` <br>( 1.9x ) | `94632` <br>( 1.02 ) | `23748` <br>( 1.236 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `8112710.0` <br>( 1.9x ) | `94632` <br>( 1.02 ) | `23748` <br>( 1.236 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `8112710.0` <br>( 1.9x ) | `94632` <br>( 1.02 ) | `23748` <br>( 1.236 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-25-TVM-LLVM-Os-spike_rv32.csv) to download the raw files for this benchmark.