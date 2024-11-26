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






## Results (Framework: tvm, Backend: tvmaot, Toolchain: gcc, Flags: -Os, Target: spike_rv64 )



<a name="20241126-tvm-tvmaot-gcc-os-spike_rv64-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `27930318.0` <br>( 0.6x ) | `104128` <br>( 1.261 ) | `61328` <br>( 2.909 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `31271085.0` <br>( 0.6x ) | `98432` <br>( 1.192 ) | `61328` <br>( 2.909 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `28646211.0` <br>( 0.6x ) | `103296` <br>( 1.251 ) | `61328` <br>( 2.909 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `28590725.0` <br>( 0.6x ) | `103198` <br>( 1.25 ) | `61328` <br>( 2.909 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `28705182.0` <br>( 0.6x ) | `103066` <br>( 1.249 ) | `61328` <br>( 2.909 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `27946305.0` <br>( 0.6x ) | `102768` <br>( 1.245 ) | `61328` <br>( 2.909 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `27886711.0` <br>( 0.6x ) | `102834` <br>( 1.246 ) | `61328` <br>( 2.909 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `27886711.0` <br>( 0.6x ) | `102834` <br>( 1.246 ) | `61328` <br>( 2.909 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `31270221.0` <br>( 0.6x ) | `98414` <br>( 1.192 ) | `61328` <br>( 2.909 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `31270221.0` <br>( 0.6x ) | `98414` <br>( 1.192 ) | `61328` <br>( 2.909 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `31270221.0` <br>( 0.6x ) | `98414` <br>( 1.192 ) | `61328` <br>( 2.909 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `31270221.0` <br>( 0.6x ) | `98414` <br>( 1.192 ) | `61328` <br>( 2.909 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `31270221.0` <br>( 0.6x ) | `98414` <br>( 1.192 ) | `61328` <br>( 2.909 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `31270221.0` <br>( 0.6x ) | `98414` <br>( 1.192 ) | `61328` <br>( 2.909 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `17462814.0` <br>( **Base** ) | `82548` <br>( **Base** ) | `21080` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `17774988.0` <br>( 1.0x ) | `82194` <br>( 0.996 ) | `25544` <br>( 1.212 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `17467940.0` <br>( 1.0x ) | `83016` <br>( 1.006 ) | `21080` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `17467903.0` <br>( 1.0x ) | `82998` <br>( 1.005 ) | `21080` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `17467903.0` <br>( 1.0x ) | `82998` <br>( 1.005 ) | `21080` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `17467903.0` <br>( 1.0x ) | `82998` <br>( 1.005 ) | `21080` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `17467903.0` <br>( 1.0x ) | `82998` <br>( 1.005 ) | `21080` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `17467903.0` <br>( 1.0x ) | `82998` <br>( 1.005 ) | `21080` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `8570247.0` <br>( 2.0x ) | `85584` <br>( 1.037 ) | `25544` <br>( 1.212 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `6549137.0` <br>( 2.7x ) | `85584` <br>( 1.037 ) | `25544` <br>( 1.212 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `5543363.0` <br>( 3.2x ) | `85584` <br>( 1.037 ) | `25544` <br>( 1.212 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `5502772.0` <br>( 3.2x ) | `85584` <br>( 1.037 ) | `25544` <br>( 1.212 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `5502772.0` <br>( 3.2x ) | `85584` <br>( 1.037 ) | `25544` <br>( 1.212 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `5504637.0` <br>( 3.2x ) | `85584` <br>( 1.037 ) | `25544` <br>( 1.212 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `17774987.0` <br>( 1.0x ) | `82662` <br>( 1.001 ) | `25544` <br>( 1.212 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `17774950.0` <br>( 1.0x ) | `82644` <br>( 1.001 ) | `25544` <br>( 1.212 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `17774950.0` <br>( 1.0x ) | `82644` <br>( 1.001 ) | `25544` <br>( 1.212 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `17774950.0` <br>( 1.0x ) | `82644` <br>( 1.001 ) | `25544` <br>( 1.212 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `17774950.0` <br>( 1.0x ) | `82644` <br>( 1.001 ) | `25544` <br>( 1.212 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `17774950.0` <br>( 1.0x ) | `82644` <br>( 1.001 ) | `25544` <br>( 1.212 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-gcc-os-spike_rv64-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `131024136.0` <br>( 0.6x ) | `213690` <br>( 1.631 ) | `110240` <br>( 1.921 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `128091259.0` <br>( 0.7x ) | `204424` <br>( 1.56 ) | `110240` <br>( 1.921 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `125043451.0` <br>( 0.7x ) | `212206` <br>( 1.62 ) | `110240` <br>( 1.921 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `129285584.0` <br>( 0.6x ) | `212026` <br>( 1.618 ) | `110240` <br>( 1.921 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `130400577.0` <br>( 0.6x ) | `211908` <br>( 1.617 ) | `110240` <br>( 1.921 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `130735242.0` <br>( 0.6x ) | `211944` <br>( 1.618 ) | `110240` <br>( 1.921 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `131022299.0` <br>( 0.6x ) | `211874` <br>( 1.617 ) | `110240` <br>( 1.921 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `131022299.0` <br>( 0.6x ) | `211874` <br>( 1.617 ) | `110240` <br>( 1.921 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `128086125.0` <br>( 0.7x ) | `204398` <br>( 1.56 ) | `110240` <br>( 1.921 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `128086125.0` <br>( 0.7x ) | `204398` <br>( 1.56 ) | `110240` <br>( 1.921 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `128086125.0` <br>( 0.7x ) | `204396` <br>( 1.56 ) | `110240` <br>( 1.921 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `128086125.0` <br>( 0.7x ) | `204396` <br>( 1.56 ) | `110240` <br>( 1.921 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `128086125.0` <br>( 0.7x ) | `204396` <br>( 1.56 ) | `110240` <br>( 1.921 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `128086125.0` <br>( 0.7x ) | `204396` <br>( 1.56 ) | `110240` <br>( 1.921 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `83904733.0` <br>( **Base** ) | `131026` <br>( **Base** ) | `57384` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `78073797.0` <br>( 1.1x ) | `130716` <br>( 0.998 ) | `57384` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `83904728.0` <br>( 1.0x ) | `132006` <br>( 1.007 ) | `57384` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `83904693.0` <br>( 1.0x ) | `131946` <br>( 1.007 ) | `57384` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `83904693.0` <br>( 1.0x ) | `131946` <br>( 1.007 ) | `57384` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `83904693.0` <br>( 1.0x ) | `131946` <br>( 1.007 ) | `57384` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `83904693.0` <br>( 1.0x ) | `131946` <br>( 1.007 ) | `57384` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `83904693.0` <br>( 1.0x ) | `131946` <br>( 1.007 ) | `57384` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `28307373.0` <br>( 3.0x ) | `134696` <br>( 1.028 ) | `57384` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `17527089.0` <br>( 4.8x ) | `134696` <br>( 1.028 ) | `57384` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `12612083.0` <br>( 6.7x ) | `134696` <br>( 1.028 ) | `57384` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `10215980.0` <br>( 8.2x ) | `134696` <br>( 1.028 ) | `57384` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8423076.0` <br>( 10.0x ) | `134696` <br>( 1.028 ) | `57384` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `7944233.0` <br>( 10.6x ) | `134696` <br>( 1.028 ) | `57384` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `78068663.0` <br>( 1.1x ) | `131696` <br>( 1.005 ) | `57384` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `78068628.0` <br>( 1.1x ) | `131636` <br>( 1.005 ) | `57384` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `78068628.0` <br>( 1.1x ) | `131636` <br>( 1.005 ) | `57384` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `78068628.0` <br>( 1.1x ) | `131636` <br>( 1.005 ) | `57384` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `78068628.0` <br>( 1.1x ) | `131636` <br>( 1.005 ) | `57384` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `78068628.0` <br>( 1.1x ) | `131636` <br>( 1.005 ) | `57384` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-gcc-os-spike_rv64-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `3131668.0` <br>( 0.6x ) | `576732` <br>( 1.851 ) | `7416` <br>( 1.121 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `3131668.0` <br>( 0.6x ) | `576732` <br>( 1.851 ) | `7416` <br>( 1.121 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `3131668.0` <br>( 0.6x ) | `576736` <br>( 1.851 ) | `7416` <br>( 1.121 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3131668.0` <br>( 0.6x ) | `576736` <br>( 1.851 ) | `7416` <br>( 1.121 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3131668.0` <br>( 0.6x ) | `576736` <br>( 1.851 ) | `7416` <br>( 1.121 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3131668.0` <br>( 0.6x ) | `576736` <br>( 1.851 ) | `7416` <br>( 1.121 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3131668.0` <br>( 0.6x ) | `576736` <br>( 1.851 ) | `7416` <br>( 1.121 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3131668.0` <br>( 0.6x ) | `576736` <br>( 1.851 ) | `7416` <br>( 1.121 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3131668.0` <br>( 0.6x ) | `576736` <br>( 1.851 ) | `7416` <br>( 1.121 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3131668.0` <br>( 0.6x ) | `576736` <br>( 1.851 ) | `7416` <br>( 1.121 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3131668.0` <br>( 0.6x ) | `576736` <br>( 1.851 ) | `7416` <br>( 1.121 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3131668.0` <br>( 0.6x ) | `576736` <br>( 1.851 ) | `7416` <br>( 1.121 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3131668.0` <br>( 0.6x ) | `576736` <br>( 1.851 ) | `7416` <br>( 1.121 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3131668.0` <br>( 0.6x ) | `576736` <br>( 1.851 ) | `7416` <br>( 1.121 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1986374.0` <br>( **Base** ) | `311530` <br>( **Base** ) | `6616` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `1986374.0` <br>( 1.0x ) | `311530` <br>( 1.0 ) | `6616` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `1986403.0` <br>( 1.0x ) | `312136` <br>( 1.002 ) | `6616` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1986403.0` <br>( 1.0x ) | `312136` <br>( 1.002 ) | `6616` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1986401.0` <br>( 1.0x ) | `312130` <br>( 1.002 ) | `6616` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1986401.0` <br>( 1.0x ) | `312130` <br>( 1.002 ) | `6616` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1986403.0` <br>( 1.0x ) | `312136` <br>( 1.002 ) | `6616` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1986403.0` <br>( 1.0x ) | `312136` <br>( 1.002 ) | `6616` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `896500.0` <br>( 2.2x ) | `313410` <br>( 1.006 ) | `6616` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `662172.0` <br>( 3.0x ) | `313410` <br>( 1.006 ) | `6616` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `545008.0` <br>( 3.6x ) | `313410` <br>( 1.006 ) | `6616` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `486966.0` <br>( 4.1x ) | `313410` <br>( 1.006 ) | `6616` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `481546.0` <br>( 4.1x ) | `313410` <br>( 1.006 ) | `6616` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `477836.0` <br>( 4.2x ) | `313410` <br>( 1.006 ) | `6616` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1986403.0` <br>( 1.0x ) | `312136` <br>( 1.002 ) | `6616` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `1986403.0` <br>( 1.0x ) | `312136` <br>( 1.002 ) | `6616` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `1986403.0` <br>( 1.0x ) | `312136` <br>( 1.002 ) | `6616` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `1986403.0` <br>( 1.0x ) | `312136` <br>( 1.002 ) | `6616` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `1986401.0` <br>( 1.0x ) | `312130` <br>( 1.002 ) | `6616` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `1986403.0` <br>( 1.0x ) | `312136` <br>( 1.002 ) | `6616` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-gcc-os-spike_rv64-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `81850639.0` <br>( 0.6x ) | `536608` <br>( 1.702 ) | `182840` <br>( 2.089 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `89234826.0` <br>( 0.6x ) | `516864` <br>( 1.64 ) | `182840` <br>( 2.089 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `83586596.0` <br>( 0.6x ) | `533272` <br>( 1.692 ) | `182840` <br>( 2.089 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `83526869.0` <br>( 0.6x ) | `532518` <br>( 1.69 ) | `182840` <br>( 2.089 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `84025692.0` <br>( 0.6x ) | `532498` <br>( 1.689 ) | `182840` <br>( 2.089 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `81853649.0` <br>( 0.6x ) | `531858` <br>( 1.687 ) | `182840` <br>( 2.089 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `81776425.0` <br>( 0.6x ) | `531966` <br>( 1.688 ) | `182840` <br>( 2.089 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `81776425.0` <br>( 0.6x ) | `531966` <br>( 1.688 ) | `182840` <br>( 2.089 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `89217602.0` <br>( 0.6x ) | `516758` <br>( 1.64 ) | `182840` <br>( 2.089 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `89217602.0` <br>( 0.6x ) | `516758` <br>( 1.64 ) | `182840` <br>( 2.089 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `89217602.0` <br>( 0.6x ) | `516758` <br>( 1.64 ) | `182840` <br>( 2.089 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `89217602.0` <br>( 0.6x ) | `516758` <br>( 1.64 ) | `182840` <br>( 2.089 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `89217602.0` <br>( 0.6x ) | `516758` <br>( 1.64 ) | `182840` <br>( 2.089 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `89217602.0` <br>( 0.6x ) | `516758` <br>( 1.64 ) | `182840` <br>( 2.089 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `51370243.0` <br>( **Base** ) | `315192` <br>( **Base** ) | `87520` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `53077205.0` <br>( 1.0x ) | `315100` <br>( 1.0 ) | `87520` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `51380480.0` <br>( 1.0x ) | `316932` <br>( 1.006 ) | `87520` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `51370107.0` <br>( 1.0x ) | `316652` <br>( 1.005 ) | `87520` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `51370107.0` <br>( 1.0x ) | `316652` <br>( 1.005 ) | `87520` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `51370107.0` <br>( 1.0x ) | `316652` <br>( 1.005 ) | `87520` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `51370107.0` <br>( 1.0x ) | `316652` <br>( 1.005 ) | `87520` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `51370107.0` <br>( 1.0x ) | `316652` <br>( 1.005 ) | `87520` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `22994010.0` <br>( 2.2x ) | `318490` <br>( 1.01 ) | `87520` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `17041350.0` <br>( 3.0x ) | `318490` <br>( 1.01 ) | `87520` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `14757444.0` <br>( 3.5x ) | `318490` <br>( 1.01 ) | `87520` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `13852870.0` <br>( 3.7x ) | `318490` <br>( 1.01 ) | `87520` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `13775790.0` <br>( 3.7x ) | `318490` <br>( 1.01 ) | `87520` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `13777655.0` <br>( 3.7x ) | `318490` <br>( 1.01 ) | `87520` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `53087442.0` <br>( 1.0x ) | `316882` <br>( 1.005 ) | `87520` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `53077069.0` <br>( 1.0x ) | `316592` <br>( 1.004 ) | `87520` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `53077069.0` <br>( 1.0x ) | `316592` <br>( 1.004 ) | `87520` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `53077069.0` <br>( 1.0x ) | `316592` <br>( 1.004 ) | `87520` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `53077069.0` <br>( 1.0x ) | `316592` <br>( 1.004 ) | `87520` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `53077069.0` <br>( 1.0x ) | `316592` <br>( 1.004 ) | `87520` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-26-TVM-GCC-Os-spike_rv64.csv) to download the raw files for this benchmark.