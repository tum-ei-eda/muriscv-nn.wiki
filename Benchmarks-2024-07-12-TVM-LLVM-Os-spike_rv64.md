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

- MLonMCU : main


- TVM :  Nightly Pre-Build


- Spike : 0bc176b3fca43560b9e8586cdbc41cfde073e17a
- Spike PK : 7e9b671c0415dfd7b562ac934feb9380075d4aa2



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes





## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm, Flags: -Os)

<a name="20240712-tvm-tvmaot-llvm-os-spikerv64-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `28357073` <br>( 0.6x ) | `103786` <br>( 1.213 ) | `61424` <br>( 2.918 ) | 128 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `24010382` <br>( 0.7x ) | `98840` <br>( 1.155 ) | `61344` <br>( 2.914 ) | 128 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `12717679` <br>( 1.2x ) | `98560` <br>( 1.152 ) | `53216` <br>( 2.528 ) | 128 |  NCHW | TVM | Autotuned | RV64GC | 0 | - |
| `24005350` <br>( 0.7x ) | `98922` <br>( 1.156 ) | `61344` <br>( 2.914 ) | 128 |  NHWC | TVM | Autotuned | RV64GC | 0 | - |
| `5896638` <br>( 2.7x ) | `102836` <br>( 1.202 ) | `61352` <br>( 2.915 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `9587844` <br>( 1.6x ) | `99950` <br>( 1.168 ) | `61344` <br>( 2.914 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `4906303` <br>( 3.2x ) | `100862` <br>( 1.179 ) | `53184` <br>( 2.527 ) | 128 |  NCHW | TVM | Autotuned | RV64GCV | 0 | Loop+SLP |
| `9585953` <br>( 1.6x ) | `100850` <br>( 1.178 ) | `61344` <br>( 2.914 ) | 128 |  NHWC | TVM | Autotuned | RV64GCV | 0 | Loop+SLP |
| `15710527` <br>( **Base** ) | `85584` <br>( **Base** ) | `21048` <br>( **Base** ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `7141242` <br>( 2.2x ) | `88730` <br>( 1.037 ) | `21048` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `6022687` <br>( 2.6x ) | `86064` <br>( 1.006 ) | `25512` <br>( 1.212 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |


<a name="20240712-tvm-tvmaot-llvm-os-spikerv64-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `123431323` <br>( 0.5x ) | `211828` <br>( 1.592 ) | `110272` <br>( 1.922 ) | 128 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `100170024` <br>( 0.6x ) | `205050` <br>( 1.541 ) | `110272` <br>( 1.922 ) | 128 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `50692903` <br>( 1.1x ) | `208804` <br>( 1.569 ) | `94088` <br>( 1.64 ) | 128 |  NCHW | TVM | Autotuned | RV64GC | 0 | - |
| `100165642` <br>( 0.6x ) | `205100` <br>( 1.541 ) | `110272` <br>( 1.922 ) | 128 |  NHWC | TVM | Autotuned | RV64GC | 0 | - |
| `24209704` <br>( 2.3x ) | `211166` <br>( 1.587 ) | `110272` <br>( 1.922 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `35938784` <br>( 1.6x ) | `205972` <br>( 1.548 ) | `110272` <br>( 1.922 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `15455900` <br>( 3.6x ) | `216088` <br>( 1.624 ) | `94088` <br>( 1.64 ) | 128 |  NCHW | TVM | Autotuned | RV64GCV | 0 | Loop+SLP |
| `35936640` <br>( 1.6x ) | `206616` <br>( 1.553 ) | `110272` <br>( 1.922 ) | 128 |  NHWC | TVM | Autotuned | RV64GCV | 0 | Loop+SLP |
| `55736887` <br>( **Base** ) | `133084` <br>( **Base** ) | `57368` <br>( **Base** ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `25746948` <br>( 2.2x ) | `137006` <br>( 1.029 ) | `57368` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15251111` <br>( 3.7x ) | `134188` <br>( 1.008 ) | `57368` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |


<a name="20240712-tvm-tvmaot-llvm-os-spikerv64-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `3202167` <br>( 0.5x ) | `577790` <br>( 1.853 ) | `7432` <br>( 1.121 ) | 128 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `3202167` <br>( 0.5x ) | `577790` <br>( 1.853 ) | `7432` <br>( 1.121 ) | 128 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `2274159` <br>( 0.7x ) | `604904` <br>( 1.94 ) | `8744` <br>( 1.318 ) | 128 |  NCHW | TVM | Autotuned | RV64GC | 0 | - |
| `2274159` <br>( 0.7x ) | `604904` <br>( 1.94 ) | `8744` <br>( 1.318 ) | 128 |  NHWC | TVM | Autotuned | RV64GC | 0 | - |
| `1041434` <br>( 1.6x ) | `577068` <br>( 1.851 ) | `7432` <br>( 1.121 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1041434` <br>( 1.6x ) | `577068` <br>( 1.851 ) | `7432` <br>( 1.121 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1435833` <br>( 1.2x ) | `588978` <br>( 1.889 ) | `8744` <br>( 1.318 ) | 128 |  NCHW | TVM | Autotuned | RV64GCV | 0 | Loop+SLP |
| `1435833` <br>( 1.2x ) | `588978` <br>( 1.889 ) | `8744` <br>( 1.318 ) | 128 |  NHWC | TVM | Autotuned | RV64GCV | 0 | Loop+SLP |
| `1662657` <br>( **Base** ) | `311812` <br>( **Base** ) | `6632` <br>( **Base** ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `628312` <br>( 2.6x ) | `312646` <br>( 1.003 ) | `6632` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `621471` <br>( 2.7x ) | `312468` <br>( 1.002 ) | `6632` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |


<a name="20240712-tvm-tvmaot-llvm-os-spikerv64-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `81861381` <br>( 0.5x ) | `535834` <br>( 1.681 ) | `183048` <br>( 2.091 ) | 128 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `69686404` <br>( 0.6x ) | `518196` <br>( 1.625 ) | `182888` <br>( 2.09 ) | 128 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `43981648` <br>( 1.0x ) | `522216` <br>( 1.638 ) | `183056` <br>( 2.092 ) | 128 |  NCHW | TVM | Autotuned | RV64GC | 0 | - |
| `69686407` <br>( 0.6x ) | `518202` <br>( 1.625 ) | `182888` <br>( 2.09 ) | 128 |  NHWC | TVM | Autotuned | RV64GC | 0 | - |
| `18260665` <br>( 2.4x ) | `531230` <br>( 1.666 ) | `182912` <br>( 2.09 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `28859346` <br>( 1.5x ) | `520966` <br>( 1.634 ) | `182888` <br>( 2.09 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `31323822` <br>( 1.4x ) | `538792` <br>( 1.69 ) | `182936` <br>( 2.09 ) | 128 |  NCHW | TVM | Autotuned | RV64GCV | 0 | Loop+SLP |
| `28858085` <br>( 1.5x ) | `521074` <br>( 1.634 ) | `182888` <br>( 2.09 ) | 128 |  NHWC | TVM | Autotuned | RV64GCV | 0 | Loop+SLP |
| `44077978` <br>( **Base** ) | `318804` <br>( **Base** ) | `87520` <br>( **Base** ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `18469687` <br>( 2.4x ) | `322812` <br>( 1.013 ) | `87520` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13478659` <br>( 3.3x ) | `320234` <br>( 1.004 ) | `87520` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |







## Original data

Click [here](Benchmarks-2024-07-12-TVM-LLVM-Os-spike_rv64.csv) to download the raw files for this benchmark.
