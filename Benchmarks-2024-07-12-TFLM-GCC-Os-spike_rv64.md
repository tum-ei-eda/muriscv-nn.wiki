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

- TFLM :  main



- Spike : 0bc176b3fca43560b9e8586cdbc41cfde073e17a
- Spike PK : 7e9b671c0415dfd7b562ac934feb9380075d4aa2



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes





## Results (Framework: tflm, Backend: tflmi, Toolchain: gcc, Flags: -Os)


<a name="20240712-tflm-tflmi-gcc-os-spikerv64-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `165492824` <br>( 0.1x ) | `129999` <br>( 0.873 ) | `38440` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GC | False | - |
| `165492824` <br>( 0.1x ) | `130001` <br>( 0.873 ) | `38440` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | False | Loop+SLP |
| `18671271` <br>( **Base** ) | `148942` <br>( **Base** ) | `38448` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV64GC | False | - |
| `18660337` <br>( 1.0x ) | `149766` <br>( 1.006 ) | `38448` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | False | Loop+SLP |
| `4180366` <br>( 4.5x ) | `149752` <br>( 1.005 ) | `38448` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | False | - |


<a name="20240712-tflm-tflmi-gcc-os-spikerv64-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `696993700` <br>( 0.1x ) | `170559` <br>( 0.935 ) | `71208` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GC | False | - |
| `696993700` <br>( 0.1x ) | `170553` <br>( 0.935 ) | `71208` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | False | Loop+SLP |
| `88730172` <br>( **Base** ) | `182496` <br>( **Base** ) | `71192` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV64GC | False | - |
| `88730480` <br>( 1.0x ) | `183048` <br>( 1.003 ) | `71192` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | False | Loop+SLP |
| `15625959` <br>( 5.7x ) | `184270` <br>( 1.01 ) | `71192` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | False | - |


<a name="20240712-tflm-tflmi-gcc-os-spikerv64-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `3877122` <br>( 0.5x ) | `330846` <br>( 0.99 ) | `21528` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GC | False | - |
| `3877122` <br>( 0.5x ) | `330838` <br>( 0.99 ) | `21528` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | False | Loop+SLP |
| `1948153` <br>( **Base** ) | `334342` <br>( **Base** ) | `21528` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV64GC | False | - |
| `1948206` <br>( 1.0x ) | `334360` <br>( 1.0 ) | `21528` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | False | Loop+SLP |
| `589615` <br>( 3.3x ) | `335070` <br>( 1.002 ) | `21528` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | False | - |


<a name="20240712-tflm-tflmi-gcc-os-spikerv64-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `466676303` <br>( 0.1x ) | `403713` <br>( 0.955 ) | `136760` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GC | False | - |
| `466676303` <br>( 0.1x ) | `403715` <br>( 0.955 ) | `136760` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | False | Loop+SLP |
| `55403045` <br>( **Base** ) | `422656` <br>( **Base** ) | `136768` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV64GC | False | - |
| `55404653` <br>( 1.0x ) | `423480` <br>( 1.002 ) | `136768` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | False | Loop+SLP |
| `13885455` <br>( 4.0x ) | `423466` <br>( 1.002 ) | `136768` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | False | - |







## Original data

Click [here](Benchmarks-2024-07-12-TFLM-GCC-Os-spike_rv64.csv) to download the raw files for this benchmark.
