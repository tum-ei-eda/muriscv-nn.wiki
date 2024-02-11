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

- TFLM :  a549448bb234cf3fed15ad5dabf83d06f82326ce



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
| `157549999` <br>( 0.1x ) | `144774` <br>( 0.96 ) | `36148` <br>( 0.998 ) | 0 | TFLM | Reference | RV32GCP | - |
| `16644695` <br>( **Base** ) | `150798` <br>( **Base** ) | `36212` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `16644695` <br>( 1.0x ) | `150804` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `16644695` <br>( 1.0x ) | `150804` <br>( 1.0 ) | `36212` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `7002129` <br>( 2.4x ) | `151322` <br>( 1.003 ) | `36212` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `2571441` <br>( 6.5x ) | `151322` <br>( 1.003 ) | `36212` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `13498251` <br>( 1.2x ) | `162366` <br>( 1.077 ) | `36156` <br>( 0.998 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `15939667` <br>( 1.0x ) | `164764` <br>( 1.093 ) | `36156` <br>( 0.998 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |

#### Notes
- TFLM Reference kernels perform extremely bad with GCC (LLVM is more than 2-4x faster here)
- AutoVectorization disabled in GCC? (Check MLonMCU config!)
- Packed muRISC-V kernels have little speedup (1-1.2x) for CNNs (Even Scalar + RVP GCC performs better..., DNNs are fine)

### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `745801113` <br>( 0.1x ) | `172997` <br>( 0.934 ) | `68968` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `745801113` <br>( 0.1x ) | `173013` <br>( 0.934 ) | `68968` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `745801113` <br>( 0.1x ) | `173013` <br>( 0.934 ) | `68968` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `697912970` <br>( 0.1x ) | `185266` <br>( 1.0 ) | `68912` <br>( 0.999 ) | 0 | TFLM | Reference | RV32GCP | - |
| `80995160` <br>( **Base** ) | `185298` <br>( **Base** ) | `68960` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `80995160` <br>( 1.0x ) | `185330` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `80995160` <br>( 1.0x ) | `185330` <br>( 1.0 ) | `68960` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `29960342` <br>( 2.7x ) | `186654` <br>( 1.007 ) | `68960` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `8347502` <br>( 9.7x ) | `186654` <br>( 1.007 ) | `68960` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `62976509` <br>( 1.3x ) | `196964` <br>( 1.063 ) | `68904` <br>( 0.999 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `68431268` <br>( 1.2x ) | `199958` <br>( 1.079 ) | `68904` <br>( 0.999 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `3094956` <br>( 0.6x ) | `333908` <br>( 0.989 ) | `19432` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `3094956` <br>( 0.6x ) | `333914` <br>( 0.989 ) | `19432` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3094956` <br>( 0.6x ) | `333914` <br>( 0.989 ) | `19432` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `3097895` <br>( 0.6x ) | `346264` <br>( 1.026 ) | `19380` <br>( 0.997 ) | 0 | TFLM | Reference | RV32GCP | - |
| `1969300` <br>( **Base** ) | `337546` <br>( **Base** ) | `19432` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `1969300` <br>( 1.0x ) | `337552` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `1969300` <br>( 1.0x ) | `337552` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `608151` <br>( 3.2x ) | `337800` <br>( 1.001 ) | `19432` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `428279` <br>( 4.6x ) | `337800` <br>( 1.001 ) | `19432` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `1873278` <br>( 1.1x ) | `349708` <br>( 1.036 ) | `19380` <br>( 0.997 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `942627` <br>( 2.1x ) | `351426` <br>( 1.041 ) | `19380` <br>( 0.997 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `495266208` <br>( 0.1x ) | `406111` <br>( 0.957 ) | `134520` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | - |
| `495266207` <br>( 0.1x ) | `406117` <br>( 0.957 ) | `134520` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | Loop+SLP |
| `495266207` <br>( 0.1x ) | `406117` <br>( 0.957 ) | `134520` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | Loop+SLP |
| `445892345` <br>( 0.1x ) | `418478` <br>( 0.986 ) | `134464` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GCP | - |
| `49676633` <br>( **Base** ) | `424502` <br>( **Base** ) | `134528` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | - |
| `49676633` <br>( 1.0x ) | `424508` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `49676633` <br>( 1.0x ) | `424508` <br>( 1.0 ) | `134528` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `21932927` <br>( 2.3x ) | `425026` <br>( 1.001 ) | `134528` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | - |
| `10503478` <br>( 4.7x ) | `425026` <br>( 1.001 ) | `134528` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | - |
| `40750242` <br>( 1.2x ) | `436070` <br>( 1.027 ) | `134472` <br>( 1.0 ) | 0 | muRISCV-NN | Scalar | RV32GCP | - |
| `49184061` <br>( 1.0x ) | `438468` <br>( 1.033 ) | `134472` <br>( 1.0 ) | 0 | muRISCV-NN | Packed | RV32GCP | - |






## Original data

Click [here](Benchmarks-2024-02-11-TFLM-GCC.csv) to download the raw files for this benchmark.