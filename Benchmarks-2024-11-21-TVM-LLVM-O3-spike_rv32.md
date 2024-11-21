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






## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm, Flags: -O3, Target: spike_rv32 )



<a name="20241121-tvm-tvmaot-llvm-o3-spike_rv32-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `13463137` <br>( 1.1x ) | `128328` <br>( 1.41 ) | `59444` <br>( 3.094 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `20995666` <br>( 0.7x ) | `114936` <br>( 1.263 ) | `59444` <br>( 3.094 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `6381776` <br>( 2.4x ) | `124962` <br>( 1.373 ) | `59444` <br>( 3.094 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6382022` <br>( 2.4x ) | `124962` <br>( 1.373 ) | `59444` <br>( 3.094 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6386314` <br>( 2.4x ) | `124962` <br>( 1.373 ) | `59444` <br>( 3.094 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6386270` <br>( 2.4x ) | `124962` <br>( 1.373 ) | `59444` <br>( 3.094 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6394746` <br>( 2.4x ) | `124962` <br>( 1.373 ) | `59444` <br>( 3.094 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6404913` <br>( 2.4x ) | `124962` <br>( 1.373 ) | `59444` <br>( 3.094 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `3645557` <br>( 4.2x ) | `131336` <br>( 1.443 ) | `59444` <br>( 3.094 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `2203743` <br>( 6.9x ) | `131336` <br>( 1.443 ) | `59444` <br>( 3.094 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1483616` <br>( 10.2x ) | `131336` <br>( 1.443 ) | `59444` <br>( 3.094 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1633682` <br>( 9.3x ) | `131336` <br>( 1.443 ) | `59444` <br>( 3.094 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `21399815` <br>( 0.7x ) | `131336` <br>( 1.443 ) | `59444` <br>( 3.094 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `21403204` <br>( 0.7x ) | `131336` <br>( 1.443 ) | `59444` <br>( 3.094 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `15197286` <br>( **Base** ) | `90988` <br>( **Base** ) | `19212` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `14572009` <br>( 1.0x ) | `90738` <br>( 0.997 ) | `23676` <br>( 1.232 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `5740108` <br>( 2.6x ) | `98530` <br>( 1.083 ) | `19252` <br>( 1.002 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5157367` <br>( 2.9x ) | `98530` <br>( 1.083 ) | `19252` <br>( 1.002 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4865375` <br>( 3.1x ) | `98530` <br>( 1.083 ) | `19252` <br>( 1.002 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4726157` <br>( 3.2x ) | `98530` <br>( 1.083 ) | `19252` <br>( 1.002 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13195473` <br>( 1.2x ) | `98530` <br>( 1.083 ) | `19252` <br>( 1.002 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13188695` <br>( 1.2x ) | `98530` <br>( 1.083 ) | `19252` <br>( 1.002 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5108678` <br>( 3.0x ) | `93352` <br>( 1.026 ) | `23676` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3974676` <br>( 3.8x ) | `93352` <br>( 1.026 ) | `23676` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3416406` <br>( 4.4x ) | `93352` <br>( 1.026 ) | `23676` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3375422` <br>( 4.5x ) | `93352` <br>( 1.026 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3378811` <br>( 4.5x ) | `93352` <br>( 1.026 ) | `23676` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3382200` <br>( 4.5x ) | `93352` <br>( 1.026 ) | `23676` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `6484176` <br>( 2.3x ) | `99054` <br>( 1.089 ) | `23716` <br>( 1.234 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `5901435` <br>( 2.6x ) | `99054` <br>( 1.089 ) | `23716` <br>( 1.234 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `5609443` <br>( 2.7x ) | `99054` <br>( 1.089 ) | `23716` <br>( 1.234 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `5470225` <br>( 2.8x ) | `99054` <br>( 1.089 ) | `23716` <br>( 1.234 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `13939541` <br>( 1.1x ) | `99054` <br>( 1.089 ) | `23716` <br>( 1.234 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `13939541` <br>( 1.1x ) | `99054` <br>( 1.089 ) | `23716` <br>( 1.234 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-llvm-o3-spike_rv32-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `60477978` <br>( 0.9x ) | `233212` <br>( 1.686 ) | `108356` <br>( 1.952 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `66644688` <br>( 0.8x ) | `228230` <br>( 1.65 ) | `108356` <br>( 1.952 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `115999621` <br>( 0.5x ) | `303086` <br>( 2.191 ) | `108356` <br>( 1.952 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `115961248` <br>( 0.5x ) | `303082` <br>( 2.191 ) | `108356` <br>( 1.952 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `116343311` <br>( 0.5x ) | `303086` <br>( 2.191 ) | `108356` <br>( 1.952 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `116353436` <br>( 0.5x ) | `303082` <br>( 2.191 ) | `108356` <br>( 1.952 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `116371580` <br>( 0.5x ) | `303082` <br>( 2.191 ) | `108356` <br>( 1.952 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `116405472` <br>( 0.5x ) | `303086` <br>( 2.191 ) | `108356` <br>( 1.952 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `54751250` <br>( 1.0x ) | `230114` <br>( 1.663 ) | `108356` <br>( 1.952 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `51625344` <br>( 1.1x ) | `230114` <br>( 1.663 ) | `108356` <br>( 1.952 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `50149363` <br>( 1.1x ) | `230116` <br>( 1.663 ) | `108356` <br>( 1.952 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `75115176` <br>( 0.7x ) | `230114` <br>( 1.663 ) | `108356` <br>( 1.952 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `91728033` <br>( 0.6x ) | `230114` <br>( 1.663 ) | `108356` <br>( 1.952 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `91744981` <br>( 0.6x ) | `230124` <br>( 1.664 ) | `108356` <br>( 1.952 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `56214248` <br>( **Base** ) | `138336` <br>( **Base** ) | `55516` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `72237140` <br>( 0.8x ) | `137914` <br>( 0.997 ) | `55516` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `11790683` <br>( 4.8x ) | `147030` <br>( 1.063 ) | `55548` <br>( 1.001 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `11337439` <br>( 5.0x ) | `147030` <br>( 1.063 ) | `55548` <br>( 1.001 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14183639` <br>( 4.0x ) | `147030` <br>( 1.063 ) | `55548` <br>( 1.001 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15672539` <br>( 3.6x ) | `147030` <br>( 1.063 ) | `55548` <br>( 1.001 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16349829` <br>( 3.4x ) | `147030` <br>( 1.063 ) | `55548` <br>( 1.001 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `35542430` <br>( 1.6x ) | `147030` <br>( 1.063 ) | `55548` <br>( 1.001 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15158451` <br>( 3.7x ) | `140960` <br>( 1.019 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9575255` <br>( 5.9x ) | `140960` <br>( 1.019 ) | `55516` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7029417` <br>( 8.0x ) | `140960` <br>( 1.019 ) | `55516` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5787289` <br>( 9.7x ) | `140960` <br>( 1.019 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4862414` <br>( 11.6x ) | `140960` <br>( 1.019 ) | `55516` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4616711` <br>( 12.2x ) | `140960` <br>( 1.019 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `17562990` <br>( 3.2x ) | `146312` <br>( 1.058 ) | `55548` <br>( 1.001 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16530556` <br>( 3.4x ) | `146312` <br>( 1.058 ) | `55548` <br>( 1.001 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17287920` <br>( 3.3x ) | `146312` <br>( 1.058 ) | `55548` <br>( 1.001 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17004708` <br>( 3.3x ) | `146312` <br>( 1.058 ) | `55548` <br>( 1.001 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16537166` <br>( 3.4x ) | `146312` <br>( 1.058 ) | `55548` <br>( 1.001 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `43320167` <br>( 1.3x ) | `146312` <br>( 1.058 ) | `55548` <br>( 1.001 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-llvm-o3-spike_rv32-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `1640614` <br>( 1.0x ) | `589816` <br>( 1.872 ) | `5548` <br>( 1.168 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `1640614` <br>( 1.0x ) | `589816` <br>( 1.872 ) | `5548` <br>( 1.168 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `834169` <br>( 2.1x ) | `590836` <br>( 1.875 ) | `5548` <br>( 1.168 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `775542` <br>( 2.2x ) | `590836` <br>( 1.875 ) | `5548` <br>( 1.168 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `759687` <br>( 2.3x ) | `590836` <br>( 1.875 ) | `5548` <br>( 1.168 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `748650` <br>( 2.3x ) | `590836` <br>( 1.875 ) | `5548` <br>( 1.168 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `748215` <br>( 2.3x ) | `590836` <br>( 1.875 ) | `5548` <br>( 1.168 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1444951` <br>( 1.2x ) | `590836` <br>( 1.875 ) | `5548` <br>( 1.168 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `834169` <br>( 2.1x ) | `590836` <br>( 1.875 ) | `5548` <br>( 1.168 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `775542` <br>( 2.2x ) | `590836` <br>( 1.875 ) | `5548` <br>( 1.168 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `759687` <br>( 2.3x ) | `590836` <br>( 1.875 ) | `5548` <br>( 1.168 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `748650` <br>( 2.3x ) | `590836` <br>( 1.875 ) | `5548` <br>( 1.168 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `748215` <br>( 2.3x ) | `590836` <br>( 1.875 ) | `5548` <br>( 1.168 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1444951` <br>( 1.2x ) | `590836` <br>( 1.875 ) | `5548` <br>( 1.168 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1716826` <br>( **Base** ) | `315108` <br>( **Base** ) | `4748` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `1716826` <br>( 1.0x ) | `315108` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `578890` <br>( 3.0x ) | `316204` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `492725` <br>( 3.5x ) | `316204` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `447509` <br>( 3.8x ) | `316204` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `424901` <br>( 4.0x ) | `316204` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `413597` <br>( 4.2x ) | `316204` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1350538` <br>( 1.3x ) | `316204` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `615647` <br>( 2.8x ) | `316414` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `498967` <br>( 3.4x ) | `316414` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `440627` <br>( 3.9x ) | `316414` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `411781` <br>( 4.2x ) | `316414` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `408150` <br>( 4.2x ) | `316414` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `406294` <br>( 4.2x ) | `316414` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `578890` <br>( 3.0x ) | `316204` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `492725` <br>( 3.5x ) | `316204` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `447509` <br>( 3.8x ) | `316204` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `424901` <br>( 4.0x ) | `316204` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `413597` <br>( 4.2x ) | `316204` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `1350538` <br>( 1.3x ) | `316204` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-llvm-o3-spike_rv32-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `38492509` <br>( 1.2x ) | `599828` <br>( 1.853 ) | `180960` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `55783771` <br>( 0.8x ) | `574392` <br>( 1.774 ) | `180960` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `72451208` <br>( 0.6x ) | `752566` <br>( 2.324 ) | `180960` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `72395265` <br>( 0.6x ) | `752562` <br>( 2.324 ) | `180960` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `72398656` <br>( 0.6x ) | `752564` <br>( 2.324 ) | `180960` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `72408823` <br>( 0.6x ) | `752564` <br>( 2.324 ) | `180960` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `72432546` <br>( 0.6x ) | `752564` <br>( 2.324 ) | `180960` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `72479991` <br>( 0.6x ) | `752562` <br>( 2.324 ) | `180960` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `12075833` <br>( 3.8x ) | `634194` <br>( 1.959 ) | `180960` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `8621760` <br>( 5.3x ) | `634194` <br>( 1.959 ) | `180960` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `10064820` <br>( 4.5x ) | `634190` <br>( 1.959 ) | `180960` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18233473` <br>( 2.5x ) | `634200` <br>( 1.959 ) | `180960` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `27235667` <br>( 1.7x ) | `634204` <br>( 1.959 ) | `180960` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `52130313` <br>( 0.9x ) | `634204` <br>( 1.959 ) | `180960` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `45311162` <br>( **Base** ) | `323774` <br>( **Base** ) | `85648` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `44877717` <br>( 1.0x ) | `323664` <br>( 1.0 ) | `85648` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `17567805` <br>( 2.6x ) | `332412` <br>( 1.027 ) | `85792` <br>( 1.002 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `17119263` <br>( 2.6x ) | `332412` <br>( 1.027 ) | `85792` <br>( 1.002 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `18291998` <br>( 2.5x ) | `332408` <br>( 1.027 ) | `85792` <br>( 1.002 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `21441713` <br>( 2.1x ) | `332410` <br>( 1.027 ) | `85792` <br>( 1.002 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `24968159` <br>( 1.8x ) | `332410` <br>( 1.027 ) | `85792` <br>( 1.002 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `38917135` <br>( 1.2x ) | `332412` <br>( 1.027 ) | `85792` <br>( 1.002 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13357010` <br>( 3.4x ) | `327252` <br>( 1.011 ) | `85648` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `10036034` <br>( 4.5x ) | `327254` <br>( 1.011 ) | `85648` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8744618` <br>( 5.2x ) | `327252` <br>( 1.011 ) | `85648` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8240634` <br>( 5.5x ) | `327254` <br>( 1.011 ) | `85648` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8196257` <br>( 5.5x ) | `327254` <br>( 1.011 ) | `85648` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8199646` <br>( 5.5x ) | `327252` <br>( 1.011 ) | `85648` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `20316581` <br>( 2.2x ) | `333070` <br>( 1.029 ) | `85792` <br>( 1.002 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `20031336` <br>( 2.3x ) | `333068` <br>( 1.029 ) | `85792` <br>( 1.002 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `21542759` <br>( 2.1x ) | `333066` <br>( 1.029 ) | `85792` <br>( 1.002 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `24692474` <br>( 1.8x ) | `333068` <br>( 1.029 ) | `85792` <br>( 1.002 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `28218920` <br>( 1.6x ) | `333070` <br>( 1.029 ) | `85792` <br>( 1.002 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `42174674` <br>( 1.1x ) | `333070` <br>( 1.029 ) | `85792` <br>( 1.002 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TVM-LLVM-O3-spike_rv32.csv) to download the raw files for this benchmark.