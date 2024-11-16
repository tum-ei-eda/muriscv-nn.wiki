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
| `174727877` <br>( 0.1x ) | `132543` <br>( 0.884 ) | `36204` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | False | - |
| `174727829` <br>( 0.1x ) | `132549` <br>( 0.885 ) | `36204` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174727829` <br>( 0.1x ) | `132549` <br>( 0.885 ) | `36204` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174727829` <br>( 0.1x ) | `132549` <br>( 0.885 ) | `36204` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174727829` <br>( 0.1x ) | `132549` <br>( 0.885 ) | `36204` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174727829` <br>( 0.1x ) | `132549` <br>( 0.885 ) | `36204` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174727829` <br>( 0.1x ) | `132549` <br>( 0.885 ) | `36204` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `157574076` <br>( 0.1x ) | `144914` <br>( 0.967 ) | `36148` <br>( 0.998 ) | 128 | TFLM | Reference | RV32GCP | False | - |
| `16660013` <br>( **Base** ) | `149852` <br>( **Base** ) | `36212` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV32GC | False | - |
| `16660013` <br>( 1.0x ) | `149854` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660013` <br>( 1.0x ) | `149854` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660013` <br>( 1.0x ) | `149854` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660013` <br>( 1.0x ) | `149854` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660013` <br>( 1.0x ) | `149854` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660013` <br>( 1.0x ) | `149854` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `4113193` <br>( 4.1x ) | `151032` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2845137` <br>( 5.9x ) | `151032` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2156449` <br>( 7.7x ) | `151032` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2114737` <br>( 7.9x ) | `151032` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2114737` <br>( 7.9x ) | `151032` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2118126` <br>( 7.9x ) | `151032` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `13526056` <br>( 1.2x ) | `161456` <br>( 1.077 ) | `36156` <br>( 0.998 ) | 128 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `15955430` <br>( 1.0x ) | `163734` <br>( 1.093 ) | `36156` <br>( 0.998 ) | 128 | muRISCV-NN | Packed | RV32GCP | False | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `745826315` <br>( 0.1x ) | `173133` <br>( 0.939 ) | `68968` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | False | - |
| `745826267` <br>( 0.1x ) | `173149` <br>( 0.939 ) | `68968` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `745826267` <br>( 0.1x ) | `173149` <br>( 0.939 ) | `68968` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `745826267` <br>( 0.1x ) | `173149` <br>( 0.939 ) | `68968` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `745826267` <br>( 0.1x ) | `173149` <br>( 0.939 ) | `68968` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `745826267` <br>( 0.1x ) | `173149` <br>( 0.939 ) | `68968` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `745826267` <br>( 0.1x ) | `173149` <br>( 0.939 ) | `68968` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `697937407` <br>( 0.1x ) | `185404` <br>( 1.006 ) | `68912` <br>( 0.999 ) | 128 | TFLM | Reference | RV32GCP | False | - |
| `81003295` <br>( **Base** ) | `184350` <br>( **Base** ) | `68960` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV32GC | False | - |
| `81003565` <br>( 1.0x ) | `184378` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81003565` <br>( 1.0x ) | `184378` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81003565` <br>( 1.0x ) | `184378` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81003565` <br>( 1.0x ) | `184378` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81003565` <br>( 1.0x ) | `184378` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81003565` <br>( 1.0x ) | `184378` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `15486943` <br>( 5.2x ) | `186362` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `9799935` <br>( 8.3x ) | `186362` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `7206287` <br>( 11.2x ) | `186362` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `5940767` <br>( 13.6x ) | `186362` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `4999076` <br>( 16.2x ) | `186362` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `4748549` <br>( 17.1x ) | `186362` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `62985030` <br>( 1.3x ) | `196058` <br>( 1.064 ) | `68904` <br>( 0.999 ) | 128 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `68447304` <br>( 1.2x ) | `198930` <br>( 1.079 ) | `68904` <br>( 0.999 ) | 128 | muRISCV-NN | Packed | RV32GCP | False | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `3106372` <br>( 0.6x ) | `334042` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | False | - |
| `3106372` <br>( 0.6x ) | `334048` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3106372` <br>( 0.6x ) | `334048` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3106372` <br>( 0.6x ) | `334048` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3106372` <br>( 0.6x ) | `334048` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3106372` <br>( 0.6x ) | `334048` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3106372` <br>( 0.6x ) | `334048` <br>( 0.991 ) | `19432` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3121245` <br>( 0.6x ) | `346402` <br>( 1.027 ) | `19380` <br>( 0.997 ) | 128 | TFLM | Reference | RV32GCP | False | - |
| `1789745` <br>( **Base** ) | `337180` <br>( **Base** ) | `19432` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV32GC | False | - |
| `1789745` <br>( 1.0x ) | `337182` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1789745` <br>( 1.0x ) | `337182` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1789745` <br>( 1.0x ) | `337182` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1789745` <br>( 1.0x ) | `337182` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1789745` <br>( 1.0x ) | `337182` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1789745` <br>( 1.0x ) | `337182` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `584271` <br>( 3.1x ) | `338094` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `465903` <br>( 3.8x ) | `338094` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `406719` <br>( 4.4x ) | `338094` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `377463` <br>( 4.7x ) | `338094` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `373779` <br>( 4.8x ) | `338094` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `371895` <br>( 4.8x ) | `338094` <br>( 1.003 ) | `19432` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `1631834` <br>( 1.1x ) | `349340` <br>( 1.036 ) | `19380` <br>( 0.997 ) | 128 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `959447` <br>( 1.9x ) | `350936` <br>( 1.041 ) | `19380` <br>( 0.997 ) | 128 | muRISCV-NN | Packed | RV32GCP | False | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `495297621` <br>( 0.1x ) | `406249` <br>( 0.959 ) | `134520` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | False | - |
| `495297621` <br>( 0.1x ) | `406255` <br>( 0.959 ) | `134520` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `495297621` <br>( 0.1x ) | `406255` <br>( 0.959 ) | `134520` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `495297621` <br>( 0.1x ) | `406255` <br>( 0.959 ) | `134520` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `495297621` <br>( 0.1x ) | `406255` <br>( 0.959 ) | `134520` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `495297621` <br>( 0.1x ) | `406255` <br>( 0.959 ) | `134520` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `495297621` <br>( 0.1x ) | `406255` <br>( 0.959 ) | `134520` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `445917090` <br>( 0.1x ) | `418618` <br>( 0.988 ) | `134464` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCP | False | - |
| `49691399` <br>( **Base** ) | `423556` <br>( **Base** ) | `134528` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV32GC | False | - |
| `49691399` <br>( 1.0x ) | `423558` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49691399` <br>( 1.0x ) | `423558` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49691399` <br>( 1.0x ) | `423558` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49691399` <br>( 1.0x ) | `423558` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49691399` <br>( 1.0x ) | `423558` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49691399` <br>( 1.0x ) | `423558` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `13486989` <br>( 3.7x ) | `424736` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `10158361` <br>( 4.9x ) | `424736` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `8869239` <br>( 5.6x ) | `424736` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `8364740` <br>( 5.9x ) | `424736` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `8316126` <br>( 6.0x ) | `424736` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `8319515` <br>( 6.0x ) | `424736` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `40776459` <br>( 1.2x ) | `435160` <br>( 1.027 ) | `134472` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `49187703` <br>( 1.0x ) | `437438` <br>( 1.033 ) | `134472` <br>( 1.0 ) | 128 | muRISCV-NN | Packed | RV32GCP | False | - |







## Original data

Click [here](Benchmarks-CUSTOM-TFLM-GCC-Os.csv) to download the raw files for this benchmark.