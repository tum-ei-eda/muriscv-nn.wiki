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


- TVM :  default 


- Spike : default
- Spike PK : default



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes






## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm, Flags: -Os, Target: spike )



<a name="20241117-tvm-tvmaot-llvm-os-spike-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `29352217` <br>( **Base** ) | `109244` <br>( **Base** ) | `59444` <br>( **Base** ) | 128 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `24905501` <br>( 1.2x ) | `102590` <br>( 0.939 ) | `59444` <br>( 1.0 ) | 128 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `10044946` <br>( 2.9x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `8396946` <br>( 3.5x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7572946` <br>( 3.9x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7160946` <br>( 4.1x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7160946` <br>( 4.1x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7160946` <br>( 4.1x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `15180894` <br>( 1.9x ) | `89970` <br>( 0.824 ) | `19212` <br>( 0.323 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `7273918` <br>( 4.0x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6431611` <br>( 4.6x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6010555` <br>( 4.9x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5800027` <br>( 5.1x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5803416` <br>( 5.1x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5806805` <br>( 5.1x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5120821` <br>( 5.7x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3986803` <br>( 7.4x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3428525` <br>( 8.6x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3387537` <br>( 8.7x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3390926` <br>( 8.7x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3394315` <br>( 8.6x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `29352217` <br>( 1.0x ) | `109244` <br>( 1.0 ) | `59444` <br>( 1.0 ) | 128 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `24905501` <br>( 1.2x ) | `102590` <br>( 0.939 ) | `59444` <br>( 1.0 ) | 128 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `10044946` <br>( 2.9x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `8396946` <br>( 3.5x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7572946` <br>( 3.9x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7160946` <br>( 4.1x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7160946` <br>( 4.1x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7160946` <br>( 4.1x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `15180894` <br>( 1.9x ) | `89970` <br>( 0.824 ) | `19212` <br>( 0.323 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `7273918` <br>( 4.0x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6431611` <br>( 4.6x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6010555` <br>( 4.9x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5800027` <br>( 5.1x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5803416` <br>( 5.1x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5806805` <br>( 5.1x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5120821` <br>( 5.7x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3986803` <br>( 7.4x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3428525` <br>( 8.6x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3387537` <br>( 8.7x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3390926` <br>( 8.7x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3394315` <br>( 8.6x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `29352217` <br>( 1.0x ) | `109244` <br>( 1.0 ) | `59444` <br>( 1.0 ) | 128 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `24905501` <br>( 1.2x ) | `102590` <br>( 0.939 ) | `59444` <br>( 1.0 ) | 128 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `10044946` <br>( 2.9x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `8396946` <br>( 3.5x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7572946` <br>( 3.9x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7160946` <br>( 4.1x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7160946` <br>( 4.1x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7160946` <br>( 4.1x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `15180894` <br>( 1.9x ) | `89970` <br>( 0.824 ) | `19212` <br>( 0.323 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `7273918` <br>( 4.0x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6431611` <br>( 4.6x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6010555` <br>( 4.9x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5800027` <br>( 5.1x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5803416` <br>( 5.1x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5806805` <br>( 5.1x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5120821` <br>( 5.7x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3986803` <br>( 7.4x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3428525` <br>( 8.6x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3387537` <br>( 8.7x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3390926` <br>( 8.7x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3394315` <br>( 8.6x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `29352217` <br>( 1.0x ) | `109244` <br>( 1.0 ) | `59444` <br>( 1.0 ) | 128 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `24905501` <br>( 1.2x ) | `102590` <br>( 0.939 ) | `59444` <br>( 1.0 ) | 128 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 4.8x ) | `105916` <br>( 0.97 ) | `59444` <br>( 1.0 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `10044946` <br>( 2.9x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `8396946` <br>( 3.5x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7572946` <br>( 3.9x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7160946` <br>( 4.1x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7160946` <br>( 4.1x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7160946` <br>( 4.1x ) | `103126` <br>( 0.944 ) | `59444` <br>( 1.0 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `15180894` <br>( 1.9x ) | `89970` <br>( 0.824 ) | `19212` <br>( 0.323 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `7273918` <br>( 4.0x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6431611` <br>( 4.6x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6010555` <br>( 4.9x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5800027` <br>( 5.1x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5803416` <br>( 5.1x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5806805` <br>( 5.1x ) | `93018` <br>( 0.851 ) | `19284` <br>( 0.324 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5120821` <br>( 5.7x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3986803` <br>( 7.4x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3428525` <br>( 8.6x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3387537` <br>( 8.7x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3390926` <br>( 8.7x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3394315` <br>( 8.6x ) | `91026` <br>( 0.833 ) | `23676` <br>( 0.398 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |








## Original data

Click [here](Benchmarks-2024-11-17-TVM-LLVM-Os-SpikeRV32.csv) to download the raw files for this benchmark.