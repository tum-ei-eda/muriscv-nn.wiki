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




## Results (Framework: tflm, Backend: tflmi, Toolchain: gcc)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `174698646` <br>( 0.1x ) | `132407` <br>( 0.879 ) | `36204` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `174698646` <br>( 0.1x ) | `132413` <br>( 0.879 ) | `36204` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `174698646` <br>( 0.1x ) | `132413` <br>( 0.879 ) | `36204` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `157549999` <br>( 0.1x ) | `144774` <br>( 0.961 ) | `36148` <br>( 0.998 ) | 0 | TFLM | Reference | RV32GCP | - |
| `16643414` <br>( **Base** ) | `150578` <br>( **Base** ) | `36212` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `16643414` <br>( 1.0x ) | `150584` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16643414` <br>( 1.0x ) | `150584` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `6995715` <br>( 2.4x ) | `151102` <br>( 1.003 ) | `36212` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `2565027` <br>( 6.5x ) | `151102` <br>( 1.003 ) | `36212` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `13496950` <br>( 1.2x ) | `162164` <br>( 1.077 ) | `36156` <br>( 0.998 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `15933233` <br>( 1.0x ) | `164564` <br>( 1.093 ) | `36156` <br>( 0.998 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `745801113` <br>( 0.1x ) | `172997` <br>( 0.935 ) | `68968` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `745801113` <br>( 0.1x ) | `173013` <br>( 0.935 ) | `68968` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `745801113` <br>( 0.1x ) | `173013` <br>( 0.935 ) | `68968` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `697912970` <br>( 0.1x ) | `185266` <br>( 1.001 ) | `68912` <br>( 0.999 ) | 0 | TFLM | Reference | RV32GCP | - |
| `80992847` <br>( **Base** ) | `185078` <br>( **Base** ) | `68960` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `80992847` <br>( 1.0x ) | `185110` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `80992847` <br>( 1.0x ) | `185110` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `29958029` <br>( 2.7x ) | `186434` <br>( 1.007 ) | `68960` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `8345189` <br>( 9.7x ) | `186434` <br>( 1.007 ) | `68960` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `62969349` <br>( 1.3x ) | `196768` <br>( 1.063 ) | `68904` <br>( 0.999 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `68428919` <br>( 1.2x ) | `199762` <br>( 1.079 ) | `68904` <br>( 0.999 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `3094956` <br>( 0.6x ) | `333908` <br>( 0.989 ) | `19432` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `3094956` <br>( 0.6x ) | `333914` <br>( 0.989 ) | `19432` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3094956` <br>( 0.6x ) | `333914` <br>( 0.989 ) | `19432` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3097895` <br>( 0.6x ) | `346264` <br>( 1.026 ) | `19380` <br>( 0.997 ) | 0 | TFLM | Reference | RV32GCP | - |
| `1969300` <br>( **Base** ) | `337550` <br>( **Base** ) | `19432` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `1969300` <br>( 1.0x ) | `337556` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1969300` <br>( 1.0x ) | `337556` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `608151` <br>( 3.2x ) | `337804` <br>( 1.001 ) | `19432` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `428279` <br>( 4.6x ) | `337804` <br>( 1.001 ) | `19432` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `1873278` <br>( 1.1x ) | `349712` <br>( 1.036 ) | `19380` <br>( 0.997 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `942627` <br>( 2.1x ) | `351430` <br>( 1.041 ) | `19380` <br>( 0.997 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `495266208` <br>( 0.1x ) | `406111` <br>( 0.957 ) | `134520` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `495266207` <br>( 0.1x ) | `406117` <br>( 0.957 ) | `134520` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `495266207` <br>( 0.1x ) | `406117` <br>( 0.957 ) | `134520` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `445892345` <br>( 0.1x ) | `418478` <br>( 0.986 ) | `134464` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GCP | - |
| `49673130` <br>( **Base** ) | `424282` <br>( **Base** ) | `134528` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `49673130` <br>( 1.0x ) | `424288` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49673130` <br>( 1.0x ) | `424288` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `21934482` <br>( 2.3x ) | `424806` <br>( 1.001 ) | `134528` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `10505033` <br>( 4.7x ) | `424806` <br>( 1.001 ) | `134528` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `40746534` <br>( 1.2x ) | `435868` <br>( 1.027 ) | `134472` <br>( 1.0 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `49175307` <br>( 1.0x ) | `438268` <br>( 1.033 ) | `134472` <br>( 1.0 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |






## Original data

Click [here](Benchmarks-2024-02-20-TFLM-GCC.csv) to download the raw files for this benchmark.