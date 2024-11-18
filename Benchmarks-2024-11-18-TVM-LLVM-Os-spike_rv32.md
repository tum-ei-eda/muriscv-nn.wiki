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



<a name="20241118-tvm-tvmaot-llvm-os-spike_rv32-aww"></a>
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



<a name="20241118-tvm-tvmaot-llvm-os-spike_rv32-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `124501442` <br>( 0.5x ) | `218448` <br>( 1.589 ) | `108356` <br>( 1.952 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `101621833` <br>( 0.6x ) | `208898` <br>( 1.52 ) | `108356` <br>( 1.952 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `25170472` <br>( 2.2x ) | `214578` <br>( 1.561 ) | `108356` <br>( 1.952 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25170472` <br>( 2.2x ) | `214578` <br>( 1.561 ) | `108356` <br>( 1.952 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25170474` <br>( 2.2x ) | `214586` <br>( 1.561 ) | `108356` <br>( 1.952 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25170472` <br>( 2.2x ) | `214578` <br>( 1.561 ) | `108356` <br>( 1.952 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25170474` <br>( 2.2x ) | `214586` <br>( 1.561 ) | `108356` <br>( 1.952 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25170475` <br>( 2.2x ) | `214588` <br>( 1.561 ) | `108356` <br>( 1.952 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `37227344` <br>( 1.5x ) | `209670` <br>( 1.526 ) | `108356` <br>( 1.952 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `28176206` <br>( 2.0x ) | `209662` <br>( 1.526 ) | `108356` <br>( 1.952 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25911632` <br>( 2.2x ) | `209670` <br>( 1.526 ) | `108356` <br>( 1.952 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25467470` <br>( 2.2x ) | `209662` <br>( 1.526 ) | `108356` <br>( 1.952 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25467470` <br>( 2.2x ) | `209662` <br>( 1.526 ) | `108356` <br>( 1.952 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25467470` <br>( 2.2x ) | `209662` <br>( 1.526 ) | `108356` <br>( 1.952 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `56364139` <br>( **Base** ) | `137434` <br>( **Base** ) | `55516` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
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



<a name="20241118-tvm-tvmaot-llvm-os-spike_rv32-toycar"></a>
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
| `1719019` <br>( **Base** ) | `314942` <br>( **Base** ) | `4748` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `623320` <br>( 2.8x ) | `315554` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `509399` <br>( 3.4x ) | `315552` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `452439` <br>( 3.8x ) | `315552` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `423960` <br>( 4.1x ) | `315554` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `409720` <br>( 4.2x ) | `315554` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `407936` <br>( 4.2x ) | `315554` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `617815` <br>( 2.8x ) | `316320` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `501135` <br>( 3.4x ) | `316320` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `442795` <br>( 3.9x ) | `316320` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `413949` <br>( 4.2x ) | `316320` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `410318` <br>( 4.2x ) | `316320` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `408460` <br>( 4.2x ) | `316316` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |



<a name="20241118-tvm-tvmaot-llvm-os-spike_rv32-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `84668759` <br>( 0.5x ) | `545120` <br>( 1.689 ) | `180952` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `72594393` <br>( 0.6x ) | `523036` <br>( 1.62 ) | `180952` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `18317732` <br>( 2.5x ) | `534922` <br>( 1.657 ) | `180952` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18317732` <br>( 2.5x ) | `534922` <br>( 1.657 ) | `180952` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18317730` <br>( 2.5x ) | `534918` <br>( 1.657 ) | `180952` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18317730` <br>( 2.5x ) | `534918` <br>( 1.657 ) | `180952` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18317729` <br>( 2.5x ) | `534918` <br>( 1.657 ) | `180952` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18321119` <br>( 2.5x ) | `534918` <br>( 1.657 ) | `180952` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `30926394` <br>( 1.5x ) | `524372` <br>( 1.625 ) | `180952` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `26295069` <br>( 1.7x ) | `524376` <br>( 1.625 ) | `180952` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `24098058` <br>( 1.9x ) | `524374` <br>( 1.625 ) | `180952` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `23175523` <br>( 2.0x ) | `524374` <br>( 1.625 ) | `180952` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `22810305` <br>( 2.0x ) | `524376` <br>( 1.625 ) | `180952` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `22782402` <br>( 2.0x ) | `524374` <br>( 1.625 ) | `180952` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `45297541` <br>( **Base** ) | `322772` <br>( **Base** ) | `85648` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `19673723` <br>( 2.3x ) | `326840` <br>( 1.013 ) | `85864` <br>( 1.003 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16807323` <br>( 2.7x ) | `326840` <br>( 1.013 ) | `85864` <br>( 1.003 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15434140` <br>( 2.9x ) | `326842` <br>( 1.013 ) | `85864` <br>( 1.003 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14929900` <br>( 3.0x ) | `326842` <br>( 1.013 ) | `85864` <br>( 1.003 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14726766` <br>( 3.1x ) | `326832` <br>( 1.013 ) | `85864` <br>( 1.003 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14712721` <br>( 3.1x ) | `326840` <br>( 1.013 ) | `85864` <br>( 1.003 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13475723` <br>( 3.4x ) | `324904` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `10154723` <br>( 4.5x ) | `324904` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8863295` <br>( 5.1x ) | `324904` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8359305` <br>( 5.4x ) | `324904` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8314925` <br>( 5.4x ) | `324902` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8318314` <br>( 5.4x ) | `324904` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |








## Original data

Click [here](Benchmarks-2024-11-18-TVM-LLVM-Os-spike_rv32.csv) to download the raw files for this benchmark.