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



<a name="20241121-tvm-tvmaot-gcc-os-spike_rv32_min-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `31578427` <br>( 0.5x ) | `141052` <br>( 1.231 ) | `59524` <br>( 3.098 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `29620671` <br>( 0.6x ) | `133348` <br>( 1.163 ) | `59524` <br>( 3.098 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `31571223` <br>( 0.5x ) | `141028` <br>( 1.23 ) | `59524` <br>( 3.098 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `31571223` <br>( 0.5x ) | `141028` <br>( 1.23 ) | `59524` <br>( 3.098 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `31571223` <br>( 0.5x ) | `141028` <br>( 1.23 ) | `59524` <br>( 3.098 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `31571223` <br>( 0.5x ) | `141028` <br>( 1.23 ) | `59524` <br>( 3.098 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `31571223` <br>( 0.5x ) | `141028` <br>( 1.23 ) | `59524` <br>( 3.098 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `31571223` <br>( 0.5x ) | `141028` <br>( 1.23 ) | `59524` <br>( 3.098 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `29620667` <br>( 0.6x ) | `133348` <br>( 1.163 ) | `59524` <br>( 3.098 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `29620667` <br>( 0.6x ) | `133348` <br>( 1.163 ) | `59524` <br>( 3.098 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `29620667` <br>( 0.6x ) | `133348` <br>( 1.163 ) | `59524` <br>( 3.098 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `29620667` <br>( 0.6x ) | `133348` <br>( 1.163 ) | `59524` <br>( 3.098 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `29620667` <br>( 0.6x ) | `133348` <br>( 1.163 ) | `59524` <br>( 3.098 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `29620667` <br>( 0.6x ) | `133348` <br>( 1.163 ) | `59524` <br>( 3.098 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16869733` <br>( **Base** ) | `114612` <br>( **Base** ) | `19212` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `16734971` <br>( 1.0x ) | `114252` <br>( 0.997 ) | `23676` <br>( 1.232 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `16869733` <br>( 1.0x ) | `114612` <br>( 1.0 ) | `19212` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16869733` <br>( 1.0x ) | `114612` <br>( 1.0 ) | `19212` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16869733` <br>( 1.0x ) | `114612` <br>( 1.0 ) | `19212` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16869733` <br>( 1.0x ) | `114612` <br>( 1.0 ) | `19212` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16869733` <br>( 1.0x ) | `114612` <br>( 1.0 ) | `19212` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16869733` <br>( 1.0x ) | `114612` <br>( 1.0 ) | `19212` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5991664` <br>( 2.8x ) | `116304` <br>( 1.015 ) | `23676` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4846552` <br>( 3.5x ) | `116304` <br>( 1.015 ) | `23676` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4278888` <br>( 3.9x ) | `116304` <br>( 1.015 ) | `23676` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4237176` <br>( 4.0x ) | `116304` <br>( 1.015 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4237176` <br>( 4.0x ) | `116304` <br>( 1.015 ) | `23676` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4240565` <br>( 4.0x ) | `116304` <br>( 1.015 ) | `23676` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `16734971` <br>( 1.0x ) | `114252` <br>( 0.997 ) | `23676` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16734971` <br>( 1.0x ) | `114252` <br>( 0.997 ) | `23676` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16734971` <br>( 1.0x ) | `114252` <br>( 0.997 ) | `23676` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16734971` <br>( 1.0x ) | `114252` <br>( 0.997 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16734971` <br>( 1.0x ) | `114252` <br>( 0.997 ) | `23676` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16734971` <br>( 1.0x ) | `114252` <br>( 0.997 ) | `23676` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-os-spike_rv32_min-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `132050728` <br>( 0.6x ) | `251176` <br>( 1.54 ) | `108436` <br>( 1.953 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `115793665` <br>( 0.7x ) | `239388` <br>( 1.468 ) | `108436` <br>( 1.953 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `132184098` <br>( 0.6x ) | `251152` <br>( 1.54 ) | `108436` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `132184098` <br>( 0.6x ) | `251152` <br>( 1.54 ) | `108436` <br>( 1.953 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `132184098` <br>( 0.6x ) | `251152` <br>( 1.54 ) | `108436` <br>( 1.953 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `132184098` <br>( 0.6x ) | `251152` <br>( 1.54 ) | `108436` <br>( 1.953 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `132184098` <br>( 0.6x ) | `251152` <br>( 1.54 ) | `108436` <br>( 1.953 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `132184098` <br>( 0.6x ) | `251152` <br>( 1.54 ) | `108436` <br>( 1.953 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `115793659` <br>( 0.7x ) | `239388` <br>( 1.468 ) | `108436` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `115793659` <br>( 0.7x ) | `239388` <br>( 1.468 ) | `108436` <br>( 1.953 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `115793659` <br>( 0.7x ) | `239388` <br>( 1.468 ) | `108436` <br>( 1.953 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `115793659` <br>( 0.7x ) | `239388` <br>( 1.468 ) | `108436` <br>( 1.953 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `115793659` <br>( 0.7x ) | `239388` <br>( 1.468 ) | `108436` <br>( 1.953 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `115793659` <br>( 0.7x ) | `239388` <br>( 1.468 ) | `108436` <br>( 1.953 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `81019100` <br>( **Base** ) | `163124` <br>( **Base** ) | `55516` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `78476567` <br>( 1.0x ) | `162692` <br>( 0.997 ) | `55516` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `81019100` <br>( 1.0x ) | `163124` <br>( 1.0 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `81019100` <br>( 1.0x ) | `163124` <br>( 1.0 ) | `55516` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `81019100` <br>( 1.0x ) | `163124` <br>( 1.0 ) | `55516` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `81019100` <br>( 1.0x ) | `163124` <br>( 1.0 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `81019100` <br>( 1.0x ) | `163124` <br>( 1.0 ) | `55516` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `81019100` <br>( 1.0x ) | `163124` <br>( 1.0 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15502385` <br>( 5.2x ) | `165384` <br>( 1.014 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `9815377` <br>( 8.3x ) | `165384` <br>( 1.014 ) | `55516` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `7221729` <br>( 11.2x ) | `165384` <br>( 1.014 ) | `55516` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5956209` <br>( 13.6x ) | `165384` <br>( 1.014 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5014518` <br>( 16.2x ) | `165384` <br>( 1.014 ) | `55516` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4763991` <br>( 17.0x ) | `165384` <br>( 1.014 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `78476567` <br>( 1.0x ) | `162692` <br>( 0.997 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `78476567` <br>( 1.0x ) | `162692` <br>( 0.997 ) | `55516` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `78476567` <br>( 1.0x ) | `162692` <br>( 0.997 ) | `55516` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `78476567` <br>( 1.0x ) | `162692` <br>( 0.997 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `78476567` <br>( 1.0x ) | `162692` <br>( 0.997 ) | `55516` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `78476567` <br>( 1.0x ) | `162692` <br>( 0.997 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-os-spike_rv32_min-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `3230152` <br>( 0.6x ) | `605364` <br>( 1.777 ) | `5548` <br>( 1.168 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `3230152` <br>( 0.6x ) | `605364` <br>( 1.777 ) | `5548` <br>( 1.168 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `3230152` <br>( 0.6x ) | `605364` <br>( 1.777 ) | `5548` <br>( 1.168 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3230152` <br>( 0.6x ) | `605364` <br>( 1.777 ) | `5548` <br>( 1.168 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3230152` <br>( 0.6x ) | `605364` <br>( 1.777 ) | `5548` <br>( 1.168 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3230152` <br>( 0.6x ) | `605364` <br>( 1.777 ) | `5548` <br>( 1.168 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3230152` <br>( 0.6x ) | `605364` <br>( 1.777 ) | `5548` <br>( 1.168 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3230152` <br>( 0.6x ) | `605364` <br>( 1.777 ) | `5548` <br>( 1.168 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3230152` <br>( 0.6x ) | `605364` <br>( 1.777 ) | `5548` <br>( 1.168 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3230152` <br>( 0.6x ) | `605364` <br>( 1.777 ) | `5548` <br>( 1.168 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3230152` <br>( 0.6x ) | `605364` <br>( 1.777 ) | `5548` <br>( 1.168 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3230152` <br>( 0.6x ) | `605364` <br>( 1.777 ) | `5548` <br>( 1.168 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3230152` <br>( 0.6x ) | `605364` <br>( 1.777 ) | `5548` <br>( 1.168 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3230152` <br>( 0.6x ) | `605364` <br>( 1.777 ) | `5548` <br>( 1.168 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1820395` <br>( **Base** ) | `340692` <br>( **Base** ) | `4748` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `1820395` <br>( 1.0x ) | `340692` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `1820395` <br>( 1.0x ) | `340692` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `340692` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `340692` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `340692` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `340692` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1820393` <br>( 1.0x ) | `340684` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `632700` <br>( 2.9x ) | `341876` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `514332` <br>( 3.5x ) | `341876` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `455148` <br>( 4.0x ) | `341876` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `425894` <br>( 4.3x ) | `341884` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `422208` <br>( 4.3x ) | `341876` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `420324` <br>( 4.3x ) | `341876` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1820395` <br>( 1.0x ) | `340692` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `340692` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `340692` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `340692` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `340692` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1820395` <br>( 1.0x ) | `340692` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-os-spike_rv32_min-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `91803400` <br>( 0.5x ) | `582856` <br>( 1.664 ) | `181032` <br>( 2.114 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `86095762` <br>( 0.6x ) | `555860` <br>( 1.587 ) | `181032` <br>( 2.114 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `91800136` <br>( 0.5x ) | `582772` <br>( 1.664 ) | `181032` <br>( 2.114 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `91800136` <br>( 0.5x ) | `582772` <br>( 1.664 ) | `181032` <br>( 2.114 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `91800136` <br>( 0.5x ) | `582772` <br>( 1.664 ) | `181032` <br>( 2.114 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `91800136` <br>( 0.5x ) | `582772` <br>( 1.664 ) | `181032` <br>( 2.114 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `91800136` <br>( 0.5x ) | `582772` <br>( 1.664 ) | `181032` <br>( 2.114 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `91800136` <br>( 0.5x ) | `582772` <br>( 1.664 ) | `181032` <br>( 2.114 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `86095762` <br>( 0.6x ) | `555860` <br>( 1.587 ) | `181032` <br>( 2.114 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `86095762` <br>( 0.6x ) | `555860` <br>( 1.587 ) | `181032` <br>( 2.114 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `86095762` <br>( 0.6x ) | `555860` <br>( 1.587 ) | `181032` <br>( 2.114 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `86095762` <br>( 0.6x ) | `555860` <br>( 1.587 ) | `181032` <br>( 2.114 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `86095762` <br>( 0.6x ) | `555860` <br>( 1.587 ) | `181032` <br>( 2.114 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `86095762` <br>( 0.6x ) | `555860` <br>( 1.587 ) | `181032` <br>( 2.114 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `49817255` <br>( **Base** ) | `350212` <br>( **Base** ) | `85648` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `50419125` <br>( 1.0x ) | `350320` <br>( 1.0 ) | `85648` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `49817255` <br>( 1.0x ) | `350212` <br>( 1.0 ) | `85648` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `49817255` <br>( 1.0x ) | `350212` <br>( 1.0 ) | `85648` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `49817255` <br>( 1.0x ) | `350212` <br>( 1.0 ) | `85648` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `49817255` <br>( 1.0x ) | `350212` <br>( 1.0 ) | `85648` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `49817255` <br>( 1.0x ) | `350212` <br>( 1.0 ) | `85648` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `49817255` <br>( 1.0x ) | `350212` <br>( 1.0 ) | `85648` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `13613532` <br>( 3.7x ) | `352372` <br>( 1.006 ) | `85648` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `10284904` <br>( 4.8x ) | `352372` <br>( 1.006 ) | `85648` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8995782` <br>( 5.5x ) | `352372` <br>( 1.006 ) | `85648` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8491283` <br>( 5.9x ) | `352372` <br>( 1.006 ) | `85648` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8442669` <br>( 5.9x ) | `352372` <br>( 1.006 ) | `85648` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8446058` <br>( 5.9x ) | `352372` <br>( 1.006 ) | `85648` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `50419125` <br>( 1.0x ) | `350320` <br>( 1.0 ) | `85648` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `50419125` <br>( 1.0x ) | `350320` <br>( 1.0 ) | `85648` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `50419125` <br>( 1.0x ) | `350320` <br>( 1.0 ) | `85648` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `50419125` <br>( 1.0x ) | `350320` <br>( 1.0 ) | `85648` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `50419125` <br>( 1.0x ) | `350320` <br>( 1.0 ) | `85648` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `50419125` <br>( 1.0x ) | `350320` <br>( 1.0 ) | `85648` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TVM-GCC-Os-spike_rv32_min.csv) to download the raw files for this benchmark.