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






## Results (Framework: tvm, Backend: tvmaot, Toolchain: gcc, Flags: -O3, Target: spike_rv32_min )



<a name="20241121-tvm-tvmaot-gcc-o3-spike_rv32_min-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `14198814` <br>( 1.1x ) | `169392` <br>( 1.282 ) | `59524` <br>( 3.097 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `21367144` <br>( 0.8x ) | `135956` <br>( 1.029 ) | `59524` <br>( 3.097 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `14218670` <br>( 1.1x ) | `165024` <br>( 1.249 ) | `59524` <br>( 3.097 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14218670` <br>( 1.1x ) | `165024` <br>( 1.249 ) | `59524` <br>( 3.097 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14218670` <br>( 1.1x ) | `165024` <br>( 1.249 ) | `59524` <br>( 3.097 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14218670` <br>( 1.1x ) | `165024` <br>( 1.249 ) | `59524` <br>( 3.097 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14218670` <br>( 1.1x ) | `165024` <br>( 1.249 ) | `59524` <br>( 3.097 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14218670` <br>( 1.1x ) | `165024` <br>( 1.249 ) | `59524` <br>( 3.097 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `21291543` <br>( 0.8x ) | `136064` <br>( 1.03 ) | `59524` <br>( 3.097 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `21291543` <br>( 0.8x ) | `136064` <br>( 1.03 ) | `59524` <br>( 3.097 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `21291543` <br>( 0.8x ) | `136064` <br>( 1.03 ) | `59524` <br>( 3.097 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `21291543` <br>( 0.8x ) | `136064` <br>( 1.03 ) | `59524` <br>( 3.097 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `21291543` <br>( 0.8x ) | `136064` <br>( 1.03 ) | `59524` <br>( 3.097 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `21291543` <br>( 0.8x ) | `136064` <br>( 1.03 ) | `59524` <br>( 3.097 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16190019` <br>( **Base** ) | `132144` <br>( **Base** ) | `19220` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `15536019` <br>( 1.0x ) | `127856` <br>( 0.968 ) | `23684` <br>( 1.232 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `16190023` <br>( 1.0x ) | `132140` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16190022` <br>( 1.0x ) | `132136` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16190023` <br>( 1.0x ) | `132140` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16190023` <br>( 1.0x ) | `132140` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16190022` <br>( 1.0x ) | `132136` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16190023` <br>( 1.0x ) | `132140` <br>( 1.0 ) | `19220` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `8457692` <br>( 1.9x ) | `134700` <br>( 1.019 ) | `23684` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `6564346` <br>( 2.5x ) | `134700` <br>( 1.019 ) | `23684` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5401652` <br>( 3.0x ) | `134700` <br>( 1.019 ) | `23684` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5364057` <br>( 3.0x ) | `134688` <br>( 1.019 ) | `23684` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5367447` <br>( 3.0x ) | `134692` <br>( 1.019 ) | `23684` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5370835` <br>( 3.0x ) | `134688` <br>( 1.019 ) | `23684` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `15536024` <br>( 1.0x ) | `127856` <br>( 0.968 ) | `23684` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15536024` <br>( 1.0x ) | `127856` <br>( 0.968 ) | `23684` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15536021` <br>( 1.0x ) | `127844` <br>( 0.967 ) | `23684` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15536021` <br>( 1.0x ) | `127844` <br>( 0.967 ) | `23684` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15536021` <br>( 1.0x ) | `127844` <br>( 0.967 ) | `23684` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15536023` <br>( 1.0x ) | `127852` <br>( 0.968 ) | `23684` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-o3-spike_rv32_min-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `57402601` <br>( 1.0x ) | `268784` <br>( 1.545 ) | `108436` <br>( 1.953 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `82399340` <br>( 0.7x ) | `244108` <br>( 1.404 ) | `108436` <br>( 1.953 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `57383701` <br>( 1.0x ) | `266836` <br>( 1.534 ) | `108436` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `57383701` <br>( 1.0x ) | `266836` <br>( 1.534 ) | `108436` <br>( 1.953 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `57383701` <br>( 1.0x ) | `266836` <br>( 1.534 ) | `108436` <br>( 1.953 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `57383701` <br>( 1.0x ) | `266836` <br>( 1.534 ) | `108436` <br>( 1.953 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `57383701` <br>( 1.0x ) | `266836` <br>( 1.534 ) | `108436` <br>( 1.953 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `57383701` <br>( 1.0x ) | `266836` <br>( 1.534 ) | `108436` <br>( 1.953 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `82425544` <br>( 0.7x ) | `244920` <br>( 1.408 ) | `108436` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `82425544` <br>( 0.7x ) | `244920` <br>( 1.408 ) | `108436` <br>( 1.953 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `82425544` <br>( 0.7x ) | `244920` <br>( 1.408 ) | `108436` <br>( 1.953 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `82425544` <br>( 0.7x ) | `244920` <br>( 1.408 ) | `108436` <br>( 1.953 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `82425544` <br>( 0.7x ) | `244920` <br>( 1.408 ) | `108436` <br>( 1.953 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `82425544` <br>( 0.7x ) | `244920` <br>( 1.408 ) | `108436` <br>( 1.953 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `54541475` <br>( **Base** ) | `173916` <br>( **Base** ) | `55524` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `72587442` <br>( 0.8x ) | `172912` <br>( 0.994 ) | `55524` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `54660130` <br>( 1.0x ) | `173916` <br>( 1.0 ) | `55524` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `54660127` <br>( 1.0x ) | `173904` <br>( 1.0 ) | `55524` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `54660130` <br>( 1.0x ) | `173916` <br>( 1.0 ) | `55524` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `54660126` <br>( 1.0x ) | `173900` <br>( 1.0 ) | `55524` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `54660130` <br>( 1.0x ) | `173916` <br>( 1.0 ) | `55524` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `54660129` <br>( 1.0x ) | `173912` <br>( 1.0 ) | `55524` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `27870986` <br>( 2.0x ) | `181892` <br>( 1.046 ) | `55524` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `17603680` <br>( 3.1x ) | `181900` <br>( 1.046 ) | `55524` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `12988170` <br>( 4.2x ) | `181900` <br>( 1.046 ) | `55524` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `10736361` <br>( 5.1x ) | `181896` <br>( 1.046 ) | `55524` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8769048` <br>( 6.2x ) | `181904` <br>( 1.046 ) | `55524` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8235085` <br>( 6.6x ) | `181904` <br>( 1.046 ) | `55524` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `72706098` <br>( 0.8x ) | `172916` <br>( 0.994 ) | `55524` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `72706101` <br>( 0.8x ) | `172928` <br>( 0.994 ) | `55524` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `72706097` <br>( 0.8x ) | `172912` <br>( 0.994 ) | `55524` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `72706101` <br>( 0.8x ) | `172928` <br>( 0.994 ) | `55524` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `72706097` <br>( 0.8x ) | `172912` <br>( 0.994 ) | `55524` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `72706096` <br>( 0.8x ) | `172908` <br>( 0.994 ) | `55524` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-o3-spike_rv32_min-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `1643358` <br>( 1.0x ) | `613196` <br>( 1.8 ) | `5548` <br>( 1.168 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `1643358` <br>( 1.0x ) | `613196` <br>( 1.8 ) | `5548` <br>( 1.168 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `1643360` <br>( 1.0x ) | `613312` <br>( 1.8 ) | `5548` <br>( 1.168 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1643360` <br>( 1.0x ) | `613312` <br>( 1.8 ) | `5548` <br>( 1.168 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1643360` <br>( 1.0x ) | `613312` <br>( 1.8 ) | `5548` <br>( 1.168 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1643360` <br>( 1.0x ) | `613312` <br>( 1.8 ) | `5548` <br>( 1.168 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1643360` <br>( 1.0x ) | `613312` <br>( 1.8 ) | `5548` <br>( 1.168 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1643360` <br>( 1.0x ) | `613312` <br>( 1.8 ) | `5548` <br>( 1.168 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1643360` <br>( 1.0x ) | `613312` <br>( 1.8 ) | `5548` <br>( 1.168 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1643360` <br>( 1.0x ) | `613312` <br>( 1.8 ) | `5548` <br>( 1.168 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1643360` <br>( 1.0x ) | `613312` <br>( 1.8 ) | `5548` <br>( 1.168 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1643360` <br>( 1.0x ) | `613312` <br>( 1.8 ) | `5548` <br>( 1.168 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1643360` <br>( 1.0x ) | `613312` <br>( 1.8 ) | `5548` <br>( 1.168 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1643360` <br>( 1.0x ) | `613312` <br>( 1.8 ) | `5548` <br>( 1.168 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1680491` <br>( **Base** ) | `340676` <br>( **Base** ) | `4748` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `1680491` <br>( 1.0x ) | `340676` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `1679544` <br>( 1.0x ) | `340844` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1679544` <br>( 1.0x ) | `340844` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1679544` <br>( 1.0x ) | `340844` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1679544` <br>( 1.0x ) | `340844` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1679544` <br>( 1.0x ) | `340844` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1679544` <br>( 1.0x ) | `340844` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `896519` <br>( 1.9x ) | `343632` <br>( 1.009 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `668799` <br>( 2.5x ) | `343632` <br>( 1.009 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `554939` <br>( 3.0x ) | `343632` <br>( 1.009 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `498525` <br>( 3.4x ) | `343632` <br>( 1.009 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `494835` <br>( 3.4x ) | `343632` <br>( 1.009 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `494620` <br>( 3.4x ) | `343632` <br>( 1.009 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1679544` <br>( 1.0x ) | `340844` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1679544` <br>( 1.0x ) | `340844` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1679544` <br>( 1.0x ) | `340844` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1679544` <br>( 1.0x ) | `340844` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1679544` <br>( 1.0x ) | `340844` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1679544` <br>( 1.0x ) | `340844` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-o3-spike_rv32_min-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `41779597` <br>( 1.1x ) | `653748` <br>( 1.781 ) | `181032` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `60699273` <br>( 0.8x ) | `566344` <br>( 1.543 ) | `181032` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `41695560` <br>( 1.1x ) | `634768` <br>( 1.729 ) | `181032` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `41695560` <br>( 1.1x ) | `634768` <br>( 1.729 ) | `181032` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `41695560` <br>( 1.1x ) | `634768` <br>( 1.729 ) | `181032` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `41695560` <br>( 1.1x ) | `634768` <br>( 1.729 ) | `181032` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `41695560` <br>( 1.1x ) | `634768` <br>( 1.729 ) | `181032` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `41695560` <br>( 1.1x ) | `634768` <br>( 1.729 ) | `181032` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `60391213` <br>( 0.8x ) | `568244` <br>( 1.548 ) | `181032` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `60391213` <br>( 0.8x ) | `568244` <br>( 1.548 ) | `181032` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `60391213` <br>( 0.8x ) | `568244` <br>( 1.548 ) | `181032` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `60391213` <br>( 0.8x ) | `568244` <br>( 1.548 ) | `181032` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `60391213` <br>( 0.8x ) | `568244` <br>( 1.548 ) | `181032` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `60391213` <br>( 0.8x ) | `568244` <br>( 1.548 ) | `181032` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46457649` <br>( **Base** ) | `367104` <br>( **Base** ) | `85656` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `46026182` <br>( 1.0x ) | `363032` <br>( 0.989 ) | `85656` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `46457653` <br>( 1.0x ) | `367100` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46457655` <br>( 1.0x ) | `367108` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46457658` <br>( 1.0x ) | `367120` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46457654` <br>( 1.0x ) | `367104` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46457653` <br>( 1.0x ) | `367100` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46457657` <br>( 1.0x ) | `367116` <br>( 1.0 ) | `85656` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `23379450` <br>( 2.0x ) | `369868` <br>( 1.008 ) | `85656` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `17463073` <br>( 2.7x ) | `369880` <br>( 1.008 ) | `85656` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `15218759` <br>( 3.1x ) | `369864` <br>( 1.008 ) | `85656` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `14190780` <br>( 3.3x ) | `369872` <br>( 1.008 ) | `85656` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `14108387` <br>( 3.3x ) | `369864` <br>( 1.008 ) | `85656` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `14111777` <br>( 3.3x ) | `369868` <br>( 1.008 ) | `85656` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `46026185` <br>( 1.0x ) | `363024` <br>( 0.989 ) | `85656` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46026185` <br>( 1.0x ) | `363024` <br>( 0.989 ) | `85656` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46026185` <br>( 1.0x ) | `363024` <br>( 0.989 ) | `85656` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46026182` <br>( 1.0x ) | `363012` <br>( 0.989 ) | `85656` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46026184` <br>( 1.0x ) | `363020` <br>( 0.989 ) | `85656` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46026182` <br>( 1.0x ) | `363012` <br>( 0.989 ) | `85656` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TVM-GCC-O3-spike_rv32_min.csv) to download the raw files for this benchmark.