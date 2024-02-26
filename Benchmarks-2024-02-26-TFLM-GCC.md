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
| `174698646` <br>( 0.1x ) | `132407` <br>( 0.881 ) | `36204` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `174698646` <br>( 0.1x ) | `132413` <br>( 0.881 ) | `36204` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `174698646` <br>( 0.1x ) | `132413` <br>( 0.881 ) | `36204` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | Loop+SLP |
| `174698646` <br>( 0.1x ) | `132413` <br>( 0.881 ) | `36204` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | Loop+SLP |
| `174698646` <br>( 0.1x ) | `132413` <br>( 0.881 ) | `36204` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `174698646` <br>( 0.1x ) | `132413` <br>( 0.881 ) | `36204` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | Loop+SLP |
| `174698646` <br>( 0.1x ) | `132413` <br>( 0.881 ) | `36204` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `157549999` <br>( 0.1x ) | `144774` <br>( 0.963 ) | `36148` <br>( 0.998 ) | 0 | TFLM | Reference | RV32GCP | - |
| `16643398` <br>( **Base** ) | `150310` <br>( **Base** ) | `36212` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `16643398` <br>( 1.0x ) | `150312` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16643398` <br>( 1.0x ) | `150312` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16643398` <br>( 1.0x ) | `150312` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16643398` <br>( 1.0x ) | `150312` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16643398` <br>( 1.0x ) | `150312` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16643398` <br>( 1.0x ) | `150312` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `4101711` <br>( 4.1x ) | `151494` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `2833655` <br>( 5.9x ) | `151494` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | - |
| `2144967` <br>( 7.8x ) | `151494` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | - |
| `2103255` <br>( 7.9x ) | `151494` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `2103255` <br>( 7.9x ) | `151494` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | - |
| `2106644` <br>( 7.9x ) | `151494` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |
| `13496938` <br>( 1.2x ) | `161878` <br>( 1.077 ) | `36156` <br>( 0.998 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `15938355` <br>( 1.0x ) | `164150` <br>( 1.092 ) | `36156` <br>( 0.998 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `745801113` <br>( 0.1x ) | `172997` <br>( 0.936 ) | `68968` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `745801113` <br>( 0.1x ) | `173013` <br>( 0.936 ) | `68968` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `745801113` <br>( 0.1x ) | `173013` <br>( 0.936 ) | `68968` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | Loop+SLP |
| `745801113` <br>( 0.1x ) | `173013` <br>( 0.936 ) | `68968` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | Loop+SLP |
| `745801113` <br>( 0.1x ) | `173013` <br>( 0.936 ) | `68968` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `745801113` <br>( 0.1x ) | `173013` <br>( 0.936 ) | `68968` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | Loop+SLP |
| `745801113` <br>( 0.1x ) | `173013` <br>( 0.936 ) | `68968` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `697912970` <br>( 0.1x ) | `185266` <br>( 1.002 ) | `68912` <br>( 0.999 ) | 0 | TFLM | Reference | RV32GCP | - |
| `80991569` <br>( **Base** ) | `184814` <br>( **Base** ) | `68960` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `80992072` <br>( 1.0x ) | `184842` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `80992072` <br>( 1.0x ) | `184842` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `80992072` <br>( 1.0x ) | `184842` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `80992072` <br>( 1.0x ) | `184842` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `80992072` <br>( 1.0x ) | `184842` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `80992072` <br>( 1.0x ) | `184842` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `15465187` <br>( 5.2x ) | `186830` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `9778179` <br>( 8.3x ) | `186830` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | - |
| `7184531` <br>( 11.3x ) | `186830` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | - |
| `5919011` <br>( 13.7x ) | `186830` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `4977320` <br>( 16.3x ) | `186830` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | - |
| `4726793` <br>( 17.1x ) | `186830` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |
| `62967943` <br>( 1.3x ) | `196482` <br>( 1.063 ) | `68904` <br>( 0.999 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `68428908` <br>( 1.2x ) | `199348` <br>( 1.079 ) | `68904` <br>( 0.999 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `3094956` <br>( 0.6x ) | `333908` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `3094956` <br>( 0.6x ) | `333914` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3094956` <br>( 0.6x ) | `333914` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3094956` <br>( 0.6x ) | `333914` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3094956` <br>( 0.6x ) | `333914` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3094956` <br>( 0.6x ) | `333914` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3094956` <br>( 0.6x ) | `333914` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3097895` <br>( 0.6x ) | `346264` <br>( 1.027 ) | `19380` <br>( 0.997 ) | 0 | TFLM | Reference | RV32GCP | - |
| `1766045` <br>( **Base** ) | `337088` <br>( **Base** ) | `19432` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `1766045` <br>( 1.0x ) | `337090` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1766045` <br>( 1.0x ) | `337090` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1766045` <br>( 1.0x ) | `337090` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1766045` <br>( 1.0x ) | `337090` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1766045` <br>( 1.0x ) | `337090` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1766045` <br>( 1.0x ) | `337090` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `572845` <br>( 3.1x ) | `338002` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `454477` <br>( 3.9x ) | `338002` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | - |
| `395293` <br>( 4.5x ) | `338002` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | - |
| `366037` <br>( 4.8x ) | `338002` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `362353` <br>( 4.9x ) | `338002` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | - |
| `360469` <br>( 4.9x ) | `338002` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |
| `1602465` <br>( 1.1x ) | `349230` <br>( 1.036 ) | `19380` <br>( 0.997 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `948713` <br>( 1.9x ) | `350820` <br>( 1.041 ) | `19380` <br>( 0.997 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `495266208` <br>( 0.1x ) | `406111` <br>( 0.958 ) | `134520` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `495266207` <br>( 0.1x ) | `406117` <br>( 0.958 ) | `134520` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `495266207` <br>( 0.1x ) | `406117` <br>( 0.958 ) | `134520` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | Loop+SLP |
| `495266207` <br>( 0.1x ) | `406117` <br>( 0.958 ) | `134520` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | Loop+SLP |
| `495266207` <br>( 0.1x ) | `406117` <br>( 0.958 ) | `134520` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `495266207` <br>( 0.1x ) | `406117` <br>( 0.958 ) | `134520` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | Loop+SLP |
| `495266207` <br>( 0.1x ) | `406117` <br>( 0.958 ) | `134520` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | Loop+SLP |
| `445892345` <br>( 0.1x ) | `418478` <br>( 0.987 ) | `134464` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GCP | - |
| `49672979` <br>( **Base** ) | `424014` <br>( **Base** ) | `134528` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `49672979` <br>( 1.0x ) | `424016` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49672979` <br>( 1.0x ) | `424016` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49672979` <br>( 1.0x ) | `424016` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49672979` <br>( 1.0x ) | `424016` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49672979` <br>( 1.0x ) | `424016` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49672979` <br>( 1.0x ) | `424016` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `13470309` <br>( 3.7x ) | `425198` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `10141681` <br>( 4.9x ) | `425198` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | - |
| `8852559` <br>( 5.6x ) | `425198` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | - |
| `8348060` <br>( 6.0x ) | `425198` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `8299446` <br>( 6.0x ) | `425198` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | - |
| `8302835` <br>( 6.0x ) | `425198` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | - |
| `40746587` <br>( 1.2x ) | `435582` <br>( 1.027 ) | `134472` <br>( 1.0 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `49175639` <br>( 1.0x ) | `437854` <br>( 1.033 ) | `134472` <br>( 1.0 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |






## Original data

Click [here](Benchmarks-2024-02-26-TFLM-GCC.csv) to download the raw files for this benchmark.