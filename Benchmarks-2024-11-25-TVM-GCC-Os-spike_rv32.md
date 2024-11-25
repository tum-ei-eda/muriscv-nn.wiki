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






## Results (Framework: tvm, Backend: tvmaot, Toolchain: gcc, Flags: -Os, Target: spike_rv32 )



<a name="20241125-tvm-tvmaot-gcc-os-spike_rv32-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `31300017.0` <br>( 0.6x ) | `109508` <br>( 1.259 ) | `59468` <br>( 3.094 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `29574264.0` <br>( 0.6x ) | `103716` <br>( 1.193 ) | `59468` <br>( 3.094 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `32008844.0` <br>( 0.5x ) | `108560` <br>( 1.248 ) | `59468` <br>( 3.094 ) | 128 |  NCHW | TVM | Fallback | RV32GCV_ZVL128B | 0 | Loop+SLP |
| `32431351.0` <br>( 0.5x ) | `108616` <br>( 1.249 ) | `59468` <br>( 3.094 ) | 256 |  NCHW | TVM | Fallback | RV32GCV_ZVL256B | 0 | Loop+SLP |
| `32817500.0` <br>( 0.5x ) | `108598` <br>( 1.249 ) | `59468` <br>( 3.094 ) | 512 |  NCHW | TVM | Fallback | RV32GCV_ZVL512B | 0 | Loop+SLP |
| `32034681.0` <br>( 0.5x ) | `108472` <br>( 1.247 ) | `59468` <br>( 3.094 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV_ZVL1024B | 0 | Loop+SLP |
| `32248424.0` <br>( 0.5x ) | `108792` <br>( 1.251 ) | `59468` <br>( 3.094 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV_ZVL2048B | 0 | Loop+SLP |
| `32248424.0` <br>( 0.5x ) | `108792` <br>( 1.251 ) | `59468` <br>( 3.094 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV_ZVL4096B | 0 | Loop+SLP |
| `29573400.0` <br>( 0.6x ) | `103700` <br>( 1.192 ) | `59468` <br>( 3.094 ) | 128 |  NHWC | TVM | Fallback | RV32GCV_ZVL128B | 0 | Loop+SLP |
| `29573400.0` <br>( 0.6x ) | `103700` <br>( 1.192 ) | `59468` <br>( 3.094 ) | 256 |  NHWC | TVM | Fallback | RV32GCV_ZVL256B | 0 | Loop+SLP |
| `29573400.0` <br>( 0.6x ) | `103700` <br>( 1.192 ) | `59468` <br>( 3.094 ) | 512 |  NHWC | TVM | Fallback | RV32GCV_ZVL512B | 0 | Loop+SLP |
| `29573400.0` <br>( 0.6x ) | `103700` <br>( 1.192 ) | `59468` <br>( 3.094 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV_ZVL1024B | 0 | Loop+SLP |
| `29573400.0` <br>( 0.6x ) | `103700` <br>( 1.192 ) | `59468` <br>( 3.094 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV_ZVL2048B | 0 | Loop+SLP |
| `29573400.0` <br>( 0.6x ) | `103700` <br>( 1.192 ) | `59468` <br>( 3.094 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV_ZVL4096B | 0 | Loop+SLP |
| `17257790.0` <br>( **Base** ) | `86968` <br>( **Base** ) | `19220` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `17203536.0` <br>( 1.0x ) | `86800` <br>( 0.998 ) | `23684` <br>( 1.232 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `17255229.0` <br>( 1.0x ) | `87116` <br>( 1.002 ) | `19220` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV_ZVL128B | 0 | Loop+SLP |
| `17255183.0` <br>( 1.0x ) | `87088` <br>( 1.001 ) | `19220` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV_ZVL256B | 0 | Loop+SLP |
| `17255183.0` <br>( 1.0x ) | `87088` <br>( 1.001 ) | `19220` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV_ZVL512B | 0 | Loop+SLP |
| `17255183.0` <br>( 1.0x ) | `87088` <br>( 1.001 ) | `19220` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV_ZVL1024B | 0 | Loop+SLP |
| `17255183.0` <br>( 1.0x ) | `87088` <br>( 1.001 ) | `19220` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV_ZVL2048B | 0 | Loop+SLP |
| `17255183.0` <br>( 1.0x ) | `87088` <br>( 1.001 ) | `19220` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV_ZVL4096B | 0 | Loop+SLP |
| `6132843.0` <br>( 2.8x ) | `89418` <br>( 1.028 ) | `23684` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV_ZVL128B | 0 | - |
| `4923797.0` <br>( 3.5x ) | `89418` <br>( 1.028 ) | `23684` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV_ZVL256B | 0 | - |
| `4324043.0` <br>( 4.0x ) | `89418` <br>( 1.028 ) | `23684` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV_ZVL512B | 0 | - |
| `4282163.0` <br>( 4.0x ) | `89418` <br>( 1.028 ) | `23684` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV_ZVL1024B | 0 | - |
| `4285554.0` <br>( 4.0x ) | `89418` <br>( 1.028 ) | `23684` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV_ZVL2048B | 0 | - |
| `4288944.0` <br>( 4.0x ) | `89418` <br>( 1.028 ) | `23684` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV_ZVL4096B | 0 | - |
| `17201475.0` <br>( 1.0x ) | `86948` <br>( 1.0 ) | `23684` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV_ZVL128B | 0 | Loop+SLP |
| `17201429.0` <br>( 1.0x ) | `86920` <br>( 0.999 ) | `23684` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV_ZVL256B | 0 | Loop+SLP |
| `17201429.0` <br>( 1.0x ) | `86920` <br>( 0.999 ) | `23684` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV_ZVL512B | 0 | Loop+SLP |
| `17201429.0` <br>( 1.0x ) | `86920` <br>( 0.999 ) | `23684` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV_ZVL1024B | 0 | Loop+SLP |
| `17201429.0` <br>( 1.0x ) | `86920` <br>( 0.999 ) | `23684` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV_ZVL2048B | 0 | Loop+SLP |
| `17201429.0` <br>( 1.0x ) | `86920` <br>( 0.999 ) | `23684` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV_ZVL4096B | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-25-TVM-GCC-Os-spike_rv32.csv) to download the raw files for this benchmark.