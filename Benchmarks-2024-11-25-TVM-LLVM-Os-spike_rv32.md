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






## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm, Flags: -Os, Target: spike_rv32 )



<a name="20241125-tvm-tvmaot-llvm-os-spike_rv32-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `29352385.0` <br>( 0.5x ) | `112074` <br>( 1.208 ) | `59444` <br>( 3.094 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `24905657.0` <br>( 0.6x ) | `105418` <br>( 1.136 ) | `59444` <br>( 3.094 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `6062412.0` <br>( 2.5x ) | `108746` <br>( 1.172 ) | `59444` <br>( 3.094 ) | 128 |  NCHW | TVM | Fallback | RV32GCV_ZVL128B | 0 | Loop+SLP |
| `5953622.0` <br>( 2.5x ) | `108430` <br>( 1.168 ) | `59444` <br>( 3.094 ) | 256 |  NCHW | TVM | Fallback | RV32GCV_ZVL256B | 0 | Loop+SLP |
| `5950021.0` <br>( 2.6x ) | `108382` <br>( 1.168 ) | `59444` <br>( 3.094 ) | 512 |  NCHW | TVM | Fallback | RV32GCV_ZVL512B | 0 | Loop+SLP |
| `5998841.0` <br>( 2.5x ) | `108514` <br>( 1.169 ) | `59444` <br>( 3.094 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV_ZVL1024B | 0 | Loop+SLP |
| `5998041.0` <br>( 2.5x ) | `108472` <br>( 1.169 ) | `59444` <br>( 3.094 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV_ZVL2048B | 0 | Loop+SLP |
| `6062500.0` <br>( 2.5x ) | `108806` <br>( 1.172 ) | `59444` <br>( 3.094 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV_ZVL4096B | 0 | Loop+SLP |
| `10045091.0` <br>( 1.5x ) | `105956` <br>( 1.142 ) | `59444` <br>( 3.094 ) | 128 |  NHWC | TVM | Fallback | RV32GCV_ZVL128B | 0 | Loop+SLP |
| `8397190.0` <br>( 1.8x ) | `106016` <br>( 1.142 ) | `59444` <br>( 3.094 ) | 256 |  NHWC | TVM | Fallback | RV32GCV_ZVL256B | 0 | Loop+SLP |
| `7578215.0` <br>( 2.0x ) | `105982` <br>( 1.142 ) | `59444` <br>( 3.094 ) | 512 |  NHWC | TVM | Fallback | RV32GCV_ZVL512B | 0 | Loop+SLP |
| `7608739.0` <br>( 2.0x ) | `114746` <br>( 1.236 ) | `59444` <br>( 3.094 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV_ZVL1024B | 0 | Loop+SLP |
| `7618909.0` <br>( 2.0x ) | `114736` <br>( 1.236 ) | `59444` <br>( 3.094 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV_ZVL2048B | 0 | Loop+SLP |
| `7642767.0` <br>( 2.0x ) | `114770` <br>( 1.237 ) | `59444` <br>( 3.094 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV_ZVL4096B | 0 | Loop+SLP |
| `15175868.0` <br>( **Base** ) | `92800` <br>( **Base** ) | `19212` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `14592937.0` <br>( 1.0x ) | `91906` <br>( 0.99 ) | `23676` <br>( 1.232 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `7274038.0` <br>( 2.1x ) | `95848` <br>( 1.033 ) | `19284` <br>( 1.004 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV_ZVL128B | 0 | Loop+SLP |
| `6431759.0` <br>( 2.4x ) | `95916` <br>( 1.034 ) | `19212` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV_ZVL256B | 0 | Loop+SLP |
| `6010703.0` <br>( 2.5x ) | `95916` <br>( 1.034 ) | `19212` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV_ZVL512B | 0 | Loop+SLP |
| `5800175.0` <br>( 2.6x ) | `95916` <br>( 1.034 ) | `19212` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV_ZVL1024B | 0 | Loop+SLP |
| `5803566.0` <br>( 2.6x ) | `95916` <br>( 1.034 ) | `19212` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV_ZVL2048B | 0 | Loop+SLP |
| `5806957.0` <br>( 2.6x ) | `95916` <br>( 1.034 ) | `19212` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV_ZVL4096B | 0 | Loop+SLP |
| `5126075.0` <br>( 3.0x ) | `93856` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV_ZVL128B | 0 | - |
| `3997232.0` <br>( 3.8x ) | `93830` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV_ZVL256B | 0 | - |
| `3438954.0` <br>( 4.4x ) | `93830` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV_ZVL512B | 0 | - |
| `3397966.0` <br>( 4.5x ) | `93830` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV_ZVL1024B | 0 | - |
| `3401357.0` <br>( 4.5x ) | `93830` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV_ZVL2048B | 0 | - |
| `3404748.0` <br>( 4.5x ) | `93830` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV_ZVL4096B | 0 | - |
| `8112710.0` <br>( 1.9x ) | `94632` <br>( 1.02 ) | `23748` <br>( 1.236 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV_ZVL128B | 0 | Loop+SLP |
| `6968615.0` <br>( 2.2x ) | `94660` <br>( 1.02 ) | `23676` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV_ZVL256B | 0 | Loop+SLP |
| `6547559.0` <br>( 2.3x ) | `94660` <br>( 1.02 ) | `23676` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV_ZVL512B | 0 | Loop+SLP |
| `6337031.0` <br>( 2.4x ) | `94660` <br>( 1.02 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV_ZVL1024B | 0 | Loop+SLP |
| `6340422.0` <br>( 2.4x ) | `94660` <br>( 1.02 ) | `23676` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV_ZVL2048B | 0 | Loop+SLP |
| `6343813.0` <br>( 2.4x ) | `94660` <br>( 1.02 ) | `23676` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV_ZVL4096B | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-25-TVM-LLVM-Os-spike_rv32.csv) to download the raw files for this benchmark.