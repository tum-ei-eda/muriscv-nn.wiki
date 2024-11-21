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






## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm, Flags: -O3, Target: spike_rv32_min )



<a name="20241121-tvm-tvmaot-llvm-o3-spike_rv32_min-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `13500949` <br>( 1.1x ) | `167952` <br>( 1.366 ) | `59492` <br>( 3.098 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `21040776` <br>( 0.7x ) | `151204` <br>( 1.23 ) | `59492` <br>( 3.098 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `15427671` <br>( 1.0x ) | `173172` <br>( 1.408 ) | `59492` <br>( 3.098 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15427917` <br>( 1.0x ) | `173172` <br>( 1.408 ) | `59492` <br>( 3.098 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15432209` <br>( 1.0x ) | `173172` <br>( 1.408 ) | `59492` <br>( 3.098 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15432165` <br>( 1.0x ) | `173172` <br>( 1.408 ) | `59492` <br>( 3.098 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15440508` <br>( 1.0x ) | `173172` <br>( 1.408 ) | `59492` <br>( 3.098 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15450675` <br>( 1.0x ) | `173172` <br>( 1.408 ) | `59492` <br>( 3.098 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3731182` <br>( 4.1x ) | `173564` <br>( 1.412 ) | `59492` <br>( 3.098 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `2281368` <br>( 6.7x ) | `173564` <br>( 1.412 ) | `59492` <br>( 3.098 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1557241` <br>( 9.7x ) | `173564` <br>( 1.412 ) | `59492` <br>( 3.098 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1704382` <br>( 8.9x ) | `173564` <br>( 1.412 ) | `59492` <br>( 3.098 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `21473032` <br>( 0.7x ) | `173564` <br>( 1.412 ) | `59492` <br>( 3.098 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `21476421` <br>( 0.7x ) | `173564` <br>( 1.412 ) | `59492` <br>( 3.098 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15180276` <br>( **Base** ) | `122964` <br>( **Base** ) | `19204` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `14533689` <br>( 1.0x ) | `122600` <br>( 0.997 ) | `23668` <br>( 1.232 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `5721725` <br>( 2.7x ) | `130420` <br>( 1.061 ) | `19204` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5140982` <br>( 3.0x ) | `130420` <br>( 1.061 ) | `19204` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4848990` <br>( 3.1x ) | `130420` <br>( 1.061 ) | `19204` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4709772` <br>( 3.2x ) | `130420` <br>( 1.061 ) | `19204` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `13179086` <br>( 1.2x ) | `130420` <br>( 1.061 ) | `19204` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `13172308` <br>( 1.2x ) | `130420` <br>( 1.061 ) | `19204` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5104594` <br>( 3.0x ) | `125064` <br>( 1.017 ) | `23668` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3970592` <br>( 3.8x ) | `125064` <br>( 1.017 ) | `23668` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3412322` <br>( 4.4x ) | `125064` <br>( 1.017 ) | `23668` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3371338` <br>( 4.5x ) | `125064` <br>( 1.017 ) | `23668` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3374727` <br>( 4.5x ) | `125064` <br>( 1.017 ) | `23668` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3378116` <br>( 4.5x ) | `125064` <br>( 1.017 ) | `23668` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `6496503` <br>( 2.3x ) | `131076` <br>( 1.066 ) | `23668` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5915760` <br>( 2.6x ) | `131076` <br>( 1.066 ) | `23668` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5623768` <br>( 2.7x ) | `131076` <br>( 1.066 ) | `23668` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5484550` <br>( 2.8x ) | `131076` <br>( 1.066 ) | `23668` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `13953864` <br>( 1.1x ) | `131076` <br>( 1.066 ) | `23668` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `13953864` <br>( 1.1x ) | `131076` <br>( 1.066 ) | `23668` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-llvm-o3-spike_rv32_min-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `61064862` <br>( 0.9x ) | `273812` <br>( 1.622 ) | `108404` <br>( 1.953 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `66654292` <br>( 0.8x ) | `263760` <br>( 1.563 ) | `108404` <br>( 1.953 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `113933313` <br>( 0.5x ) | `347592` <br>( 2.059 ) | `108404` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `113940764` <br>( 0.5x ) | `347584` <br>( 2.059 ) | `108404` <br>( 1.953 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `114806667` <br>( 0.5x ) | `347592` <br>( 2.059 ) | `108404` <br>( 1.953 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `114816794` <br>( 0.5x ) | `347592` <br>( 2.059 ) | `108404` <br>( 1.953 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `114834927` <br>( 0.5x ) | `347592` <br>( 2.059 ) | `108404` <br>( 1.953 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `114868817` <br>( 0.5x ) | `347592` <br>( 2.059 ) | `108404` <br>( 1.953 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `54563056` <br>( 1.0x ) | `266432` <br>( 1.578 ) | `108404` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `51452493` <br>( 1.1x ) | `266428` <br>( 1.578 ) | `108404` <br>( 1.953 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `49976255` <br>( 1.1x ) | `266432` <br>( 1.578 ) | `108404` <br>( 1.953 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `74950821` <br>( 0.7x ) | `266428` <br>( 1.578 ) | `108404` <br>( 1.953 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `91571281` <br>( 0.6x ) | `266432` <br>( 1.578 ) | `108404` <br>( 1.953 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `91588224` <br>( 0.6x ) | `266424` <br>( 1.578 ) | `108404` <br>( 1.953 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `56116898` <br>( **Base** ) | `168804` <br>( **Base** ) | `55508` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `72279849` <br>( 0.8x ) | `168220` <br>( 0.997 ) | `55508` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `11795213` <br>( 4.8x ) | `178016` <br>( 1.055 ) | `55508` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `11322287` <br>( 5.0x ) | `178016` <br>( 1.055 ) | `55508` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14178290` <br>( 4.0x ) | `178016` <br>( 1.055 ) | `55508` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15668866` <br>( 3.6x ) | `178016` <br>( 1.055 ) | `55508` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16346210` <br>( 3.4x ) | `178016` <br>( 1.055 ) | `55508` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `35559319` <br>( 1.6x ) | `178016` <br>( 1.055 ) | `55508` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15161657` <br>( 3.7x ) | `171388` <br>( 1.015 ) | `55508` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `9578909` <br>( 5.9x ) | `171388` <br>( 1.015 ) | `55508` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `7033295` <br>( 8.0x ) | `171388` <br>( 1.015 ) | `55508` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5791279` <br>( 9.7x ) | `171388` <br>( 1.015 ) | `55508` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4866460` <br>( 11.5x ) | `171388` <br>( 1.015 ) | `55508` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4620785` <br>( 12.1x ) | `171388` <br>( 1.015 ) | `55508` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `17491228` <br>( 3.2x ) | `176964` <br>( 1.048 ) | `55508` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16459249` <br>( 3.4x ) | `176964` <br>( 1.048 ) | `55508` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `17216837` <br>( 3.3x ) | `176964` <br>( 1.048 ) | `55508` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16933737` <br>( 3.3x ) | `176964` <br>( 1.048 ) | `55508` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16466249` <br>( 3.4x ) | `176964` <br>( 1.048 ) | `55508` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `43249278` <br>( 1.3x ) | `176964` <br>( 1.048 ) | `55508` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-llvm-o3-spike_rv32_min-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `1645154` <br>( 1.0x ) | `617748` <br>( 1.809 ) | `5540` <br>( 1.169 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `1645154` <br>( 1.0x ) | `617748` <br>( 1.809 ) | `5540` <br>( 1.169 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `838334` <br>( 2.0x ) | `618528` <br>( 1.811 ) | `5540` <br>( 1.169 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `779707` <br>( 2.2x ) | `618528` <br>( 1.811 ) | `5540` <br>( 1.169 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `760463` <br>( 2.3x ) | `618528` <br>( 1.811 ) | `5540` <br>( 1.169 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `746037` <br>( 2.3x ) | `618528` <br>( 1.811 ) | `5540` <br>( 1.169 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `738824` <br>( 2.3x ) | `618528` <br>( 1.811 ) | `5540` <br>( 1.169 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1424627` <br>( 1.2x ) | `618528` <br>( 1.811 ) | `5540` <br>( 1.169 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `838334` <br>( 2.0x ) | `618528` <br>( 1.811 ) | `5540` <br>( 1.169 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `779707` <br>( 2.2x ) | `618528` <br>( 1.811 ) | `5540` <br>( 1.169 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `760463` <br>( 2.3x ) | `618528` <br>( 1.811 ) | `5540` <br>( 1.169 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `746037` <br>( 2.3x ) | `618528` <br>( 1.811 ) | `5540` <br>( 1.169 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `738824` <br>( 2.3x ) | `618528` <br>( 1.811 ) | `5540` <br>( 1.169 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1424627` <br>( 1.2x ) | `618528` <br>( 1.811 ) | `5540` <br>( 1.169 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1716804` <br>( **Base** ) | `341560` <br>( **Base** ) | `4740` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `1716804` <br>( 1.0x ) | `341560` <br>( 1.0 ) | `4740` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `579233` <br>( 3.0x ) | `342552` <br>( 1.003 ) | `4740` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `493043` <br>( 3.5x ) | `342552` <br>( 1.003 ) | `4740` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `447827` <br>( 3.8x ) | `342552` <br>( 1.003 ) | `4740` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `425219` <br>( 4.0x ) | `342552` <br>( 1.003 ) | `4740` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `413915` <br>( 4.1x ) | `342552` <br>( 1.003 ) | `4740` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1350577` <br>( 1.3x ) | `342552` <br>( 1.003 ) | `4740` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `614904` <br>( 2.8x ) | `342876` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `498224` <br>( 3.4x ) | `342876` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `439884` <br>( 3.9x ) | `342876` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `411038` <br>( 4.2x ) | `342876` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `407407` <br>( 4.2x ) | `342876` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `405551` <br>( 4.2x ) | `342876` <br>( 1.004 ) | `4740` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `579233` <br>( 3.0x ) | `342552` <br>( 1.003 ) | `4740` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `493043` <br>( 3.5x ) | `342552` <br>( 1.003 ) | `4740` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `447827` <br>( 3.8x ) | `342552` <br>( 1.003 ) | `4740` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `425219` <br>( 4.0x ) | `342552` <br>( 1.003 ) | `4740` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `413915` <br>( 4.1x ) | `342552` <br>( 1.003 ) | `4740` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1350577` <br>( 1.3x ) | `342552` <br>( 1.003 ) | `4740` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-llvm-o3-spike_rv32_min-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `42156440` <br>( 1.1x ) | `661060` <br>( 1.847 ) | `181000` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `55746660` <br>( 0.8x ) | `626504` <br>( 1.75 ) | `181000` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `73545675` <br>( 0.6x ) | `828500` <br>( 2.315 ) | `181000` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `74134043` <br>( 0.6x ) | `828500` <br>( 2.315 ) | `181000` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `75739769` <br>( 0.6x ) | `828504` <br>( 2.315 ) | `181000` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `75753325` <br>( 0.6x ) | `828504` <br>( 2.315 ) | `181000` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `75773658` <br>( 0.6x ) | `828500` <br>( 2.315 ) | `181000` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `75821105` <br>( 0.6x ) | `828504` <br>( 2.315 ) | `181000` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `12171597` <br>( 3.7x ) | `703580` <br>( 1.966 ) | `181000` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `8713151` <br>( 5.2x ) | `703580` <br>( 1.966 ) | `181000` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `10144805` <br>( 4.5x ) | `703560` <br>( 1.966 ) | `181000` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `19304454` <br>( 2.3x ) | `703560` <br>( 1.966 ) | `181000` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `28294481` <br>( 1.6x ) | `703568` <br>( 1.966 ) | `181000` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `53191788` <br>( 0.9x ) | `703580` <br>( 1.966 ) | `181000` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `45236919` <br>( **Base** ) | `357924` <br>( **Base** ) | `85640` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `44747699` <br>( 1.0x ) | `357756` <br>( 1.0 ) | `85640` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `17563361` <br>( 2.6x ) | `365856` <br>( 1.022 ) | `85640` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `17114821` <br>( 2.6x ) | `365856` <br>( 1.022 ) | `85640` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `18296773` <br>( 2.5x ) | `365856` <br>( 1.022 ) | `85640` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `21446487` <br>( 2.1x ) | `365856` <br>( 1.022 ) | `85640` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `24972933` <br>( 1.8x ) | `365856` <br>( 1.022 ) | `85640` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `38921909` <br>( 1.2x ) | `365856` <br>( 1.022 ) | `85640` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `13352946` <br>( 3.4x ) | `360696` <br>( 1.008 ) | `85640` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `10031970` <br>( 4.5x ) | `360696` <br>( 1.008 ) | `85640` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8740554` <br>( 5.2x ) | `360696` <br>( 1.008 ) | `85640` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8236570` <br>( 5.5x ) | `360696` <br>( 1.008 ) | `85640` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8192193` <br>( 5.5x ) | `360696` <br>( 1.008 ) | `85640` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8195582` <br>( 5.5x ) | `360696` <br>( 1.008 ) | `85640` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `20335814` <br>( 2.2x ) | `366708` <br>( 1.025 ) | `85640` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `20050570` <br>( 2.3x ) | `366704` <br>( 1.025 ) | `85640` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `21561995` <br>( 2.1x ) | `366708` <br>( 1.025 ) | `85640` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `24711709` <br>( 1.8x ) | `366708` <br>( 1.025 ) | `85640` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `28238154` <br>( 1.6x ) | `366704` <br>( 1.025 ) | `85640` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `42193909` <br>( 1.1x ) | `366708` <br>( 1.025 ) | `85640` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TVM-LLVM-O3-spike_rv32_min.csv) to download the raw files for this benchmark.