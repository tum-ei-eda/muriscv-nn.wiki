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
| `174727666` <br>( 0.1x ) | `132619` <br>( 0.885 ) | `36204` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | False | - |
| `174727618` <br>( 0.1x ) | `132625` <br>( 0.885 ) | `36204` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174727618` <br>( 0.1x ) | `132625` <br>( 0.885 ) | `36204` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174727618` <br>( 0.1x ) | `132625` <br>( 0.885 ) | `36204` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174727618` <br>( 0.1x ) | `132625` <br>( 0.885 ) | `36204` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174727618` <br>( 0.1x ) | `132625` <br>( 0.885 ) | `36204` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174727618` <br>( 0.1x ) | `132625` <br>( 0.885 ) | `36204` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `157574046` <br>( 0.1x ) | `145020` <br>( 0.967 ) | `36152` <br>( 0.998 ) | 128 | TFLM | Reference | RV32GCP | False | - |
| `16654909` <br>( **Base** ) | `149928` <br>( **Base** ) | `36212` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV32GC | False | - |
| `16654909` <br>( 1.0x ) | `149930` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16654909` <br>( 1.0x ) | `149930` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16654909` <br>( 1.0x ) | `149930` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16654909` <br>( 1.0x ) | `149930` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16654909` <br>( 1.0x ) | `149930` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16654909` <br>( 1.0x ) | `149930` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `4113222` <br>( 4.0x ) | `151108` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2845166` <br>( 5.9x ) | `151108` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2156478` <br>( 7.7x ) | `151108` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2114766` <br>( 7.9x ) | `151108` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2114766` <br>( 7.9x ) | `151108` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2118155` <br>( 7.9x ) | `151108` <br>( 1.008 ) | `36212` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `13526014` <br>( 1.2x ) | `161562` <br>( 1.078 ) | `36160` <br>( 0.999 ) | 128 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `15950339` <br>( 1.0x ) | `163840` <br>( 1.093 ) | `36160` <br>( 0.999 ) | 128 | muRISCV-NN | Packed | RV32GCP | False | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `745826110` <br>( 0.1x ) | `173209` <br>( 0.939 ) | `68968` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | False | - |
| `745826062` <br>( 0.1x ) | `173225` <br>( 0.939 ) | `68968` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `745826062` <br>( 0.1x ) | `173225` <br>( 0.939 ) | `68968` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `745826062` <br>( 0.1x ) | `173225` <br>( 0.939 ) | `68968` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `745826062` <br>( 0.1x ) | `173225` <br>( 0.939 ) | `68968` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `745826062` <br>( 0.1x ) | `173225` <br>( 0.939 ) | `68968` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `745826062` <br>( 0.1x ) | `173225` <br>( 0.939 ) | `68968` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `697937374` <br>( 0.1x ) | `185510` <br>( 1.006 ) | `68916` <br>( 0.999 ) | 128 | TFLM | Reference | RV32GCP | False | - |
| `81003736` <br>( **Base** ) | `184426` <br>( **Base** ) | `68960` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV32GC | False | - |
| `81003608` <br>( 1.0x ) | `184454` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81003608` <br>( 1.0x ) | `184454` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81003608` <br>( 1.0x ) | `184454` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81003608` <br>( 1.0x ) | `184454` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81003608` <br>( 1.0x ) | `184454` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `81003608` <br>( 1.0x ) | `184454` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `15486978` <br>( 5.2x ) | `186438` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `9799970` <br>( 8.3x ) | `186438` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `7206322` <br>( 11.2x ) | `186438` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `5940802` <br>( 13.6x ) | `186438` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `4999111` <br>( 16.2x ) | `186438` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `4748584` <br>( 17.1x ) | `186438` <br>( 1.011 ) | `68960` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `62985081` <br>( 1.3x ) | `196164` <br>( 1.064 ) | `68908` <br>( 0.999 ) | 128 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `68452416` <br>( 1.2x ) | `199036` <br>( 1.079 ) | `68908` <br>( 0.999 ) | 128 | muRISCV-NN | Packed | RV32GCP | False | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `3106395` <br>( 0.6x ) | `334118` <br>( 0.991 ) | `19448` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | False | - |
| `3106395` <br>( 0.6x ) | `334124` <br>( 0.991 ) | `19448` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3106395` <br>( 0.6x ) | `334124` <br>( 0.991 ) | `19448` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3106395` <br>( 0.6x ) | `334124` <br>( 0.991 ) | `19448` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3106395` <br>( 0.6x ) | `334124` <br>( 0.991 ) | `19448` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3106395` <br>( 0.6x ) | `334124` <br>( 0.991 ) | `19448` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3106395` <br>( 0.6x ) | `334124` <br>( 0.991 ) | `19448` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3121206` <br>( 0.6x ) | `346510` <br>( 1.027 ) | `19384` <br>( 0.997 ) | 128 | TFLM | Reference | RV32GCP | False | - |
| `1789685` <br>( **Base** ) | `337256` <br>( **Base** ) | `19448` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV32GC | False | - |
| `1789685` <br>( 1.0x ) | `337258` <br>( 1.0 ) | `19448` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1789685` <br>( 1.0x ) | `337258` <br>( 1.0 ) | `19448` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1789685` <br>( 1.0x ) | `337258` <br>( 1.0 ) | `19448` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1789685` <br>( 1.0x ) | `337258` <br>( 1.0 ) | `19448` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1789685` <br>( 1.0x ) | `337258` <br>( 1.0 ) | `19448` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1789685` <br>( 1.0x ) | `337258` <br>( 1.0 ) | `19448` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `584299` <br>( 3.1x ) | `338170` <br>( 1.003 ) | `19448` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `465931` <br>( 3.8x ) | `338170` <br>( 1.003 ) | `19448` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `406747` <br>( 4.4x ) | `338170` <br>( 1.003 ) | `19448` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `377491` <br>( 4.7x ) | `338170` <br>( 1.003 ) | `19448` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `373807` <br>( 4.8x ) | `338170` <br>( 1.003 ) | `19448` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `371923` <br>( 4.8x ) | `338170` <br>( 1.003 ) | `19448` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `1631783` <br>( 1.1x ) | `349446` <br>( 1.036 ) | `19384` <br>( 0.997 ) | 128 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `959480` <br>( 1.9x ) | `351042` <br>( 1.041 ) | `19384` <br>( 0.997 ) | 128 | muRISCV-NN | Packed | RV32GCP | False | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `495292368` <br>( 0.1x ) | `406325` <br>( 0.959 ) | `134520` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | False | - |
| `495292306` <br>( 0.1x ) | `406331` <br>( 0.959 ) | `134520` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `495292306` <br>( 0.1x ) | `406331` <br>( 0.959 ) | `134520` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `495292306` <br>( 0.1x ) | `406331` <br>( 0.959 ) | `134520` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `495292306` <br>( 0.1x ) | `406331` <br>( 0.959 ) | `134520` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `495292306` <br>( 0.1x ) | `406331` <br>( 0.959 ) | `134520` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `495292306` <br>( 0.1x ) | `406331` <br>( 0.959 ) | `134520` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `445917146` <br>( 0.1x ) | `418724` <br>( 0.988 ) | `134468` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCP | False | - |
| `49691563` <br>( **Base** ) | `423632` <br>( **Base** ) | `134528` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV32GC | False | - |
| `49691563` <br>( 1.0x ) | `423634` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49691563` <br>( 1.0x ) | `423634` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49691563` <br>( 1.0x ) | `423634` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49691563` <br>( 1.0x ) | `423634` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49691563` <br>( 1.0x ) | `423634` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `49691563` <br>( 1.0x ) | `423634` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `13487052` <br>( 3.7x ) | `424812` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `10158424` <br>( 4.9x ) | `424812` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `8869302` <br>( 5.6x ) | `424812` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `8364803` <br>( 5.9x ) | `424812` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `8316189` <br>( 6.0x ) | `424812` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `8319578` <br>( 6.0x ) | `424812` <br>( 1.003 ) | `134528` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `40776347` <br>( 1.2x ) | `435266` <br>( 1.027 ) | `134476` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `49192857` <br>( 1.0x ) | `437544` <br>( 1.033 ) | `134476` <br>( 1.0 ) | 128 | muRISCV-NN | Packed | RV32GCP | False | - |







## Original data

Click [here](Benchmarks-2024-06-29-TFLM-GCC-Os.csv) to download the raw files for this benchmark.