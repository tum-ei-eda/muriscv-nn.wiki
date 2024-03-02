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





## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm, Flags: -O3)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `43744941` <br>( 0.3x ) | `184988` <br>( 0.824 ) | `36148` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 1 | - |
| `30274641` <br>( 0.4x ) | `176782` <br>( 0.788 ) | `36156` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `28775843` <br>( 0.4x ) | `176782` <br>( 0.788 ) | `36156` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `28071579` <br>( 0.5x ) | `176782` <br>( 0.788 ) | `36156` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `27722836` <br>( 0.5x ) | `176782` <br>( 0.788 ) | `36156` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `45618312` <br>( 0.3x ) | `176782` <br>( 0.788 ) | `36156` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `45628479` <br>( 0.3x ) | `176782` <br>( 0.788 ) | `36156` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `12762261` <br>( **Base** ) | `224482` <br>( **Base** ) | `36148` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 1 | - |
| `5441657` <br>( 2.3x ) | `207008` <br>( 0.922 ) | `36156` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `4987314` <br>( 2.6x ) | `207008` <br>( 0.922 ) | `36156` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `4650042` <br>( 2.7x ) | `207008` <br>( 0.922 ) | `36156` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `5430891` <br>( 2.3x ) | `207008` <br>( 0.922 ) | `36156` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `14405776` <br>( 0.9x ) | `207008` <br>( 0.922 ) | `36156` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `14412554` <br>( 0.9x ) | `207008` <br>( 0.922 ) | `36156` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `4134844` <br>( 3.1x ) | `217420` <br>( 0.969 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `2874138` <br>( 4.4x ) | `217420` <br>( 0.969 ) | `36148` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `2193828` <br>( 5.8x ) | `217420` <br>( 0.969 ) | `36148` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `2151344` <br>( 5.9x ) | `217420` <br>( 0.969 ) | `36148` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `2154733` <br>( 5.9x ) | `217420` <br>( 0.969 ) | `36148` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `2158122` <br>( 5.9x ) | `217420` <br>( 0.969 ) | `36148` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 1 | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `103172599` <br>( 0.5x ) | `230296` <br>( 0.905 ) | `68916` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 1 | - |
| `52726655` <br>( 0.9x ) | `219378` <br>( 0.862 ) | `68924` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `45065220` <br>( 1.0x ) | `219378` <br>( 0.862 ) | `68924` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `89148488` <br>( 0.5x ) | `219378` <br>( 0.862 ) | `68924` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `117445975` <br>( 0.4x ) | `219378` <br>( 0.862 ) | `68924` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `134767789` <br>( 0.3x ) | `219378` <br>( 0.862 ) | `68924` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `134777956` <br>( 0.3x ) | `219378` <br>( 0.862 ) | `68924` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `47066297` <br>( **Base** ) | `254392` <br>( **Base** ) | `68912` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 1 | - |
| `11915160` <br>( 4.0x ) | `239236` <br>( 0.94 ) | `68920` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `11575114` <br>( 4.1x ) | `239236` <br>( 0.94 ) | `68920` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `14598011` <br>( 3.2x ) | `239236` <br>( 0.94 ) | `68920` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `16166934` <br>( 2.9x ) | `239236` <br>( 0.94 ) | `68920` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `16870635` <br>( 2.8x ) | `239236` <br>( 0.94 ) | `68920` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `36764323` <br>( 1.3x ) | `239236` <br>( 0.94 ) | `68920` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `15308395` <br>( 3.1x ) | `248474` <br>( 0.977 ) | `68912` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `9723407` <br>( 4.8x ) | `248474` <br>( 0.977 ) | `68912` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `7176673` <br>( 6.6x ) | `248474` <br>( 0.977 ) | `68912` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `5934097` <br>( 7.9x ) | `248474` <br>( 0.977 ) | `68912` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `5008998` <br>( 9.4x ) | `248474` <br>( 0.977 ) | `68912` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `4763183` <br>( 9.9x ) | `248474` <br>( 0.977 ) | `68912` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 1 | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2172235` <br>( 0.6x ) | `354834` <br>( 0.972 ) | `19384` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 1 | - |
| `804320` <br>( 1.7x ) | `348234` <br>( 0.954 ) | `19384` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `631456` <br>( 2.1x ) | `348234` <br>( 0.954 ) | `19384` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `540992` <br>( 2.5x ) | `348234` <br>( 0.954 ) | `19384` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `495760` <br>( 2.7x ) | `348234` <br>( 0.954 ) | `19384` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `473144` <br>( 2.9x ) | `348234` <br>( 0.954 ) | `19384` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `2421552` <br>( 0.6x ) | `348234` <br>( 0.954 ) | `19384` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `1355958` <br>( **Base** ) | `365130` <br>( **Base** ) | `19384` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 1 | - |
| `552375` <br>( 2.5x ) | `356532` <br>( 0.976 ) | `19384` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `465699` <br>( 2.9x ) | `356532` <br>( 0.976 ) | `19384` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `420483` <br>( 3.2x ) | `356532` <br>( 0.976 ) | `19384` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `397875` <br>( 3.4x ) | `356532` <br>( 0.976 ) | `19384` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `386571` <br>( 3.5x ) | `356532` <br>( 0.976 ) | `19384` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `1368879` <br>( 1.0x ) | `356532` <br>( 0.976 ) | `19384` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `587274` <br>( 2.3x ) | `360912` <br>( 0.988 ) | `19384` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `470594` <br>( 2.9x ) | `360912` <br>( 0.988 ) | `19384` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `412254` <br>( 3.3x ) | `360912` <br>( 0.988 ) | `19384` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `383408` <br>( 3.5x ) | `360912` <br>( 0.988 ) | `19384` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `379777` <br>( 3.6x ) | `360912` <br>( 0.988 ) | `19384` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `377921` <br>( 3.6x ) | `360912` <br>( 0.988 ) | `19384` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 1 | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `108773568` <br>( 0.4x ) | `459112` <br>( 0.921 ) | `134476` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 1 | - |
| `72681675` <br>( 0.5x ) | `450472` <br>( 0.903 ) | `134484` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `70405415` <br>( 0.5x ) | `450472` <br>( 0.903 ) | `134484` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `70819959` <br>( 0.5x ) | `450472` <br>( 0.903 ) | `134484` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `77504860` <br>( 0.5x ) | `450472` <br>( 0.903 ) | `134484` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `84902960` <br>( 0.4x ) | `450472` <br>( 0.903 ) | `134484` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `113653201` <br>( 0.3x ) | `450472` <br>( 0.903 ) | `134484` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 1 | Loop+SLP |
| `38161972` <br>( **Base** ) | `498608` <br>( **Base** ) | `134476` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 1 | - |
| `17726201` <br>( 2.2x ) | `480700` <br>( 0.964 ) | `134484` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `17260819` <br>( 2.2x ) | `480700` <br>( 0.964 ) | `134484` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `18508291` <br>( 2.1x ) | `480700` <br>( 0.964 ) | `134484` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `21845416` <br>( 1.7x ) | `480700` <br>( 0.964 ) | `134484` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `25581497` <br>( 1.5x ) | `480700` <br>( 0.964 ) | `134484` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `40407453` <br>( 0.9x ) | `480700` <br>( 0.964 ) | `134484` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 1 | Loop+SLP |
| `13538800` <br>( 2.8x ) | `491546` <br>( 0.986 ) | `134476` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `10206184` <br>( 3.7x ) | `491546` <br>( 0.986 ) | `134476` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `8909812` <br>( 4.3x ) | `491546` <br>( 0.986 ) | `134476` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `8404302` <br>( 4.5x ) | `491546` <br>( 0.986 ) | `134476` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `8359304` <br>( 4.6x ) | `491546` <br>( 0.986 ) | `134476` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 1 | - |
| `8362693` <br>( 4.6x ) | `491546` <br>( 0.986 ) | `134476` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 1 | - |







## Original data

Click [here](Benchmarks-CUSTOM-TFLM-LLVM-O3.csv) to download the raw files for this benchmark.