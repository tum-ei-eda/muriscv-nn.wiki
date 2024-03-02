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
| `760806875` <br>( 0.1x ) | `492196` <br>( 0.883 ) | `36552` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `777856093` <br>( 0.1x ) | `501682` <br>( 0.9 ) | `36552` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `777856093` <br>( 0.1x ) | `501682` <br>( 0.9 ) | `36552` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `777856093` <br>( 0.1x ) | `501682` <br>( 0.9 ) | `36552` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `777856093` <br>( 0.1x ) | `501682` <br>( 0.9 ) | `36552` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `777856093` <br>( 0.1x ) | `501682` <br>( 0.9 ) | `36552` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `777856093` <br>( 0.1x ) | `501682` <br>( 0.9 ) | `36552` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `49497634` <br>( **Base** ) | `557404` <br>( **Base** ) | `36552` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `49831052` <br>( 1.0x ) | `567446` <br>( 1.018 ) | `36552` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `49831052` <br>( 1.0x ) | `567446` <br>( 1.018 ) | `36552` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `49831052` <br>( 1.0x ) | `567446` <br>( 1.018 ) | `36552` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `49831052` <br>( 1.0x ) | `567446` <br>( 1.018 ) | `36552` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `49831052` <br>( 1.0x ) | `567446` <br>( 1.018 ) | `36552` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `49831052` <br>( 1.0x ) | `567446` <br>( 1.018 ) | `36552` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `12971531` <br>( 3.8x ) | `572476` <br>( 1.027 ) | `36552` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9480452` <br>( 5.2x ) | `572476` <br>( 1.027 ) | `36552` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7611039` <br>( 6.5x ) | `572476` <br>( 1.027 ) | `36552` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7362684` <br>( 6.7x ) | `572476` <br>( 1.027 ) | `36552` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7372851` <br>( 6.7x ) | `572476` <br>( 1.027 ) | `36552` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7396574` <br>( 6.7x ) | `572476` <br>( 1.027 ) | `36552` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `3214569787` <br>( 0.1x ) | `540272` <br>( 0.929 ) | `69320` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `3287614757` <br>( 0.1x ) | `549994` <br>( 0.945 ) | `69320` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `3287614757` <br>( 0.1x ) | `549994` <br>( 0.945 ) | `69320` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `3287614757` <br>( 0.1x ) | `549994` <br>( 0.945 ) | `69320` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `3287614757` <br>( 0.1x ) | `549994` <br>( 0.945 ) | `69320` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `3287614757` <br>( 0.1x ) | `549994` <br>( 0.945 ) | `69320` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `3287614757` <br>( 0.1x ) | `549994` <br>( 0.945 ) | `69320` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `169995535` <br>( **Base** ) | `581708` <br>( **Base** ) | `69316` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `170536398` <br>( 1.0x ) | `591752` <br>( 1.017 ) | `69316` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `170536398` <br>( 1.0x ) | `591752` <br>( 1.017 ) | `69316` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `170536398` <br>( 1.0x ) | `591752` <br>( 1.017 ) | `69316` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `170536398` <br>( 1.0x ) | `591752` <br>( 1.017 ) | `69316` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `170536398` <br>( 1.0x ) | `591752` <br>( 1.017 ) | `69316` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `170536398` <br>( 1.0x ) | `591752` <br>( 1.017 ) | `69316` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `40875788` <br>( 4.2x ) | `596740` <br>( 1.026 ) | `69316` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `27852613` <br>( 6.1x ) | `596740` <br>( 1.026 ) | `69316` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `21907968` <br>( 7.8x ) | `596740` <br>( 1.026 ) | `69316` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `19008173` <br>( 8.9x ) | `596740` <br>( 1.026 ) | `69316` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `16860188` <br>( 10.1x ) | `596740` <br>( 1.026 ) | `69316` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `16299427` <br>( 10.4x ) | `596740` <br>( 1.026 ) | `69316` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `10907635` <br>( 0.4x ) | `654112` <br>( 0.972 ) | `19844` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `10937540` <br>( 0.4x ) | `662896` <br>( 0.985 ) | `19844` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `10937540` <br>( 0.4x ) | `662896` <br>( 0.985 ) | `19844` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `10937540` <br>( 0.4x ) | `662896` <br>( 0.985 ) | `19844` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `10937540` <br>( 0.4x ) | `662896` <br>( 0.985 ) | `19844` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `10937540` <br>( 0.4x ) | `662896` <br>( 0.985 ) | `19844` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `10937540` <br>( 0.4x ) | `662896` <br>( 0.985 ) | `19844` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `4737107` <br>( **Base** ) | `673216` <br>( **Base** ) | `19844` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `4748028` <br>( 1.0x ) | `682224` <br>( 1.013 ) | `19844` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4748028` <br>( 1.0x ) | `682224` <br>( 1.013 ) | `19844` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4748028` <br>( 1.0x ) | `682224` <br>( 1.013 ) | `19844` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4748028` <br>( 1.0x ) | `682224` <br>( 1.013 ) | `19844` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4748028` <br>( 1.0x ) | `682224` <br>( 1.013 ) | `19844` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4748028` <br>( 1.0x ) | `682224` <br>( 1.013 ) | `19844` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1092298` <br>( 4.3x ) | `685050` <br>( 1.018 ) | `19844` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `805047` <br>( 5.9x ) | `685050` <br>( 1.018 ) | `19844` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `663116` <br>( 7.1x ) | `685050` <br>( 1.018 ) | `19844` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `594613` <br>( 8.0x ) | `685050` <br>( 1.018 ) | `19844` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `595738` <br>( 8.0x ) | `685050` <br>( 1.018 ) | `19844` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `614844` <br>( 7.7x ) | `685050` <br>( 1.018 ) | `19844` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2169831336` <br>( 0.1x ) | `766102` <br>( 0.922 ) | `134856` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `2219541682` <br>( 0.1x ) | `775592` <br>( 0.933 ) | `134856` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `2219541682` <br>( 0.1x ) | `775592` <br>( 0.933 ) | `134856` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `2219541682` <br>( 0.1x ) | `775592` <br>( 0.933 ) | `134856` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `2219541682` <br>( 0.1x ) | `775592` <br>( 0.933 ) | `134856` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `2219541682` <br>( 0.1x ) | `775592` <br>( 0.933 ) | `134856` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `2219541682` <br>( 0.1x ) | `775592` <br>( 0.933 ) | `134856` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `148868990` <br>( **Base** ) | `831312` <br>( **Base** ) | `134856` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `149946771` <br>( 1.0x ) | `841356` <br>( 1.012 ) | `134856` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `149946771` <br>( 1.0x ) | `841356` <br>( 1.012 ) | `134856` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `149946771` <br>( 1.0x ) | `841356` <br>( 1.012 ) | `134856` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `149946771` <br>( 1.0x ) | `841356` <br>( 1.012 ) | `134856` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `149946771` <br>( 1.0x ) | `841356` <br>( 1.012 ) | `134856` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `149946771` <br>( 1.0x ) | `841356` <br>( 1.012 ) | `134856` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `42673369` <br>( 3.5x ) | `846386` <br>( 1.018 ) | `134856` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `33786094` <br>( 4.4x ) | `846386` <br>( 1.018 ) | `134856` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `30280074` <br>( 4.9x ) | `846386` <br>( 1.018 ) | `134856` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `28958673` <br>( 5.1x ) | `846386` <br>( 1.018 ) | `134856` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `28793628` <br>( 5.2x ) | `846386` <br>( 1.018 ) | `134856` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `28810573` <br>( 5.2x ) | `846386` <br>( 1.018 ) | `134856` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |







## Original data

Click [here](Benchmarks-2024-03-02-TFLM-LLVM-O3.csv) to download the raw files for this benchmark.