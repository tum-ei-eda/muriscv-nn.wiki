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






## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm, Flags: -Os, Target: spike_rv32 )



<a name="20241121-tvm-tvmaot-llvm-os-spike_rv32-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `29352217` <br>( 0.5x ) | `109244` <br>( 1.214 ) | `59444` <br>( 3.094 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `24905501` <br>( 0.6x ) | `102590` <br>( 1.14 ) | `59444` <br>( 3.094 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `6067390` <br>( 2.5x ) | `105916` <br>( 1.177 ) | `59444` <br>( 3.094 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 2.5x ) | `105916` <br>( 1.177 ) | `59444` <br>( 3.094 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 2.5x ) | `105916` <br>( 1.177 ) | `59444` <br>( 3.094 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 2.5x ) | `105916` <br>( 1.177 ) | `59444` <br>( 3.094 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 2.5x ) | `105916` <br>( 1.177 ) | `59444` <br>( 3.094 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6067390` <br>( 2.5x ) | `105916` <br>( 1.177 ) | `59444` <br>( 3.094 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `10044946` <br>( 1.5x ) | `103126` <br>( 1.146 ) | `59444` <br>( 3.094 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `8396946` <br>( 1.8x ) | `103126` <br>( 1.146 ) | `59444` <br>( 3.094 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7572946` <br>( 2.0x ) | `103126` <br>( 1.146 ) | `59444` <br>( 3.094 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7160946` <br>( 2.1x ) | `103126` <br>( 1.146 ) | `59444` <br>( 3.094 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7160946` <br>( 2.1x ) | `103126` <br>( 1.146 ) | `59444` <br>( 3.094 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7160946` <br>( 2.1x ) | `103126` <br>( 1.146 ) | `59444` <br>( 3.094 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `15180894` <br>( **Base** ) | `89970` <br>( **Base** ) | `19212` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `14604217` <br>( 1.0x ) | `89076` <br>( 0.99 ) | `23676` <br>( 1.232 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `7273918` <br>( 2.1x ) | `93018` <br>( 1.034 ) | `19284` <br>( 1.004 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6431611` <br>( 2.4x ) | `93018` <br>( 1.034 ) | `19284` <br>( 1.004 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6010555` <br>( 2.5x ) | `93018` <br>( 1.034 ) | `19284` <br>( 1.004 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5800027` <br>( 2.6x ) | `93018` <br>( 1.034 ) | `19284` <br>( 1.004 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5803416` <br>( 2.6x ) | `93018` <br>( 1.034 ) | `19284` <br>( 1.004 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5806805` <br>( 2.6x ) | `93018` <br>( 1.034 ) | `19284` <br>( 1.004 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5120821` <br>( 3.0x ) | `91026` <br>( 1.012 ) | `23676` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3986803` <br>( 3.8x ) | `91026` <br>( 1.012 ) | `23676` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3428525` <br>( 4.4x ) | `91026` <br>( 1.012 ) | `23676` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3387537` <br>( 4.5x ) | `91026` <br>( 1.012 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3390926` <br>( 4.5x ) | `91026` <br>( 1.012 ) | `23676` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3394315` <br>( 4.5x ) | `91026` <br>( 1.012 ) | `23676` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8118832` <br>( 1.9x ) | `91804` <br>( 1.02 ) | `23748` <br>( 1.236 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `7276525` <br>( 2.1x ) | `91804` <br>( 1.02 ) | `23748` <br>( 1.236 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `6855469` <br>( 2.2x ) | `91804` <br>( 1.02 ) | `23748` <br>( 1.236 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `6644941` <br>( 2.3x ) | `91804` <br>( 1.02 ) | `23748` <br>( 1.236 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `6648330` <br>( 2.3x ) | `91804` <br>( 1.02 ) | `23748` <br>( 1.236 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `6651719` <br>( 2.3x ) | `91804` <br>( 1.02 ) | `23748` <br>( 1.236 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-llvm-os-spike_rv32-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `124501442` <br>( 0.5x ) | `218448` <br>( 1.589 ) | `108356` <br>( 1.952 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `101626965` <br>( 0.6x ) | `208890` <br>( 1.52 ) | `108356` <br>( 1.952 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `25170472` <br>( 2.2x ) | `214578` <br>( 1.561 ) | `108356` <br>( 1.952 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25170472` <br>( 2.2x ) | `214578` <br>( 1.561 ) | `108356` <br>( 1.952 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25170474` <br>( 2.2x ) | `214586` <br>( 1.561 ) | `108356` <br>( 1.952 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25170474` <br>( 2.2x ) | `214586` <br>( 1.561 ) | `108356` <br>( 1.952 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25170473` <br>( 2.2x ) | `214580` <br>( 1.561 ) | `108356` <br>( 1.952 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25170472` <br>( 2.2x ) | `214578` <br>( 1.561 ) | `108356` <br>( 1.952 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `37227344` <br>( 1.5x ) | `209670` <br>( 1.526 ) | `108356` <br>( 1.952 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `28176208` <br>( 2.0x ) | `209670` <br>( 1.526 ) | `108356` <br>( 1.952 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25911632` <br>( 2.2x ) | `209670` <br>( 1.526 ) | `108356` <br>( 1.952 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25467470` <br>( 2.2x ) | `209662` <br>( 1.526 ) | `108356` <br>( 1.952 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25467470` <br>( 2.2x ) | `209662` <br>( 1.526 ) | `108356` <br>( 1.952 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25467470` <br>( 2.2x ) | `209662` <br>( 1.526 ) | `108356` <br>( 1.952 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `56364139` <br>( **Base** ) | `137434` <br>( **Base** ) | `55516` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `72376786` <br>( 0.8x ) | `136732` <br>( 0.995 ) | `55516` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `26154130` <br>( 2.2x ) | `140960` <br>( 1.026 ) | `55588` <br>( 1.001 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `18289343` <br>( 3.1x ) | `140960` <br>( 1.026 ) | `55588` <br>( 1.001 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14602807` <br>( 3.9x ) | `140960` <br>( 1.026 ) | `55588` <br>( 1.001 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `12923379` <br>( 4.4x ) | `140960` <br>( 1.026 ) | `55588` <br>( 1.001 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `12107568` <br>( 4.7x ) | `140960` <br>( 1.026 ) | `55588` <br>( 1.001 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `11496557` <br>( 4.9x ) | `140960` <br>( 1.026 ) | `55588` <br>( 1.001 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15262911` <br>( 3.7x ) | `139180` <br>( 1.013 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9679715` <br>( 5.8x ) | `139180` <br>( 1.013 ) | `55516` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7133877` <br>( 7.9x ) | `139180` <br>( 1.013 ) | `55516` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5891749` <br>( 9.6x ) | `139180` <br>( 1.013 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4966874` <br>( 11.3x ) | `139180` <br>( 1.013 ) | `55516` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4721171` <br>( 11.9x ) | `139180` <br>( 1.013 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `20419156` <br>( 2.8x ) | `139628` <br>( 1.016 ) | `55588` <br>( 1.001 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `14323841` <br>( 3.9x ) | `139628` <br>( 1.016 ) | `55588` <br>( 1.001 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `11466745` <br>( 4.9x ) | `139628` <br>( 1.016 ) | `55588` <br>( 1.001 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `10165173` <br>( 5.5x ) | `139628` <br>( 1.016 ) | `55588` <br>( 1.001 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `9533682` <br>( 5.9x ) | `139628` <br>( 1.016 ) | `55588` <br>( 1.001 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `9060911` <br>( 6.2x ) | `139628` <br>( 1.016 ) | `55588` <br>( 1.001 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-llvm-os-spike_rv32-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `3203505` <br>( 0.5x ) | `580884` <br>( 1.844 ) | `5548` <br>( 1.168 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `3203505` <br>( 0.5x ) | `580884` <br>( 1.844 ) | `5548` <br>( 1.168 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `1037055` <br>( 1.7x ) | `580062` <br>( 1.842 ) | `5548` <br>( 1.168 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1037055` <br>( 1.7x ) | `580062` <br>( 1.842 ) | `5548` <br>( 1.168 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1037055` <br>( 1.7x ) | `580062` <br>( 1.842 ) | `5548` <br>( 1.168 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1037055` <br>( 1.7x ) | `580062` <br>( 1.842 ) | `5548` <br>( 1.168 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1037055` <br>( 1.7x ) | `580062` <br>( 1.842 ) | `5548` <br>( 1.168 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1037055` <br>( 1.7x ) | `580062` <br>( 1.842 ) | `5548` <br>( 1.168 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1037055` <br>( 1.7x ) | `580062` <br>( 1.842 ) | `5548` <br>( 1.168 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1037055` <br>( 1.7x ) | `580062` <br>( 1.842 ) | `5548` <br>( 1.168 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1037055` <br>( 1.7x ) | `580062` <br>( 1.842 ) | `5548` <br>( 1.168 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1037055` <br>( 1.7x ) | `580062` <br>( 1.842 ) | `5548` <br>( 1.168 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1037055` <br>( 1.7x ) | `580062` <br>( 1.842 ) | `5548` <br>( 1.168 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1037055` <br>( 1.7x ) | `580062` <br>( 1.842 ) | `5548` <br>( 1.168 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1719020` <br>( **Base** ) | `314944` <br>( **Base** ) | `4748` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `1719018` <br>( 1.0x ) | `314940` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `623320` <br>( 2.8x ) | `315554` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `509400` <br>( 3.4x ) | `315556` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `452437` <br>( 3.8x ) | `315546` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `423960` <br>( 4.1x ) | `315554` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `409718` <br>( 4.2x ) | `315550` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `407935` <br>( 4.2x ) | `315552` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `617815` <br>( 2.8x ) | `316322` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `501134` <br>( 3.4x ) | `316318` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `442794` <br>( 3.9x ) | `316318` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `413949` <br>( 4.2x ) | `316320` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `410318` <br>( 4.2x ) | `316320` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `408460` <br>( 4.2x ) | `316314` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `623321` <br>( 2.8x ) | `315556` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `509399` <br>( 3.4x ) | `315554` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `452440` <br>( 3.8x ) | `315554` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `423960` <br>( 4.1x ) | `315554` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `409720` <br>( 4.2x ) | `315554` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `407936` <br>( 4.2x ) | `315554` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-llvm-os-spike_rv32-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `84668759` <br>( 0.5x ) | `545120` <br>( 1.689 ) | `180952` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `72594391` <br>( 0.6x ) | `523034` <br>( 1.62 ) | `180952` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `18317731` <br>( 2.5x ) | `534920` <br>( 1.657 ) | `180952` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18317731` <br>( 2.5x ) | `534920` <br>( 1.657 ) | `180952` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18317730` <br>( 2.5x ) | `534918` <br>( 1.657 ) | `180952` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18317732` <br>( 2.5x ) | `534922` <br>( 1.657 ) | `180952` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18317732` <br>( 2.5x ) | `534922` <br>( 1.657 ) | `180952` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18321118` <br>( 2.5x ) | `534916` <br>( 1.657 ) | `180952` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `30926394` <br>( 1.5x ) | `524372` <br>( 1.625 ) | `180952` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `26295067` <br>( 1.7x ) | `524374` <br>( 1.625 ) | `180952` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `24098058` <br>( 1.9x ) | `524372` <br>( 1.625 ) | `180952` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `23175523` <br>( 2.0x ) | `524374` <br>( 1.625 ) | `180952` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `22810302` <br>( 2.0x ) | `524372` <br>( 1.625 ) | `180952` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `22782402` <br>( 2.0x ) | `524372` <br>( 1.625 ) | `180952` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `45297540` <br>( **Base** ) | `322770` <br>( **Base** ) | `85648` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `45040272` <br>( 1.0x ) | `322000` <br>( 0.998 ) | `85648` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `19673722` <br>( 2.3x ) | `326836` <br>( 1.013 ) | `85864` <br>( 1.003 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16807323` <br>( 2.7x ) | `326838` <br>( 1.013 ) | `85864` <br>( 1.003 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15434139` <br>( 2.9x ) | `326840` <br>( 1.013 ) | `85864` <br>( 1.003 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14929898` <br>( 3.0x ) | `326836` <br>( 1.013 ) | `85864` <br>( 1.003 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14726768` <br>( 3.1x ) | `326838` <br>( 1.013 ) | `85864` <br>( 1.003 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14712721` <br>( 3.1x ) | `326838` <br>( 1.013 ) | `85864` <br>( 1.003 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13475723` <br>( 3.4x ) | `324902` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `10154723` <br>( 4.5x ) | `324902` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8863295` <br>( 5.1x ) | `324904` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8359305` <br>( 5.4x ) | `324902` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8314924` <br>( 5.4x ) | `324900` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8318313` <br>( 5.4x ) | `324900` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `22512782` <br>( 2.0x ) | `325728` <br>( 1.009 ) | `85864` <br>( 1.003 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `19729326` <br>( 2.3x ) | `325728` <br>( 1.009 ) | `85864` <br>( 1.003 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `18397614` <br>( 2.5x ) | `325728` <br>( 1.009 ) | `85864` <br>( 1.003 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17893374` <br>( 2.5x ) | `325728` <br>( 1.009 ) | `85864` <br>( 1.003 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17690243` <br>( 2.6x ) | `325728` <br>( 1.009 ) | `85864` <br>( 1.003 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17676195` <br>( 2.6x ) | `325724` <br>( 1.009 ) | `85864` <br>( 1.003 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TVM-LLVM-Os-spike_rv32.csv) to download the raw files for this benchmark.