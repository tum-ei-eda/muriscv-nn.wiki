## Setup

### Simulator


- Spike ([`riscv-isa-sim `](https://github.com/riscv-software-src/riscv-isa-sim)) (ISS, CPI=1)


### Toolchains



- LLVM/Clang:
  - TODO: Version
  - Linker: lld (TODO)
  - RISC-V GCC for Headers, libc,...


### Models


- [MLPerfTiny](https://github.com/mlcommons/tiny) Benchmark

- TODO: others!

### Package Versions

- MLonMCU : default

- TFLM :  default



- Spike : default
- Spike PK : default



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes






## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm, Flags: -Os, Target: spike )



<a name="20241117-tflm-tflmi-llvm-os-spike-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `39294217` <br>( 0.4x ) | `146784` <br>( 0.86 ) | `36060` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | 0 | - |
| `33486320` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `31693648` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30797312` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30349144` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30352533` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30352533` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `15086527` <br>( **Base** ) | `170734` <br>( **Base** ) | `36060` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `6142945` <br>( 2.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5140254` <br>( 2.9x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4639006` <br>( 3.3x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4351675` <br>( 3.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4351675` <br>( 3.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4355064` <br>( 3.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4077937` <br>( 3.7x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2822959` <br>( 5.3x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2145641` <br>( 7.0x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2104653` <br>( 7.2x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2108042` <br>( 7.2x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2111431` <br>( 7.1x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `39294217` <br>( 0.4x ) | `146784` <br>( 0.86 ) | `36060` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | 0 | - |
| `33486320` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `31693648` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30797312` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30349144` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30352533` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30352533` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `15086527` <br>( 1.0x ) | `170734` <br>( 1.0 ) | `36060` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `6142945` <br>( 2.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5140254` <br>( 2.9x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4639006` <br>( 3.3x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4351675` <br>( 3.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4351675` <br>( 3.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4355064` <br>( 3.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4077937` <br>( 3.7x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2822959` <br>( 5.3x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2145641` <br>( 7.0x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2104653` <br>( 7.2x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2108042` <br>( 7.2x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2111431` <br>( 7.1x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `39294217` <br>( 0.4x ) | `146784` <br>( 0.86 ) | `36060` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | 0 | - |
| `33486320` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `31693648` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30797312` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30349144` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30352533` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30352533` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `15086527` <br>( 1.0x ) | `170734` <br>( 1.0 ) | `36060` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `6142945` <br>( 2.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5140254` <br>( 2.9x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4639006` <br>( 3.3x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4351675` <br>( 3.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4351675` <br>( 3.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4355064` <br>( 3.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4077937` <br>( 3.7x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2822959` <br>( 5.3x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2145641` <br>( 7.0x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2104653` <br>( 7.2x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2108042` <br>( 7.2x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2111431` <br>( 7.1x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `39294217` <br>( 0.4x ) | `146784` <br>( 0.86 ) | `36060` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | 0 | - |
| `33486320` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `31693648` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30797312` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30349144` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30352533` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30352533` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `15086527` <br>( 1.0x ) | `170734` <br>( 1.0 ) | `36060` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `6142945` <br>( 2.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5140254` <br>( 2.9x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4639006` <br>( 3.3x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4351675` <br>( 3.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4351675` <br>( 3.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4355064` <br>( 3.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4077937` <br>( 3.7x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2822959` <br>( 5.3x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2145641` <br>( 7.0x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2104653` <br>( 7.2x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2108042` <br>( 7.2x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2111431` <br>( 7.1x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |








## Original data

Click [here](Benchmarks-2024-11-17-TFLM-LLVM-Os-SpikeRV32.csv) to download the raw files for this benchmark.