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

- TFLM :  main



- Spike : 0bc176b3fca43560b9e8586cdbc41cfde073e17a
- Spike PK : 7e9b671c0415dfd7b562ac934feb9380075d4aa2



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes





## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm, Flags: -Os)


<a name="20240712-tflm-tflmi-llvm-os-spikerv64-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `39726561` <br>( 0.4x ) | `144344` <br>( 0.875 ) | `38368` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GC | 0 | - |
| `31995059` <br>( 0.5x ) | `149314` <br>( 0.905 ) | `38376` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `14707968` <br>( **Base** ) | `164938` <br>( **Base** ) | `38368` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `5814997` <br>( 2.5x ) | `172038` <br>( 1.043 ) | `38376` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `4075836` <br>( 3.6x ) | `165578` <br>( 1.004 ) | `38368` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |


<a name="20240712-tflm-tflmi-llvm-os-spikerv64-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `121121849` <br>( 0.5x ) | `185832` <br>( 0.935 ) | `71136` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GC | 0 | - |
| `57765532` <br>( 1.0x ) | `191734` <br>( 0.965 ) | `71144` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `55740377` <br>( **Base** ) | `198762` <br>( **Base** ) | `71136` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `25745638` <br>( 2.2x ) | `206928` <br>( 1.041 ) | `71144` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15253027` <br>( 3.7x ) | `200146` <br>( 1.007 ) | `71136` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |


<a name="20240712-tflm-tflmi-llvm-os-spikerv64-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2786519` <br>( 0.6x ) | `339238` <br>( 0.988 ) | `21472` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GC | 0 | - |
| `957684` <br>( 1.7x ) | `341466` <br>( 0.994 ) | `21472` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `1638030` <br>( **Base** ) | `343362` <br>( **Base** ) | `21472` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `597658` <br>( 2.7x ) | `346358` <br>( 1.009 ) | `21472` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `585725` <br>( 2.8x ) | `344156` <br>( 1.002 ) | `21472` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |


<a name="20240712-tflm-tflmi-llvm-os-spikerv64-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `104299852` <br>( 0.4x ) | `418098` <br>( 0.953 ) | `136688` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GC | 0 | - |
| `67381214` <br>( 0.7x ) | `423006` <br>( 0.964 ) | `136696` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `43982589` <br>( **Base** ) | `438708` <br>( **Base** ) | `136688` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `18364049` <br>( 2.4x ) | `445746` <br>( 1.016 ) | `136696` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13378250` <br>( 3.3x ) | `439348` <br>( 1.001 ) | `136688` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |







## Original data

Click [here](Benchmarks-2024-07-12-TFLM-LLVM-Os-spike_rv64.csv) to download the raw files for this benchmark.
