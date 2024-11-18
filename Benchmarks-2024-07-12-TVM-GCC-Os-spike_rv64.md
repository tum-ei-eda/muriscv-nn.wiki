## Setup

### Simulator


- Spike ([`riscv-isa-sim `](https://github.com/riscv-software-src/riscv-isa-sim)) (ISS, CPI=1)


### Toolchains


- RISC-V GCC:
  - **Scalar:** TODO: version & url
  - **Vector:** TODO: version & url
  - **Packed:** Self compiled using patches found in https://github.com/riscv-collab/riscv-gcc/pull/258 and https://github.com/riscvarchive/riscv-binutils-gdb/pull/257



### Models


- [MLPerfTiny](https://github.com/mlcommons/tiny) Benchmark

- TODO: others!

### Package Versions

- MLonMCU : main


- TVM :  Nightly Pre-Build


- Spike : 0bc176b3fca43560b9e8586cdbc41cfde073e17a
- Spike PK : 7e9b671c0415dfd7b562ac934feb9380075d4aa2



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes





## Results (Framework: tvm, Backend: tvmaot, Toolchain: gcc, Flags: -Os)


<a name="20240712-tvm-tvmaot-gcc-os-spikerv64-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `28221379` <br>( 0.7x ) | `103616` <br>( 1.268 ) | `61392` <br>( 2.912 ) | 128 |  NCHW | TVM | Fallback | RV64GC | False | - |
| `31790880` <br>( 0.6x ) | `97562` <br>( 1.194 ) | `61392` <br>( 2.912 ) | 128 |  NHWC | TVM | Fallback | RV64GC | False | - |
| `14059913` <br>( 1.3x ) | `97110` <br>( 1.188 ) | `53224` <br>( 2.525 ) | 128 |  NCHW | TVM | Autotuned | RV64GC | False | - |
| `31786538` <br>( 0.6x ) | `97742` <br>( 1.196 ) | `61392` <br>( 2.912 ) | 128 |  NHWC | TVM | Autotuned | RV64GC | False | - |
| `28254733` <br>( 0.7x ) | `103654` <br>( 1.268 ) | `61392` <br>( 2.912 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | False | Loop+SLP |
| `31790876` <br>( 0.6x ) | `97562` <br>( 1.194 ) | `61392` <br>( 2.912 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | False | Loop+SLP |
| `14059909` <br>( 1.3x ) | `97110` <br>( 1.188 ) | `53224` <br>( 2.525 ) | 128 |  NCHW | TVM | Autotuned | RV64GCV | False | Loop+SLP |
| `31786534` <br>( 0.6x ) | `97742` <br>( 1.196 ) | `61392` <br>( 2.912 ) | 128 |  NHWC | TVM | Autotuned | RV64GCV | False | Loop+SLP |
| `18611278` <br>( **Base** ) | `81728` <br>( **Base** ) | `21080` <br>( **Base** ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GC | False | - |
| `18611278` <br>( 1.0x ) | `81730` <br>( 1.0 ) | `21080` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | False | Loop+SLP |
| `5960146` <br>( 3.1x ) | `82442` <br>( 1.009 ) | `25544` <br>( 1.212 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | False | - |


<a name="20240712-tvm-tvmaot-gcc-os-spikerv64-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `130951668` <br>( 0.7x ) | `212978` <br>( 1.637 ) | `110304` <br>( 1.922 ) | 128 |  NCHW | TVM | Fallback | RV64GC | False | - |
| `129273687` <br>( 0.7x ) | `203592` <br>( 1.564 ) | `110304` <br>( 1.922 ) | 128 |  NHWC | TVM | Fallback | RV64GC | False | - |
| `55911290` <br>( 1.6x ) | `207274` <br>( 1.593 ) | `94120` <br>( 1.64 ) | 128 |  NCHW | TVM | Autotuned | RV64GC | False | - |
| `129269969` <br>( 0.7x ) | `203742` <br>( 1.566 ) | `110304` <br>( 1.922 ) | 128 |  NHWC | TVM | Autotuned | RV64GC | False | - |
| `130924269` <br>( 0.7x ) | `212966` <br>( 1.636 ) | `110304` <br>( 1.922 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | False | Loop+SLP |
| `129273681` <br>( 0.7x ) | `203594` <br>( 1.564 ) | `110304` <br>( 1.922 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | False | Loop+SLP |
| `55911284` <br>( 1.6x ) | `207280` <br>( 1.593 ) | `94120` <br>( 1.64 ) | 128 |  NCHW | TVM | Autotuned | RV64GCV | False | Loop+SLP |
| `129269963` <br>( 0.7x ) | `203744` <br>( 1.566 ) | `110304` <br>( 1.922 ) | 128 |  NHWC | TVM | Autotuned | RV64GCV | False | Loop+SLP |
| `88726729` <br>( **Base** ) | `130142` <br>( **Base** ) | `57384` <br>( **Base** ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GC | False | - |
| `88726729` <br>( 1.0x ) | `130142` <br>( 1.0 ) | `57384` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | False | Loop+SLP |
| `15638544` <br>( 5.7x ) | `131354` <br>( 1.009 ) | `57384` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | False | - |


<a name="20240712-tvm-tvmaot-gcc-os-spikerv64-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `3132537` <br>( 0.6x ) | `576066` <br>( 1.853 ) | `7440` <br>( 1.12 ) | 128 |  NCHW | TVM | Fallback | RV64GC | False | - |
| `3132537` <br>( 0.6x ) | `576066` <br>( 1.853 ) | `7440` <br>( 1.12 ) | 128 |  NHWC | TVM | Fallback | RV64GC | False | - |
| `2580611` <br>( 0.8x ) | `612998` <br>( 1.972 ) | `8752` <br>( 1.318 ) | 128 |  NCHW | TVM | Autotuned | RV64GC | False | - |
| `2580611` <br>( 0.8x ) | `612998` <br>( 1.972 ) | `8752` <br>( 1.318 ) | 128 |  NHWC | TVM | Autotuned | RV64GC | False | - |
| `3132537` <br>( 0.6x ) | `576070` <br>( 1.853 ) | `7440` <br>( 1.12 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | False | Loop+SLP |
| `3132537` <br>( 0.6x ) | `576070` <br>( 1.853 ) | `7440` <br>( 1.12 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | False | Loop+SLP |
| `2580611` <br>( 0.8x ) | `612998` <br>( 1.972 ) | `8752` <br>( 1.318 ) | 128 |  NCHW | TVM | Autotuned | RV64GCV | False | Loop+SLP |
| `2580611` <br>( 0.8x ) | `612998` <br>( 1.972 ) | `8752` <br>( 1.318 ) | 128 |  NHWC | TVM | Autotuned | RV64GCV | False | Loop+SLP |
| `1989922` <br>( **Base** ) | `310838` <br>( **Base** ) | `6640` <br>( **Base** ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GC | False | - |
| `1989922` <br>( 1.0x ) | `310838` <br>( 1.0 ) | `6640` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | False | Loop+SLP |
| `626252` <br>( 3.2x ) | `311126` <br>( 1.001 ) | `6640` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | False | - |


<a name="20240712-tvm-tvmaot-gcc-os-spikerv64-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `82293698` <br>( 0.7x ) | `536764` <br>( 1.706 ) | `182912` <br>( 2.09 ) | 128 |  NCHW | TVM | Fallback | RV64GC | False | - |
| `89548654` <br>( 0.6x ) | `516256` <br>( 1.641 ) | `182912` <br>( 2.09 ) | 128 |  NHWC | TVM | Fallback | RV64GC | False | - |
| `48170963` <br>( 1.2x ) | `518604` <br>( 1.648 ) | `182912` <br>( 2.09 ) | 128 |  NCHW | TVM | Autotuned | RV64GC | False | - |
| `89548657` <br>( 0.6x ) | `516268` <br>( 1.641 ) | `182912` <br>( 2.09 ) | 128 |  NHWC | TVM | Autotuned | RV64GC | False | - |
| `82344705` <br>( 0.7x ) | `536804` <br>( 1.706 ) | `182912` <br>( 2.09 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | False | Loop+SLP |
| `89548654` <br>( 0.6x ) | `516256` <br>( 1.641 ) | `182912` <br>( 2.09 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | False | Loop+SLP |
| `48168095` <br>( 1.2x ) | `518596` <br>( 1.648 ) | `182912` <br>( 2.09 ) | 128 |  NCHW | TVM | Autotuned | RV64GCV | False | Loop+SLP |
| `89548657` <br>( 0.6x ) | `516268` <br>( 1.641 ) | `182912` <br>( 2.09 ) | 128 |  NHWC | TVM | Autotuned | RV64GCV | False | Loop+SLP |
| `55502755` <br>( **Base** ) | `314632` <br>( **Base** ) | `87528` <br>( **Base** ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GC | False | - |
| `55502755` <br>( 1.0x ) | `314634` <br>( 1.0 ) | `87528` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | False | Loop+SLP |
| `13988725` <br>( 4.0x ) | `315612` <br>( 1.003 ) | `87528` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | False | - |







## Original data

Click [here](Benchmarks-2024-07-12-TVM-GCC-Os-spike_rv64.csv) to download the raw files for this benchmark.
