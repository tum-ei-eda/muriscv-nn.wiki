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
| `705185215` <br>( 0.1x ) | `432536` <br>( 0.893 ) | `38220` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | False | - |
| `705185215` <br>( 0.1x ) | `432540` <br>( 0.893 ) | `38220` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `705185215` <br>( 0.1x ) | `432540` <br>( 0.893 ) | `38220` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `705185215` <br>( 0.1x ) | `432540` <br>( 0.893 ) | `38220` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `705185215` <br>( 0.1x ) | `432540` <br>( 0.893 ) | `38220` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `705185215` <br>( 0.1x ) | `432540` <br>( 0.893 ) | `38220` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `705185215` <br>( 0.1x ) | `432540` <br>( 0.893 ) | `38220` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `706548915` <br>( 0.1x ) | `394528` <br>( 0.815 ) | `37904` <br>( 0.992 ) | 0 | TFLM | Reference | RV32GCP | False | - |
| `48740054` <br>( **Base** ) | `484368` <br>( **Base** ) | `38220` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | False | - |
| `48740042` <br>( 1.0x ) | `484372` <br>( 1.0 ) | `38220` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `48740042` <br>( 1.0x ) | `484372` <br>( 1.0 ) | `38220` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `48740042` <br>( 1.0x ) | `484372` <br>( 1.0 ) | `38220` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `48740042` <br>( 1.0x ) | `484372` <br>( 1.0 ) | `38220` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `48740042` <br>( 1.0x ) | `484372` <br>( 1.0 ) | `38220` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `48740042` <br>( 1.0x ) | `484372` <br>( 1.0 ) | `38220` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `38666721` <br>( 1.3x ) | `515464` <br>( 1.064 ) | `38220` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `27008886` <br>( 1.8x ) | `515464` <br>( 1.064 ) | `38220` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `20758235` <br>( 2.3x ) | `515464` <br>( 1.064 ) | `38220` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `19891880` <br>( 2.5x ) | `515464` <br>( 1.064 ) | `38220` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `19905436` <br>( 2.4x ) | `515464` <br>( 1.064 ) | `38220` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `19929159` <br>( 2.4x ) | `515464` <br>( 1.064 ) | `38220` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `47992765` <br>( 1.0x ) | `445478` <br>( 0.92 ) | `37904` <br>( 0.992 ) | 0 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `43682699` <br>( 1.1x ) | `457394` <br>( 0.944 ) | `37904` <br>( 0.992 ) | 0 | muRISCV-NN | Packed | RV32GCP | False | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `3000008034` <br>( 0.1x ) | `478842` <br>( 0.939 ) | `70980` <br>( 1.001 ) | 0 | TFLM | Reference | RV32GC | False | - |
| `3000008034` <br>( 0.1x ) | `478846` <br>( 0.939 ) | `70980` <br>( 1.001 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3000008034` <br>( 0.1x ) | `478846` <br>( 0.939 ) | `70980` <br>( 1.001 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3000008034` <br>( 0.1x ) | `478846` <br>( 0.939 ) | `70980` <br>( 1.001 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3000008034` <br>( 0.1x ) | `478846` <br>( 0.939 ) | `70980` <br>( 1.001 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3000008034` <br>( 0.1x ) | `478846` <br>( 0.939 ) | `70980` <br>( 1.001 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3000008034` <br>( 0.1x ) | `478846` <br>( 0.939 ) | `70980` <br>( 1.001 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `3008426994` <br>( 0.1x ) | `440896` <br>( 0.864 ) | `70664` <br>( 0.996 ) | 0 | TFLM | Reference | RV32GCP | False | - |
| `167400456` <br>( **Base** ) | `510050` <br>( **Base** ) | `70924` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | False | - |
| `167400456` <br>( 1.0x ) | `510054` <br>( 1.0 ) | `70924` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `167400456` <br>( 1.0x ) | `510054` <br>( 1.0 ) | `70924` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `167400456` <br>( 1.0x ) | `510054` <br>( 1.0 ) | `70924` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `167400456` <br>( 1.0x ) | `510054` <br>( 1.0 ) | `70924` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `167400456` <br>( 1.0x ) | `510054` <br>( 1.0 ) | `70924` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `167400456` <br>( 1.0x ) | `510054` <br>( 1.0 ) | `70924` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `122339571` <br>( 1.4x ) | `536352` <br>( 1.052 ) | `70924` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `79644416` <br>( 2.1x ) | `536352` <br>( 1.052 ) | `70924` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `60162213` <br>( 2.8x ) | `536352` <br>( 1.052 ) | `70924` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `50656242` <br>( 3.3x ) | `536352` <br>( 1.052 ) | `70924` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `43585518` <br>( 3.8x ) | `536352` <br>( 1.052 ) | `70924` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `41697821` <br>( 4.0x ) | `536352` <br>( 1.052 ) | `70924` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `165817632` <br>( 1.0x ) | `471450` <br>( 0.924 ) | `70616` <br>( 0.996 ) | 0 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `214105621` <br>( 0.8x ) | `482752` <br>( 0.946 ) | `70616` <br>( 0.996 ) | 0 | muRISCV-NN | Packed | RV32GCP | False | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `10685737` <br>( 0.4x ) | `600668` <br>( 0.978 ) | `20996` <br>( 1.001 ) | 0 | TFLM | Reference | RV32GC | False | - |
| `10685737` <br>( 0.4x ) | `600672` <br>( 0.978 ) | `20996` <br>( 1.001 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `10685737` <br>( 0.4x ) | `600672` <br>( 0.978 ) | `20996` <br>( 1.001 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `10685737` <br>( 0.4x ) | `600672` <br>( 0.978 ) | `20996` <br>( 1.001 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `10685737` <br>( 0.4x ) | `600672` <br>( 0.978 ) | `20996` <br>( 1.001 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `10685737` <br>( 0.4x ) | `600672` <br>( 0.978 ) | `20996` <br>( 1.001 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `10685737` <br>( 0.4x ) | `600672` <br>( 0.978 ) | `20996` <br>( 1.001 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `10932879` <br>( 0.4x ) | `562886` <br>( 0.917 ) | `20724` <br>( 0.988 ) | 0 | TFLM | Reference | RV32GCP | False | - |
| `4639785` <br>( **Base** ) | `614150` <br>( **Base** ) | `20976` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | False | - |
| `4639785` <br>( 1.0x ) | `614154` <br>( 1.0 ) | `20976` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `4639785` <br>( 1.0x ) | `614154` <br>( 1.0 ) | `20976` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `4639785` <br>( 1.0x ) | `614154` <br>( 1.0 ) | `20976` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `4639785` <br>( 1.0x ) | `614154` <br>( 1.0 ) | `20976` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `4639785` <br>( 1.0x ) | `614154` <br>( 1.0 ) | `20976` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `4639785` <br>( 1.0x ) | `614154` <br>( 1.0 ) | `20976` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `2422985` <br>( 1.9x ) | `629296` <br>( 1.025 ) | `20976` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `1641318` <br>( 2.8x ) | `629296` <br>( 1.025 ) | `20976` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `1252179` <br>( 3.7x ) | `629296` <br>( 1.025 ) | `20976` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `1061944` <br>( 4.4x ) | `629296` <br>( 1.025 ) | `20976` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `1051040` <br>( 4.4x ) | `629296` <br>( 1.025 ) | `20976` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `1062203` <br>( 4.4x ) | `629296` <br>( 1.025 ) | `20976` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `4634902` <br>( 1.0x ) | `576150` <br>( 0.938 ) | `20700` <br>( 0.987 ) | 0 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `3754112` <br>( 1.2x ) | `584290` <br>( 0.951 ) | `20700` <br>( 0.987 ) | 0 | muRISCV-NN | Packed | RV32GCP | False | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2020714891` <br>( 0.1x ) | `706408` <br>( 0.932 ) | `136524` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | False | - |
| `2020716786` <br>( 0.1x ) | `706412` <br>( 0.932 ) | `136524` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `2020716786` <br>( 0.1x ) | `706412` <br>( 0.932 ) | `136524` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `2020716786` <br>( 0.1x ) | `706412` <br>( 0.932 ) | `136524` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `2020716786` <br>( 0.1x ) | `706412` <br>( 0.932 ) | `136524` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `2020716786` <br>( 0.1x ) | `706412` <br>( 0.932 ) | `136524` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `2020716786` <br>( 0.1x ) | `706412` <br>( 0.932 ) | `136524` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `2024677582` <br>( 0.1x ) | `668406` <br>( 0.882 ) | `136208` <br>( 0.998 ) | 0 | TFLM | Reference | RV32GCP | False | - |
| `146739477` <br>( **Base** ) | `758240` <br>( **Base** ) | `136524` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | False | - |
| `146739114` <br>( 1.0x ) | `758244` <br>( 1.0 ) | `136524` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `146739114` <br>( 1.0x ) | `758244` <br>( 1.0 ) | `136524` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `146739114` <br>( 1.0x ) | `758244` <br>( 1.0 ) | `136524` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `146739114` <br>( 1.0x ) | `758244` <br>( 1.0 ) | `136524` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `146739114` <br>( 1.0x ) | `758244` <br>( 1.0 ) | `136524` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `146739114` <br>( 1.0x ) | `758244` <br>( 1.0 ) | `136524` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `123125830` <br>( 1.2x ) | `789336` <br>( 1.041 ) | `136524` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `93566779` <br>( 1.6x ) | `789336` <br>( 1.041 ) | `136524` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `81906183` <br>( 1.8x ) | `789336` <br>( 1.041 ) | `136524` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `77515443` <br>( 1.9x ) | `789336` <br>( 1.041 ) | `136524` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `76928517` <br>( 1.9x ) | `789336` <br>( 1.041 ) | `136524` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `76948851` <br>( 1.9x ) | `789336` <br>( 1.041 ) | `136524` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `144363847` <br>( 1.0x ) | `719356` <br>( 0.949 ) | `136208` <br>( 0.998 ) | 0 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `130630411` <br>( 1.1x ) | `731272` <br>( 0.964 ) | `136208` <br>( 0.998 ) | 0 | muRISCV-NN | Packed | RV32GCP | False | - |







## Original data

Click [here](Benchmarks-2024-03-02-TFLM-GCC-Os.csv) to download the raw files for this benchmark.