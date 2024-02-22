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
| `174698646` <br>( 0.1x ) | `132407` <br>( 0.878 ) | `36204` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `174698646` <br>( 0.1x ) | `132413` <br>( 0.878 ) | `36204` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `174698646` <br>( 0.1x ) | `132413` <br>( 0.878 ) | `36204` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `174698646` <br>( 0.1x ) | `132413` <br>( 0.878 ) | `36204` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `157549999` <br>( 0.1x ) | `144774` <br>( 0.96 ) | `36148` <br>( 0.998 ) | 0 | TFLM | Reference | RV32GCP | - |
| `16643408` <br>( **Base** ) | `150730` <br>( **Base** ) | `36212` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `16643408` <br>( 1.0x ) | `150736` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16643408` <br>( 1.0x ) | `150736` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16643408` <br>( 1.0x ) | `150736` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `4519571` <br>( 3.7x ) | `151794` <br>( 1.007 ) | `36212` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `2410011` <br>( 6.9x ) | `151794` <br>( 1.007 ) | `36212` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `2413400` <br>( 6.9x ) | `151794` <br>( 1.007 ) | `36212` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |
| `13496949` <br>( 1.2x ) | `162294` <br>( 1.077 ) | `36156` <br>( 0.998 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `15933233` <br>( 1.0x ) | `164564` <br>( 1.092 ) | `36156` <br>( 0.998 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `745801113` <br>( 0.1x ) | `172997` <br>( 0.934 ) | `68968` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `745801113` <br>( 0.1x ) | `173013` <br>( 0.934 ) | `68968` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `745801113` <br>( 0.1x ) | `173013` <br>( 0.934 ) | `68968` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `745801113` <br>( 0.1x ) | `173013` <br>( 0.934 ) | `68968` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `697912970` <br>( 0.1x ) | `185266` <br>( 1.0 ) | `68912` <br>( 0.999 ) | 0 | TFLM | Reference | RV32GCP | - |
| `80992082` <br>( **Base** ) | `185230` <br>( **Base** ) | `68960` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `80992082` <br>( 1.0x ) | `185262` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `80992082` <br>( 1.0x ) | `185262` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `80992082` <br>( 1.0x ) | `185262` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16827198` <br>( 4.8x ) | `187126` <br>( 1.01 ) | `68960` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `6662526` <br>( 12.2x ) | `187126` <br>( 1.01 ) | `68960` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `5392484` <br>( 15.0x ) | `187126` <br>( 1.01 ) | `68960` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |
| `62967673` <br>( 1.3x ) | `196896` <br>( 1.063 ) | `68904` <br>( 0.999 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `68428919` <br>( 1.2x ) | `199762` <br>( 1.078 ) | `68904` <br>( 0.999 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `3094956` <br>( 0.6x ) | `333908` <br>( 0.989 ) | `19432` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `3094956` <br>( 0.6x ) | `333914` <br>( 0.989 ) | `19432` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3094956` <br>( 0.6x ) | `333914` <br>( 0.989 ) | `19432` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3094956` <br>( 0.6x ) | `333914` <br>( 0.989 ) | `19432` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3097895` <br>( 0.6x ) | `346264` <br>( 1.025 ) | `19380` <br>( 0.997 ) | 0 | TFLM | Reference | RV32GCP | - |
| `1766145` <br>( **Base** ) | `337704` <br>( **Base** ) | `19432` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `1766145` <br>( 1.0x ) | `337710` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1766145` <br>( 1.0x ) | `337710` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1766145` <br>( 1.0x ) | `337710` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `572955` <br>( 3.1x ) | `338498` <br>( 1.002 ) | `19432` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `366147` <br>( 4.8x ) | `338498` <br>( 1.002 ) | `19432` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `360579` <br>( 4.9x ) | `338498` <br>( 1.002 ) | `19432` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |
| `1602575` <br>( 1.1x ) | `349840` <br>( 1.036 ) | `19380` <br>( 0.997 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `942627` <br>( 1.9x ) | `351430` <br>( 1.041 ) | `19380` <br>( 0.997 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `495266208` <br>( 0.1x ) | `406111` <br>( 0.957 ) | `134520` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `495266207` <br>( 0.1x ) | `406117` <br>( 0.957 ) | `134520` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `495266207` <br>( 0.1x ) | `406117` <br>( 0.957 ) | `134520` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `495266207` <br>( 0.1x ) | `406117` <br>( 0.957 ) | `134520` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `445892345` <br>( 0.1x ) | `418478` <br>( 0.986 ) | `134464` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GCP | - |
| `49673166` <br>( **Base** ) | `424434` <br>( **Base** ) | `134528` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `49673166` <br>( 1.0x ) | `424440` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49673166` <br>( 1.0x ) | `424440` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49673166` <br>( 1.0x ) | `424440` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14864594` <br>( 3.3x ) | `425498` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `9450505` <br>( 5.3x ) | `425498` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `9403232` <br>( 5.3x ) | `425498` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |
| `40746574` <br>( 1.2x ) | `435998` <br>( 1.027 ) | `134472` <br>( 1.0 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `49175307` <br>( 1.0x ) | `438268` <br>( 1.033 ) | `134472` <br>( 1.0 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |






## Original data

Click [here](Benchmarks-2024-02-22-TFLM-GCC.csv) to download the raw files for this benchmark.