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
| `174698646` <br>( 1.0x ) | `132407` <br>( 1.0 ) | `36204` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `174698646` <br>( 1.0x ) | `132413` <br>( 1.0 ) | `36204` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `174698646` <br>( 1.0x ) | `132413` <br>( 1.0 ) | `36204` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | Loop+SLP |
| `174698646` <br>( 1.0x ) | `132413` <br>( 1.0 ) | `36204` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | Loop+SLP |
| `174698646` <br>( 1.0x ) | `132413` <br>( 1.0 ) | `36204` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `174698646` <br>( **Base** ) | `132413` <br>( **Base** ) | `36204` <br>( **Base** ) | 2048 | TFLM | Reference | RV32GCV | Loop+SLP |
| `174698646` <br>( 1.0x ) | `132413` <br>( 1.0 ) | `36204` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `157549999` <br>( 1.1x ) | `144774` <br>( 1.093 ) | `36148` <br>( 0.998 ) | 0 | TFLM | Reference | RV32GCP | - |
| `16643398` <br>( 10.5x ) | `150310` <br>( 1.135 ) | `36212` <br>( 1.0 ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `16643398` <br>( 10.5x ) | `150312` <br>( 1.135 ) | `36212` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16643398` <br>( 10.5x ) | `150312` <br>( 1.135 ) | `36212` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16643398` <br>( 10.5x ) | `150312` <br>( 1.135 ) | `36212` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16643398` <br>( 10.5x ) | `150312` <br>( 1.135 ) | `36212` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16643398` <br>( 10.5x ) | `150312` <br>( 1.135 ) | `36212` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16643398` <br>( 10.5x ) | `150312` <br>( 1.135 ) | `36212` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `4101711` <br>( 42.6x ) | `151494` <br>( 1.144 ) | `36212` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `2833655` <br>( 61.7x ) | `151494` <br>( 1.144 ) | `36212` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | - |
| `2144967` <br>( 81.4x ) | `151494` <br>( 1.144 ) | `36212` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | - |
| `2103255` <br>( 83.1x ) | `151494` <br>( 1.144 ) | `36212` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `2103255` <br>( 83.1x ) | `151494` <br>( 1.144 ) | `36212` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | - |
| `2106644` <br>( 82.9x ) | `151494` <br>( 1.144 ) | `36212` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |
| `13496938` <br>( 12.9x ) | `161878` <br>( 1.223 ) | `36156` <br>( 0.999 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `15938355` <br>( 11.0x ) | `164150` <br>( 1.24 ) | `36156` <br>( 0.999 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `745801113` <br>( 1.0x ) | `172997` <br>( 1.0 ) | `68968` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `745801113` <br>( 1.0x ) | `173013` <br>( 1.0 ) | `68968` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `745801113` <br>( 1.0x ) | `173013` <br>( 1.0 ) | `68968` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | Loop+SLP |
| `745801113` <br>( 1.0x ) | `173013` <br>( 1.0 ) | `68968` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | Loop+SLP |
| `745801113` <br>( 1.0x ) | `173013` <br>( 1.0 ) | `68968` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `745801113` <br>( **Base** ) | `173013` <br>( **Base** ) | `68968` <br>( **Base** ) | 2048 | TFLM | Reference | RV32GCV | Loop+SLP |
| `745801113` <br>( 1.0x ) | `173013` <br>( 1.0 ) | `68968` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `697912970` <br>( 1.1x ) | `185266` <br>( 1.071 ) | `68912` <br>( 0.999 ) | 0 | TFLM | Reference | RV32GCP | - |
| `80991569` <br>( 9.2x ) | `184814` <br>( 1.068 ) | `68960` <br>( 1.0 ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `80992072` <br>( 9.2x ) | `184842` <br>( 1.068 ) | `68960` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `80992072` <br>( 9.2x ) | `184842` <br>( 1.068 ) | `68960` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `80992072` <br>( 9.2x ) | `184842` <br>( 1.068 ) | `68960` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `80992072` <br>( 9.2x ) | `184842` <br>( 1.068 ) | `68960` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `80992072` <br>( 9.2x ) | `184842` <br>( 1.068 ) | `68960` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `80992072` <br>( 9.2x ) | `184842` <br>( 1.068 ) | `68960` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `15465187` <br>( 48.2x ) | `186830` <br>( 1.08 ) | `68960` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `9778179` <br>( 76.3x ) | `186830` <br>( 1.08 ) | `68960` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | - |
| `7184531` <br>( 103.8x ) | `186830` <br>( 1.08 ) | `68960` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | - |
| `5919011` <br>( 126.0x ) | `186830` <br>( 1.08 ) | `68960` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `4977320` <br>( 149.8x ) | `186830` <br>( 1.08 ) | `68960` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | - |
| `4726793` <br>( 157.8x ) | `186830` <br>( 1.08 ) | `68960` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |
| `62967943` <br>( 11.8x ) | `196482` <br>( 1.136 ) | `68904` <br>( 0.999 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `68428908` <br>( 10.9x ) | `199348` <br>( 1.152 ) | `68904` <br>( 0.999 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `3094956` <br>( 1.0x ) | `333908` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `3094956` <br>( 1.0x ) | `333914` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3094956` <br>( 1.0x ) | `333914` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3094956` <br>( 1.0x ) | `333914` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3094956` <br>( 1.0x ) | `333914` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3094956` <br>( **Base** ) | `333914` <br>( **Base** ) | `19432` <br>( **Base** ) | 2048 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3094956` <br>( 1.0x ) | `333914` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3097895` <br>( 1.0x ) | `346264` <br>( 1.037 ) | `19380` <br>( 0.997 ) | 0 | TFLM | Reference | RV32GCP | - |
| `1766045` <br>( 1.8x ) | `337088` <br>( 1.01 ) | `19432` <br>( 1.0 ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `1766045` <br>( 1.8x ) | `337090` <br>( 1.01 ) | `19432` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1766045` <br>( 1.8x ) | `337090` <br>( 1.01 ) | `19432` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1766045` <br>( 1.8x ) | `337090` <br>( 1.01 ) | `19432` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1766045` <br>( 1.8x ) | `337090` <br>( 1.01 ) | `19432` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1766045` <br>( 1.8x ) | `337090` <br>( 1.01 ) | `19432` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1766045` <br>( 1.8x ) | `337090` <br>( 1.01 ) | `19432` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `572845` <br>( 5.4x ) | `338002` <br>( 1.012 ) | `19432` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `454477` <br>( 6.8x ) | `338002` <br>( 1.012 ) | `19432` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | - |
| `395293` <br>( 7.8x ) | `338002` <br>( 1.012 ) | `19432` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | - |
| `366037` <br>( 8.5x ) | `338002` <br>( 1.012 ) | `19432` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `362353` <br>( 8.5x ) | `338002` <br>( 1.012 ) | `19432` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | - |
| `360469` <br>( 8.6x ) | `338002` <br>( 1.012 ) | `19432` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |
| `1602465` <br>( 1.9x ) | `349230` <br>( 1.046 ) | `19380` <br>( 0.997 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `948713` <br>( 3.3x ) | `350820` <br>( 1.051 ) | `19380` <br>( 0.997 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `495266208` <br>( 1.0x ) | `406111` <br>( 1.0 ) | `134520` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `495266207` <br>( 1.0x ) | `406117` <br>( 1.0 ) | `134520` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `495266207` <br>( 1.0x ) | `406117` <br>( 1.0 ) | `134520` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | Loop+SLP |
| `495266207` <br>( 1.0x ) | `406117` <br>( 1.0 ) | `134520` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | Loop+SLP |
| `495266207` <br>( 1.0x ) | `406117` <br>( 1.0 ) | `134520` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `495266207` <br>( **Base** ) | `406117` <br>( **Base** ) | `134520` <br>( **Base** ) | 2048 | TFLM | Reference | RV32GCV | Loop+SLP |
| `495266207` <br>( 1.0x ) | `406117` <br>( 1.0 ) | `134520` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `445892345` <br>( 1.1x ) | `418478` <br>( 1.03 ) | `134464` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GCP | - |
| `49672979` <br>( 10.0x ) | `424014` <br>( 1.044 ) | `134528` <br>( 1.0 ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `49672979` <br>( 10.0x ) | `424016` <br>( 1.044 ) | `134528` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49672979` <br>( 10.0x ) | `424016` <br>( 1.044 ) | `134528` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49672979` <br>( 10.0x ) | `424016` <br>( 1.044 ) | `134528` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49672979` <br>( 10.0x ) | `424016` <br>( 1.044 ) | `134528` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49672979` <br>( 10.0x ) | `424016` <br>( 1.044 ) | `134528` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49672979` <br>( 10.0x ) | `424016` <br>( 1.044 ) | `134528` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `13470309` <br>( 36.8x ) | `425198` <br>( 1.047 ) | `134528` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `10141681` <br>( 48.8x ) | `425198` <br>( 1.047 ) | `134528` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | - |
| `8852559` <br>( 55.9x ) | `425198` <br>( 1.047 ) | `134528` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | - |
| `8348060` <br>( 59.3x ) | `425198` <br>( 1.047 ) | `134528` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `8299446` <br>( 59.7x ) | `425198` <br>( 1.047 ) | `134528` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | - |
| `8302835` <br>( 59.7x ) | `425198` <br>( 1.047 ) | `134528` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |
| `40746587` <br>( 12.2x ) | `435582` <br>( 1.073 ) | `134472` <br>( 1.0 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `49175639` <br>( 10.1x ) | `437854` <br>( 1.078 ) | `134472` <br>( 1.0 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |






## Original data

Click [here](Benchmarks-2024-02-26-TFLM-GCC.csv) to download the raw files for this benchmark.