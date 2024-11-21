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






## Results (Framework: tvm, Backend: tvmaot, Toolchain: gcc, Flags: -Os, Target: spike_rv64 )



<a name="20241121-tvm-tvmaot-gcc-os-spike_rv64-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `28220550` <br>( 0.7x ) | `102062` <br>( 1.27 ) | `61320` <br>( 2.91 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `31795178` <br>( 0.6x ) | `96008` <br>( 1.195 ) | `61320` <br>( 2.91 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `28253904` <br>( 0.7x ) | `102100` <br>( 1.27 ) | `61320` <br>( 2.91 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `28253904` <br>( 0.7x ) | `102100` <br>( 1.27 ) | `61320` <br>( 2.91 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `28253904` <br>( 0.7x ) | `102100` <br>( 1.27 ) | `61320` <br>( 2.91 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `28253904` <br>( 0.7x ) | `102100` <br>( 1.27 ) | `61320` <br>( 2.91 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `28253904` <br>( 0.7x ) | `102100` <br>( 1.27 ) | `61320` <br>( 2.91 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `28253904` <br>( 0.7x ) | `102100` <br>( 1.27 ) | `61320` <br>( 2.91 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `31795174` <br>( 0.6x ) | `96008` <br>( 1.195 ) | `61320` <br>( 2.91 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `31795174` <br>( 0.6x ) | `96008` <br>( 1.195 ) | `61320` <br>( 2.91 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `31795174` <br>( 0.6x ) | `96008` <br>( 1.195 ) | `61320` <br>( 2.91 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `31795174` <br>( 0.6x ) | `96008` <br>( 1.195 ) | `61320` <br>( 2.91 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `31795174` <br>( 0.6x ) | `96008` <br>( 1.195 ) | `61320` <br>( 2.91 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `31795174` <br>( 0.6x ) | `96008` <br>( 1.195 ) | `61320` <br>( 2.91 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `18616405` <br>( **Base** ) | `80374` <br>( **Base** ) | `21072` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `18697806` <br>( 1.0x ) | `80056` <br>( 0.996 ) | `25536` <br>( 1.212 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `18616405` <br>( 1.0x ) | `80376` <br>( 1.0 ) | `21072` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `18616405` <br>( 1.0x ) | `80376` <br>( 1.0 ) | `21072` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `18616405` <br>( 1.0x ) | `80376` <br>( 1.0 ) | `21072` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `18616405` <br>( 1.0x ) | `80376` <br>( 1.0 ) | `21072` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `18616405` <br>( 1.0x ) | `80376` <br>( 1.0 ) | `21072` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `18616405` <br>( 1.0x ) | `80376` <br>( 1.0 ) | `21072` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `5960196` <br>( 3.1x ) | `81780` <br>( 1.017 ) | `25536` <br>( 1.212 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4812620` <br>( 3.9x ) | `81780` <br>( 1.017 ) | `25536` <br>( 1.212 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4243724` <br>( 4.4x ) | `81780` <br>( 1.017 ) | `25536` <br>( 1.212 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4201396` <br>( 4.4x ) | `81780` <br>( 1.017 ) | `25536` <br>( 1.212 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4203261` <br>( 4.4x ) | `81780` <br>( 1.017 ) | `25536` <br>( 1.212 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4203261` <br>( 4.4x ) | `81780` <br>( 1.017 ) | `25536` <br>( 1.212 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `18697806` <br>( 1.0x ) | `80058` <br>( 0.996 ) | `25536` <br>( 1.212 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `18697806` <br>( 1.0x ) | `80058` <br>( 0.996 ) | `25536` <br>( 1.212 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `18697806` <br>( 1.0x ) | `80058` <br>( 0.996 ) | `25536` <br>( 1.212 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `18697806` <br>( 1.0x ) | `80058` <br>( 0.996 ) | `25536` <br>( 1.212 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `18697806` <br>( 1.0x ) | `80058` <br>( 0.996 ) | `25536` <br>( 1.212 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `18697806` <br>( 1.0x ) | `80058` <br>( 0.996 ) | `25536` <br>( 1.212 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-os-spike_rv64-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `130956119` <br>( 0.7x ) | `211422` <br>( 1.642 ) | `110232` <br>( 1.921 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `129273011` <br>( 0.7x ) | `202036` <br>( 1.569 ) | `110232` <br>( 1.921 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `130928720` <br>( 0.7x ) | `211414` <br>( 1.642 ) | `110232` <br>( 1.921 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `130928720` <br>( 0.7x ) | `211414` <br>( 1.642 ) | `110232` <br>( 1.921 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `130928720` <br>( 0.7x ) | `211412` <br>( 1.642 ) | `110232` <br>( 1.921 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `130928720` <br>( 0.7x ) | `211410` <br>( 1.642 ) | `110232` <br>( 1.921 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `130928720` <br>( 0.7x ) | `211412` <br>( 1.642 ) | `110232` <br>( 1.921 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `130928720` <br>( 0.7x ) | `211416` <br>( 1.642 ) | `110232` <br>( 1.921 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `129273005` <br>( 0.7x ) | `202038` <br>( 1.569 ) | `110232` <br>( 1.921 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `129273005` <br>( 0.7x ) | `202038` <br>( 1.569 ) | `110232` <br>( 1.921 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `129273005` <br>( 0.7x ) | `202036` <br>( 1.569 ) | `110232` <br>( 1.921 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `129273005` <br>( 0.7x ) | `202038` <br>( 1.569 ) | `110232` <br>( 1.921 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `129273005` <br>( 0.7x ) | `202038` <br>( 1.569 ) | `110232` <br>( 1.921 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `129273005` <br>( 0.7x ) | `202036` <br>( 1.569 ) | `110232` <br>( 1.921 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `88726729` <br>( **Base** ) | `128788` <br>( **Base** ) | `57376` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `78422385` <br>( 1.1x ) | `128500` <br>( 0.998 ) | `57376` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `88726729` <br>( 1.0x ) | `128788` <br>( 1.0 ) | `57376` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `88726729` <br>( 1.0x ) | `128788` <br>( 1.0 ) | `57376` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `88726729` <br>( 1.0x ) | `128788` <br>( 1.0 ) | `57376` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `88726729` <br>( 1.0x ) | `128788` <br>( 1.0 ) | `57376` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `88726729` <br>( 1.0x ) | `128788` <br>( 1.0 ) | `57376` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `88726729` <br>( 1.0x ) | `128788` <br>( 1.0 ) | `57376` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15643673` <br>( 5.7x ) | `130692` <br>( 1.015 ) | `57376` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `9962489` <br>( 8.9x ) | `130692` <br>( 1.015 ) | `57376` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `7371753` <br>( 12.0x ) | `130692` <br>( 1.015 ) | `57376` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `6107689` <br>( 14.5x ) | `130692` <br>( 1.015 ) | `57376` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `5165202` <br>( 17.2x ) | `130692` <br>( 1.015 ) | `57376` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4913515` <br>( 18.1x ) | `130692` <br>( 1.015 ) | `57376` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `78422385` <br>( 1.1x ) | `128500` <br>( 0.998 ) | `57376` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `78422385` <br>( 1.1x ) | `128500` <br>( 0.998 ) | `57376` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `78422385` <br>( 1.1x ) | `128500` <br>( 0.998 ) | `57376` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `78422385` <br>( 1.1x ) | `128500` <br>( 0.998 ) | `57376` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `78422385` <br>( 1.1x ) | `128500` <br>( 0.998 ) | `57376` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `78422385` <br>( 1.1x ) | `128500` <br>( 0.998 ) | `57376` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-os-spike_rv64-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `3127410` <br>( 0.6x ) | `574402` <br>( 1.858 ) | `7408` <br>( 1.121 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `3127410` <br>( 0.6x ) | `574402` <br>( 1.858 ) | `7408` <br>( 1.121 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `3127410` <br>( 0.6x ) | `574406` <br>( 1.858 ) | `7408` <br>( 1.121 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3127410` <br>( 0.6x ) | `574406` <br>( 1.858 ) | `7408` <br>( 1.121 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3127410` <br>( 0.6x ) | `574406` <br>( 1.858 ) | `7408` <br>( 1.121 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3127410` <br>( 0.6x ) | `574406` <br>( 1.858 ) | `7408` <br>( 1.121 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3127410` <br>( 0.6x ) | `574406` <br>( 1.858 ) | `7408` <br>( 1.121 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3127410` <br>( 0.6x ) | `574406` <br>( 1.858 ) | `7408` <br>( 1.121 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3127410` <br>( 0.6x ) | `574406` <br>( 1.858 ) | `7408` <br>( 1.121 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3127410` <br>( 0.6x ) | `574406` <br>( 1.858 ) | `7408` <br>( 1.121 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3127410` <br>( 0.6x ) | `574406` <br>( 1.858 ) | `7408` <br>( 1.121 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3127410` <br>( 0.6x ) | `574406` <br>( 1.858 ) | `7408` <br>( 1.121 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3127410` <br>( 0.6x ) | `574406` <br>( 1.858 ) | `7408` <br>( 1.121 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3127410` <br>( 0.6x ) | `574406` <br>( 1.858 ) | `7408` <br>( 1.121 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1995049` <br>( **Base** ) | `309174` <br>( **Base** ) | `6608` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `1995049` <br>( 1.0x ) | `309174` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `1995049` <br>( 1.0x ) | `309174` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1995047` <br>( 1.0x ) | `309168` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1995047` <br>( 1.0x ) | `309168` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1995049` <br>( 1.0x ) | `309174` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1995047` <br>( 1.0x ) | `309168` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1995049` <br>( 1.0x ) | `309174` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `626638` <br>( 3.2x ) | `310152` <br>( 1.003 ) | `6608` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `508270` <br>( 3.9x ) | `310152` <br>( 1.003 ) | `6608` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `449086` <br>( 4.4x ) | `310152` <br>( 1.003 ) | `6608` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `419830` <br>( 4.8x ) | `310152` <br>( 1.003 ) | `6608` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `416146` <br>( 4.8x ) | `310152` <br>( 1.003 ) | `6608` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `414262` <br>( 4.8x ) | `310152` <br>( 1.003 ) | `6608` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1995049` <br>( 1.0x ) | `309174` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `1995049` <br>( 1.0x ) | `309174` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `1995047` <br>( 1.0x ) | `309168` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `1995049` <br>( 1.0x ) | `309174` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `1995049` <br>( 1.0x ) | `309174` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `1995049` <br>( 1.0x ) | `309174` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-os-spike_rv64-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `82298726` <br>( 0.7x ) | `535008` <br>( 1.709 ) | `182832` <br>( 2.089 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `89553682` <br>( 0.6x ) | `514420` <br>( 1.644 ) | `182832` <br>( 2.089 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `82349733` <br>( 0.7x ) | `535046` <br>( 1.709 ) | `182832` <br>( 2.089 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `82349733` <br>( 0.7x ) | `535048` <br>( 1.709 ) | `182832` <br>( 2.089 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `82349733` <br>( 0.7x ) | `535048` <br>( 1.709 ) | `182832` <br>( 2.089 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `82349733` <br>( 0.7x ) | `535046` <br>( 1.709 ) | `182832` <br>( 2.089 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `82349733` <br>( 0.7x ) | `535046` <br>( 1.709 ) | `182832` <br>( 2.089 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `82349733` <br>( 0.7x ) | `535048` <br>( 1.709 ) | `182832` <br>( 2.089 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `89553682` <br>( 0.6x ) | `514420` <br>( 1.644 ) | `182832` <br>( 2.089 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `89553682` <br>( 0.6x ) | `514420` <br>( 1.644 ) | `182832` <br>( 2.089 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `89553682` <br>( 0.6x ) | `514420` <br>( 1.644 ) | `182832` <br>( 2.089 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `89553682` <br>( 0.6x ) | `514420` <br>( 1.644 ) | `182832` <br>( 2.089 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `89553682` <br>( 0.6x ) | `514420` <br>( 1.644 ) | `182832` <br>( 2.089 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `89553682` <br>( 0.6x ) | `514420` <br>( 1.644 ) | `182832` <br>( 2.089 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `55507882` <br>( **Base** ) | `312994` <br>( **Base** ) | `87512` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `56472867` <br>( 1.0x ) | `312944` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `55507882` <br>( 1.0x ) | `312996` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `55507882` <br>( 1.0x ) | `312996` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `55507882` <br>( 1.0x ) | `312996` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `55507882` <br>( 1.0x ) | `312996` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `55507882` <br>( 1.0x ) | `312996` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `55507882` <br>( 1.0x ) | `312996` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13988781` <br>( 4.0x ) | `314668` <br>( 1.005 ) | `87512` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `10654717` <br>( 5.2x ) | `314668` <br>( 1.005 ) | `87512` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `9363237` <br>( 5.9x ) | `314668` <br>( 1.005 ) | `87512` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8858009` <br>( 6.3x ) | `314668` <br>( 1.005 ) | `87512` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8811008` <br>( 6.3x ) | `314668` <br>( 1.005 ) | `87512` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8811008` <br>( 6.3x ) | `314668` <br>( 1.005 ) | `87512` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `56472867` <br>( 1.0x ) | `312946` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `56472867` <br>( 1.0x ) | `312946` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `56472867` <br>( 1.0x ) | `312946` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `56472867` <br>( 1.0x ) | `312946` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `56472867` <br>( 1.0x ) | `312946` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `56472867` <br>( 1.0x ) | `312946` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TVM-GCC-Os-spike_rv64.csv) to download the raw files for this benchmark.