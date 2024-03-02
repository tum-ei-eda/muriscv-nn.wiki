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


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `174727949` <br>( 0.1x ) | `132511` <br>( 0.881 ) | `36204` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | False | - |
| `174727949` <br>( 0.1x ) | `132517` <br>( 0.881 ) | `36204` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174727949` <br>( 0.1x ) | `132517` <br>( 0.881 ) | `36204` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174727949` <br>( 0.1x ) | `132517` <br>( 0.881 ) | `36204` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174727949` <br>( 0.1x ) | `132517` <br>( 0.881 ) | `36204` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174727949` <br>( 0.1x ) | `132517` <br>( 0.881 ) | `36204` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174727949` <br>( 0.1x ) | `132517` <br>( 0.881 ) | `36204` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `157574106` <br>( 0.1x ) | `144880` <br>( 0.963 ) | `36148` <br>( 0.998 ) | 0 | TFLM | Reference | RV32GCP | False | - |
| `16660002` <br>( **Base** ) | `150416` <br>( **Base** ) | `36212` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | False | - |
| `16660002` <br>( 1.0x ) | `150418` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660002` <br>( 1.0x ) | `150418` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660002` <br>( 1.0x ) | `150418` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660002` <br>( 1.0x ) | `150418` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660002` <br>( 1.0x ) | `150418` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660002` <br>( 1.0x ) | `150418` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `4118315` <br>( 4.0x ) | `151600` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2850259` <br>( 5.8x ) | `151600` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2161571` <br>( 7.7x ) | `151600` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2119859` <br>( 7.9x ) | `151600` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2119859` <br>( 7.9x ) | `151600` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2123248` <br>( 7.8x ) | `151600` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `13520505` <br>( 1.2x ) | `161982` <br>( 1.077 ) | `36156` <br>( 0.998 ) | 0 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `15963290` <br>( 1.0x ) | `164254` <br>( 1.092 ) | `36156` <br>( 0.998 ) | 0 | muRISCV-NN | Packed | RV32GCP | False | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `745826387` <br>( 0.1x ) | `173101` <br>( 0.936 ) | `68968` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | False | - |
| `745826339` <br>( 0.1x ) | `173117` <br>( 0.936 ) | `68968` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `745826339` <br>( 0.1x ) | `173117` <br>( 0.936 ) | `68968` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `745826339` <br>( 0.1x ) | `173117` <br>( 0.936 ) | `68968` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `745826339` <br>( 0.1x ) | `173117` <br>( 0.936 ) | `68968` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `745826339` <br>( 0.1x ) | `173117` <br>( 0.936 ) | `68968` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `745826339` <br>( 0.1x ) | `173117` <br>( 0.936 ) | `68968` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `697937425` <br>( 0.1x ) | `185370` <br>( 1.002 ) | `68912` <br>( 0.999 ) | 0 | TFLM | Reference | RV32GCP | False | - |
| `81008676` <br>( **Base** ) | `184918` <br>( **Base** ) | `68960` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | False | - |
| `81008676` <br>( 1.0x ) | `184946` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81008676` <br>( 1.0x ) | `184946` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81008676` <br>( 1.0x ) | `184946` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81008676` <br>( 1.0x ) | `184946` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81008676` <br>( 1.0x ) | `184946` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81008676` <br>( 1.0x ) | `184946` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `15481791` <br>( 5.2x ) | `186934` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `9794783` <br>( 8.3x ) | `186934` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `7201135` <br>( 11.2x ) | `186934` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `5935615` <br>( 13.6x ) | `186934` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `4993924` <br>( 16.2x ) | `186934` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `4743397` <br>( 17.1x ) | `186934` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `62984859` <br>( 1.3x ) | `196586` <br>( 1.063 ) | `68904` <br>( 0.999 ) | 0 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `68445967` <br>( 1.2x ) | `199452` <br>( 1.079 ) | `68904` <br>( 0.999 ) | 0 | muRISCV-NN | Packed | RV32GCP | False | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `3106372` <br>( 0.6x ) | `334010` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | False | - |
| `3106372` <br>( 0.6x ) | `334016` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3106372` <br>( 0.6x ) | `334016` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3106372` <br>( 0.6x ) | `334016` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3106372` <br>( 0.6x ) | `334016` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3106372` <br>( 0.6x ) | `334016` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3106372` <br>( 0.6x ) | `334016` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3121275` <br>( 0.6x ) | `346368` <br>( 1.027 ) | `19380` <br>( 0.997 ) | 0 | TFLM | Reference | RV32GCP | False | - |
| `1789729` <br>( **Base** ) | `337190` <br>( **Base** ) | `19432` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | False | - |
| `1789729` <br>( 1.0x ) | `337192` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1789729` <br>( 1.0x ) | `337192` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1789729` <br>( 1.0x ) | `337192` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1789729` <br>( 1.0x ) | `337192` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1789729` <br>( 1.0x ) | `337192` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1789729` <br>( 1.0x ) | `337192` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `584261` <br>( 3.1x ) | `338104` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `465893` <br>( 3.8x ) | `338104` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `406709` <br>( 4.4x ) | `338104` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `377453` <br>( 4.7x ) | `338104` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `373769` <br>( 4.8x ) | `338104` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `371885` <br>( 4.8x ) | `338104` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `1631830` <br>( 1.1x ) | `349334` <br>( 1.036 ) | `19380` <br>( 0.997 ) | 0 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `959437` <br>( 1.9x ) | `350924` <br>( 1.041 ) | `19380` <br>( 0.997 ) | 0 | muRISCV-NN | Packed | RV32GCP | False | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `495297744` <br>( 0.1x ) | `406217` <br>( 0.958 ) | `134520` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | False | - |
| `495297744` <br>( 0.1x ) | `406223` <br>( 0.958 ) | `134520` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `495297744` <br>( 0.1x ) | `406223` <br>( 0.958 ) | `134520` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `495297744` <br>( 0.1x ) | `406223` <br>( 0.958 ) | `134520` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `495297744` <br>( 0.1x ) | `406223` <br>( 0.958 ) | `134520` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `495297744` <br>( 0.1x ) | `406223` <br>( 0.958 ) | `134520` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `495297744` <br>( 0.1x ) | `406223` <br>( 0.958 ) | `134520` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `445917096` <br>( 0.1x ) | `418584` <br>( 0.987 ) | `134464` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GCP | False | - |
| `49689783` <br>( **Base** ) | `424120` <br>( **Base** ) | `134528` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | False | - |
| `49689783` <br>( 1.0x ) | `424122` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49689783` <br>( 1.0x ) | `424122` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49689783` <br>( 1.0x ) | `424122` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49689783` <br>( 1.0x ) | `424122` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49689783` <br>( 1.0x ) | `424122` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49689783` <br>( 1.0x ) | `424122` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `13486964` <br>( 3.7x ) | `425304` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `10158336` <br>( 4.9x ) | `425304` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `8869214` <br>( 5.6x ) | `425304` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `8364715` <br>( 5.9x ) | `425304` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `8316101` <br>( 6.0x ) | `425304` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `8319490` <br>( 6.0x ) | `425304` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `40770787` <br>( 1.2x ) | `435688` <br>( 1.027 ) | `134472` <br>( 1.0 ) | 0 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `49192784` <br>( 1.0x ) | `437960` <br>( 1.033 ) | `134472` <br>( 1.0 ) | 0 | muRISCV-NN | Packed | RV32GCP | False | - |







## Original data

Click [here](Benchmarks-2024-03-02-TFLM-GCC-Os.csv) to download the raw files for this benchmark.